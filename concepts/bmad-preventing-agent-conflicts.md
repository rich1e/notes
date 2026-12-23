---
title: "BMad 架构护栏防多 Agent 冲突"
category: concepts
tags:
  - bmad-method
  - design-patterns
  - multi-agent
  - adr
  - concept
summary: "BMad v7.3 用共享架构文档防止多 agent 同时实施一个系统时做冲突技术决策：Winston 只定「两个 builder 会做反」的决策（技术栈 / 服务边界 / 数据归属 / 认证 / 托管 / AI 安全与成本护栏），ADR 记录决策，build 时按 baseline_revision 读规则，ORCHESTRATE 用隔离 worktree 做运行时隔离。"
sources:
  - "https://github.com/bmad-code-org/bmad-method"
  - https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.3.0 (2026-12-23)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/agents/winston-architect.md (v7.3)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/skills/method/bmad-agent-architect/customize.toml (v7.3)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/docs/build/build-a-change.md (v7.3)
created: "2026-08-05T07:00:00Z"
updated: 2026-12-23T07:04:42Z
provenance:
  extracted: 0.92
  inferred: 0.06
  ambiguous: 0.02
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "2026-12-23 按上游 v7.3.0 docs/agents/winston-architect.md + bmad-agent-architect customize.toml + build-a-change.md 复核：Winston 的决策边界、完整产出面、agent-readiness 评估、build 时护栏执行点与 worktree 隔离"
tier: supporting
relationships:
  - target: "[[concepts/bmad-build-workflow]]"
    type: related_to
  - target: "[[entities/bmad-method]]"
    type: related_to
  - target: [[concepts-agent-operating-system × concepts-deterministic-agent-memory]]
    type: related_to
snapshots:
  - "[[_raw/_archived/github-bmad-code-org-bmad-method.md|github-bmad-code-org-bmad-method]]"
---

# BMad 架构护栏防多 Agent 冲突

> 当多个 AI agent 实施同一系统的不同部分时，它们可能做**冲突技术决策**。BMad 用 **architecture documentation 建立共享标准** 防止。

## Winston 的 v7.3 边界：只定"两个 builder 会做反"的东西

这是 v7.3 最关键的一条收窄。Winston（`bmad-agent-architect`）写的共享架构文档**只敲定那些"独立选择会打架"的决策**：

- 技术栈
- 服务边界
- 数据归属
- 认证
- 托管
- AI 安全与成本护栏

**日常实施细节留给 coding session**，好让文档保持精简。他的 `customize.toml` 把这条写成原则：

> "Fix only what two builders could get incompatibly wrong; defer everything else to the level that owns it."

配套的另外几条原则：

- 复杂度匹配真实赌注与负载——**一个简单部署能扛住，就不要上分布式或云规模机器**；
- 推荐技术栈、starter 或边界之前，先读既有代码并用工具核实当前版本与文档——**没真读过的文件、没真跑过的 web 检查不许声称做过**，没验证就说"from memory"；
- 每个架构决策必须先过**明示的数值 OKR 边界与硬 invariant** 才算定案；
- 不要为了低层字段或 payload 停下来空等，也不要给 stub 的未来工作凭空发明 schema。

## 3 类常见冲突

### API 风格冲突

**没有架构**：
- Agent A 用 REST `/users/{id}`
- Agent B 用 GraphQL mutations
- **结果**：API pattern 不一致，消费者糊涂

**有架构**：
- ADR 规定："所有 client-server 通信用 GraphQL"
- **所有 agent 跟同 pattern**

### 数据库设计冲突

**没有架构**：
- Agent A 用 snake_case 列名
- Agent B 用 camelCase 列名
- **结果**：schema 不一致，查询混乱

**有架构**：
- Standards 文档规定命名约定
- **所有 agent 跟同 pattern**

### 状态管理冲突

**没有架构**：
- Agent A 用 Redux 管全局 state
- Agent B 用 React Context
- **结果**：多种 state management 方案，复杂度爆炸

**有架构**：
- ADR 规定 state management 方案
- **所有 agent 一致实施**

## 架构如何防冲突

### 1. 显式 ADR（Architecture Decision Records）

v7.3 对 ADR 的定义很朴素：**简短的一页笔记，说明为什么做了某个技术选择、否决了哪些替代方案**，好让后来的队友不用猜。

常见五段结构：

- **Context** —— 为何这个决策重要
- **Options considered** —— 存在什么替代
- **Decision** —— 我们选了什么
- **Rationale** —— 为何选它
- **Consequences** —— 接受什么 trade-offs

### 2. FR / NFR 特定指南

架构把每个 functional requirement 映射到技术方案：

```
FR-001: 用户管理     → GraphQL mutations
FR-002: 移动应用     → 优化查询
```

### 3. 标准与约定

显式文档：

- 目录结构
- 命名约定
- 代码组织
- 测试 pattern

Winston 的文档、决策记录与 API contract 都存到 `_bmad-output/`，让队友与下游 agent 之后能读到。

## Winston 的完整产出面

