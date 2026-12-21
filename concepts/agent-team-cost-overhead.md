---

title: "Agent Team 的 Token 成本权衡"
category: concepts
tags:
  - claude-code
  - ai-agents
  - cost
  - token-optimization
  - concept
summary: "Claude Code Agent Teams token cost 随 teammate 数线性扩展（每个 teammate 独立 context window）；官方推荐 3-5 teammates + 5-6 tasks per teammate；与 subagent 的 summarized-back 模型对比。"
sources:
  - "https://docs.claude.com/en/docs/claude-code/agent-teams"
  - "https://code.claude.com/docs/en/settings-reference.md#teammatedefaultmodel"
  - "https://code.claude.com/docs/en/env-vars.md"
  - "https://platform.claude.com/docs/en/about-claude/pricing.md"
created: "2026-08-05T04:30:00Z"
updated: "2026-12-21T09:19:17Z"
provenance:
  extracted: 0.92
  inferred: 0.06
  ambiguous: 0.02
base_confidence: 0.82
lifecycle: reviewed
lifecycle_changed: "2026-12-21"
lifecycle_reason: "refreshed against upstream agent-teams + settings-reference + pricing on 2026-12-21"
tier: core
---
# Agent Team 的 Token 成本权衡

> Agent Teams 的 token 成本**随 teammate 数线性增长**——每个 teammate 独立 context window。这是与 subagent 模式的**根本性成本差异**，也是 vault token 优化知识簇的新维度。

## 官方核心论断

> "Agent teams use significantly more tokens than a single session. Each teammate has its own context window, and token usage scales with the number of active teammates."

> "For research, review, and new feature work, the extra tokens are usually worthwhile. For routine tasks, a single session is more cost-effective."

> "Token costs scale linearly: each teammate has its own context window and consumes tokens independently."

## 三模式 token 模型对比

| 模式 | Token 模型 | 适用 |
|---|---|---|
| **单 session** | 1x 你的 context | 日常任务 |
| **Subagents** | 主 + 子 agents 各自 context，但子结果**summarized back** | 独立子任务 |
| **Agent Teams** | N teammates × **各自独立** context | 复杂任务 |

**核心差异**:
- Subagents 的子 agent **压缩汇报**——主 context 只增加 1 条总结
- Agent Teams 的 teammates **不向 lead 汇报中间过程**——他们自己有自己的 context 自己花

官方 Compare with subagents 表的 Token cost 行：Subagents **Lower: results summarized back to main context**；Agent teams **Higher: each teammate is a separate Claude instance**。

## 官方推荐规模

### 团队大小

| 数量 | 推荐 |
|---|---|
| **3-5 teammates** | **多数工作流最佳** |
| 6+ | 协调成本上升，需明确任务边界 |
| 更多 | 收益递减 —— 官方只说「没有硬上限，但有实际约束」，**没有给「15+ 不建议」这种硬线** |

官方给的三条约束：**token 成本线性扩展** / **协调开销随人数上升**（更多通信、任务协调、冲突）/ **收益递减**（超过某点后加人不等比提速）。原话：`Start with 3-5 teammates for most workflows.` + `Three focused teammates often outperform five scattered ones.`

### 任务粒度

> "Start with 3-5 teammates for most workflows. This balances parallel work with manageable coordination."

> "Having 5-6 tasks per teammate keeps everyone productive without excessive context switching."

> "If you have 15 independent tasks, 3 teammates is a good starting point."

## 何时不该用 agent teams

官方明确**反例**：

> "For sequential tasks, same-file edits, or work with many dependencies, a single session or subagents are more effective."

| 任务特征 | 推荐 |
|---|---|
| 串行 | 单 session |
| 多人改同文件 | 单 session / subagent |
| 依赖密集 | 单 session |
| 独立多角度并行 | **Agent Teams** |
| 独立模块并行开发 | **Agent Teams** |
| 对抗式 debug | **Agent Teams** |

## 模型选择的 token 影响

### `teammateDefaultModel` 已在 v2.1.234 移除

**2026-12-21 核实**：旧资料里的「`/config` → Default teammate model」**已经不存在**。`teammateDefaultModel` 与它的 `/config` 行在 **v2.1.234** 一起被移除，settings.json 里残留的值被直接忽略；v2.1.233 及更早才有效。

### 现在的 teammate 模型解析顺序（官方）

Claude Code 按**第一个适用**的来源决定 teammate 模型：

1. **spawn prompt 里为该 teammate 点名的模型**（`Use Sonnet for each teammate`）
2. **subagent definition 的 `model`**（`inherit` = 跟 lead）
3. **`CLAUDE_CODE_SUBAGENT_MODEL`**（设成 `inherit` 以外的任何值时）
4. **lead 当前模型**

叠加规则：

- 已安装的 **mod 在 `agent.spawn` hook 里设了模型** → 顶替第 1 条
- **`CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`**（v2.1.257+）→ 第 1、2 条不适用，全部 teammate 走 `CLAUDE_CODE_SUBAGENT_MODEL`（非 `inherit` 时）否则走 lead 当前模型
- **`availableModels` 允许名单拦截**时自动替换：家族别名（`opus`/`sonnet`/`haiku`）在 Anthropic API 与 Claude Platform on AWS 上换成该家族里允许的最新版本；其他被拦值（含别名在不支持替换的 provider 上）回落到 **lead 的模型**（若设了 `CLAUDE_CODE_SUBAGENT_MODEL` 会先试它）
- **`CLAUDE_CODE_SUBAGENT_MODEL` 的历史差异**：v2.1.251 之前它会**覆盖** per-invocation 模型和 definition 的 `model`；现在不会

**默认行为**：teammate 跑在 lead 模型上时**继承 lead 的 effort level**（split-pane 模式从 v2.1.186 起）。

