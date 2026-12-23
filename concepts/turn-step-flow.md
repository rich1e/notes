---
title: "Turn-Step Flow — Agent Loop 执行模型"
category: concepts
tags:
  - agent-loop
  - turn
  - step
  - session-event
  - concept
summary: "dsh agent loop 的 turn/step 模型：turn = drain admitted input（一次 drain）；step = 一次模型请求 + 它引发的工具调用；turn 包含 0+ steps。turn 内的事件流：turn/start → agent/pre-step → step/start → agent/request → llm/stream → assistant/chunk* → tool/call* → tools/* → step/end → turn/end。"
sources:
  - "https://github.com/deepseek-ai/deepseek-harness/blob/main/docs/architecture.md"
created: "2026-08-14T01:28:00Z"
updated: "2026-12-23T08:06:09Z"
provenance:
  extracted: 0.95
  inferred: 0.04
  ambiguous: 0.01
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "refreshed against deepseek-harness upstream HEAD 9e7a095 (2026-12-17)"
tier: supporting
relationships:
  - target: "[[entities/deepseek-harness]]"
    type: derived_from
  - target: "[[concepts/cordis-plugin-framework]]"
    type: extends
  - target: "[[concepts/durable-session-log]]"
    type: related_to
---

# Turn-Step Flow — Agent Loop 执行模型

> dsh 的 agent 循环抽象：turn 是单位执行，step 是 turn 内的模型请求。三种事件语义：durable session event / live waterfall / serial。

## 三层时间单位

**版本基线**：本页原按 2026-08-14 的仓库状态写，2026-12-23 对照上游 HEAD `9e7a095`（2026-12-17）重核。上游 `docs/glossary.md` 的 **loop hierarchy** 一节是权威定义，共 **4 个**单位（不是 3 个）：

| 单位 | 上游定义（`docs/glossary.md#loop-hierarchy`） |
|---|---|
| **step** | 一次模型请求 + 其响应引发的工具执行；**一个 turn 含 0 个或多个 step** |
| **turn** | session 内**一次 admitted input 的 drain**，在模型与它的工具停下、或有 terminal policy 介入时结束 |
| **round** | **包含一个 turn** 的外层策略迭代，例如 goal round。**round 计数器属于该策略，不数 session 里的每个 turn** |
| **exchange** | 从「第一个 step admit 了人类输入」的 turn 起、到下一个这样的 turn 止的**连续若干 turn**；被 notice 唤醒的 turn（已 settle 的 subagent、goal round、schedule）**留在前一个 exchange 里**。Chat 的 next-message folding 保持最新 exchange 展开 |

**两处旧版错误**：

1. `round` 旧版写「多 turn」——上游是「**包含一个 turn**」
2. `round` 旧版举例「Ralph 一次 fresh agent attempt」——**上游 glossary 无此说法**

旧版表里的持续时间列（~秒-分钟 / ~分钟-小时）上游未给，属本地推断，不应当作上游口径。

**关键区别**：
- **step counter** 按每个 step 自增
- **round counter** 属于外层策略，不数 turn
- **goal round counter** 同 round counter

## 完整 turn 流

```
turn/start
  claim next-step input plus one queued message
  snapshot model selection; capture ToolStep; assemble sections + ToolStep schemas
  → agent/pre-step; project runtime context at fallback
                                     reject | enter(messages, startsRequestSeries?)
     reject, or a first enter rewritten empty → close the turn with no step
     step/start
     agent/request → prepareCall (cancellation commits neither system nor users)
     commit system/message updates; rebuild the system head after compaction
     append entered messages as user/message; reconcile retained runtime context
     log request/header and request/context as needed
     derive and freeze model history from the log
     stream the bound prepared call → llm/stream → agent/assistant-stream start
       agent/assistant-stream chunk*
       assistant/message | assistant/attempt → agent/assistant-stream end
     → tool/call* → tools/pre-execute → tools/execute → tools/post-execute → tool/result*
     step/end
     tools owe another request, or next-step input arrived → claim → next step
  → agent/turn-stopping
turn/end
```

