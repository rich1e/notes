---
title: "omo Ultrawork 模式（ulw keyword 家族 + /ulw-plan → /ulw-execute）"
category: concepts
tags:
  - omo
  - keyword
  - ultrawork
  - workflow
  - concept
sources:
  - "https://github.com/code-yeongyu/oh-my-openagent"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/guide/keywords.md"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/guide/orchestration.md"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/reference/features.md"
created: "2026-08-05T07:30:00Z"
updated: 2026-12-23T06:43:40Z
provenance:
  extracted: 0.93
  inferred: 0.05
  ambiguous: 0.02
base_confidence: 0.80
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "refreshed against upstream dev docs/guide/keywords.md + orchestration.md + features.md on 2026-12-23"
tier: supporting
relationships:
  - target: "[[entities/oh-my-openagent]]"
    type: related_to
  - target: "[[entities/sisyphus-agent]]"
    type: related_to
  - target: "[[concepts/omo-discipline-agents]]"
    type: related_to
  - target: "[[concepts/omo-intent-gate]]"
    type: related_to
summary: "omo 的 keyword 家族：Native 5 个 keyword（ulw、ulw loop、ulw plan、ulw research、mass ulw）触发不同工作模式；规划走 /ulw-plan（面试 + plan-consultant + plan-reviewer），执行走 /ulw-execute（boulder state + 5 道 gate + ledger），大规模并行走 mass ulw 的 workflow DAG。/ulw-loop slash command 已移除，改为 /goal。"
snapshots:
  - "[[_raw/_archived/github-code-yeongyu-oh-my-openagent.md|github-code-yeongyu-oh-my-openagent]]"
---

# omo Ultrawork 模式（ulw keyword 家族 + /ulw-plan → /ulw-execute）

> `ultrawork`（或 `ulw`）是 omo 的**单 keyword 触发器**——装好 omo 后只打这词，agent 自动探索、规划、委派、并行执行、验证，**不停直到完成**。2026-12 它已经不是一个 mode，而是一整个 keyword 家族 + 一条 plan/execute 流水线。

## 一句话机制

> "Once installed, just type: `ultrawork`. That's it. The agent figures everything out: explores your codebase, researches patterns, implements the feature, verifies with diagnostics. Keeps working until done."（`docs/guide/overview.md`）

## Native 的 5 个 keyword

| Keyword | OmO 做什么 |
|---|---|
| `ulw` 或 `ultrawork` | 规划任务、动手做、在真实表面上验证结果，一直做到完成 |
| `ulw loop` | 先设一个「带可证明检查项」的目标，然后逐步做到每个检查都通过 |
| `ulw plan` | 先探索代码，写出一份完整计划，再动任何东西 |
| `ulw research` | 派一队 agent 扫多个来源，交回一份带出处的报告 |
| `mass ulw` | 把大任务拆成多个任务，作为 workflow 并排跑 |

`mass ulw` 也认 `mulw`、`ulw mass`、`meth`。keyword 可组合：`mass ulw research` 就是把研究任务当 workflow 跑。

### 识别规则

- 大小写无关；空格、连字符、无间隔都算（`ulw loop` = `ulw-loop` = `ulwloop`）
- 只认整词：`ulwx` 这种长词里的 `ulw` 不触发
- `inline code` 与代码块里的词被忽略——可以正常写关于 keyword 的文字
- 否定句不触发："don't use ulw"、"avoid ulw"、"no ultrawork"、"skip ulw-loop"、"without ultrawork" 都算建议而非请求；引号内文本与 `>` 开头的行同样忽略
- 只是提到 keyword 时，OmO 只会确认你要不要这个模式，不会直接开工

### 关掉

```jsonc
// .omo/omo.jsonc（项目）或 ~/.omo/omo.jsonc（全局）
{ "keyword_detector": { "disabled_keywords": ["ultrawork"] } }
```

OmO Native 单次启动也可用 `--omo-senpi-ultrawork-disabled`。

## OpenCode edition 的 keyword-detector

`keyword-detector` hook 在 OpenCode edition 上识别 `ultrawork` 与 `ulw`、`team`、`hyperplan`、`hyperplan-ultrawork`；另有 `think-mode` hook：用户消息里出现 "think" 或 "ultrathink" 就把 message variant 设为 `high`（已经是 high 就不动）。

> 2026-08 页面写的「5 种 modes：ultrawork、search、analyze、team、hyperplan」已不在上游；`search` 与 `analyze` 无对应物。

## 规划：`/ulw-plan`

`/ulw-plan` 把 main agent 变成 **Ultrawork Planner**（planning consultant）：先宣布 `ULW-PLAN MODE ENABLED!`，声明在你说 okay 之前不动手实现，approval 只授权写计划。**Plan mode 是 sticky 的**——"do X"、"fix X"、"just do it" 都只表示"计划 X"。

