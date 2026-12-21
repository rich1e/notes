---

title: "BMad Method 框架"
category: entities
tags:
  - bmad-method
  - ai-agents
  - agile
  - framework
  - entity
sources:
  - "https://github.com/bmad-code-org/bmad-method"
  - https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.0.0 (2026-11-29)
  - https://github.com/bmad-code-org/BMAD-METHOD/releases/tag/v7.2.1 (2026-12-07)
  - https://github.com/bmad-code-org/BMAD-METHOD/blob/main/README.md (v7)
created: "2026-08-05T07:00:00Z"
updated: 2026-12-21T08:56:05Z
summary: "BMad Method（BMad Code, LLC 出品，MIT）是 AI 驱动敏捷交付框架。v7.0.0（2026-11-29）是在开放 Agent Skills 格式上的重建：bmad 取代 bmad-help，Core Tools + Method 必装，模块可选 Toolsmith / Founder / Creative / TEA / BMad Loop / GDS；v6.12 线在 V6.12 分支维护。"
provenance:
  extracted: 0.88
  inferred: 0.08
  ambiguous: 0.04
base_confidence: 0.8
lifecycle: reviewed
lifecycle_reason: "2026-12-21 复核 v7.0.0 / v7.2.1 release notes 与当前 README 后改写版本、安装、生态段"
lifecycle_changed: "2026-12-21"
tier: supporting
relationships:
  - target: "[[concepts/bmad-delivery-loop]]"
    type: related_to
  - target: "[[concepts/bmad-named-agent-architecture]]"
    type: related_to
  - target: "[[entities/bmad-named-agent]]"
    type: related_to
  - target: "[[entities/bmad-party-mode]]"
    type: related_to

  - target: [[concepts-agent-operating-system × concepts-deterministic-agent-memory]]
    type: related_to
snapshots:
  - "[[_raw/_archived/github-bmad-code-org-bmad-method.md|github-bmad-code-org-bmad-method]]"
---
# BMad Method 框架