**旧版流程缺的 7 步**：snapshot model selection + capture `ToolStep`、`startsRequestSeries?` 入参、`system/message` 提交与 compaction 后重建 system head、`request/header` 与 `request/context` 的按需记录、**freeze** model history、`agent/assistant-stream` 的 start/chunk/end 三帧、`assistant/attempt` 兜底分支。

### `startsRequestSeries` 与 request series

enter 决策可以设 `startsRequestSeries`：loop 会记一条新的 `request/header`（reason = `series`，或 envelope 也变了时用 `change` + `startsSeries: true`）。**包装型监听器用 `{ ...decision, messages }` 保留它**。

surface 替换与 image-offload 决策会**开一个新的 request series**；未变的 resume 继续当前 series。

### compaction 后的 system head 重建

每次 attempt 都 append 该次 assembly 的 `systemUpdates()` 写入；**在记下 compaction summary 之后的第一次 attempt（含 retry）**，它们会清掉保留的 system additions，并**通过普通 `system/message` 事件**用捕获的 instructions 替换初始 system node。

## 事件分类

### Durable session events（写入 log）

| Event | 时机 |
|---|---|
| `turn/start` | turn 打开 |
| `turn/end` | turn 关闭 |
| `step/start` | step 打开 |
| `step/end` | step 关闭 |
| `system/message` | 系统提示更新（旧版漏了） |
| `user/message` | 用户消息 appended |
| `assistant/message` | 完整助手消息（内嵌产生它的 compact timed stream） |
| `assistant/attempt` | 已 settle 的 failed / retried / cancelled / stream-error attempt，不进 model history（旧版漏了） |
| `tool/call*` | 工具调用 |
| `tool/result*` | 工具结果 |

**`assistant/chunk*` 不是 durable event**（旧版写错）：流式增量走 **live** 的 `agent/assistant-stream`（start / transient chunk / end 三帧，process-local），loop 把完整 compact stream 提交成一条 message 或 log-only attempt 后才发 committed end 帧。**唯一远端消费者是 Web Session-follow adapter**。settle 之前硬进程丢失 → 不留任何 durable attempt stream。

### Live waterfall events（可拦截 + 必须 next()）

| Event | 用途 |
|---|---|
| `agent/pre-step` | 改写 / 拒绝 next-step input |
| `agent/request` | 拦截模型请求——**已 deprecated**：只能调 controls，**不能改 provider / model / effort 选择**；`prepareCall()` 负责绑 adapter |
| `llm/stream` | 拦截模型流 |
| `tools/pre-execute` | 工具执行前 |
| `tools/execute` | 工具执行中 |
| `tools/post-execute` | 工具执行后 |

**关键约束**：不调 `next()` = short-circuit 链路（`AGENTS.md` 写成硬规则：**Waterfall listeners MUST call `next()`**）。

**取消语义**：在 `agent/request` 或 `prepareCall()` 任一阶段取消，**既不提交 system 候选也不提交已接受的 users**。

### Live serial events（通知类，无 next()）

| Event | 用途 |
|---|---|
| `agent/turn-stopping` | turn 终止（无 next()）|

## 输入分发

- **Input reaches the driver through one inbox** — 单一 inbox
- **Some messages wake it immediately** — 立即唤醒
- **Injected context waits in the inbox until another message does** — 注入的 context 等其他消息

`inbox` projection 跨 Agent lifetime 追踪队列与**未打开 step 的 claim**。上游原话：Injected context waits for a wake。

> "The driver materializes a goal round as one goal-sourced turn, which can contain zero or more steps; unrelated human turns in the same session do not consume the goal-round cap."

- Goal round = 一个 goal-sourced turn
- 无关的人类 turn 不消耗 goal-round 配额
- Session log 仍是 source of truth

### goal / goal round / goal activation（glossary 的 goal 一节）

| 术语 | 定义 |
|---|---|
| **goal** | 挂在既有 session 上的**一个持久完成目标**，带 revisioned 的 `active` / `paused` / `blocked` / `complete` phase 与 goal-round cap；`blocked` 保留 policy code 与解释。**goal 是状态，不是调度器，也不是另一个对话**；session log 仍是它的 source of truth |
| **goal round** | 为当前 goal admit 的**一个续跑周期**。同 session driver 把它物化成**一个 goal-sourced turn**（可含 0+ step）；同 session 里无关的人类 turn **不消耗** goal-round cap |
| **goal activation** | 续跑消费者 admit 下一个 goal round 的**进程内许可**，取值 `armed` / `disarmed`。**故意不进 durable replay**，所以 resume 与 fork 必须先经 `/goal` 或模型 tool 做一次人类授权的 resume mutation，才能自动干活 |

