---
title: "Durable Session Log — Model History 的 Source of Truth"
category: concepts
tags:
  - session-log
  - session-event
  - durability
  - model-history
  - concept
summary: "dsh 的 durable session log：append-only 的 SessionEvent 序列，是 model history 的 source of truth（不是 message buffer）。fork / resume / transcript / telemetry 全部从 log 派生。invariant：「Model-visible ⟺ logged」— 任何到模型的内容必须能从 log 重建。"
sources:
  - "https://github.com/deepseek-ai/deepseek-harness/blob/main/docs/architecture.md"
  - "https://github.com/deepseek-ai/deepseek-harness/blob/main/AGENTS.md"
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
tier: core
relationships:
  - target: "[[entities/deepseek-harness]]"
    type: derived_from
  - target: "[[concepts/turn-step-flow]]"
    type: related_to
  - target: "[[concepts/deterministic-agent-memory]]"
    type: related_to
  - target: "[[entities/sqlite]]"
    type: related_to
  - target: "[[entities/postgresql]]"
    type: related_to
---

# Durable Session Log — Model History 的 Source of Truth

> dsh 的核心数据抽象：`SessionEvent` 的 append-only 序列。不是 message buffer — 是 **facts 序列**。所有 model history、fork、resume、transcript、telemetry 都从它派生。

## 核心 invariant

> "**Model-visible means logged.** Anything that reaches a model request must be reconstructable from the log, and a runtime invariant asserts it. This is why a new model-visible input requires a new session event: extend `SessionEventMap` and render from the log."

**「Model-visible ⟺ logged」**：如果你想让模型看到某事：
1. 定义新的 SessionEvent 类型（extend `SessionEventMap`）
2. 在某个时间点 emit 它
3. 在 `deriveMessages()` 中渲染
4. 模型下次请求时自动看到

**反之亦然**：如果不写 log，模型看不见。

## SessionEvent 分类

**版本基线**：本页原按 2026-08-14 的仓库状态写，2026-12-23 对照上游 HEAD `9e7a095`（2026-12-17）重核。仓库已变成 pnpm monorepo（root `@deepseek-ai/dsh-root` v0.3.0-rc.4）。

### 必需 logged 的（durable session events）

`docs/architecture.md` 的原文清单：`turn/*`、`step/*`、`system/message`、`user/message`、`assistant/message`、`assistant/attempt`、`tool/*` 是 durable session events；**其余都是三个域里的 live 扩展点**。

| Event | 用途 |
|---|---|
| `turn/start` / `turn/end` | turn 边界 |
| `step/start` / `step/end` | step 边界 |
| `system/message` | 系统提示更新（**旧版漏了这条**） |
| `user/message` | 用户输入 |
| `assistant/message` | 完整助手消息，**内嵌产生其内容的那条完整 compact timed stream** |
| `assistant/attempt` | 保留已 settle 的 failed / retried / cancelled / stream-error attempt，**不进 model history**（**旧版漏了这条**） |
| `tool/call*` | 工具调用 |
| `tool/result*` | 工具结果 |

**`assistant/chunk*` 不是 durable session event**（旧版写错了）。流式增量走的是 **live** 的 `agent/assistant-stream`：它发布 process-local 的 start / transient chunk / end 帧；loop 会把完整 compact stream 作为**一条 message 或 log-only attempt** 提交，然后才发 committed end 帧。**`agent/assistant-stream` 的唯一远端消费者是 Web Session-follow adapter**。硬进程丢失发生在 settle 之前时，不会留下任何 durable attempt stream。

### Live-only（不 logged）

- `agent/pre-step`、`agent/request`、`llm/stream` 等 waterfall 事件
- `agent/turn-stopping` 等 serial 事件
- 它们是**操作**而非事实

**waterfall 监听器必须调 `next()` 才能委派**（`AGENTS.md` 的硬规则）；`agent/turn-stopping` 是 serial，**没有 `next()`**。

### Registry-subject（关于 registry 自身的事件）

