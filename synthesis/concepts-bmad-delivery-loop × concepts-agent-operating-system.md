---
title: bmad-delivery-loop × agent-operating-system
category: synthesis
tags:
  - bmad-method
  - agent-orchestration
  - workflow
  - memory
  - design-patterns
sources:
  - "[[concepts/bmad-delivery-loop]]"
  - "[[concepts/agent-operating-system]]"
  - "[[concepts/bmad-preventing-agent-conflicts]]"
  - "[[entities/bmad-method]]"
  - "[[concepts/claude-mem-memory-architecture]]"
created: 2026-08-12T05:49:00Z
updated: 2026-12-23T05:34:30Z
summary: "BMad 4 阶段交付闭环（Clarify→Plan→Build→Learn）vs AOS 5 层持续 memory 框架：前者管工作流节奏，后者管状态跨会话持久化——两者互补而非竞争，合体才能让 AI agent 交付跨越单次会话。"
provenance:
  extracted: 0.20
  inferred: 0.72
  ambiguous: 0.08
base_confidence: 0.62
lifecycle: draft
lifecycle_changed: "2026-12-23"
lifecycle_reason: "refreshed against local vault source pages on 2026-12-23"
---

# BMad 交付闭环 × Agent Operating System

## 关联

两个概念来自不同来源。2026-12-23 用 `/tmp/cooc_b11.py` 重算，**同时链接两者的页共 7 个（含本页；不含本页 6 个）**：

- `entities/bmad-method` 同时链接两者——v7 口径下 `bmad-checkpoint-preview` 已改名 **`bmad-walkthrough`**；BMad 的 Learn 阶段产物可类比 AOS 的 compact checkpoint 模板
- `concepts/bmad-named-agent-architecture`、`entities/bmad-named-agent`、`concepts/dual-loop-agent-delivery` 也同时链接两者
- `concepts/bmad-preventing-agent-conflicts` **只链接 AOS，不链接 bmad-delivery-loop**——它讲的是 BMad 的 ADR 防多 agent 冲突决策，对应 AOS 的 ADR 层
- `misc/web-youtube-com-watch-v-cskoa-ccmq0w` **只链接 AOS，不链接 bmad-delivery-loop**——它讲 shared memory MD 把 AOS 的 Handoff 层从"单 session 交接"扩展为"多 agent 团队交接"

## 跨框架洞见

**BMad 描述工作流节奏（何时做什么），AOS 描述记忆架构（在哪里存什么）—— 两者各解决一半问题，合体才能让 AI agent 真正跨会话持续交付。** ^[inferred]

BMad 的 4 阶段是时序的："先 Clarify（澄清）再 Plan（计划）再 Build（构建）再 Learn（学习）"。它很好地描述了单次工作节律，但**沉默于一件事**：如果 Build 阶段用掉了 Claude 的整个上下文窗口怎么办？Clarify 阶段的决策在 compact 后还能被下一个会话访问吗？

AOS 的五层 memory（Handoff / Auto Memory / claude-mem / ADR / Knowledge Base）恰好填补这一沉默：

| AOS 层 | 对应 BMad 阶段 | 具体内容 |
|---|---|---|
| **Handoff (Task Memory)** | Clarify → Plan 边界 | 任务进展 + 当前上下文交接；在任务进展 / handoff / compact 前后更新 |
| **Auto Memory (Working Memory)** | Build 阶段 | 当前 session 的短期推理、步骤、临时信息；每次推理 / 任务推进更新 |
| **claude-mem (Semantic Memory)** | Build → Learn | 稳定知识点、通用事实、可迁移经验；`PostToolUse` async hook **每次工具调用都捕获**（默认跳过 `ListMcpResourcesTool` / `SlashCommand` / `Skill` / `TodoWrite` / `AskUserQuestion` 这类噪音工具），失败调用走 `PostToolUseFailure` 也进记忆，`Stop` hook 在会话结束汇总 summary，`SessionStart(startup／clear／compact)` 从**第二次会话**起注入 |
| **ADR Memory (Decision Memory)** | Plan → Build 边界 | 架构决策、理由、权衡、替代方案；重大决策时 / compact 后回顾 |
| **Knowledge Base (Knowledge Memory)** | Learn → Clarify | 设计标准、规范、通用规则、最佳实践；知识沉淀、标准变更时更新 |

> compact checkpoint **不是第六层**——AOS 里它是「把 compact 当同步点」的 7 段固定模板，与五层并列的交付物。

**第二个洞见：两框架对"Learn 阶段"的理解相互强化。** BMad 的 Learn 是"retrospective + checkpoint preview + 调整回 Plan"（出自 `concepts/bmad-delivery-loop`，v6 口径），偏定性；AOS 的 compact checkpoint 是一个 **7 段固定段落**的 markdown 模板（`Done` / `Todo` / `Decisions` / `Risks` / `Open Questions` / `Next Actions` / `Candidate Long-term Memories`），并被明确当作 handoff 协议使用。把 AOS 的模板用在 BMad 的 Learn 阶段，可以把 retrospective 从"感觉复盘"升级为"可被下一会话 agent 直接消费的结构化上下文" ^[inferred]。