**human command 平面**（glossary）：`/goal` 由 `dsh-command-goal` 贡献，它直接观察或改当前 goal，而 goal 域拥有每一条 durable、model-visible 记录。命令输出是 UI state，除非 handler 另行改动 durable 域。

## 关键语义点

### 1. `agent/pre-step` 决定模型看见什么

```
agent/pre-step fires
  → listener may rewrite claimed messages
  → listener may reject outright
  → rejected / empty first claim → close durable turn (no step spent)
```

**重要**：即使 turn 没产生 step（input 被拒绝），也会写一条 durable `turn/end`（session log 记录这个 attempt）。

### 2. Model history 从 log 派生

```
session log ──deriveMessages()──→ model history
```

不是「每次重新构建 history」，而是**从 log 重放**。这是 dsh 实现 fork / resume / transcript / telemetry 的基础。

### 3. 多个 step 在同一 turn

```
turn
  step 1 (model request + 5 tool calls)
  step 2 (model request + 0 tool calls, final)
  step 3 (model request, goal achieved)
turn/end
```

**何时新增 step**：
- tools owe another request（工具结果触发了下一步模型调用）
- next-step input arrived（用户中途输入）

### 4. Cancel / Error recovery

→ 上游指向三份文档：`docs/agent-lifecycle.md`（sequence diagram）、`docs/tool-execution-pipeline.md`（`ctx.tools.execute()` 背后的 tool pipeline）、`docs/subsystems/core.md#the-agent-handle`（cancellation and error recovery）。

**失败的 step 会记录缺失的 tool result**（`docs/architecture.md`：Failed steps record missing tool results）。

**AgentLoop 启动失败会回滚**，并等待串行的 `agent/created` 再处理排队工作；shutdown 会取消并等待进行中的工作，**即使 queue-cleanup 失败也要等完**才释放资源。

**Subagent Activations 拥有 runtime tree membership**。

## 与其他 agent loop 对比 (^[inferred])

| 维度 | dsh | Claude Code | LangGraph |
|---|---|---|---|
| **Turn 抽象** | explicit | implicit | node-level |
| **Step 抽象** | explicit (model request + tools) | implicit | per-node |
| **取消机制** | `agent/turn-stopping` | SIGINT/Ctrl+C | node interrupt |
| **事件可拦截** | waterfall events | 无 | state hooks |
| **历史来源** | session log replay | context buffer | state graph |
| **Goal 抽象** | explicit (goal round) | none | none |

dsh 的独特之处：**显式 turn/step 抽象 + waterfall 可拦截 + log replay** — 三件套组合让 fork / resume / telemetry 成为免费副产品。

## 反向论证

| 误区 | 实际 |
|---|---|
| 「turn = 一个用户消息」 | 可能是 0 个（被拒绝）或多个 steps |
| 「step = 一个 tool call」 | step 是「一次模型请求」，可能 0+ tool call |
| 「tool 不响应就 crash」 | `tools/post-execute` waterfall 可恢复 |
| 「Session log 是 message buffer」 | 是 **facts 序列**，不是 message buffer |

## Open Questions

1. **Subagent 的 turn 是否独立计数** — 大概率是，但 lineage 怎么算 ^[ambiguous]（glossary 只说 lineage 是 parent/child **数据**：`parentSession` / durable `delegationDepth` / runtime `subagentDepth`，**绝不影响可见性**）
2. **Goal round 嵌套** — 同一 turn 内能否有 sub-goal？^[ambiguous]
3. **`agent/assistant-stream` chunk 的粒度** — token 级 / sentence 级 / 段落级 ^[inferred] 上游只说 transient chunk，未给粒度

## 相关页面

- [[entities/deepseek-harness]] — dsh 实现
- [[concepts/cordis-plugin-framework]] — waterfall 事件机制
- [[concepts/durable-session-log]] — log 作为 model history 源
- [[concepts/ralph-loop]] — Ralph round 与 turn 的关系