> BMad Method 是 [BMad Code, LLC](https://bmadcode.com) 出品的**开源 AI 驱动敏捷交付框架**（MIT）。它把"用 LLM 写代码"扩展为"用 LLM 做整个交付周期"——从模糊想法 / 改动请求到能运行的软件，把决策显式化、context 持续携带、过程按工作量自动 size。

## 版本状态（2026-12-21 复核）

**v7 是重建，不是小版本升级。** v7.0.0（2026-11-29）把整个框架重做在开放 **Agent Skills** 格式上；当前最新 **v7.2.1（2026-12-07）**。v6.12 线冻结在 `V6.12` 分支只修 bug，用 `npx bmad-method@6 install` 装。

v7 相对 v6 的破坏性变化（直接影响本页旧描述）：

- **入口改名**：`bmad-help` → **`bmad`**（Chief of Staff：setup / status / 更新 / 迁移 / 模块目录 / 当前 initiative）。`bmad-quick-dev` → `bmad-build`，`bmad-dev-auto` → `bmad-build-auto`，`bmad-checkpoint-preview` → `bmad-walkthrough`，`bmad-ticket` → `bmad-agent-po`，`bmad-eval-runner` → `bmad-eval`。
- **技能大面积退役**：v6 转发 shim 与 `bmad-bmm-*` 全删；规划类（`bmad-spec`、`bmad-sprint-planning`、`bmad-create-epics-and-stories`、`bmad-correct-course`、`bmad-sprint-status`、`bmad-preview-ticketing`、`bmad-check-implementation-readiness`）由 **Sofia**（`bmad-agent-po`）取代；独立文档 / UX / 架构技能（`bmad-prd`、`bmad-product-brief`、`bmad-prfaq`、`bmad-ux`、`bmad-create-ux-design`、`bmad-architecture`、`bmad-create-architecture`）被吸收进专家 agent 的 **`bmad-facilitate`** 引擎；`bmad-agent-sm` / `bmad-agent-qa` / `bmad-agent-quick-flow-solo-dev` / `bmad-agent-tech-writer` 退休；`bmad-distillator` / `bmad-index-docs` / `bmad-init` / `bmad-shard-doc` / `bmad-investigate` 移除。
- **`_bmad/scripts/memlog.py` 被移除**——v7 多数技能不再留隐藏 `.memlog.md`，改为各技能本地日志（`ideas.md` / `claims.md` / `memory.md` / Sofia 的 per-ticket `.memlog.md`）。
- **配置换轨**：四层 TOML（`~/.bmad/config.toml` → `_bmad/config.toml` → `_bmad/custom/config.toml` → `_bmad/custom/config.user.toml`）取代 v6 YAML；`_bmad/core/config.yaml`、`_bmad/bmm/config.yaml` 与手写 `config.user.toml` 不再被读。
- **票据树取代 sprint 文件**：`tickets/` + `tickets.toml`（program / initiative / epic / story 四层）取代 `epics.md`、`sprint-status.yaml`、`stories.yaml`；`bmad-build` 无参时构建 `tickets.py next` 的下一条，**构建停在 `built`，只有人或编排器写 `done`**。
- **模块记录**：`bmod.toml` + `help/routing.toml` + `[bmod] scripts` 取代 per-skill `module-manifest.toml`。

## v7 的 agent 编制

| Agent | 角色 | 取代的 v6 技能 |
|---|---|---|
| `bmad` | Chief of Staff（唯一入口） | `bmad-help` |
| Sofia `bmad-agent-po` | 拆票 / initiative 管理 | `bmad-spec`、`bmad-sprint-planning`、`bmad-create-epics-and-stories`、`bmad-correct-course` 等 |
| Amelia `bmad-agent-dev` | 构建与验证，协调 `bmad-build` / `bmad-build-auto` / `bmad-code-review` / `bmad-walkthrough` / `bmad-qa-generate-e2e-tests` / `bmad-retrospective` | `bmad-quick-dev`、`bmad-dev-auto` |
| Mary / John / Sally / Winston | 分析师 / PM / UX / 架构师，经 `bmad-facilitate` 教练文档 | `bmad-prd`、`bmad-ux`、`bmad-architecture` 等独立技能 |

## 是什么

**Agile AI Driven Development (AiDD)** 覆盖整个 effort，不只是 code：what to build、how it holds together、how it changes as you learn。BMad Method 是做这件事的**敏捷方式**：

- 决策保持**显式**
- Context **向前传递**而不是每次重解释
- 过程按工作量 size 自己——小改动直进 Build，复杂工作才拿它需要的深度

> "The same method covers a weekend prototype and a system with years of history behind it."

## 核心特性（v7 README 8 条）

| 特性 | 含义 |
|---|---|
| **One front door, unlimited power** | `bmad` 是唯一入口：问它任何事，让它协调 setup、更新与下一步 |
| **Zero skill bloat, adaptive coaching** | Facilitation Engine 让专家 agent 按需推荐能力，不靠堆技能表 |
| **Not heavy ceremony, not a loose bag of prompts** | 小改动一步进 `bmad-build`；大 initiative 才展开 spec / UX / 架构 / tickets |
| **Built for solo builders and real teams** | 周末原型到多人共享决策与票据上下文，greenfield 与既有 codebase 都行 |
| **Customizable without forking** | `_bmad/custom/` + `bmad-customize` 覆盖 agent 行为、常驻规则、工作流与模板，升级不丢 |
| **No lock-in** | 开放 Agent Skills 格式，可与任意第三方 skill 共存；Toolsmith 还能优化 / 评估它们 |
| **Truly open, not a funnel** | 100% 免费 MIT，无付费工作流、无付费技能包 |
| **More than software delivery** | BMad Method 只是生态里的一个模块 |

v6.12 README 的 6 条（Right-sized process / New or existing code / Durable context / Specialized perspectives / Guided collaboration / One delivery path）仍然成立，但已不是 v7 的主叙事。

## 安装

v7（Node.js 22+ + npm + Git + uv；uv 是 `bmad setup` 与 Python 脚本的**必需**项，Python 3.11+）：

```bash
npx bmad-method                      # 交互式：一次选好模块与 coding 工具
npx bmad-method install -m method -t claude-code -y   # headless / CI
npx skills add bmad-code-org/BMAD-METHOD/skills/core-tools --skill '*'
npx skills add bmad-code-org/BMAD-METHOD/skills/method --skill '*'
```

也可以走原生插件市场（只需 uv，不需要 Node.js）：`/plugin marketplace add bmad-code-org/bmad-plugins` 后装 `bmad-core-tools@bmad`、`bmad-method@bmad`；Codex 用 `codex plugin marketplace add bmad-code-org/bmad-plugins`。

v6.12（Node.js 20.12+ / Python 3.10+ / uv）：`npx bmad-method@6 install`。

## 模块生态（v7）

| Module | 用途 |
|---|---|
| **Core Tools**（必装） | `bmad` agent + 共享工具（`bmad-facilitate`、`bmad-shard-pro`、`bmad-ingest`、`bmad-deep-recon`、`bmad-party-mode`、`bmad-walkthrough`） |
| **BMad Method**（软件交付必装） | 交付 agent 与 build 工作流 |
| **[Toolsmith](https://docs.bmad-method.org/toolsmith/toolsmith/)** | Smithy `bmad-toolsmith` + `bmad-eval`：造 / 转换 / 评审 / 打包 / 评估 skill、agent、模块；**取代 BMad Builder** |
| **[Founder](https://docs.bmad-method.org/founder/founder/)** | Nadia：17 类商业文档 + runway / cap table 计算 + 投资人 Pitch Room |
| **[Creative](https://docs.bmad-method.org/creative/creative/)** | Clio：演讲 / 文章 / 剧本 / 故事 / 视觉 deck；**取代 Creative Intelligence Suite** |
| **[Test Architect (TEA)](https://bmad-code-org.github.io/bmad-method-test-architecture-enterprise/)** | Murat：风险驱动测试策略、框架搭建、自动化、发布闸门 |
| **[BMad Loop](https://github.com/bmad-code-org/bmad-loop)** | 确定性 loop 编排器 + TUI，驱动无人值守 epic 构建 / 评审 / 验证 / 提交（`uv tool install "bmad-loop[tui] @ git+https://github.com/bmad-code-org/bmad-loop.git"`） |
| **[Game Dev Studio (GDS)](https://game-dev-studio-docs.bmad-method.org/)** | 游戏设计文档与规划；**目前仍是 v6.12**，v7 未发布 |

组织与社区模块由 Toolsmith 支撑，用同一套 `npx skills add` 布局从任意 Git 仓库发布。

## Web bundles（v6 时代能力）

v6 把 BMad 工作流打包为 **Google Gemini Gems** 和 **ChatGPT Custom GPTs**（`bmadcode.com/web-bundles/`），可在 web 订阅里做 planning 再把 artifacts 带进 coding 工具。**v7 README 已不再提及 Web bundles**，本段按 v6 记录保留。

## 与 vault 已有知识的关系

| vault 已有 | 在 BMad 框架的位置 |
|---|---|
| [[concepts/ai-agent]] | BMad 是"多 agent 协作"的商业化产品 |
| [[concepts/agent-operating-system]] | BMad 命名 agent = AOS 的具名 persona 落地 |
| [[concepts/claude-code-three-modes]] | BMad Party Mode 的 4 modes 直接借鉴 subagent/agent team 模式 |
| [[concepts/claude-code-agent-teams]] | BMad `agent-team` 模式 = Claude Code Agent Teams 的应用 |
| [[concepts/agent-team-mailbox-protocol]] | BMad Party Mode `subagent` / `agent-team` 都用 Mailbox 通信 |
| [[concepts/ai-tool-specialization]] | 命名 agent 各守一阶段 = "工具栈专业化分工"（v6 是 5 个；v7 是 `bmad` + Sofia + Amelia + Mary / John / Sally / Winston） |
| [[concepts/deterministic-agent-memory]] | **v6** 的 `sprint_planning.py` 把 epic 解析 / status 合并做"deterministic fact layer"；v7 该技能已被 Sofia 取代 |
| [[entities/claude-mem]] | **v6** 的 memlog（`_bmad/scripts/memlog.py`）是 v6.9+ 标准 working-memory 原语；**v7 已移除**，改为各技能本地日志 |
| [[entities/openlore]] | 同 vault "hot path 0 LLM + 失败显式分桶"哲学——v6 `sprint_planning.py` 的失败语义 |

## Open Questions

- ~~BMad v7 全面转 `uv run` 的迁移路径~~ → **已落地**：v7 的 `bmad setup` 与脚本直接要求 uv（Python 3.11+），不再有"过渡期 shim"问题。
- "bmad-loop unattended"的安全边界 → v7 给出部分答案：`bmad-build-auto` 由 spec-frontmatter 状态机驱动、评审深度可配、构建只到 `built`、只有人或编排器写 `done`；BMad Loop 本身是确定性编排器 + TUI。**自动合并 / 自动批准**的策略仍需实测。
- "Web bundles"对 vault 工作流（macOS Claude Code 终端）的桥接价值 → v7 已不再提及该能力，先确认它是否还在维护。
- v6 口径的兄弟页（[[entities/bmad-named-agent]]、[[concepts/bmad-delivery-loop]]、[[entities/bmad-party-mode]]、[[skills/bmad-install-and-setup]]、[[references/bmad-method-github-readme]]）尚未按 v7 刷新，属后续批次。

## Related
- [[synthesis/concepts-ai-tool-specialization × entities-bmad-method]] — synthesis

- [[references/bmad-method-github-readme]] — 完整 README + 文件索引
- [[concepts/bmad-delivery-loop]] — Clarify→Plan→Build→Learn 闭环
- [[concepts/bmad-named-agent-architecture]] — 三腿凳模型
- [[entities/bmad-named-agent]] — 5 个具名 agent
- [[entities/bmad-party-mode]] — 多 agent 房间
- [[skills/bmad-install-and-setup]] — 安装流程
- <!-- broken link: this synthesis page does not exist -->（未来可生成） — 通用 AI agent 框架 × 具体落地产品
- [[synthesis/concepts-deterministic-agent-memory × entities-bmad-method|确定性 Agent 记忆 × BMad 方法论]] — synthesis
