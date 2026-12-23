---

title: "Oh My OpenAgent (omo)"
category: entities
tags:
  - omo
  - agent-orchestration
  - multi-model
  - opencode
  - entity
sources:
  - "https://github.com/code-yeongyu/oh-my-openagent"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/reference/features.md"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/guide/agent-model-matching.md"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/guide/installation.md"
created: "2026-08-05T07:30:00Z"
updated: 2026-12-23T06:43:40Z
summary: "oh-my-openagent（code-yeongyu, SUL-1.0, dev 5.1.184 / release v5.1.183）是多模型 agent 编排 harness，三个 edition：Ultimate（OpenCode 插件，10 builtin agents / 58 hook slots / 4 内置 MCP / Team Mode）、Light（Codex CLI 插件，11 组件）、OmO Native（独立 omo 命令，senpi 引擎 + 6 category + 3 curated agents）。"
provenance:
  extracted: 0.94
  inferred: 0.04
  ambiguous: 0.02
base_confidence: 0.82
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "refreshed against upstream dev docs + source (package 5.1.184, release v5.1.183) on 2026-12-23"
tier: supporting
relationships:
  - target: "[[entities/sisyphus-agent]]"
    type: related_to
  - target: "[[entities/hephaestus-agent]]"
    type: related_to
  - target: "[[concepts/omo-ultrawork-mode]]"
    type: related_to
  - target: "[[concepts/omo-team-mode]]"
    type: related_to
  - target: "[[concepts/omo-editions-ultimate-vs-light]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-code-yeongyu-oh-my-openagent.md|github-code-yeongyu-oh-my-openagent]]"
---
# Oh My OpenAgent (omo)