1. **并行只读调研**：先过 `explore`，需要时向 `architect` 与 `unspecified-high` 要设计建议
2. **判断意图**：CLEAR（只问幸存的 owner-decision，且只问 repo 回答不了的）；UNCLEAR（直接采用并宣布 best-practice 默认值，同时自动打开高准确度评审）；on the fence（按 CLEAR 处理，只问一个问题）
3. **写 brief → 等 approval**
4. **`plan-consultant` gap analysis**：挖隐藏意图、会坑死 worker 的歧义、过度设计与 scope creep、缺失验收标准、未处理的边界
5. **写计划**：跑 `scaffold-plan.mjs` 而不是手搓文件；草稿在 `.omo/drafts/<slug>.md`（compaction-safe 的 resume 点，带 `intent`、`review_required`、决策、approval gate），okay 之后落到 `.omo/plans/<slug>.md`
6. **`plan-reviewer` 高准确度轮次**：默认开启，唯一 opt-out 是你拒绝。一轮 = 对完整计划文件的一次评审；reviewer 偏 approval，只拒**已验证的 blocker**（引用文件不存在、任务没给可用起点、任务互相矛盾、QA scenario 没写工具与步骤与预期、缺信息会让执行卡死）。带 note 的 approve 算 approve；拒绝则 planner 修完每条被引问题再提交

计划里每个可执行条目都是 column-zero 的 `- [ ] N. <title>` 行，带 references、acceptance criteria、QA scenarios，以及一行 `Recommended task executor category:`。

### Plan-gate 规则

- `plan-consultant` 与 `plan-reviewer` 只在三个条件同时满足时开放：显式请求了 ulw-plan 工作流、本 session 触碰过 `.omo/plans/*.md`、`/ulw-execute` 还没跑过
- 裸 `ulw` 永远拿不到它们，不管任务多大——改为在 notepad 里自评
- `/ulw-execute` 找不到计划而自行 bootstrap `/ulw-plan` 时，gate 仍锁着：那份 bootstrap 计划**没有** gap analysis 与 review，planner 会明说

## 执行：`/ulw-execute`

```text
/ulw-execute [plan-name] [--worktree <absolute-path>] [--make-pr] [--ship]
```

main agent 在**同一个 session** 里执行已批准的计划；它不会变成另一个 agent，但会拿到 execution skill 与一条硬规则：**绝不自己写产品代码**。它只碰计划选择、`.omo/` 状态、拆解、派发、裁决与证据。

1. **选计划**：读 `.omo/boulder.json`，本 session 有 active 或 paused 的活就 resume；否则匹配 `plan-name`、自动选唯一计划，或在剩多个时问一个聚焦问题；一个都没有就先 bootstrap `/ulw-plan`
2. **登记 goal 与 todos**：session 一个 goal（工具存在时用 `create_goal`），每个 column-zero checkbox 一个 todo，一次性全部登记
3. **写 boulder state**：`.omo/boulder.json` 是多 work 注册表（`works` + `active_work_id`），每个 work 记 `active_plan`、`plan_name`、`session_ids`（前缀 `senpi:<session_id>`）、`status`、`worktree_path`
4. **执行下一个 checkbox**：判 LIGHT 或 HEAVY，拆成 worker 尺寸的子任务，所有互相独立的子任务一次并行 burst 派出去，按计划的 `Recommended task executor category:` 或 delegation router 路由
5. **验证并记录**：每个 checkbox 5 道 gate——plan reread、自动化验证、Manual-QA artifact、对抗式 QA、cleanup receipts；证据写到 `.omo/ulw-execute/ledger.jsonl`。worker 的 done 声明要由独立 reviewer（gate reviewer 或新起的 reviewer worker）验证后才把 checkbox 翻成 `- [x]`
6. **收尾**：所有顶层 checkbox 打勾后跑计划的最终验证、同步 `.omo/` 状态、按需完成 PR 生命周期，打印 `ORCHESTRATION COMPLETE`

每个 plan wave 跑在自己的 task-owned worktree 里，checkbox 验证通过后才落回 integration base；**只有 orchestrator 能 merge**。

### 跨 session 续跑

`ulw-execute-continuation` 盯着 `.omo/boulder.json`：只要当前 session 的 work 是 active 或 paused 且计划还有未勾的顶层框，每条用户 prompt 都会追加 steering reminder（读 boulder state 与计划、带证据继续执行、别开无关工作），idle turn 会被自动重注入，**最多连续 8 次**。session 中途死掉不丢进度——再跑一次 `/ulw-execute` 就从 checkbox 与 ledger 接着走。

