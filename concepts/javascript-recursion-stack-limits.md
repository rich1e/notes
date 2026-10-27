---
title: >-
  JavaScript 递归的栈上限 — 尾调用位置、TCO 不可依赖与蹦床
category: concepts
tags:
  - javascript
  - programming
sources:
  - "_raw/_archived/Your Recursion Is Lying to You.md"
created: 2026-10-27T00:00:00Z
updated: 2026-10-27T00:00:00Z
summary: >-
  JavaScript 里尾递归形状不等于栈安全：TCO 在各引擎长期不可依赖，深度由用户或数据驱动时应在设计阶段就换成迭代或蹦床，而不是赌运行时的优化。
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-27"
base_confidence: 0.44
provenance:
  extracted: 0.8
  inferred: 0.15
  ambiguous: 0.05
relationships:
  - target: "[[concepts/javascript-event-loop]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/Your Recursion Is Lying to You|Your Recursion Is Lying to You]]"
---

# JavaScript 递归的栈上限

> 递归写法在逻辑上完全正确，仍然会在某个深度崩掉 —— 因为栈是物理限制，不是正确性问题。而「改成尾递归就好了」这条常识，在 JavaScript 里不成立。

## 核心事实：栈帧按调用次数消耗，与逻辑正确性无关

```js
function sum(n) {
  if (n === 0) return 0;
  return n + sum(n - 1);
}

sum(10);      // 55
sum(100000);  // RangeError / InternalError: too much recursion
```

每次调用都留在栈上等下一次返回。深度到 10 万时运行时耗尽栈空间 —— 结果本身没错，纯粹是嵌套帧数量的物理上限。

## 尾调用位置是一个精确的定义

`sum` 虽然把递归调用写在最后一行，但**不是尾递归**：`sum(n - 1)` 返回后还有待办（加到 `n` 上）。

> **只有当返回值被立即转发、后面没有任何待计算操作时，这次调用才在尾位置。**

改成累加器版本才满足：

```js
function sumTR(n, acc = 0) {
  if (n === 0) return acc;
  return sumTR(n - 1, acc + n);
}
```

运行中的总量存在 `acc` 里，而不是存在等待中的栈帧里。理论上支持 TCO 的运行时可以用常量栈空间跑完任意深度。

## TCO 在 JavaScript 里不可依赖

**这是本篇最关键的一点：** 即使结构完全正确的尾递归，在多数 JS 运行时里仍然逐次分配栈帧，大深度照样抛错。

ECMAScript 2015 在严格模式下正式规定了 proper tail calls，但主流引擎从未一致采纳：有的实现后因性能回退撤回，有的从未实现。

作者写作时（2026-05）的状况：

| 运行时 | 引擎 | 可依赖的 proper tail calls？ | 实践结论 |
| --- | --- | --- | --- |
| Chrome | V8 | 否 | 不要指望尾递归栈安全 |
| Node.js | V8 | 否 | 尾递归代码仍会溢出 |
| Deno | V8 | 否 | 与 Node/Chrome 相同 |
| Firefox | SpiderMonkey | 否 | 不要把尾递归当安全保证 |
| Safari | JavaScriptCore | 不一致 —— JSC 历史上实现过又撤回 | 不可依赖，跨版本行为变过 |
| Bun | 基于 JavaScriptCore | 取决于引擎，非跨运行时保证 | 按具体版本验证 |

**为什么这条重要：** 尾递归是**函数结构**的性质，栈复用是**运行时实现**的性质。生产环境的 JS 通常跨多个目标，正确性不该依赖某个优化器的具体行为。^[inferred]

## Fibonacci 是红鲱鱼

教科书常拿 Fibonacci 演示递归，它确实也会栈溢出，但真正的问题是**指数时间复杂度**：

```js
function fib(n) {
  if (n <= 1) return n;
  return fib(n - 1) + fib(n - 2);
}
```

调用数按 Θ(φⁿ)（φ ≈ 1.6，通常近似写成 O(2ⁿ)）增长。`fib(30)` 已经超过一百万次调用，`fib(50)` 是数百亿次。浏览器里它会在触到栈上限之前先把标签页冻住 —— 现象看起来像栈溢出，根因完全不同。

尾递归版 `fibTR(n, a=0, b=1)` 是线性的，但**仍因 TCO 不可靠而有溢出风险**。指数爆炸与栈溢出是两个问题，从外部看症状相似（页面卡死或崩溃），修法完全不同。

## 生产环境的替代方案

### 直接迭代

任何递归函数都能改写成迭代，输入深度可能增长时这通常是最安全的选择 —— 它不依赖任何运行时优化：

```js
function sumIter(n) {
  let acc = 0;
  for (let i = n; i > 0; i--) acc += i;
  return acc;
}

sumIter(1000000);   // 栈不增长
```

### 蹦床（trampoline）

想保留递归的可读结构又不想长栈，用蹦床：一个循环反复调用「返回最终值或返回下一个待调函数」的函数。

```js
function trampoline(fn) {
  let result = fn;
  while (typeof result === 'function') {
    result = result();
  }
  return result;
}

function sumTrampoline(n, acc = 0) {
  if (n === 0) return acc;
  return () => sumTrampoline(n - 1, acc + n);
}

trampoline(() => sumTrampoline(100000));   // 不溢出
```

代价是额外的函数分配与调度开销 —— 蹦床适合「保留递归结构比裸性能更重要」的场合。

## 决策规则

- 深度**由你控制且有界** → 递归可以留着，它往往是更清晰的心智模型。
- 深度**由用户输入、数据或运行环境决定** → 在设计阶段就换成迭代或蹦床，不要赌 TCO。
- 热路径上两种都跑基准，但**正确性不能建立在假定的 TCO 之上**。

配套的检查清单：永远不要在生产关键路径上假设 TCO；用贴近真实的规模上限做测试而不是玩具输入；把递归当可读性工具而不是栈安全保证。

## Open Questions

- 上表是 2026-05 的快照，各引擎状态可能已变；本页未做本机复核。若要依赖 TCO，应对目标版本实测而非引用本表。^[ambiguous]
- Bun 明确标注「按具体版本验证」而非给出确定答案，说明其 JSC 版本策略与 Safari 不同步；具体差异来源未在原文说明。

## Related

- [[concepts/javascript-event-loop]] — JavaScript 单线程执行模型与调用栈/任务队列的关系
- [[concepts/browser-process-model]] — 浏览器进程线程模型（栈溢出的运行环境背景）

## Sources

- [[_raw/_archived/Your Recursion Is Lying to You|Your Recursion Is Lying to You]] — Gábor Koós, 2026-05-09（二手博客，单一线索）
