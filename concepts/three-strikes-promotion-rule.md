---
title: "三振晋升（Seen 3× 规则）"
category: concepts
tags: [ai-agents, ai-coding, knowledge-management, concept]
sources:
  - "url:https://mp.weixin.qq.com/s/kCbn1DSPbhX5ak-2ojAgog"
summary: >-
  同类教训在 3 个以上不同日期复发，才从「错题本」晋升为「永久规范」并写成测试。1 次是噪音，2 次是巧合，3 次跨越不同日期才算模式——这是把 Agent 行为熵转成环境规则熵的机制。
valid_from: 2026-12-08
provenance:
  extracted: 0.76
  inferred: 0.20
  ambiguous: 0.04
base_confidence: 0.55
lifecycle: draft
lifecycle_changed: 2026-12-17
tier: supporting
created: 2026-12-17T05:42:19Z
updated: 2026-12-17T05:42:19Z
relationships:
  - target: "[[concepts/agent-environment-engineering]]"
    type: derived_from
  - target: "[[concepts/agent-constraint-layers]]"
    type: related_to
  - target: "[[concepts/darwin-ratchet-mechanism]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/wechat-2026-12-08-magpie-170-versions|wechat-2026-12-08-magpie-170-versions]]"
---

# 三振晋升（Seen 3× 规则）

## 机制

magpie 团队设一个**独立目标的 Agent**，每天夜间复盘过去 24 小时合并的提交，专门打捞一类记录：**当天发布、当天返工**。处理流程是：

1. 以「规则 + 事故现场（commit hash / issue 号）」写进 `LESSONS.md`（错题本），标 `Seen N× (日期)`；
2. 同类教训在 **≥3 个不同日期**复发 → 晋升进 `docs/code-standards.md`；
3. 晋升时尽可能**写成自动化测试**（即从第 4 层软约束搬到第 2/3 层硬约束，见 [[concepts/agent-constraint-layers]]）。

## 为什么是「不同日期」而不是「3 次」

同一天里连踩三次，只说明**这一次任务**的上下文有问题（同一个误解被重复执行）。跨越不同日期仍然复发，说明错误来自**环境**而不是某次对话——只有后者值得固化成规则。

> 判据可以形式化成：`复发次数` 与 `跨度天数` 必须同时达标。只看次数会被一次灾难性 session 带偏。

## 它到底在做什么：熵的转移

对比 OpenAI Harness Engineering 的慢环（doc-gardening、扫偏差、自动发起重构 PR，目标是**对抗熵增**）：

| | OpenAI | magpie |
|---|---|---|
| 目标 | 对抗熵增（系统逐渐混乱） | **熵的转移** |
| 手段 | 定期清理、重构 | 把行为熵沉淀为结构熵 |
| 结果 | 系统回到有序 | 规则库变复杂，换取确定性 |

也就是说：**用「环境规则库的复杂度」上限，换「Agent 行为方差」的下限**。代价是规则库会越来越重，最终需要回收机制——magpie 目前只做了单向升维（只升不降）。

## 与棘轮机制的异同

[[concepts/darwin-ratchet-mechanism]] 也是「只进不退」：只在改进被验证后前进一步，退步自动回滚。区别在于**晋升的对象**：

- 棘轮：晋升的是**产物**（更好的 skill / 更好的分数）；
- 三振：晋升的是**约束**（把教训变成门禁）。

两者都缺同一件事：**降级通道**。一旦环境变了（模型变强、业务变窄），旧的约束就变成纯摩擦，而「只进不退」的结构天然无法把它摘掉^[inferred]。

## 落地要点

- 错题本必须带**事故现场**（hash / issue 号），否则一年后没人能判断这条规则还成不成立；
- 日期戳是判据的一半，不能省；
- 晋升时必须同步写测试，否则只是从一份散文搬到另一份散文；
- 需要一个**不承担交付目标**的 Agent 来做这件事——让交付 Agent 顺便复盘，它一定会优先交活。

## Related

- [[concepts/agent-environment-engineering]] — 上位框架（阶段三）
- [[concepts/anti-fake-green-verification]] — 常被「三振」的典型条目
- [[concepts/dual-loop-agent-delivery]] — 慢环的另一种形态
- [[references/magpie-agent-engineering]] — 原始做法

## Sources

- [[_raw/_archived/wechat-2026-12-08-magpie-170-versions|原文快照]]（第二节）
- https://mp.weixin.qq.com/s/kCbn1DSPbhX5ak-2ojAgog