> [code-yeongyu / oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) 是**多模型 agent 编排 harness**——SUL-1.0 许可。dev 分支 package 版本 **5.1.184**，最新 release **v5.1.183**（2026-12-22）。**三个 edition**：Ultimate（OpenCode 插件）/ Light（Codex CLI 插件）/ **OmO Native**（独立 `omo` 命令，内置 senpi 引擎——senpi 是 [pi](https://github.com/badlogic/pi-mono) 的 fork）。

## 一句话定位

> "Oh My OpenAgent is a multi-model agent orchestration harness. … Not locked to Claude. Not locked to OpenAI. Not locked to anyone. Just better results, cheaper models, real orchestration."（`docs/guide/overview.md`）

## 安装（3 条路径）

| 想要 | 命令 |
|---|---|
| **OmO Native**（独立，不需先装 host） | `curl -fsSL https://get.omo.dev/install.sh \| bash`（Windows：`irm https://get.omo.dev/install.ps1 \| iex`） |
| **Ultimate**（OpenCode） | `bunx oh-my-openagent install`（TUI 引导） |
| **Light**（Codex CLI） | `npx lazycodex-ai install` |
| 两个插件都装 | `bunx oh-my-openagent install --platform=both` |

Native 也走包管理器：`bun add -g --trust omo-ai`（或 `npm i -g omo-ai`），装到 `~/.local/bin/omo`。**不要装 npm 上的 `omo`**——那是另一位作者的无关包。

**强烈建议让 LLM agent 帮你装 Ultimate**——涉及订阅检测、per-agent / per-category 模型选择、provider 鉴权、配置迁移，人装易错。给 agent：

```
Install and configure oh-my-openagent by following the instructions here:
https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/refs/heads/dev/docs/guide/installation.md
```

## 20 项 Highlights

| # | 特性 | 版本 | 做什么 |
|---|---|---|---|
| 🤖 | **Agents** | Ultimate / Native | Ultimate：10 个 builtin agent（4 primary + 6 subagent）。Native：main agent + 3 curated read-only agents（`explore` / `plan-consultant` / `plan-reviewer`）+ 3 ulw-loop reviewers + 6 category |
| 🧩 | **Codex CLI Light Edition** | Light | 11 个 portable 组件 + 4 个 plugin-scoped MCP + 共享 `ast-grep` skill；无 OpenCode agent registry、无 `team_*` 工具族，但有 Codex-native agent roles 与 script-and-skill 驱动的 `teammode` 组件 |
| 👥 | **Team Mode**（experimental, OFF by default） | Ultimate | 当前 session 即 lead，最多 8 members（同时在飞 4，2026-12 默认）+ 12 个 `team_*` 工具 + 可选 tmux pane 与 per-member git worktree。`hyperplan` = 5 人对抗 team；`security-research` = 3 hunters + 2 PoC engineers |
| ⚡ | **`ultrawork` / `ulw`** | Both + Native | 一个词。Native 5 个 keyword：`ulw`/`ultrawork`、`ulw loop`、`ulw plan`、`ulw research`、`mass ulw`（别名 `mulw` / `ulw mass` / `meth`） |
| 🚪 | **IntentGate** | Ultimate | `keyword-detector` hook；OpenCode edition 识别 `ultrawork`/`ulw`、`team`、`hyperplan`、`hyperplan-ultrawork` |
| 🔗 | **Hash-Anchored Edit Tool** | Ultimate | `LINE#ID`，**只在 `hashline_edit: true` 时注册（默认 false）**；ID 字母表 `ZPMQVRWSNKTXJBYH`；改动前校验内容哈希，拒绝 stale hash 编辑 |
| 🛠️ | **LSP 集成** | Both | 9 个 `lsp_*` 别名由内置 `lsp` MCP 提供（不在 tool registry 里）：status / diagnostics / prepare_rename / rename / format / goto_definition / find_references / symbols / install_decision |
| 🔎 | **AST-Grep** | Both | 现在是 `ast-grep` **skill**（不再是原生 tool）：`sg` helper + `mcp__ast_grep_search` / `_rewrite` / `_scan`，**25 种语言** |
| 🧠 | **Background Agents** | Ultimate | `task(run_in_background: true)` + `background_output` / `background_cancel`；`call_omo_agent` 是 `explore` 的窄兼容路径 |
| 📚 | **Built-in MCPs** | Ultimate | **4 个**：`websearch`（Exa AI）/ `context7` / `grep_app` / `lsp`（本地 stdio）。运行时注入，`opencode mcp list` 看不到，要用 `bunx oh-my-openagent doctor --verbose` |
| 🔁 | **Goal / `/goal`** | Ultimate | session 级持久目标。**`/ulw-loop` slash command 已移除**，持续目标改由 `/goal` 承担（`omo-agent-toolkit ulw-loop` CLI 子命令保留为 Codex LazyCodex 的 passthrough） |
| ✅ | **Todo Enforcer** | Ultimate | `todo-continuation-enforcer` hook：agent idle 就拽回工作 |
| 💬 | **Comment Checker** | Both | `@code-yeongyu/comment-checker` 拦 AI slop 注释；`// @allow` 单行绕过、`// comment-checker-disable-file` 文件级绕过 |
| 📐 | **Rules Injection** | Both | `rules-injector`（`.claude/rules/`，支持 glob + alwaysApply）+ `directory-agents-injector` / `directory-readme-injector` |
| 🎯 | **`/ulw-plan` → `/ulw-execute`** | Both + Native | 面试式规划落 `.omo/plans/<slug>.md`，同 session 执行：boulder state + 每 checkbox 5 道 gate + `.omo/ulw-execute/ledger.jsonl` |
| 🖥️ | **Tmux 集成** | Ultimate | background agent / Team Mode member 各占一个 pane（`opencode attach`）；也兼容 cmux（`CMUX_SOCKET_PATH`） |
| 🔌 | **Claude Code 兼容** | Ultimate | `claude-code-hooks` hook + `.mcp.json` loader（`${VAR}` 展开）+ Claude Code plugin loader |
| 🧬 | **Skill-Embedded MCPs** | Ultimate | `SKILL.md` frontmatter 声明，按 `sessionID:skillName:serverName` 隔离，支持 OAuth 2.1 |
| 📋 | **Prometheus Planner** | Ultimate | primary agent，interview 式战略规划；只能写 `.omo/` 下的 `.md`（`prometheus-md-only` hook），`bash` 被拒 |
| 🔍 | **`init-deep`** | Ultimate | 是 **skill 不是 command**；生成层级 `AGENTS.md`，支持 `--create-new` / `--max-depth=N` |

## 规模（`docs/reference/features.md` Architecture Snapshot）

| 项 | 数 |
|---|---|
| feature modules（`src/features/`） | 23 |
| tool registry | **12–38 个**（config-gated）；9 个 LSP 别名走 `lsp` MCP，不进 registry |
| hook slots | **58**（Session 23 + Tool Guard 18 + Transform 8 + Continuation 7 + Skill 2）；默认约 50–51，最大 **62**（含 4 个 Team Mode 直接 event handler） |
| MCP 层 | 3 层：内置（3 remote + 1 本地 stdio `lsp`）/ `.mcp.json` loader / skill-embedded |
| config pipeline | 6 阶段：provider → plugin-components → agents → tools → MCPs → commands |
| OpenClaw | Discord / Telegram / HTTP / shell 双向集成 + reply listener daemon |

> `docs/guide/installation.md` 仍把 Ultimate 写成「54+ lifecycle hooks」——与 features.md 的 58 slots 口径不一致，两处都是上游原文。^[ambiguous]

## 核心哲学

> "We used to call this 'Claude Code on steroids.' That was wrong. This isn't about making Claude Code better. It's about breaking free from the idea that one model, one provider, one way of working is enough."（`docs/guide/overview.md`）

omo 不绑定任何单一模型：session model 做编排，category / curated agent 各自带 fallback chain。**agent 性能是唯一指标**（ROADMAP：「If a structure is harder for a human to understand but makes the agent's job easier, we keep it.」）。

## 模型路由（6 个 category）

| Category | 用途 | 默认链首 |
|---|---|---|
| `architect` | 大局系统设计 + 跨源广域调试；需要改动时也实施（可要求只给建议） | `claude-fable-5-2`（xhigh） |
| `visual-engineering` | 前端 / UI/UX / CSS / 动画 / 设计系统 | `claude-fable-5-2`（max） |
| `deep` | 一个目标 + 一个交付物，机制要先追清再改 | `gpt-6.3-astra`（medium） |
| `quick` | 单文件改动 / typo / boilerplate | `gpt-6-luna-fast`（low） |
| `unspecified-low` | 归不进别处，低 effort | `claude-sonnet-5-5`（medium） |
| `unspecified-high` | 归不进别处，高 effort | `claude-opus-5-6`（medium） |

agent 说它需要什么类型的工作，harness 自动选对模型。`deep` 需要 `gpt-6.3-astra` 或 `gpt-6.2-astra` 才会上架，`architect` 需要 `claude-fable-5-2` 或 `claude-fable-5-1`；自己写 `categories.<name>` 可绕过两道 gate。

**Legacy 映射**：`artistry`→`visual-engineering`、`git`→`quick`、`writing`→`unspecified-low`、**`ultrabrain`→`deep`**（#17350）。旧页「`ultrabrain` 路由到 GPT-5.6 Sol xhigh，fallback 也是 GPT-5.6 Sol xhigh」是抄错——`ultrabrain` 现在就是 `deep` 的别名。

## 主 agent 模型档位（4 条 lane）

`model_profile` 一个 key 选 lane：`daily-normal`（默认）/ `daily-heavy` / `geeky-normal` / `geeky-heavy`。**`capable` / `deep-work` / `simple-work` 已退休且无别名**（`builtin-profiles.ts`），配置里留着只会拿到 unknown-profile 提示。

编排 prompt 的调优阶梯（按偏好序）：Claude Opus 5.6 → Claude Fable 5.1 → Kimi K3 → GPT-6.2 Astra → GPT-6.1 Sol → GPT-6 Sol → GLM 5.3。阶梯外的模型「不是受支持的主 agent」，官方明确说不接受这类 bug 报告。

## 订阅（2026-12 口径）

上游 `installation.md` 现在只问订阅、不列价格：Claude Pro/Max、ChatGPT Plus、Gemini、GitHub Copilot、OpenCode Zen、Z.ai Coding Plan、OpenCode Go、Kimi for Coding、Bailian Coding Plan、MiniMax CN / Global、Vercel AI Gateway。唯一带价格的是 **OpenCode Go $10/月**（GLM 5.2 / Kimi K3 / K2.7 / MiniMax M2.7 / M3）。`/login` 覆盖 Claude、ChatGPT、Kimi、GLM 订阅。

> 旧页「ChatGPT $20 + Kimi Code $19 + GLM $10 = $49/月 vs Claude Code $200/月」是 2026-08 README 口径，上游现已不列这些价格——保留为历史记录，不再当现行事实。

## Telemetry（匿名）

伪匿名使用数据发往 PostHog（美国）。命令行与 OmO Desktop 各自**先问再发**；OpenCode 插件与 Codex adapter 不问，默认发每日一次 activity event。identity = `sha256("omo:device:v1\0" + OS machine id)`，只发单向哈希，不建个人 profile。

```bash
# 全局关掉（所有 omo 产品）
omo telemetry off          # 或 ~/.omo/omo.jsonc 里 {"telemetry": {"enabled": false}}
DO_NOT_TRACK=1
OMO_DISABLE_TELEMETRY=1
OMO_DISABLE_POSTHOG=1
OMO_SEND_ANONYMOUS_TELEMETRY=0

# adapter 专用
OMO_SENPI_DISABLE_POSTHOG=1
OMO_SENPI_SEND_ANONYMOUS_TELEMETRY=0
OMO_CODEX_DISABLE_POSTHOG=1
OMO_CODEX_SEND_ANONYMOUS_TELEMETRY=0
```

迁移注意（#14920）：`*_SEND_ANONYMOUS_TELEMETRY` 以前把 `yes` 当 opt-out，现在 `yes` 是保持开启；`0` / `false` / `no` 才是关闭。

## 与 vault 已有概念的关系

| vault 已有 | 在 omo 中的体现 |
|---|---|
| [[entities/claude-code-agent-teams-feature]] | Team Mode 直接借鉴 + 扩展（12 `team_*` tools + `hyperplan` + `security-research`） |
| [[entities/bmad-method]] | omo 的 named agent 与 BMad "named agent" 同源哲学 |
| [[concepts/agent-team-display-modes]] | Team Mode 用 tmux pane 可视化（与 Claude Code `teammateMode: tmux` 同思路） |
| [[concepts/agent-team-mailbox-protocol]] | Team Mode 确实用 mailbox JSON：`~/.omo/runtime/{runId}/inboxes/{member}/{uuid}.json` 原子单消息文件 + `.delivering-{uuid}.json` 投递预留 + `processed/` 已 ack |
| [[concepts/agent-team-cost-overhead]] | Team Mode 11 字段上限（2026-12 默认：8 members、4 in flight、32KB 每消息、10000 消息每 run、120 分钟、500 turns）是 token 节流的具体措施 |
| [[concepts/ai-tool-specialization]] | 6 category routing = 按工作类型选模型的最成熟实现 |
| [[concepts/agent-team-race-condition-task-claim]] | Team Mode 共享 task list 用 file-locked claims（`tasks/claims/` + `.highwatermark`） |
| [[skills/claude-code-token-optimization]] | Skill-Embedded MCPs = MCP schema 不进主 context 的实现 |

## 已作废的 2026-08 口径

以下说法在 2026-12 上游已不成立，本页据此改写：

- 「11 个 discipline agents」→ OpenCode edition 是 **10 个 builtin agent**；`Librarian` 已删除（#17345，改用 `explore`）
- 「54+ hooks」→ 58 slots（默认约 50–51，最大 62）
- 「5 内置 MCP」→ **4 个**（`websearch` / `context7` / `grep_app` / `lsp`）
- 「4 个 category，含 `ultrabrain`」→ **6 个 category**，`ultrabrain` 已并入 `deep`
- 「17 项 Highlights」→ 表格实际 20 行，本页按 20 项重写
- 「Anthropic blocked OpenCode because of us」→ 2026-12 的 README / docs 已无此句，只剩 2026-08 快照孤证

## Open Questions

- `docs/guide/overview.md` 与 `docs/guide/agent-model-matching.md` 口径不一致：overview 仍在写 `model_profile: "capable"` 与「Recommended profile」，而 `builtin-profiles.ts` 已把 `capable` / `deep-work` / `simple-work` 标为 retired 且无别名 ambiguous
- `hyperplan` SKILL.md 仍写旧配置路径 `~/.config/opencode/oh-my-opencode.jsonc` 与过期 category 模型表（`deep` = `gpt-5.6-sol` medium）ambiguous
- 「Anthropic blocked OpenCode」的具体故事背景——2026-08 thdxr 推文是孤证，上游现已不提 ambiguous

## Related
- [[synthesis/concepts-ai-tool-specialization × entities-oh-my-openagent]] — synthesis

- [[entities/sisyphus-agent]] / [[entities/hephaestus-agent]] — 核心 agents
- [[concepts/omo-ultrawork-mode]] — 单 keyword 触发
- [[concepts/omo-team-mode]] — 多 agent team
- [[concepts/omo-hashline-edits]] — 防 stale-line error 的编辑工具
- [[concepts/omo-agent-category-routing]] — category → model 自动选择
- [[concepts/omo-skill-embedded-mcps]] — skill 自带 MCP
- [[concepts/omo-intent-gate]] — 行动前分析意图
- [[concepts/omo-editions-ultimate-vs-light]] — 三 edition 对比
- [[skills/omo-install-and-setup]] — 安装流程
- [[references/omo-github-readme]] — README 索引
- [[references/omo-team-mode-config-schema]] — 11 字段 team_mode 配置
- [[_raw/_archived/github-code-yeongyu-oh-my-openagent.md|github-code-yeongyu-oh-my-openagent]] — 2026-08 gitingest 快照（`.md.gz` 为完整正文，stub `.md` 为索引）
- [[synthesis/concepts-agent-team-cost-overhead × entities-oh-my-openagent|Agent Team 成本 × omo 编排器]] — synthesis
- [[synthesis/entities-claude-code-agent-teams-feature × entities-oh-my-openagent|Agent Teams × Oh My OpenAgent]] — synthesis(协调基座 vs 策略层)
