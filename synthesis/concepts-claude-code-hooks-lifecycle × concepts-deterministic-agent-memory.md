---
title: Hook 捕获 × 确定性 Agent 记忆
category: synthesis
tags: [claude-code, memory, ai-agents, synthesis]
sources:
  - concepts/claude-code-hooks-lifecycle
  - concepts/deterministic-agent-memory
  - concepts/claude-mem-memory-architecture
created: 2026-12-02T09:38:21Z
updated: 2026-12-02T09:38:21Z
summary: >-
  Hook 是「经历」的采样器，确定性记忆是「结构」的重放器；把 hook 日志当事实层会把采样偏差和异步丢失带进 agent 的证据链，两者应分工而非合并。
provenance:
  extracted: 0.22
  inferred: 0.73
  ambiguous: 0.05
base_confidence: 0.72
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
relationships:
  - target: "[[concepts/claude-code-hooks-lifecycle]]"
    type: related_to
  - target: "[[concepts/deterministic-agent-memory]]"
    type: related_to
---

# Hook 捕获 × 确定性 Agent 记忆

## The Connection

[[concepts/claude-code-hooks-lifecycle]] 描述的是 agent 会话里「什么时候能挂脚本」：Setup、SessionStart、UserPromptSubmit、PostToolUse、PreToolUse、Stop。[[concepts/deterministic-agent-memory]] 描述的是「agent 拿到的事实在事后能不能回放」：同一查询同一答案、每条事实带 file:line / commit、stale 显式标注。

把两者放在一起，问题就变成了：**hook 捕获到的东西，够不够格成为确定性记忆的输入？** 表面看是「捕获 → 存储」的流水线，实际上两者对「真相」的定义不同。^[inferred]

## Where They Co-occur

两者共同出现在 claude-mem 记忆簇与 OpenLore / agent memory 簇：[[concepts/claude-mem-memory-architecture]] 用 hook 捕获 observation，再压进 SQLite/Chroma；OpenLore 则完全不靠 hook，而是重新分析代码生成图。两类系统都自称「记忆」，但一个记录**发生过什么**，一个重放**现在是什么**。^[inferred]

## Cross-cutting Insight

**Hook 是采样器，不是事务日志；确定性记忆是重放器，不是记录器。**

- hook 在事件点触发，`PostToolUse` 用 `matcher: *` 兜底，再靠 skip 名单过滤；这天然是有损采样：工具之外发生的推理、用户口头决策、hook 之间的顺序，都没有被捕获。^[inferred]
- claude-mem 的捕获/总结 hook 是 `async: true`——为了不拖慢交互，牺牲了「捕获完成」与「会话继续」之间的顺序保证。异步 fire-and-forget 意味着崩溃或提前退出会丢事件。^[inferred]
- 确定性记忆的承诺是「同 query 同答案」，这要求输入本身可重放。hook 日志不是可重放输入：它依赖当时的会话、matcher、skip 配置与异步时序。

因此正确的分工是：**hook 层产出「经历线索」（可能不完整、带时间戳、用于回忆）；确定性层产出「结构事实」（重新计算、带引用、用于判定）。** 把前者当后者，就是把采样偏差写进证据链；把后者塞进 hook，则会让每个事件都变慢。^[inferred]

## Tensions and Trade-offs

- **完整性 vs 交互延迟**：同步 hook 能保证顺序与落盘，但会阻塞 agent；async hook 保交互，但丢失与崩溃风险上升。claude-mem 选择 async 是产品取舍，不是真值取舍。^[inferred]
- **覆盖面 vs 可回放**：`matcher: *` 覆盖所有工具，但工具名/参数 schema 变化会让旧 observation 失去解释力；代码图则随 commit 重算，旧结论会被显式标 stale。
- **隐私与证据**：hook 捕获可能包含用户输入与文件内容；确定性图只索引结构。把两者合并存储会扩大敏感面。^[inferred]

## Strongest Objection

这个连接可能是**范畴错误**：claude-mem 与 OpenLore 本就是两套互不依赖的系统，前者从不需要「可回放代码行」，后者也从不消费 hook 日志。把它们摆在一起说「hook 不够格做事实层」，是在用一个系统的标准评判另一个系统的目的——记忆系统可以合法地只追求「回忆」而不追求「重放」。

> test: 在 vault 里是否存在任何页面主张「hook 捕获的 observation 被用作确定性事实（带 file:line/commit 的判定）」？若没有，这个张力只是本文构造的。

## Open Questions

- 若要让 hook 捕获接近可重放，最小改动是什么：同步落盘 + 事件序号 + 捕获时的 commit hash？代价有多大？
- 一个混合记忆层能否同时保留「经历线索」与「结构事实」，并在查询时明确标注来源类型，而不是混排？
- 当 hook 日志与代码图冲突（日志说改过、图说没有），agent 应该信哪一个？目前没有协议。

## Related

- [[concepts/claude-code-hooks-lifecycle]]
- [[concepts/deterministic-agent-memory]]
- [[concepts/claude-mem-memory-architecture]] — hook 驱动的经验记忆
- [[concepts/static-analysis-knowledge-graph]] — 重放式的结构记忆
- [[concepts/agent-operating-system]] — 把两类记忆放在不同层
