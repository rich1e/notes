---
title: 专业化的三个轴：领域 × 阶段 × 会话拓扑
category: synthesis
tags: [ai-agents, workflow, claude-code, synthesis]
sources:
  - concepts/ai-tool-specialization
  - concepts/bmad-delivery-loop
  - concepts/claude-code-three-modes
created: 2026-12-02T09:54:33Z
updated: 2026-12-02T09:54:33Z
summary: >-
  领域专业化（谁擅长什么）、阶段专业化（交付流程的哪一步）、会话拓扑专业化（Default/Subagents/Teams）是三条正交轴；多数失败源于用一条轴去解决另一条轴的问题。
provenance:
  extracted: 0.25
  inferred: 0.72
  ambiguous: 0.03
base_confidence: 0.40
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
relationships:
  - target: "[[concepts/ai-tool-specialization]]"
    type: related_to
  - target: "[[concepts/bmad-delivery-loop]]"
    type: related_to
  - target: "[[concepts/claude-code-three-modes]]"
    type: related_to
---

# 专业化的三个轴：领域 × 阶段 × 会话拓扑

## The Connection

[[concepts/ai-tool-specialization]]、[[concepts/bmad-delivery-loop]] 和 [[concepts/claude-code-three-modes]] 分别从三个角度谈「把工作拆开」：

- **领域**：视觉归 Stitch、逻辑归 Claude Code、数据归 NotebookLM。
- **阶段**：Clarify → Plan → Build → Learn，每个阶段有对应的命名 agent。
- **拓扑**：Default（单会话）、Subagents（主会话 + 短命子任务）、Agent Teams（leader + 独立长会话）。

它们经常被当成三套互相竞争的方法论，但更准确的读法是：**这是三条正交的拆分轴，回答的是三个不同的问题。**^[inferred]

## 三条轴

| 轴 | 回答的问题 | 单位 | 源页面 | 主要收益 | 主要代价 |
|---|---|---|---|---|---|
| **领域** | 谁擅长这件事？ | 工具 / agent 专长 | [[concepts/ai-tool-specialization]] | 上下文不重叠、工具可专精 | 交接需要协议；摘要会丢证据 |
| **阶段** | 现在处于交付的哪一步？ | Clarify / Plan / Build / Learn | [[concepts/bmad-delivery-loop]] | 每步有明确产出与负责人 | 小任务容易流程过度；阶段仪式化 |
| **拓扑** | 用几个会话、如何通信？ | 单会话 / 子任务 / 团队 | [[concepts/claude-code-three-modes]] | 并行、隔离、token 节流 | 成本随会话数线性增长；协调开销 |

三者的关键差异在「失败时长什么样」：

- 领域轴失败 → 交接时只传自然语言摘要，下游拿不到可回放的证据。^[inferred]
- 阶段轴失败 → 清晰小改动也被迫走完 Clarify/Plan，流程成本高于任务本身。
- 拓扑轴失败 → 用更多 agent 去解决一个本可以靠更窄工具或更清晰任务定义解决的问题，token 线性上涨而质量不涨。^[inferred]

## Where They Co-occur

三页在 vault 里通过「多 agent」「token 优化」「agent 架构」簇相连：BMAD 页面明确把 5 个命名 agent 称为「工具栈专业化分工」；三模式页面把 Agent Teams 的模型分级视为成本工程；专业化页面则把 MCP 视为分工的协议基础。三者共同出现在讨论「一个任务应该交给谁、走几步、开几个会话」的页面里。^[inferred]

## Cross-cutting Insight

**先选领域，再选阶段，最后才选拓扑。**

这个顺序来自三条轴的代价结构：领域拆分缩小每次调用的任务面，通常降低单次成本；阶段拆分增加流程步骤，但每步的产出可复用；拓扑拆分增加**并发的会话数**，成本随 teammate 线性增长，且协调开销最高。^[inferred]

多数团队把顺序做反了：一遇到复杂任务就开 Agent Teams（拓扑），却没有先明确领域边界（哪些活不该由这个 agent 做）和阶段产物（这一步该交付什么）。结果是多个会话在同一团模糊任务上并行，token 花在重复探索而非分工。

反过来，三条轴也不能互相替代：

- **Agent Teams 不是领域专业化**。给 5 个 teammate 相同的 prompt，只是把同一个模糊任务复制 5 份；领域轴要回答的是「谁不该做这件事」。^[inferred]
- **BMAD 的阶段不是领域专长**。Mary 是 Business Analyst，不代表她拥有数据查询工具或设计 token 的领域能力；阶段角色解决的是「何时做什么」，不是「谁最擅长」。
- **领域专家不必是独立会话**。一个窄工具可以被 Default 会话直接调用，也可以封装成 Subagent；拓扑是部署选择，不是专长本身。^[inferred]

## Tensions and Trade-offs

- **BMAD 的命名 agent 同时占了两条轴**：Mary/John/Sally 既是阶段角色，也被人格化为领域专家。这让「阶段轴」在实践中很难与「领域轴」分离。^[inferred]
- **Agent Teams 的 leader 拆分任务时，实际上在做阶段分解**：leader 先 plan、再分派，拓扑轴依赖阶段轴。纯正交只存在于概念层。
- **三条轴都增加协调点**：领域拆分增加交接，阶段拆分增加门禁，拓扑拆分增加会话。三者叠加时，协调成本可能相乘而非相加。^[inferred]

## Strongest Objection

这三条轴可能是**事后分类**：三个页面来自不同来源（一篇 Medium 文章、BMAD 官方仓库、Anthropic 文档），它们从未声称自己属于同一个分类体系。把「领域 / 阶段 / 拓扑」并列，可能只是本文为了整齐而构造的框架；真实使用中，选择一条轴几乎总会强制另一条轴的选择，正交性不成立。

> test: 取一个具体任务，尝试只改变一条轴而保持另外两条不变（例如同一领域分工下只切换 Default→Subagents；同一阶段流程下只替换领域工具）。如果找不到这样的对照，说明三轴并不独立。

## Open Questions

- 三条轴有没有可测的成本排序？领域拆分通常最便宜，拓扑最贵，但这只是推断，缺少对照数据。
- 一个 agent 能否同时在三条轴上专业化（窄领域 + 固定阶段 + 独立会话）？还是能力会因过度约束而下降？
- 当阶段轴与领域轴冲突时（BMAD 的 Plan 阶段需要架构专长，但架构 agent 属于领域轴），应该由谁裁决？

## Related

- [[concepts/ai-tool-specialization]] — 领域轴
- [[concepts/bmad-delivery-loop]] — 阶段轴
- [[concepts/claude-code-three-modes]] — 拓扑轴
- [[concepts/agent-team-cost-overhead]] — 拓扑轴的成本约束
- [[synthesis/concepts-ai-tool-specialization × concepts-deterministic-agent-memory]] — 领域轴 × 证据边界
- [[synthesis/concepts-agent-team-cost-overhead × concepts-ai-tool-specialization]] — 拓扑成本 × 领域分工
