---
title: Agent Teams 的两种协调原语：消息传递 × 互斥锁
category: synthesis
tags: [claude-code, ai-agents, concurrency, synthesis]
sources:
  - concepts/agent-team-mailbox-protocol
  - concepts/agent-team-race-condition-task-claim
  - concepts/claude-code-agent-teams
created: 2026-12-02T10:03:17Z
updated: 2026-12-02T10:03:17Z
summary: >-
  Mailbox 与 task file lock 是 Agent Teams 的两条文件系统 IPC：一条偏向活性（坏消息丢弃、继续送），一条偏向安全（拿不到锁就等待）；两者失败模式相反，不能互相替代。
provenance:
  extracted: 0.35
  inferred: 0.62
  ambiguous: 0.03
base_confidence: 0.75
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
relationships:
  - target: "[[concepts/agent-team-mailbox-protocol]]"
    type: related_to
  - target: "[[concepts/agent-team-race-condition-task-claim]]"
    type: related_to
---

# Agent Teams 的两种协调原语：消息传递 × 互斥锁

## The Connection

[[concepts/agent-team-mailbox-protocol]] 与 [[concepts/agent-team-race-condition-task-claim]] 描述的是 Agent Teams 的两条协调通道，常被并列成「都是文件系统 IPC」。但它们解决的是**两个不同的并发问题**：

- Mailbox：teammate 之间**怎么说话**——每个 agent 一个 JSON inbox，写文件即发送，读文件即接收。
- File lock：多个 teammate **谁能做这件事**——claim 任务是原子操作，一次只有一个 owner。

一个是**消息传递（message passing）**，一个是**互斥（mutual exclusion）**。把两者混为一谈，就会用「多发消息」去解决「任务被重复认领」，或用「抢任务」去解决「上下文没同步」。^[inferred]

## 两条原语的对照

| 维度 | Mailbox | Task file lock |
|---|---|---|
| 解决的问题 | 通信 | 互斥 |
| 通道 | `inboxes/{agent}.json` | TaskList 的 claim 操作 |
| 操作语义 | append 消息 / 消费消息 | 原子地标记 `pending → in_progress` |
| 失败偏向 | **活性**：损坏条目丢弃，其余继续投递 | **安全**：拿不到锁就等待，避免双写 |
| 典型故障 | 消息丢失、重复、无投递确认 | 锁残留、status lag、有任务无人认领 |
| 持久性 | session 内 | 共享任务文件，按 cleanupPeriodDays 保留 |

## Cross-cutting Insight

**两条原语的失败偏向是相反的，这正是它们必须并存的原因。**

- Mailbox 在读到格式错误的条目时会**丢弃坏消息并继续投递**（v2.1.207+）。这是活性优先：系统不因一条坏消息停摆，代价是消息可能静默丢失。
- File lock 在 claim 冲突时会**阻塞/等待**，直到当前 owner 完成。这是安全优先：不会有两个 agent 同时写同一任务，代价是 owner 崩溃时锁可能残留、依赖任务卡住。

如果把 mailbox 当锁用（靠「我发消息说我做了」来防止重复），两个 agent 仍可能同时开始；如果把锁当消息用（靠抢任务来传递信息），信息会丢在 owner 的私有 context 里。^[inferred]

更深一层：**两者都只覆盖「当前团队」**。Mailbox 是 session 内的，Team config 在 session 结束删除；锁保护的是运行时任务状态。跨 session 的决策、理由与证据不在这两条原语里——那是 [[concepts/deterministic-agent-memory]] 或 shared MD 的职责。这也解释了为什么 [[synthesis/concepts-claude-code-agent-teams × concepts-deterministic-agent-memory|Agent Teams × 确定性记忆]] 会把「协调状态 ≠ 知识状态」列为团队层的缺口。

## Tensions and Trade-offs

- **活性 vs 安全不可能同时最大化**：mailbox 选择「继续」，锁选择「等待」。团队层没有统一的失败策略，取决于消息走哪条通道。
- **没有投递确认**：mailbox 的文件即队列模型不保证对方已读；发送方无法区分「已送达」与「写在无人读的 inbox 里」。
- **没有锁租约**：file lock 的语义未公开超时/续约；如果 owner 崩溃，任务可能永久停在 in_progress。这与 mailbox 的「坏消息自动丢弃」形成不对称：消息能自愈，锁不能。^[inferred]
- **任务状态会滞后**：官方 troubleshooting 明确提到 teammates 有时不标 completed，依赖任务因此卡住——这是安全偏向的代价。

## Strongest Objection

这可能只是**一个产品的两个实现细节**，而不是可推广的协调模式。Mailbox 与 file lock 的「活性/安全」偏向是本文从默认实现推断出来的，官方文档并没有把它们描述成一对设计取舍；锁也可能有未公开的超时，mailbox 也可能有隐式确认。把两个文件路径升格为「两种原语」，有过度抽象的风险。

> test: 在官方文档或实现中，mailbox 是否存在投递确认/重试？file lock 是否存在超时/租约/owner 心跳？若两者都有，本文的「偏向相反」就不成立。

## Open Questions

- Mailbox 是否需要 ack/重试来接近「至少一次投递」？代价是什么？
- File lock 是否应该引入租约（lease）与心跳，避免 owner 崩溃后的永久 in_progress？
- 任务状态与消息能否合并为一条带 owner/freshness 的团队日志，而不是两个独立文件？
- 跨 session 恢复时，哪条原语的状态应该被保留？mailbox、TaskList 还是 shared MD？

## Related

- [[concepts/agent-team-mailbox-protocol]]
- [[concepts/agent-team-race-condition-task-claim]]
- [[concepts/claude-code-agent-teams]] — 两条原语所属的团队模型
- [[concepts/deterministic-agent-memory]] — 跨 session 的知识状态
- [[synthesis/concepts-claude-code-agent-teams × concepts-deterministic-agent-memory|Agent Teams × 确定性 Agent 记忆]] — 协调状态与知识状态的缺口
- [[synthesis/concepts-agent-team-race-condition-task-claim × concepts-deterministic-agent-memory|任务竞态保护 × 确定性 Agent 记忆]] — 相邻的「锁 × 记忆」合成
