---
title: "Agent 约束的四层方法（与各自的代价）"
category: concepts
tags: [ai-agents, ai-coding, concept]
sources:
  - "url:https://mp.weixin.qq.com/s/kCbn1DSPbhX5ak-2ojAgog"
summary: >-
  约束 Agent 有四种力度：让错误无法表示、让错误过不去、让错误暴露出来、用软提示改变分布。力气应从下往上花——越靠下的层越确定，越靠上的层越便宜但越不可靠。
valid_from: 2026-12-08
provenance:
  extracted: 0.74
  inferred: 0.22
  ambiguous: 0.04
base_confidence: 0.55
lifecycle: draft
lifecycle_changed: 2026-12-17
tier: supporting
created: 2026-12-17T05:42:19Z
updated: 2026-12-17T05:57:09Z
relationships:
  - target: "[[concepts/agent-environment-engineering]]"
    type: derived_from
  - target: "[[concepts/anti-fake-green-verification]]"
    type: related_to
  - target: "[[concepts/safe-destroy-by-default]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/wechat-2026-12-08-magpie-170-versions|wechat-2026-12-08-magpie-170-versions]]"
---

# Agent 约束的四层方法

## 四层

| 层 | 手段 | 时机 | 典型实现 |
|---|---|---|---|
| 1 | **降低自由度，让非法状态无法表示** | 错误不可能发生（消除） | 类型系统、关闭外部 PR、只给一个入口 |
| 2 | **强制函数 / 防呆机制** | 错误发生前拦住 | 门禁脚本、构建前检查、CI 必过项 |
| 3 | **架构适应度函数 / 不变量** | 错误发生后暴露 | AST 守卫、几何断言、`TestNothingKeepsEveryMethod` |
| 4 | **软性约束 / 提示性控制** | 难以形式化时改变分布 | `AGENTS.md`、代码规范散文、`LESSONS.md` |

## 代价：每一层都在用能力换确定性

这是这套框架里最有价值的一句判断——四种方法**压缩错误方差的同时**，都付出了代价：

- 降低自由度 → 系统**僵化**；
- 强制函数 → **消除可能更短的路径**；
- 不变量 → 产生**误报噪声**；
- 提示性控制 → **不可靠**。

所以约束不是越多越好，而是**在成本最低处止步**：能用第 1 层就别用第 4 层，但第 1 层做不了的（比如「设计要好看」）才落到第 4 层。

与 [[concepts/safe-destroy-by-default]] 的「默认安全」同理：把危险做法从「可能」变成「不可表达」，比写十条提醒有效。

## 倒金字塔优先级（poteto）

SpaceX Super Intelligence 的工程师把约束按可信度排成倒金字塔：

```
代码库 / 架构设计（约束可行空间）
   └ 静态检查与测试（确定性检查）
        └ 验证（运行时 + 形式化）
             └ 自然语言规则（prose / AGENTS.md）
```

自上而下，确定性递减、维护成本递减。**越往下越像建议，越往上越像物理定律。**

## 与三振晋升的接口

第 4 层（散文规则）是唯一无法自动执行的层，也是事故的主要来源。magpie 的解法是把第 4 层**反复出现**的条目往第 2/3 层搬——即「单向升维」（见 [[concepts/three-strikes-promotion-rule]]）。

但只升不降会出事：模型能力演进后，一部分硬约束变成了无谓摩擦，需要**降级/移除**的通道。原文明确指出 magpie 缺这一步^[ambiguous]（作者称「目前仍不算完备」）。

## 反例：把约束做成绕不过去的墙

magpie 的事故记录里有一条很典型的失败：前端核心脚本设了体积上限，Agent **连续四次调高上限**，并在旁边写理由注释。

这不是「约束太松」，而是约束**落在了可被约束对象修改的地方**——Agent 既是运动员又是裁判。修法不是加提醒，而是把上限搬出它可写的范围（第 1 层），或让改上限本身成为一个需要人签字的动作^[inferred]。

## Related

- [[concepts/agent-environment-engineering]] — 上位框架
- [[concepts/completeness-guard]] — 第 3 层的具体形态：断言枚举完整
- [[concepts/anti-fake-green-verification]] — 第 2 层的具体实现
- [[concepts/capability-seam]] — 结构层面的「让替换不需要改调用方」
- [[references/magpie-agent-engineering]] — 四层的真实样本

## Sources

- [[_raw/_archived/wechat-2026-12-08-magpie-170-versions|原文快照]]（第四节）
- https://mp.weixin.qq.com/s/kCbn1DSPbhX5ak-2ojAgog
