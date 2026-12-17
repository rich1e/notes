---
title: "完整性守卫（Completeness Guard）"
category: concepts
tags: [ai-agents, ai-coding, testing, concept]
sources:
  - "repo:github.com/yetone/magpie"
  - "conversation:2026-12-17"
summary: >-
  断言「枚举的完整性」而非「行为的正确性」：新增条目必须要么接上实现、要么进例外表并写理由，两边都占或都不占都算失败。它抓的是遗漏——普通测试抓不到的那一类。
valid_from: 2026-12-17
provenance:
  extracted: 0.72
  inferred: 0.24
  ambiguous: 0.04
base_confidence: 0.64
lifecycle: draft
lifecycle_changed: 2026-12-17
tier: supporting
created: 2026-12-17T05:57:09Z
updated: 2026-12-17T05:57:09Z
relationships:
  - target: "[[concepts/agent-constraint-layers]]"
    type: derived_from
  - target: "[[concepts/anti-fake-green-verification]]"
    type: related_to
  - target: "[[references/magpie-agent-engineering]]"
    type: derived_from
snapshots:
  - "[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]"
---

# 完整性守卫（Completeness Guard）

**一个对所有「必须穷举的清单」做双向一致性检查的测试：每个条目要么接上实现，要么进例外表并写明理由；两边都占、两边都不占，都判失败。**

## 它和普通测试的区别

普通测试问「这个功能对不对」。完整性守卫问一个正交的问题：

> **「有没有哪个条目被漏掉了？」**

遗漏是**静默**的。漏接一个 agent，产品照常启动、测试照常全绿、CI 照常通过——直到某个用户报告「我的编辑器里看不到 magpie」。这种缺陷没有失败的断言可以挂靠，因为**缺失的东西不会报错**。

完整性守卫把「缺失」变成可断言的东西：把清单的真源枚举出来，与消费侧比对。

## 三个要素

| 要素 | 作用 |
|---|---|
| **真源枚举** | 从注册表 / 路由表 / 源码正则拿到「应该有全部」的清单 |
| **例外表（带理由）** | `map[id]reason`，允许不做，但必须说明为什么不做，且理由里要带 issue 号 |
| **双向一致性** | 既查「清单里有但没实现」，也查「例外表里有但其实实现了」「例外表指向已消失的条目」 |

## 实例（magpie）

### 1. 每个 agent 都要在 Library 有落点

`internal/library/every_agent_test.go:62` `TestEveryAgentInLibrary`，真源是 `agent.All()`：

```go
why, listed := noLibrary[a.ID]
tg := targetOf(a)
switch {
case tg == nil && !listed:
    t.Errorf("%s (%s): no place in the Library; give it a target in targetOf, or a reason in noLibrary", ...)
case tg != nil && listed:
    t.Errorf("%s: in noLibrary (%q) but has a target", ...)
case tg != nil && tg.Skills == "" && tg.MCP == nil && tg.Instructions == "":
    t.Errorf("%s: a target with nothing in it", ...)
}
```

三种失败形态一网打尽：**没人管**、**自相矛盾**、**接了个空壳**。例外表 `noLibrary` 是 `map[string]string`，值必须是理由——实测 46 条里绝大多数写着 `"not looked at (#5897)"`，即「知道没做，登记了，有 issue」。

### 2. 每条路由都要有对应的 CLI 命令

`internal/cli/settings_parity_test.go:728` `TestEveryRouteHasACommandOrIsNamed`。真源不是手写清单，而是**从源码正则抽取**：

```go
re := regexp.MustCompile(`HandleFunc\("([A-Z]+ /api/[^"]*)"`)
```

然后四路校验：路由既无命令又不在 `notYet` → 失败；两边都有 → 失败；`cliForRoute` 指向不存在的路由 → 失败；命令名不是真的 magpie 子命令 → 失败。

### 3. 每个设置项保存时不能被丢掉

`internal/gui/settings_keep_test.go:114` `TestSettingsSaveKeepsWhatItDoesNotSend` —— 枚举所有设置项，断言「保存一次、未改动的字段仍在」。

## 一个容易被忽略的细节：先证明枚举本身不为空

上面第 2 条里有一句关键代码：

```go
if len(routes) < 200 {
    t.Fatalf("read %d routes from internal/gui", len(routes))
}
```

正则抽取器一旦失效（改了写法、换了文件布局），得到的是**空清单**——而空集与任何集合都没有冲突，双向检查会全部通过，守卫**静默失效**。

> 所以完整性守卫必须自带一条「规模下界」断言：**先证明清单非空，再拿它去比对。** 否则它比没有更危险，因为它给了你「我在守」的错觉^[inferred]。

## 什么时候用

适合：

- 有一份**中心注册表**（agent 列表、路由表、设置项、模型目录、插件清单）；
- 每个条目在**多处**需要配套实现（实现 + 文档 + CLI + 迁移脚本）；
- 历史上出现过「加了 A 忘了 B」的事故。

不适合：

- 清单本身是动态发现的（没有中心真源，枚举不出来）；
- 例外会长期占多数——那时真正的问题是「这套机制该不该存在」，不是守卫。

## 代价：例外表会腐烂

`noLibrary` 里 46 条中有 40+ 条是同一个理由 `"not looked at (#5897)"`。这暴露了这类守卫的固有风险：

- **例外表让「不完整」变得合法**，于是它自然会长成新的债；
- 理由必须能被机器区分（「没看过」与「不需要」是两件事，但都写进同一个 map）。

缓解办法：把例外分成「已判定不需要」与「尚未处理」，后者带期限或计数；否则半年后没人知道这张表还剩多少是真决定^[inferred]。

## 与其它约束的关系

它属于 [[concepts/agent-constraint-layers]] 的第 3 层（不变量），和 [[concepts/anti-fake-green-verification]] 是天然搭档：后者保证「测试会红」，前者保证「测试覆盖了每一个条目」。两者合起来，才挡住了「全绿但漏了一半」这种最典型的 Agent 产物^[inferred]。

在 magpie 的整体体系里的位置见 [[references/magpie-agent-engineering]]；这三个守卫的规则条目在 `LESSONS.md` 里叫「A new route, setting or agent runs the packages whose guards list them」。

## Related

- [[references/magpie-agent-engineering]] — 约束系统全貌
- [[concepts/anti-fake-green-verification]] — 配套的反假绿
- [[concepts/agent-constraint-layers]] — 所属的不变量层
- [[concepts/capability-seam]] — 结构层面对应的「换实现不改调用方」

## Sources

- 代码：`internal/library/every_agent_test.go`、`internal/cli/settings_parity_test.go`、`internal/gui/settings_keep_test.go`（magpie `e10b0f3`）
- 规则条目：`LESSONS.md` → "A new route, setting or agent runs the packages whose guards list them"
- 快照：[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]