**实战建议**（综合官方 + vault 知识）：
- **Lead 给 Opus** — 做正确 plan + 拆任务 + 写 prompt
- **简单干活 agent 给 Sonnet/Haiku** — 任务清单清楚后不需要顶级模型
- **可混合** — 关键 backend agent 用 Sonnet，QA agent 用 Haiku 即够

### 当前价格（2026-12-21，Anthropic API，USD / MTok）

| 模型 | 输入 | 5m cache 写 | 1h cache 写 | cache 读 | 输出 |
|---|---|---|---|---|---|
| **Opus 5.5** | $4 | $5 | $8 | $0.20 | $20 |
| Opus 5 / 4.8 / 4.7 / 4.6 / 4.5 | $5 | $6.25 | $10 | $0.50 | $25 |
| **Sonnet 5.5** | $2 | $2.50 | $4 | $0.10 | $10 |
| Sonnet 5 | $2 | $2.50 | $4 | $0.20 | $10 |
| Sonnet 4.6 | $3 | $3.75 | $6 | $0.30 | $15 |
| **Haiku 5.5**（prompt ≤100K） | $0.10 | $0.125 | $0.20 | $0.01 | $0.50 |
| Haiku 5.5（prompt >100K） | $0.50 | $0.625 | $1 | $0.05 | $2.50 |
| Haiku 4.5 | $1 | $1.25 | $2 | $0.10 | $5 |

**修正**：旧版本页写的「Opus 4.6 = $5/M input, $25/M output」**数字本身没错**，但它把出处标成了 agent-teams 文档 —— agent-teams 文档**从不谈价格**，实际出处是 Anthropic 定价页。且 Opus 4.6 已不是 `opus` 别名解析到的模型（Anthropic API 上 `opus` 现在解析到 **Opus 5.5**，$4/$20）。

**两个容易算错账的坑**：

- **Tokenizer 变了**：Claude 4.7 及以后（含 Opus 5.5 / Sonnet 5.5）用新 tokenizer，**同样文本多产约 30% token**（幅度随内容变化）。Sonnet 4.6 及更早是旧 tokenizer。跨代比较单价会低估新模型的实际成本。
- **Sonnet 4.6 已从 Pro / Max / Ultra 的模型列表移除**（2026-12-17）；`sonnet` 别名解析到 Sonnet 5.5。

## 提示缓存 TTL：teammate 不在主对话的 bucket 里

**这是 agent teams 成本里最被忽略的一条**（官方 Token usage 段）：

> in-process teammate 的请求**落在主对话的 cache TTL bucket 之外**，所以它的缓存默认只保持 **5 分钟**（Claude 订阅也一样）。

要拉到 1 小时，设 `subagentPromptCacheTtl` 为 `"1h"`（settings.json，v2.1.242+；或 env `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL=1h`）。**代价**：API 对 1 小时 cache write 按 **2x 基础输入价**计费（5 分钟是 1.25x）。

优先级（高 → 低）：`FORCE_PROMPT_CACHING_5M` > `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL` > `subagentPromptCacheTtl` > `ENABLE_PROMPT_CACHING_1H`。

**盈亏平衡点**（官方）：5 分钟缓存在**读 1 次**后开始省钱，1 小时缓存在**读 2 次**后开始省钱。teammate 跑长任务、反复读同一批上下文时，`1h` 划算；短平快 teammate 用默认 5m。

## Token 监控

### 单 session 层

`/cost` 或 `/usage` 看主 lead session 的账单。

### dashboard 限制（重要）

YouTube 教程 [[misc/web-youtube-com-watch-v-cskoa-ccmq0w]] 提到 "$1.15 / 4 分钟 / 5 agent" 但 dashboard 只显示约 5 分钟——**可能是 dashboard 只算主 lead 时长**，不计所有 teammate。官方未明确说但**确认 token 是线性扩展**，所以**真实账单应远高于 dashboard 显示**。

> **结论**：以 Anthropic Console 账单为准，dashboard 时长是误导信号。

## 与 vault token 优化知识簇的关系

| 概念 | 在 agent teams 的角色 |
|---|---|
| [[skills/claude-code-token-optimization]] | 提示缓存 + context 管理 → 也适用于 teammates |
| [[concepts/ai-tool-specialization]] | 按模型分级调度 = "Lead Opus + 干活 Sonnet" |
| [[concepts/deterministic-agent-memory]] | race lock 防 token 双扣 |
| **本概念页** | linear scaling + 团队规模决策 |

## 经验法则

```
任务并行价值 > 线性 token 成本？
├── 是 → Agent Teams（3-5 teammates）
├── 否（日常任务）→ 单 session
└── 中间（独立子任务不需互通信）→ Subagents
```

## Related
- [[concepts/claude-code-agent-teams]] — Agent Teams 总体
- [[concepts/agent-team-race-condition-task-claim]] — File lock 防双扣 token 浪费
- [[skills/claude-code-token-optimization]] — 通用 token 优化
- [[concepts/ai-tool-specialization]] — 按模型分级调度
- anthropic-claude-code-agent-teams-docs — 官方一手
- [[synthesis/concepts-agent-team-cost-overhead × entities-oh-my-openagent|Agent Team 成本 × omo 编排器]] — synthesis
- [[synthesis/concepts-agent-team-cost-overhead × entities-claude-code-agent-teams-feature|Agent Teams 成本曲线 × Agent Teams 特性]] — synthesis(线性扩展与功能门控的权衡)
- [[synthesis/concepts-agent-team-cost-overhead × concepts-ai-tool-specialization|Agent Team 成本 × AI 工具专业化]] — synthesis：专业化只在交接成本低于上下文节省时降本