- 工具注册 / 移除
- plugin mount / unload

上游 glossary 的精确语义：**registry-subject 事件保持不过滤**——「关于某个 agent 活动的事件用该 agent 的 carrier dispatch；关于 registry 自身的事件（某个 tool 被加了）属于 *registry-subject*，保持 unfiltered」。这说的是**过滤**规则，不是"不写 log"。

## Session 格式与迁移链（旧版结论已推翻）

旧版写「`SESSION_FORMAT_VERSION = 0`（无兼容性承诺）/ 字段重命名、event type 删除 = 自由做 / 旧的 on-disk 格式直接 reject（不写迁移代码）」，并引用了「Remove this section at the first tagged release」。**上游现在已经建好了迁移链**（`docs/architecture.md` 的 Session log 一节）：

| 事实 | 内容 |
|---|---|
| 文件名 | JSONL **v0** 用 `session.jsonl[.zstd]`；**v1 及以后**用小写 `session.vN.jsonl[.zstd]` |
| generation 不可变 | **已提交的 generation 路径永不改名、永不替换、永不删除** |
| `stat` / `list` | header-only：重扫每个 Session 目录，选**数字最大的 canonical generation**，翻译受支持的历史 header，**不加载 events、不发布后继** |
| `open` | 选同一 generation；**拒绝 future version**；或一次性解码并组合**静态相邻迁移链**，再返回校验过的当前逻辑 events |
| read open vs write open | **read open** 直接用内存结果、**不发布后继**；**write open** 先编码、校验，再**独占发布**最终版本名的后继（放在未改动的源文件旁边） |
| 迁移粒度 | **每个相邻迁移包只负责一个 `vN -> vN+1` 步骤**；JSONL provider 拥有物理 framing、压缩、generation 选择与独占发布 |
| 尾部修复 | 未 seal 的中断尾部由 handle consumer 负责普通修复；**迁移只会为「已被更晚的 `turn/start` seal 住的有界已发布重启」补一条缺失的中断 `turn/end`** |

**bump 规则**（`AGENTS.md`）：只有当现有 discriminator 无法防止不安全解释时才 bump `SESSION_FORMAT_VERSION`；同版本变更要求 reader 行为安全。`SessionEventMap` 成员默认 **required-on-read**，除非 envelope 带 `ignorable: true`。

## Projection seam（旧版没有）

`dsh-session-projection` 拥有 `ctx.sessionProjections`：

- registered units **fold committed events**
- carriers 通过 `getProjections()` 读选定的 client view
- domain service 等注册完成后保留私有 handle，再暴露业务方法
- `AgentRegistry` 通过 `turnBoundaryOf(session)` 暴露 turn / step 状态
- `AgentLoop` 拥有 `modelSelection` 与 inbox 状态

改变已有 message 内容的插件要注册 **pure message projections**；detached reader 显式提供同样的定义。

## Session 持久化接口（旧版 Open Question 已有答案）

换存储后端要实现 **`SessionPersistence`**，5 个方法：`create` / `open` / `stat` / `list` / `export`，跑在共享的 handle scaffolding 上。

## SessionEventMap — 类型化扩展点

```typescript
declare module '@deepseek-ai/dsh' {
  interface SessionEventMap {
    'session/start': SessionStartEvent;
    'session/end': SessionEndEvent;
    'turn/start': TurnStartEvent;
    // ... 
  }
}
```

**机制**：TypeScript declaration merging — 新增一个事件 = 写一个 declare 文件扩展 `SessionEventMap`：
- `SessionEventMap` 成员默认 **required-on-read**
- 不知道事件类型的构建（早于 declare）会**拒绝 log** 除非 envelope 带 `ignorable: true`
- 仅**结构化格式变化**触发 `SESSION_FORMAT_VERSION` bump

## deriveMessages() — 从 log 派生 model history

```
session log (SessionEvent[])
       │
       ▼
  deriveMessages()
       │
       ▼
  model history (Message[])  ←─ 模型实际看到的
```

