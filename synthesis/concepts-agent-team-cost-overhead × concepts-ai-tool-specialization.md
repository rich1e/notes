---
title: Agent Team 成本 × AI 工具专业化
category: synthesis
tags: [ai-agents, cost, token-optimization, synthesis]
sources:
  - concepts/agent-team-cost-overhead
  - concepts/ai-tool-specialization
  - concepts/claude-code-agent-teams
created: 2026-12-02T09:38:21Z
updated: 2026-12-02T09:38:21Z
summary: >-
  Agent Teams 的成本随 teammate 线性增长，专业化则通过缩小每个上下文来降本；两者叠加是一条 U 形曲线——分工的收益必须大于新增的交接与协调 token，否则越专业越贵。
provenance:
  extracted: 0.25
  inferred: 0.72
  ambiguous: 0.03
base_confidence: 0.40
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
relationships:
  - target: "[[concepts/agent-team-cost-overhead]]"
    type: related_to
  - target: "[[concepts/ai-tool-specialization]]"
    type: related_to
---

# Agent Team 成本 × AI 工具专业化

## The Connection

[[concepts/agent-team-cost-overhead]] 给出一条硬约束：Agent Teams 的 token 成本**随 teammate 数线性增长**，因为每个 teammate 有独立 context window；官方推荐 3-5 人、每人 5-6 个任务。

[[concepts/ai-tool-specialization]] 给出一条降本直觉：把任务拆给擅长的工具，每个上下文不重叠，token 利用率更高。

把两条放在一起，会出现一个反直觉的结论：**专业化既是降本手段，也是成本放大器。** 拆分让每个 agent 的上下文更小，但拆分会增加 agent 数量与交接次数——而交接本身要花 token。^[inferred]

## Where They Co-occur

两者共同出现在 Agent Teams 的成本讨论、omo/BMad 的多 agent 编排页，以及 token 优化簇。成本页甚至直接把「按模型分级调度」列为专业化的一个实例（Lead Opus + 干活 Sonnet/Haiku）。^[inferred]

## Cross-cutting Insight

**专业化只有在「交接成本 < 被移除的上下文成本」时才降本。**

设一个任务原本需要上下文 C。拆成 k 个专业 agent 后，每个 agent 的上下文约为 C/k，但每次交接要传任务说明、引用、结果摘要，成本为 h。总成本大致是 `k × (C/k) + (k-1) × h = C + (k-1)h`——**只要 h > 0，拆得越多越贵**。只有当专业化真的把某些上下文从每个 agent 里彻底移除（例如视觉 agent 完全不需要代码库），使 `k × C_k < C`，净收益才出现。^[inferred]

这解释了几件事：

- 为什么官方推荐 3-5 个 teammate，而不是 15 个：`(k-1)h` 随 k 线性增长，协调成本最终压过并行收益。
- 为什么「按模型分级」是更安全的专业化：它不增加 agent 数量，只降低单个 agent 的单价，`h` 几乎不变。^[inferred]
- 为什么简单任务不该拆：C 本来就小，`(k-1)h` 很容易超过节省的上下文。

## Tensions and Trade-offs

- **上下文隔离 vs 共享事实**：专业化要求上下文不重叠，但交接需要共享事实；共享得越多，`h` 越大，专业化收益越小。
- **模型分级 vs 领域分级**：两者都叫「专业化」，但前者降单价、后者降上下文面。混用会让成本归因变得困难——省下的钱到底来自便宜模型，还是来自更小的 context？^[inferred]
- **可观测性缺口**：团队 dashboard 只算主 lead 的时长，真实账单可能远高于显示值；如果用 dashboard 评估专业化收益，会系统性高估。^[inferred]

## Strongest Objection

这个 U 形模型是本文构造的经济学类比，源页面并没有给出 `h` 的测量，也没有任何页面做过「N 个专业 agent vs N 个通用 agent」的对照实验。专业化可能主要收益在**质量**而非成本：更窄的上下文让模型犯错更少，返工减少带来的节省可能远大于交接开销，而本文的公式完全没算返工。

> test: 在相同任务集上，比较 3 个专业 agent 与 3 个通用 agent 的总 token、返工次数与最终质量；若专业组返工显著更少，成本模型应把返工项加回去。

## Open Questions

- 交接成本 `h` 在 MCP 工具调用里大概占多少 token？有没有页面记录过实测？
- 模型分级与领域分级能否叠加到同一个 agent（便宜模型 + 窄领域），还是会产生能力缺口？
- 当团队规模达到 6+ 时，协调成本的增长是线性的还是超线性的？官方只说「协调爆炸」，没有曲线。

## Related

- [[concepts/agent-team-cost-overhead]]
- [[concepts/ai-tool-specialization]]
- [[concepts/claude-code-agent-teams]] — 团队机制与模型分级
- [[skills/claude-code-token-optimization]] — 通用 token 优化
- [[synthesis/concepts-agent-team-cost-overhead × entities-oh-my-openagent]] — 成本 × 编排器
