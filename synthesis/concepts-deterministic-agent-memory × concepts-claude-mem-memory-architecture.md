---
title: "确定性 agent 记忆 × claude-mem 记忆架构"
category: synthesis
tags:
  - memory
  - ai-agents
  - claude-code
  - openlore
  - synthesis
sources:
  - "[[concepts/deterministic-agent-memory]]"
  - "[[concepts/claude-mem-memory-architecture]]"
  - "[[concepts/static-analysis-knowledge-graph]]"
  - "[[concepts/agent-operating-system]]"
created: 2026-11-11T08:53:14Z
updated: 2026-11-11T08:53:14Z
summary: "两种记忆对「真相」的假设相反：可重放的引用 vs 可压缩的叙述。压缩即失真，claude-mem 的三层检索本身就是在补偿这一步损失；分层混用会得到「看起来对的错」。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-11"
base_confidence: 0.68
provenance:
  extracted: 0.35
  inferred: 0.6
  ambiguous: 0.05
relationships:
  - target: "[[concepts/deterministic-agent-memory]]"
    type: derived_from
  - target: "[[concepts/claude-mem-memory-architecture]]"
    type: derived_from
  - target: "[[concepts/static-analysis-knowledge-graph]]"
    type: related_to
  - target: "[[concepts/agent-operating-system]]"
    type: related_to
---

# 确定性 agent 记忆 × claude-mem 记忆架构

## The Connection

两页都在回答「agent 跨会话应该记住什么」，但给出的答案在**认识论**上相反：

| 维度 | [[concepts/deterministic-agent-memory]] | [[concepts/claude-mem-memory-architecture]] |
|---|---|---|
| 真相的形状 | 可重放的引用（file:line + commit） | 可压缩的叙述（title / narrative / facts） |
| 谁产生记忆 | 静态分析器 + git 图谱 | `PostToolUse` hook 捕获工具调用 |
| 有损了吗 | 不压缩；只标注 fresh / stale / ambiguous | 由 haiku 压缩成 observation，必然有损 |
| 何时注入 | 按查询现算 | 会话开始前批量注入（从第二次会话起） |
| 失败模式 | **显式**：stale / no-evidence / 拒答 | **静默**：「看起来对」的摘要 |
| 成本 | 一次性 CPU + 磁盘 | 持续 token / API + 检索三步 |

把两页并排看，会发现一个它们各自都没点破的事实：**claude-mem 的「三层检索」不是检索优化，而是对压缩损失的补偿机制** ^[inferred]。

## Where They Co-occur

- **AOS 的五层记忆**：[[concepts/agent-operating-system]] 同时把 Handoff / Auto / claude-mem / ADR / Knowledge Base 列为候选层，两页是同一个分层问题下的两种实现。
- **no-llm hot path**：[[concepts/no-llm-hot-path]] 与 [[concepts/algorithmic-self-portrait]] 都把「昂贵、非确定性的调用移出每次都要跑的路径」当作共性论据。
- **符号级查询**：`concepts/static-analysis-knowledge-graph` 提供确定性层的骨架，claude-mem 提供上下文层的入口。

## Cross-cutting Insight

**压缩发生在「事实」变成「claim」的那一刻，而 claude-mem 的检索流程正好是逆向还原这一步。**

claude-mem 的三段式——`search` 拿索引表（ID + 时间 + 类型 + 标题）→ `timeline` 取前后上下文 → `get_observations(ids)` 只对筛选后的 ID 取全文——表面上是为了省 token（约 10×）。但从信息保真的角度看，它做的事是：**索引表对应压缩后的摘要，timeline 对应摘要的语境，全文对应压缩前的原始 observation**。它知道自己压缩过，所以保留了一条「逐级回到原文」的路径 ^[inferred]。

对比之下，确定性记忆干脆**不压缩**：`locate_symbol_span` 在文件已变时拒绝给出 offset，宁可说 stale 也不给一个自己没验证过的字节位置。它用「拒答」把压缩这一步整个取消了。

由此得到的使用分工：

| 问题形状 | 用哪一层 | 理由 |
|---|---|---|
| 「X 函数在哪 / 谁调用它 / 是否已合入 main」 | 确定性层 | 有唯一正确答案，且能回放到行号 |
| 「上次为什么这样改 / 当时否掉了什么方案」 | 叙述层 | 没有 ground truth，只能靠回忆 |
| 「这个模块大概怎么组织」 | 两者皆可，但**先叙述后验证** | 摘要给方向，确定性层给坐标 |

**混用的代价**：把叙述层的摘要当证据用，就会复现 OpenLore README 那句「expensive failure mode isn't ignorance — it's confidence」——agent confident about a stale fact。反过来，用确定性层回答意图问题，只会得到「未找到」——安全，但无用。

## Tensions and Trade-offs

- **保真 vs 召回**：确定性层只覆盖静态分析能建模的东西；意图、取舍、会议结论这类最需要记忆的内容，恰好没有可重放的引用。叙述层能覆盖它们，代价是必须接受失真。
- **静默失败 vs 频繁拒答**：claude-mem 的错误是「摘要听起来合理但细节漂移」；确定性层的错误是「大量 stale 让 agent 频繁空手而归」。前者危险，后者烦人。
- **本地 vs 云端**：确定性层完全离线；claude-mem 默认本地（SQLite + Chroma），但压缩调用要出机器，Pro 云同步还会上传 observation 叙述与完整 prompt——隐私边界不同。

## Strongest Objection

**「两种真相假设」可能是范畴错误。** 静态分析器能回答的问题集合与「跨会话记忆」要解决的问题集合几乎不重叠：前者是代码结构，后者是工作上下文。把两者放在同一张表里比较「谁更可信」，就像比较温度计和日记谁更真实——它们测量的不是同一个东西。若按这个读法，本页的「压缩即失真」只是对 claude-mem 实现的一句评论，够不上一个跨页结论 ^[inferred]。

> test: 取 20 个真实的 agent 提问，先人工标注「答案是否有客观唯一解」。若确定性层只覆盖其中 <30%，则两类记忆是互补而非对立，本页应改写为「分工边界」而不是「两种范式」。

## Open Questions

- claude-mem 的 observation 全文能否被当作「原始证据」？它本身已经是 haiku 的二次转述，和原文差几层？
- 能否给叙述层加一个确定性锚：每条摘要附上 `files` 字段里的文件 hash，让「摘要所依据的代码是否已变」可判定？
- AOS 的五层记忆里，ADR 与 Knowledge Base 是否已经构成一个「结构化的确定性层」？

## Related

- [[concepts/deterministic-agent-memory]] — 可重放的事实层
- [[concepts/claude-mem-memory-architecture]] — capture → compress → inject
- [[concepts/static-analysis-knowledge-graph]] — 确定性层的骨架
- [[concepts/agent-operating-system]] — 记忆分层的上位框架
- [[concepts/no-llm-hot-path]] — 同一条「把不确定性移出热路径」的设计原则
