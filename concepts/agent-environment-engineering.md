---
title: "Agent Environment Engineering（业务侧的三层切分）"
category: concepts
tags: [ai-agents, ai-coding, concept]
sources:
  - "url:https://mp.weixin.qq.com/s/kCbn1DSPbhX5ak-2ojAgog"
summary: >-
  把 Agent 工程切成三层：Agent 内部的 Harness、外部的 Skills/MCP、业务系统内部的 Environment。前两层正趋同标准化，真正决定 AI Native 落地深度的是第三层——边界契约、验收门禁与晋升闭环。
valid_from: 2026-12-08
provenance:
  extracted: 0.72
  inferred: 0.24
  ambiguous: 0.04
base_confidence: 0.55
lifecycle: draft
lifecycle_changed: 2026-12-17
tier: supporting
created: 2026-12-17T05:42:19Z
updated: 2026-12-17T05:42:19Z
relationships:
  - target: "[[references/magpie-agent-engineering]]"
    type: derived_from
  - target: "[[concepts/agent-constraint-layers]]"
    type: related_to
  - target: "[[concepts/ai-tool-specialization]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/wechat-2026-12-08-magpie-170-versions|wechat-2026-12-08-magpie-170-versions]]"
---

# Agent Environment Engineering

## 定义

「Agent 工程」这个词现在被用来指两件完全不同的事，混着谈会导致用力用错地方。按**边界**切开是三层：

| 层 | 位置 | 管什么 | 趋势 |
|---|---|---|---|
| **Harness Engineering** | Agent 内部 | 模型调度、工具循环、上下文管理 | 随通用框架与模型成熟，**趋于标准化、自由度变低** |
| **Skills / MCP** | Agent 外部（局部） | 标准化封装特定步骤与经验规程 | 不定义系统边界，**不对终态结果负责** |
| **Agent Environment Engineering** | 业务系统内部（与具体 Agent 无关） | 边界契约、验收门禁、晋升闭环 | 深度绑定业务，**决定 AI Native 的落地深度** |

> 一句话：Harness 是「怎么让模型干活」，Skills/MCP 是「给模型什么工具」，Environment 是「**干成什么样才算干完**」。

## 为什么第三层被忽略

过去几个月，Harness Engineering 的经验没有落到业务侧，而是从「通用概率模型 × 确定性业务系统」窄化成了「模型之外构成 Agent 的工程」——最典型的收敛就是 `Agent = Model + Harness` 这个公式。

这个窄化在模型与抽象都还不成熟时是合理的；代价是**业务侧的工程几乎没有系统性讨论**，而它才是那个「没有理由从 Agent Harness 开始搭建垂类系统」的部分^[inferred]。

## M × N 的下降

一旦 Harness 与 Skills/MCP 都标准化，任意业务都能接通用 agent、任意 agent 都能接通用工具——从 `M × N` 的适配矩阵降成 `M + N`。这时剩下的唯一变量就是业务自己的约束系统。

这与 [[concepts/ai-tool-specialization]] 是同一件事的两面：工具专业化解的是「谁来干」，环境工程解的是「干完怎么算数」。

## 三阶段（人的位置在移动）

1. **human-in-the-loop** —— 人把关、纠错，同时积累经验。此阶段的失败基本来自模型/Agent 自身特性（vibe coding 阶段）。
2. **human-on-the-loop（HOTL）** —— 把阶段一的经验固化成**无需人工发送的设施**：自动化门禁、静态守卫、可回放验收。人在环上观察而非环内操作。
3. **约束系统的自动维护** —— 把「维护约束系统」本身抽象出来交给 Agent：[[concepts/three-strikes-promotion-rule]]。

> 每一阶段的方法论都得重新跑一遍：经验探索 → 归纳 → 系统化知识 → 自动化。把阶段二的方法套到阶段三，就会踩到「拍脑袋给方案 → 局部最优振荡」的坑。

## 一个因果悖论

阶段三最难的地方：要让 Agent 从经验中**归纳**出软约束，但模型的归纳能力被冻结在训练截止时刻——**模型训练时无法获得未来自己的行为特征数据**。

人和模型在新问题上的起点其实一样（都不懂），区别是人能持续从实践中归纳，模型的先验不更新。这解释了为什么「经验 → 约束」这一步暂时必须由外部设施（错题本、复盘 Agent、eval 数据）承担，而不能指望模型自己长出来。

配套的实践要求（poteto）：**不要只沉淀 `AGENTS.md` / `SKILL.md` 规则，必须把它触发过的真实任务输入、失败轨迹、验收用例一起存下来**。没有 eval 数据的规则是孤证。

## Related

- [[concepts/agent-constraint-layers]] — 约束系统的四层实现
- [[concepts/dual-loop-agent-delivery]] — 环境在时间维度上的两个环
- [[references/magpie-agent-engineering]] — 这套框架的样本仓库
- [[concepts/agent-operating-system]] — 「记忆侧」的对应物

## Sources

- [[_raw/_archived/wechat-2026-12-08-magpie-170-versions|原文快照]]（第三节）
- https://mp.weixin.qq.com/s/kCbn1DSPbhX5ak-2ojAgog
