---
title: AI 工具专业化 × 确定性 Agent 记忆
category: synthesis
tags: [ai-agents, memory, llm, synthesis]
sources:
  - concepts/ai-tool-specialization
  - concepts/deterministic-agent-memory
  - concepts/agent-operating-system
  - entities/openlore
created: 2026-12-02T09:38:21Z
updated: 2026-12-02T09:38:21Z
summary: >-
  专业化缩小每次模型调用的任务面，确定性记忆把「事实」移出模型；两者合起来才是「窄调用 + 可回放证据」的 agent 架构，但交接若只传摘要就会抵消确定性收益。
provenance:
  extracted: 0.18
  inferred: 0.77
  ambiguous: 0.05
base_confidence: 0.40
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
relationships:
  - target: "[[concepts/ai-tool-specialization]]"
    type: related_to
  - target: "[[concepts/deterministic-agent-memory]]"
    type: related_to
---

# AI 工具专业化 × 确定性 Agent 记忆

## The Connection

[[concepts/ai-tool-specialization]] 和 [[concepts/deterministic-agent-memory]] 看起来分别在谈两件事：一个说「把任务拆给擅长的工具」，一个说「让 agent 拿到的每个事实都能回放到代码行」。但两者其实在回答同一个问题的两半——**如何减少模型在单次调用里必须「猜对」的东西**。

专业化减少的是**任务面的宽度**：视觉归 Stitch、逻辑归 Claude Code、数据归 NotebookLM，每个上下文不重叠。确定性记忆减少的是**事实面的不确定性**：函数在哪、谁调用它、这个 spec 是否还覆盖它，都由图/签名/BM25 给出可回放答案，而不是 embedding 的「看起来对」。

一个是「少做事」，一个是「少猜事」。^[inferred]

## Where They Co-occur

两者共同出现在 8 个左右的页面里，集中在 agent 架构簇：[[concepts/agent-operating-system]] 的五层框架、[[entities/openlore]] 的参考实现、以及 BMad / omo 这类多 agent 编排方案。典型语境是「一个 agent 团队应该怎么分工、每个 agent 又该从哪里拿事实」。^[inferred]

## Cross-cutting Insight

**专业化的真正单位不是工具，而是证据边界。**

如果分工只按「谁擅长什么」来切，交接仍然是一个 agent 把结论写成自然语言摘要交给下一个 agent；确定性记忆的价值在交接处就被丢掉了——下一个 agent 拿到的是「X 可能是 dead code」，而不是「X 在 commit abc 的调用图里没有 caller」。反过来，如果每个专业 agent 都绑定一个可回放的证据源（设计 token 文件、代码图、报告缓存），交接就可以传递**引用**而不是复述。

因此两者组合的正确形态是：**每个窄 agent 拥有自己的确定性证据面，跨 agent 只传引用与判定，不传转述。**^[inferred] 这也解释了为什么 MCP 在这条链路里关键：它让「证据源」以标准接口暴露，而不是每个 agent 私有集成。

## Tensions and Trade-offs

- **专业化增加交接次数，而每次交接都是确定性衰减点。** 每多一个 agent，就多一次「把事实压缩成 prompt」的机会；如果压缩步骤没有引用，确定性记忆只覆盖了单个 agent 内部。^[inferred]
- **确定性记忆倾向集中，专业化倾向分散。** 一个代码图可以服务所有专业 agent；若每个 agent 各建一份索引，成本与 stale 风险都会上升。共享证据层与自治 agent 之间存在基础设施上的拉扯。
- **确定性要求 schema 与 freshness，专业化要求快速迭代。** 证据源的字段一旦变化，依赖它的多个专业 agent 都要跟着改；这让「窄 agent」在组织上并不一定更轻。^[inferred]

## Strongest Objection

这两个页面可能只是同属「agent 架构」标签簇才高频共现，概念上并不互相依赖：专业化可以在没有任何确定性记忆的情况下工作（Stitch 生成设计、Claude Code 读设计稿），确定性记忆也可以服务一个完全不分专业的单 agent（OpenLore 给一个 Claude Code 会话提供代码图）。把两者绑成「窄调用 + 可回放证据」的架构，可能是本文的过度归纳。

> test: 在同时提及两者的页面里，是否存在「专业 agent 实际调用确定性证据源」的具体案例？还是只把它们并列列为相关概念？

## Open Questions

- 跨 agent 交接「只传引用」在现有 MCP 客户端里可行吗？多数客户端仍以自然语言 tool result 传递，引用能否保持可点击/可解析？
- 每个专业 agent 各自维护证据面，与共享一个证据层，哪种在 3-5 agent 规模下 token 成本更低？
- 当证据源 stale 时，专业化链路应该让哪个 agent 停下来？目前没有明确的归属规则。

## Related

- [[concepts/ai-tool-specialization]]
- [[concepts/deterministic-agent-memory]]
- [[concepts/agent-operating-system]] — 五层框架把两者放在不同层
- [[concepts/static-analysis-knowledge-graph]] — 确定性证据面的骨架
- [[entities/openlore]] — 参考实现