## 张力与权衡

- **主动 vs 被动记忆写入**：BMad 的 Clarify/Plan 产物需要人工 review 后手动写入 ADR；AOS 的 claude-mem 层是自动 hook 捕获，确实会捕获噪声（每次工具调用都记，只靠 `CLAUDE_MEM_SKIP_TOOLS` 挡掉一小批噪音工具）。两种策略在高速 Build 阶段会产生结构性冲突——hook 记录太细，ADR 记录太慢。
- **框架深度**：BMad 要求团队接受一套完整的敏捷 vocabulary（epics/stories/sprints）；AOS 是 memory 抽象，与工作流无关。前者适合有组织纪律的团队，后者适合独立开发者 ^[ambiguous]。
- **"Learn → Clarify" 的回路速度**：BMad 假设每个闭环结束后有人工 review；AOS 的 SessionStart hook 是自动触发，下一会话直接继承记忆而不需要人工审批。两种回路速度对 agent 自主性的要求不同。

## 最强质疑

**AOS 实际上比 BMad 更激进 —— 两者真的兼容吗？** 质疑：AOS 设计的最终目标是"无限 AI 工作流"（compact → inject → 继续），需要最小化人工介入；而 BMad 的闭环常被读成以"人工 review"作为阶段门。**但源页只给了 "Right-sized process — Go directly to implementation for clear changes or add deeper planning for larger initiatives"，没有写"Clarify 结束前产品 owner 必须确认"这道门** ^[ambiguous]。如果把 AOS 的 auto-memory 塞进 BMad，可能是在绕过 BMad 要求的人工门控，让 AI 在没有显式确认的情况下"记住并继续" —— 这会破坏 BMad 的"right-sized process"原则。

> **test：** 找一个已经在用 BMad 的团队，让 claude-mem hook 在 Build 阶段自动记录，然后问他们"下一轮 Clarify 之前，你们有没有 review 过 claude-mem 注入的内容？"如果答案是"没有"，则说明 AOS auto-memory 确实绕过了 BMad 的阶段门。

## 未解问题

1. BMad 的 SKILL 文件与 AOS 的 KB（knowledge base）层有多少重叠？能否把 BMad SKILL 文件直接作为 AOS KB 的内容？
2. BMad 的 `bmad-build` workflow 与 AOS 的 compact checkpoint 模板能否合并为单一模板？
3. 在高频 Build 场景（每天多次 PR），AOS 的 5 层 memory 该如何决定写入哪一层？是否需要一个"layer router"？

## 核对说明（2026-12-23）

- 源页：`concepts/bmad-delivery-loop`（v6 口径，`entities/bmad-method` 自注"尚未按 v7 刷新"）、`concepts/agent-operating-system`（2026-12-18 重写为五层 memory 分工 + compact 同步点 + 事件驱动）、`concepts/bmad-preventing-agent-conflicts`、`entities/bmad-method`（v7）、`concepts/claude-mem-memory-architecture`
- 本轮修正：共现从"3 页"改为实测 **7 页（含本页）**，并纠正两处误挂（`bmad-preventing-agent-conflicts` 与 `misc/web-youtube-com-watch-v-cskoa-ccmq0w` 都**只**链接 AOS）；AOS 五层表把 **Auto Memory 与 claude-mem 拆回两层**（原表把两者合成一行，还把 compact checkpoint 当成第五层）；删掉源里没有的"捕获 30 分钟以上的 Build 活动"；compact checkpoint 模板由"当前目标 / 已读文件 / 测试结果 / 决策理由 / 失败原因"改为 AOS 实际的 **7 段**；`bmad-checkpoint-preview` 在 v7 已改名 `bmad-walkthrough`；"Clarify 结束前产品 owner 必须确认"标为无源
- `concepts/bmad-delivery-loop` 的 4 阶段（Clarify→Plan→Build→Learn）与 `entities/bmad-method` 的 v7 口径尚未对齐，本页按 v6 阶段表写，未擅自改成 v7

## Related

- [[concepts/bmad-delivery-loop]] — BMad 4 阶段详解
- [[concepts/agent-operating-system]] — AOS 5 层 memory 架构
- [[concepts/bmad-preventing-agent-conflicts]] — ADR 防冲突机制（AOS ADR 层的最直接对应）
- [[concepts/claude-mem-memory-architecture]] — Auto memory 层的实现机制
- [[concepts/bmad-build-workflow]] — Build 阶段在两框架中的角色
- [[entities/bmad-method]] — BMad 完整框架