**关键属性**：
- `assistant/chunk*` 保留 — 用于 replay / UI 还原
- 不是「压缩到 message buffer」— 是「保留完整事实 + 重新渲染」
- fork 时从某 boundary 截取，resume 时从某 checkpoint 截取

## 三大反直觉设计

### 1. Fork 不复制 state，而是定义 boundary

```typescript
// 上游 2026-12-17 的写法（docs/architecture.md「Where new behavior goes」）
ctx.agents.create({
  sessionId,
  source,
  inheritedEventCount,
  meta: { isSeeded: true },
});
// 在发布前存下传入的父前缀与子事件
```

- Fork 是**逻辑操作**，不是物理复制
- 物理：两个 session 共享 log 段直到 boundary
- 之后各自 append 自己的 events

**creation / resume / fork 都走 `ctx.agents`**，由它委派给 loop 注册的 factory；它们用 `ctx.sessionData` 提供的 loop-owned `SessionData`；**持久化后端要先 drain 打开的父 writer**。Setup 顺序：SessionStore entry → `session/created` → **然后**才 `agent/created`；关闭事件先于移除。

### 2. Resume = 重新 derive

```typescript
ctx.agents.create({ sessionId, source, inheritedEventCount, meta: { isSeeded: true } });
```

不需要「保存 current state」—— log 是 source of truth，resume 就是 re-derive。

### 3. Telemetry 是 log 的纯函数

```typescript
const tokensUsed = ctx.sessions
  .query(sessionId)
  .reduce((sum, event) => sum + (event.tokens || 0), 0);
```

telemetry / billing / debugging 都是 log 的 query。

## 与其他 session 抽象对比

| 维度 | dsh | LangGraph | Claude Code |
|---|---|---|---|
| **数据模型** | append-only SessionEvent 序列 | state graph（节点 + edge）| conversation messages |
| **Source of truth** | log（event sourcing）| state 值 | messages buffer |
| **Fork 模型** | turn 边界 + `inheritedEventCount` 前缀 | boundary 截取 | 复制 messages |
| **Resume 模型** | re-derive（`deriveMessages()`） | re-execute graph | 重读 messages |
| **Model-visible input** | 必须 logged | 必须 in state | 在 messages |

## 反向论证

| 误区 | 实际 |
|---|---|
| 「log 只是 message buffer」 | 是 facts 序列 |
| 「fork 复制数据」 | log-level boundary |
| 「resume 需要 save state」 | re-derive |
| 「可以偷偷给模型塞东西」 | invariant 会 reject（除非 logged）|

## Open Questions

1. **Retention policy** — session 多久过期？可配置吗？^[ambiguous]（上游 `docs/architecture.md` 未规定）
2. **`assistant/attempt` 的保留期** — 只说「保留已 settle 的 attempt」，未说保留多久或能否裁剪 ^[ambiguous]
3. **迁移链的长度上限** — 每个 `vN -> vN+1` 一个包，链越长 `open` 越贵，上游未给上限 ^[ambiguous]

原 Open Question「storage backend 是 SQLite 还是 PostgreSQL」**已由上游回答**：换后端要实现 `SessionPersistence`（`create`/`open`/`stat`/`list`/`export`），默认 provider 是 JSONL（v0 `session.jsonl[.zstd]`、v1+ `session.vN.jsonl[.zstd]`），物理 framing / 压缩 / generation 选择 / 独占发布都归 JSONL provider。

## 相关页面

- [[concepts/turn-step-flow]] — log 中的事件流
- [[concepts/cordis-plugin-framework]] — events 的 Cordis 类型化机制
- [[concepts/deterministic-agent-memory]] — vault 已有相似主题
- [[entities/deepseek-harness]] — dsh 实现
- [[synthesis/concepts-sqlite-as-file-format × concepts-durable-session-log]] — synthesis: SQLite fopen() 哲学与 session log 可重建性的交汇
