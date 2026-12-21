---
title: "Agent Team 任务认领的 File Lock 机制"
category: concepts
tags:
  - claude-code
  - ai-agents
  - concurrency
  - file-locking
  - concept
summary: "Claude Code Agent Teams 的 task claim 用文件系统锁（file locking）防止多个 teammate 同时认领同一任务的 race condition；依赖自动 unblock、阻塞任务不可自领；这是 vault deterministic-agent-memory 哲学的『动态调度』延伸。"
sources:
  - "https://docs.claude.com/en/docs/claude-code/agent-teams"
created: "2026-08-05T04:30:00Z"
updated: "2026-12-21T09:19:17Z"
provenance:
  extracted: 0.88
  inferred: 0.10
  ambiguous: 0.02
base_confidence: 0.75
lifecycle: reviewed
lifecycle_changed: "2026-12-21"
lifecycle_reason: "refreshed against upstream agent-teams on 2026-12-21"
tier: supporting
relationships:
  - target: "[[concepts/deterministic-agent-memory]]"
    type: extends
---

# Agent Team 任务认领的 File Lock 机制

> Claude Code Agent Teams 在多 teammate 并行认领任务时，**用文件系统锁（file locking）** 保证一次只有一个 teammate 能 claim 同一任务。这把 [[concepts/deterministic-agent-memory]] 的"同 query 同答案 / 失败显式分桶"哲学从"静态查询"扩到"动态调度"。

## 官方原话

> "Task claiming uses file locking to prevent race conditions when multiple teammates try to claim the same task simultaneously."
> —— anthropic-claude-code-agent-teams-docs

## 3 状态 + 2 模式 + 依赖

**3 状态**:
- `pending` — 未开始
- `in progress` — 已被某 teammate 认领
- `completed` — 完成

**2 种 assignment 模式**:
- **Lead assigns** — 用户告诉 lead 把任务 X 给 teammate Y
- **Self-claim** — teammate 完成当前任务后**自动**认领下一个未分配未阻塞的任务

**依赖**:
- pending 任务若有未完成依赖 → **不能被 claim**
- 某任务完成时，依赖它的任务**自动 unblock**

**2026-12-21 官方补充**：

- **阻塞任务只挡自领，不挡指派** —— "Teammates don't self-claim a blocked task, but you or the lead can still assign it." 任务在 task list 里显示为 blocked，直到依赖完成
- **依赖自动管理** —— "Claude Code manages task dependencies automatically: when a teammate completes a task that other tasks depend on, it unblocks the dependent tasks **without any action from you**."
- **没有 Task 工具的 agent 不走 task list** —— "Agents without the Task tools coordinate through messages instead of the shared task list." 共享 task list 只对**有 Task 工具的** session 生效
- **task list 落盘** —— `~/.claude/tasks/{team-name}/` 在会话结束后**仍留在磁盘**（team config 目录则会在 lead 正常退出时删除）；保留时长由 `cleanupPeriodDays` 控制
- **subagent definition 决定有没有 Task 工具** —— in-process teammate 会拿到 `TaskCreate` / `TaskGet` / `TaskList` / `TaskUpdate`（前提是会话有 Task 工具）；定义里的 `disallowedTools` 移除不了这几个和 `SendMessage`

## 为什么需要 file lock

3 个 teammate 同时完成手头任务 → 3 个都去看 TaskList → 3 个都"想认领 task X"——如果不加锁：

```
T1: read TaskList  → task X is pending  → claim X
T2: read TaskList  → task X is pending  → claim X  ← RACE
T3: read TaskList  → task X is pending  → claim X  ← RACE
```

文件锁让"claim X"成为原子操作——T1 拿锁，T2/T3 等；T1 写完 `in_progress` + T1 的 owner 字段后释放锁；T2/T3 看到 task X 已经是 in_progress 不再 claim。

## 失败的常见模式（官方 Troubleshooting）

- **Task status can lag**（Limitations）— teammates 有时不标 completed → 依赖任务卡住。官方给的对策：**确认活真的做完了**，然后手动改任务状态，或让 lead 去催那个 teammate
- **Lead shuts down before work is done**（Troubleshooting）— lead 误判"团队完工"，告诉它继续
- **Orphaned tmux sessions**（Troubleshooting）— teammate 在 tmux 里跑、lead 会话已结束。清理流程：
  - 在 tmux **里**起的 lead → 直接在自己窗口关掉 teammate pane
  - 在 tmux **外**起的 lead → pane 在**另一个 tmux server** 上名为 `claude-swarm` 的 session 里，用 `tmux -L` 访问：

    ```bash
    ls "${TMUX_TMPDIR:-/tmp}/tmux-$(id -u)/"          # 找 claude-swarm-<lead-pid> socket
    ps -p <lead-pid>                                   # 只输出表头 = lead 已退出；有进程就跳过这个 socket
    tmux -L claude-swarm-<lead-pid> kill-session -t claude-swarm
    ```

    报 `no server running` 说明 session 已经没了

## File lock 在 vault 已有概念里的位置

| 概念 | 失败语义 | 与 Agent Team lock 的关系 |
|---|---|---|
| [[concepts/deterministic-agent-memory]] | `fresh/stale/ambiguous/not-found` | 同 query 同答案（静态） |
| [[entities/openlore]] | `verified/approved_not_synced/drafts_pending` | 文档态机 |
| **Agent Team file lock** | `pending/in-progress/completed` | 任务态机（动态） |

三者是 vault "显式失败 / 状态分桶"哲学的**三个应用层**：

- deterministic-agent-memory: 内存查询
- openlore: 代码事实层
- agent team file lock: 多 agent 调度层

## 实现细节（推测）

官方未公开具体实现。可能的技术路径：
- **POSIX `fcntl` lock** (`flock` / `lockf`) — 进程间文件锁标准 API
- **`fs.watch` + inotify 事件** — 文件变化触发 claim
- **轮询 + 写时校验** — 简单但低效

## Related

- [[concepts/claude-code-agent-teams]] — Agent Teams 总体概念
- [[concepts/agent-team-mailbox-protocol]] — Mailbox JSON 文件协议（同级 IPC 通道）
- anthropic-claude-code-agent-teams-docs — 官方一手
- csdn-agent-teams-multi-process — IPC 工程视角
- [[synthesis/concepts-agent-team-race-condition-task-claim × concepts-deterministic-agent-memory|任务竞态保护 × 确定性 Agent 记忆]] — synthesis(同一哲学在动态调度上的延伸)
- [[synthesis/concepts-agent-team-mailbox-protocol × concepts-agent-team-race-condition-task-claim|Agent Teams 的两种协调原语：消息传递 × 互斥锁]] — synthesis：安全偏向 vs 活性偏向