## 依赖图：`mass-ulw`

任务有真实先后（C 依赖 A 和 B）时，`mass-ulw` 从 eval cell 为 `workflow` 工具定义一个 run：节点带 `id`、`prompt`、`category`、`dependsOn`。**一个 run 覆盖一个 phase**，下一个 phase 是新的 run。失败节点用 `retry` 恢复、用 `send` 纠偏、用 `amend` 改写，都不会重跑已完成的部分。`/dag` 打开详情视图。

## 相关 skill 与命令

- **`ulw-research`**（skill）：并行 `explore` 扫代码、文档、web、OSS 仓库，递归跟 `EXPAND` 线索直到收敛，用真跑代码证明有争议的断言，交回带引用的综述。**故意不自动触发**——只有研究本身是交付物时才用。
- **`/hyperplan`**（command）：加载 `hyperplan` skill，跑对抗式 `team_create` 规划，需 `team_mode.enabled: true`。
- **`/goal`**（command）：设、看、暂停、恢复、清空 thread goal。**`/ulw-loop` slash command 已移除**，持续目标改由 `/goal` 承担。
- **`/stop-continuation`**（command）：停掉本 session 所有 continuation（todo continuation、Goal、boulder）。
- **`/refactor`**（command）：LSP + AST-grep + 架构分析 + TDD 验证的重构，带 `--scope` 与 `--strategy`。
- **`/remove-ai-slops`**（command）：清分支改动里的 AI slop 并复核。
- **`/handoff`**（command）：生成跨 session 交接文档。

## Light Edition 的对应实现

Light（Codex CLI）组件里**同时有** `ultrawork`、`ulw-loop`、`ulw-execute-continuation`、`teammode`——所以 2026-08 的「Light 版只识别 `ultrawork` 与 `ulw`」已不成立。`omo-agent-toolkit ulw-loop` CLI 子命令保留为 Codex LazyCodex ulw-loop CLI 的 passthrough。

## Tab 切 agent

OpenCode edition 有 agent tab cycling，默认顺序 `sisyphus`、`hephaestus`、`prometheus`、`atlas`（`agent_order` 可覆盖）；按 Tab 进 Prometheus 就是 interview 式规划。OmO Native 的交互式 TUI **忽略 `model_profile`**（含 pin），因为还没有 lane 界面——TUI session 保持启动时的模型，或被 senpi 自己的 recommended-model switch 挪走。

## 与 vault 已有概念的关系

| vault 已有 | 在 ultrawork 中的体现 |
|---|---|
| [[concepts/agent-team-display-modes]] | Team Mode 用 tmux 可视化 |
| [[concepts/agent-team-cost-overhead]] | category 分档 + 11 字段 team 上限 = 成本控制手段 |
| [[entities/claude-code-agent-teams-feature]] | Team Mode = Claude Code Agent Teams 的 omo 实现 |
| [[concepts/agent-team-race-condition-task-claim]] | 并行 worker 依赖 task claim lock + per-wave worktree |

## 关键风险

| 风险 | 缓解 |
|---|---|
| 用户不知道 agent 在干什么 | tmux pane 可视化 + 每 phase 的短报告 |
| Token 失控 | category 分档、Team Mode 11 字段上限、`quick` 默认承接可拆分的机械活 |
| 失败无限循环 | 5 道 gate + 独立 reviewer 验证 done 声明；`/stop-continuation` 一键停 |
| 用户指令模糊 | planner 的 CLEAR 与 UNCLEAR 分流：UNCLEAR 直接采用 best-practice 默认值并自动开高准确度评审 |
| 计划没人审 | plan-gate：裸 `ulw` 拿不到 `plan-consultant` 与 `plan-reviewer`，只在 notepad 自评 |

## Open Questions

- `/ultrawork` 与 `ultrawork` 是否等效 → Native 侧 keyword 是消息里的词，不是 slash command；slash 面上是 `/ulw-plan`、`/ulw-execute`、`/hyperplan`、`/goal`。OpenCode edition 另有 `auto-slash-command` hook 把识别到的 slash command 展开成模板 ambiguous
- `ulw loop` keyword 与已被移除的 `/ulw-loop` command 的关系 → keyword 仍在（Native），slash command 已删；Codex Light 仍保留 `ulw-loop` 组件与 CLI passthrough ambiguous

## Related

- [[entities/oh-my-openagent]] — 框架本体
- [[entities/sisyphus-agent]] — OpenCode edition 主 orchestrator
- [[concepts/omo-intent-gate]] — keyword 检测器
- [[concepts/omo-discipline-agents]] — 10 个 builtin agent
- [[concepts/omo-team-mode]] — team 形态
