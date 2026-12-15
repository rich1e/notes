---
title: Claude Code Agent Teams × 确定性 Agent 记忆
category: synthesis
tags: [claude-code, ai-agents, memory, synthesis]
sources:
  - concepts/claude-code-agent-teams
  - concepts/deterministic-agent-memory
  - concepts/agent-team-mailbox-protocol
  - concepts/agent-team-race-condition-task-claim
created: 2026-12-02T09:38:21Z
updated: 2026-12-02T09:38:21Z
summary: >-
  Agent Teams 的 mailbox 与 file lock 是临时协调状态，shared memory MD 是跨会话的权宜记忆；确定性记忆给出了团队状态应有的样子——可归属、可判 stale、可回放，而当前团队层缺这一块。
provenance:
  extracted: 0.28
  inferred: 0.68
  ambiguous: 0.04
base_confidence: 0.80
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
relationships:
  - target: "[[concepts/claude-code-agent-teams]]"
    type: related_to
  - target: "[[concepts/deterministic-agent-memory]]"
    type: related_to
---

# Claude Code Agent Teams × 确定性 Agent 记忆

## The Connection

[[concepts/claude-code-agent-teams]] 描述的是一个「leader 只调度、teammate 各自独立 context」的协作模型：任务用 file lock 抢占，teammate 之间用 mailbox JSON 通信，跨会话则靠一份 `.team-shared/` 的 MD 文件延续上下文。

[[concepts/deterministic-agent-memory]] 描述的是另一种状态：事实必须可回放到 file:line / commit，同 query 同答案，stale 显式标注。

两者相遇的地方是**团队状态**：谁在做哪个任务、做到哪、为什么这样决定。Agent Teams 目前用临时文件与自然语言 MD 承载这些状态；确定性记忆则提供了一套判断「这些状态够不够可靠」的标准。^[inferred]

## Where They Co-occur

两者共同出现在 Agent Teams 的机制页、memory 架构页与 agent operating system 簇。共享记忆 MD 被明确称为「跨 session 桥」，而 vault 的 todo **t5** 正好追问：Agent Teams 缺一个 session 层，`/resume` 是否恢复 teammates？若不恢复，团队状态只能靠外部文件维护。^[inferred]

## Cross-cutting Insight

**协调状态与知识状态是两种不同的持久化问题，Agent Teams 目前只有前者的一半。**

| 状态类型 | 载体 | 生命周期 | 失败模式 |
|---|---|---|---|
| 任务占用 | file lock | 当前团队 | 崩溃后锁残留/无人释放 |
| 消息 | mailbox JSON | 当前团队 | 乱序、丢失、无投递确认 |
| 决策/进展 | shared MD | 跨 session | 无 owner、无 freshness、并发写冲突 |
| 代码事实 | 确定性图 | 随 commit | 显式 stale / unresolved |

file lock 与 mailbox 解决的是**互斥与投递**，不是**真相**；shared MD 解决的是「下次还能读到」，但没有解决「读到的还是不是真的」。确定性记忆的 freshness verdict（fresh / stale / ambiguous / not-found）恰好是 shared MD 缺的那一层。^[inferred]

因此团队层真正缺的不是「更多记忆」，而是**带归属与新鲜度的团队状态**：每条任务/决策记录谁写的、基于哪个 commit、什么时候失效。没有这一层，跨 session 恢复的团队会自信地在过期决策上继续盖楼——这正是确定性记忆页所说的最贵失败模式。

## Tensions and Trade-offs

- **独立 context vs 共享真相**：teammate 上下文隔离带来并行，但也意味着每个 teammate 对「团队现状」的理解是局部的；mailbox 只传消息，不传共同事实。^[inferred]
- **低摩擦 vs 可回放**：shared MD 谁都能写、写完即用，摩擦最低；一旦加上 owner/freshness/commit 字段，写入变重，团队可能绕过它。确定性记忆在单 agent 场景已经面对同样的采纳阻力。
- **实时性 vs 持久性**：file lock 必须实时，shared MD 必须持久；把两者塞进同一个存储会让锁的争用影响记忆读取。^[inferred]

## Strongest Objection

Agent Teams 是**运行时协调机制**，不是知识管理系统；要求它提供确定性记忆，可能是把两个不同层次的责任混在一起。mailbox 与 file lock 的设计目标就是「这次协作不打架」，shared MD 也只是给人类的便捷缓存——团队完全可以外接 OpenLore/claude-mem 来补记忆，而不必内建。本文说的「缺口」也许只是**分层设计**，不是缺陷。

> test: 在 `/resume` 恢复团队后，shared MD 与 mailbox 是否仍被读取？若团队实际依赖它们恢复状态，缺口成立；若恢复后一切从零、MD 只是人类参考，则缺口只是文档缺失。

## Open Questions

- Agent Teams 的 mailbox 与 file lock 在 session 结束后是否清理？残留锁会不会阻塞下一次团队？
- shared MD 有没有最小 schema（owner / commit / valid_until）可以被团队协议强制？
- 若把确定性记忆接进团队，应该由 leader 统一查询，还是每个 teammate 各自查询？前者省 token 但增加 leader 负担，后者并行但可能读到不同版本。

## Related

- [[concepts/claude-code-agent-teams]]
- [[concepts/deterministic-agent-memory]]
- [[concepts/agent-team-mailbox-protocol]] — 临时消息层
- [[concepts/agent-team-race-condition-task-claim]] — 任务互斥层
- [[concepts/agent-operating-system]] — 把协调与记忆分层的框架
- [[synthesis/concepts-agent-team-race-condition-task-claim × concepts-deterministic-agent-memory]] — 相邻的「竞态 × 记忆」合成