| 他帮你做什么 | 产出 |
|---|---|
| 选技术栈 + 定共享架构护栏 | 一份短共享架构文档，只定会打架的决策 |
| 对着**活的代码库**设计功能 | 先读既有代码、尊重生产里已经 work 的模式，映射数据 schema、API contract、数据迁移与状态流 |
| 设计 AI / agent 系统 | prompt 与模型边界、评估钩子、安全护栏、延迟预算、成本上限 |
| 权衡 build-vs-buy 并记录决策 | 加权取舍、总成本、锁定风险；或写短 ADR |
| 写技术提案与 API contract | RFC；公开 API / webhook / 伙伴集成 contract，带版本与错误约定 |
| 规划高风险迁移与上线 | 验证检查、安全回滚步骤、可靠性目标、容量检查、go-live readiness review |
| 安全评审与事故复盘 | 威胁建模、OWASP Top 10 这类结构化清单；无指责 postmortem（时间线、根因、follow-up、必要时客户沟通稿） |
| **agent-readiness 评估** | 在老仓库里找出让 coding agent 困惑的隐藏摩擦、噪音注释与不一致模式，让自动化构建变得可预测；也能更新既有架构文档，或**只读**校验它找缺口 |

## 护栏在 build 时怎么被执行

光有文档不够——v7.3 把"读架构"变成了 build 流程里的硬步骤：

- **Amelia 的 recon** 先读 `TESTING.md` 与相关仓库指南（`ARCHITECTURE.md`、`DESIGN.md`、`GLOSSARY.md`、`docs/adr/`），并追 linked `context:` / `references:` / `companions:` / `sources:`；输入没带链接时，她扫 `{initiative_folder}` 与外层 epic 目录找 `<folder>/<folder>.md` 主文档。
- **reviewer 按 `baseline_revision` 读规则文件** —— 非冷启动 reviewer 会读 `AGENTS.md`、`REVIEW.md`、`CODE_REVIEW_GUIDELINES.md`、`CODING_STANDARDS.md`、`CONTRIBUTING.md`、`.github/copilot-instructions.md`、`GLOSSARY.md`、`docs/adr/`，而且读的是**改动前那一版**，所以 diff 无法通过削弱规则来让自己过关。
- **Sofia 的 epic inception** 在切 story 之前读活代码 + `GLOSSARY.md` + `docs/adr/`（存在时），**先标冲突再切片**。
- **Sofia 把架构文档挂到 ticket 上** —— 她把 Winston 的架构文档与 contract 作为 reference 附进项目计划，于是每个 coding session 都读同一套已定案的契约。
- **`bmad-project-context` 维护 `AGENTS.md`** —— 仓库级约定（已验证的命令、坑、trigger-gated 指针）由它建立 / 采纳 / 刷新 / 记录 / 审计；Mary 也会维护 `AGENTS.md`，并且拿真实 build 命令、约定与反复踩的坑去核对仓库，不让文件被过期建议撑胖。

## 运行时隔离：worktree

设计时靠架构文档，运行时靠隔离。`ORCHESTRATE` 把独立 DAG frontier 条目放进**隔离的 git worktree** 并发跑，配一个 merger subagent 负责合并（`commit=local` 时）；紧耦合条目在集成分支上顺序跑，`commit=none` 或 `NO_VCS` 时顺序跑或 soft-reset 已合并的 worktree。

这条与 [[concepts/agent-team-race-condition-task-claim]] 是同一问题的两面：架构文档管"决策不打架"，worktree 隔离管"文件不打架"。

## 什么时候跳过 Winston

- **单个直接、且贴合既有代码库的功能** → 跳过 Winston，直接给 Amelia（`bmad-agent-dev`）。
- **功能有界面** → 先跟 Sally 一起做，让用户需求引导技术设计。
- **工作有多块且互相依赖** → 先让 Sofia 拆成有序 story，再让 Amelia 一次建一块。

## 架构作为共享 Context

> "Think of architecture as the shared context that all agents read before implementing"

```
PRD:         "What to build"
              ↓
Architecture: "How to build it"
              ↓
Tasks:        "What each agent does"
```

所有 agent 实施前**都读架构**——架构是统一视角的"宪法"。

## 与 vault 已有概念的关系

| vault 已有 | 在 BMad 防 agent 冲突中的体现 |
|---|---|
| [[concepts/claude-code-hooks-lifecycle]] | hooks 也是"统一行为"的载体——但 hooks 是运行时，ADR 是设计时 |
| [[concepts/agent-team-mailbox-protocol]] | Mailbox 让 agent 间通信**有标准**——避免 ad-hoc schema |
| [[concepts/agent-team-race-condition-task-claim]] | "任务分配冲突"是 BMad 防冲突的另一面——不让多个 agent 抢同一任务 |
| [[concepts/deterministic-agent-memory]] | ADR + `AGENTS.md` = AOS 五层里的 decision memory 层在交付流程中的落地 |

## ADR 在工程实践中的地位

ADR 不只是 BMad 的概念——是软件架构的标准模式：

- **MADR** (Markdown ADR) —— 业界常用格式
- **Y-statements** —— "In the context of X, facing Y, we decided for Z, to achieve A, accepting B"
- **Lightweight ADRs** —— 单文件，简单 5 字段

BMad 的做法属于最后一种：Winston 写的是"简短一页笔记"，且明确它是为"未来队友不用猜"服务的。

## Related

- [[concepts/bmad-build-workflow]] — build 时怎么读这些护栏
- [[entities/bmad-named-agent]] — Winston（`bmad-agent-architect`）守 Plan 活动里的架构段
- [[concepts/agent-team-race-condition-task-claim]] — "任务冲突"的运行时另一面
- [[concepts/agent-team-mailbox-protocol]] — "通信 schema 冲突"的护栏
