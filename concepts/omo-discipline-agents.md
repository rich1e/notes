---
title: "omo Agents（OpenCode 10 builtin + Native curated trio）"
category: concepts
tags:
  - omo
  - agent-orchestration
  - parallel
  - concept
sources:
  - "https://github.com/code-yeongyu/oh-my-openagent"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/packages/omo-opencode/src/config/schema/agent-names.ts"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/packages/model-core/src/agent-model-requirements.ts"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/guide/agent-model-matching.md"
created: "2026-08-05T07:30:00Z"
updated: 2026-12-23T06:43:40Z
provenance:
  extracted: 0.93
  inferred: 0.05
  ambiguous: 0.02
base_confidence: 0.80
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "refreshed against upstream dev source + docs (agent-names.ts / agent-model-requirements.ts / agent-model-matching.md) on 2026-12-23"
tier: supporting
relationships:
  - target: "[[entities/sisyphus-agent]]"
    type: related_to
  - target: "[[entities/hephaestus-agent]]"
    type: related_to
  - target: "[[entities/oh-my-openagent]]"
    type: related_to
summary: "omo 的 agent 编制：OpenCode edition（Ultimate）注册 10 个 builtin agent（4 primary + 6 subagent，Librarian 已删）；OmO Native 不用 agent registry，改用 main agent + 3 curated read-only agents + 3 ulw-loop reviewers + 6 category，每条链各自带 provider 优先序。"
snapshots:
  - "[[_raw/_archived/github-code-yeongyu-oh-my-openagent.md|github-code-yeongyu-oh-my-openagent]]"
---

# omo Agents（OpenCode 10 builtin + Native curated trio）

> 2026-08 的「5 disciplines：Sisyphus 协调 Hephaestus / Oracle / Librarian / Explore + Prometheus」口径已作废。**`Librarian` 已删除**（#17345，改用 `explore`；Native 忽略旧 `agents.librarian` override，Codex installer 删除未修改的 bundled Librarian 文件）。当前 OpenCode edition（Ultimate）注册 **10 个 builtin agent**；OmO Native（senpi）不用这套 registry，改用 **main agent + 3 curated read-only agents + 3 ulw-loop reviewers + 6 category**。

## OpenCode edition：10 个 builtin agent

来源：`packages/omo-opencode/src/config/schema/agent-names.ts`（`BuiltinAgentNameSchema`）、`packages/model-core/src/agent-model-requirements.ts`（默认链）、`packages/omo-opencode/src/agents/AGENTS.md`（mode / 权限）。

| Agent | mode | 角色（上游 description） | 默认链首 | 工具限制 |
|---|---|---|---|---|
| `sisyphus` | primary | 主 orchestrator：规划、委派、并行推进 | `claude-opus-5-6`（max） | 温度不设，用模型默认 |
| `hephaestus` | primary | autonomous deep worker | `gpt-6-sol`（medium） | 只接受 GPT-5.3 Codex / 5.4 / 5.5 / 5.6 / GPT-6 全系 |
| `prometheus` | primary | planning consultant，sticky plan mode | `claude-fable-5-2`（xhigh） | 只能写 `.omo/` 下的 `.md`（`prometheus-md-only` hook），`bash` 被拒 |
| `atlas` | primary | Master Orchestrator：conductor，不自己写代码，靠 `task()` 跑完 work plan 并过 Final Verification Wave | `claude-sonnet-5` | — |
| `oracle` | subagent | 只读顾问，高 IQ 推理：硬 bug 调试 + 高难度架构设计 | `gpt-5.6-sol`（xhigh） | 不能 write / edit / apply patch |
| `explore` | subagent | 只读检索：本地代码 + 官方文档 + GitHub | `kimi-for-coding-highspeed`（off） | 只读 allowlist |
| `multimodal-looker` | subagent | 媒体解读（PDF / 图片 / 图），要的是分析结果而非字面内容 | `gpt-5.6-sol`（low） | 只能 `read` |
| `metis` | subagent | pre-planning consultant：挖隐藏意图、歧义、AI 失败点 | `claude-fable-5-2`（max） | 不能 write / edit / apply patch |
| `momus` | subagent | work plan 评审：清晰性 / 可验证性 / 完整性 | `gpt-6.3-astra`（xhigh） | 不能 write / edit / apply patch |
| `sisyphus-junior` | subagent | junior worker | `claude-sonnet-5` | 不能调 `task`，可调 `call_omo_agent` |

**顺序**：默认 `sisyphus → hephaestus → prometheus → atlas`，其余按字母序；`agent_order` 可覆盖，未知 / 重复名被忽略并弹 config toast。

**模型解析**：UI 选中的模型 → agent 自己的 fallback chain → system default。`reasoning` 在 build 时降级成 OpenCode 的 `variant`，并覆盖已废弃的 `variant` / `reasoningEffort`。

### 完整 fallback chain

| Agent | 链（按序） |
|---|---|
| `sisyphus` | `claude-opus-5-6`(max) → `claude-opus-5-5`(max) → `kimi-k3.1-pro` → `kimi-k3` → `gpt-5.6-sol`(medium) → `glm-5.2` → `big-pickle` |
| `hephaestus` | `gpt-6-sol`(medium) → `gpt-5.6-sol`(medium) |
| `prometheus` | `claude-fable-5-2`(xhigh) → `claude-fable-5-1`(xhigh) → `claude-opus-5-6`(max) → `claude-opus-5-5`(max) → `kimi-k3.1-pro`(max) → `kimi-k3`(max) |
| `atlas` | `claude-sonnet-5` → `kimi-k3.1-pro` → `gpt-5.6-sol`(medium) → `minimax-m3` → `MiniMax-M3` → `minimax-m2.7` |
| `oracle` | `gpt-5.6-sol`(xhigh) → `gpt-5.6-sol`(high, Copilot) → `gemini-4-argon`(high) → `gemini-3.1-pro`(high) → `claude-opus-5-6`(max) → `claude-opus-5-5`(max) → `glm-5.2` |
| `explore` | `kimi-for-coding-highspeed`(off) → `gpt-6-luna-fast`(low) → `claude-haiku-5-5`(medium) → `deepseek-flash`(max) → `qwen3.7-plus` → `minimax-m2.7` |
| `multimodal-looker` | `gpt-5.6-sol`(low) → `kimi-k3.1-pro` → `glm-4.6v` → `gpt-6-luna` |
| `metis` | `claude-fable-5-2`(max) → `claude-fable-5-1`(max) → `claude-opus-5-6`(max) → `claude-opus-5-5`(max) → `kimi-k3.1-pro`(max) → `kimi-k3`(max) |
| `momus` | `gpt-6.3-astra`(xhigh) → `gpt-6.3-astra`(high) → `claude-opus-5-6`(max) → `claude-opus-5-5`(max) → `gemini-4-argon`(high) → `gemini-3.1-pro`(high) → `glm-5.2` |
| `sisyphus-junior` | `claude-sonnet-5` → `kimi-k3.1-pro` → `gpt-5.6-sol`(medium) → `minimax-m3` → `MiniMax-M3` → `minimax-m2.7` → `big-pickle` |

## OmO Native：不用 agent registry

| 角色 | 谁 | 链 |
|---|---|---|
| main agent | session model（`model_profile` 4 lane / pin / `/model`） | 无自己的链；mid-session 失败走 senpi retry chain |
| curated read-only | `explore` / `plan-consultant` / `plan-reviewer` | 各自硬编码链（`senpi-task/src/agents/builtin/fallback-chains.ts`） |
| ulw-loop reviewers | `omo-native-code-reviewer` / `omo-native-gate-reviewer` / `omo-native-qa-executor` | 无手写链，按 category 顺序解析（`unspecified-high` / `deep`+`unspecified-high` / `deep`+`unspecified-low`） |
| category worker | `architect` / `visual-engineering` / `deep` / `quick` / `unspecified-low` / `unspecified-high` | `senpi-task/src/category/fallback-chains.ts` |

`plan-consultant` 与 `plan-reviewer` 是 **plan-gated**：只有显式请求 ulw-plan 工作流、本 session 触碰过 `.omo/plans/*.md`、且 `/ulw-execute` 还没跑时才可 spawn。裸 `ulw` 永远拿不到它们，改为在 notepad 里自评。`plan-reviewer` 是 one-shot，`task_send` 永远被拒。旧拼写 `omo-senpi-*` 仍能解析。

对应关系：Native 的 `plan-consultant` / `plan-reviewer` ≈ OpenCode 的 `metis` / `momus`；`oracle` 的对应物是 `task(category: "architect")`——上游明说「架构咨询不是 agent，是 category」。

## 工作流（当前口径）

```
User: ulw / ultrawork + (optional task)
   ↓
main agent（session model）：理解任务
   ↓
task(category=...)              → category worker（fresh session，category 的模型 + skills）
task(subagent_type="explore")   → 只读检索
   ↓
main agent：收结果 + 证据，持续推进
   ↓
todo-continuation-enforcer / goal / ulw-execute 5 道 gate：done?
```

## "Aggressive Parallel Execution"

> "The main agent is your session. It runs on your session model … plans the work, fans out delegation, and drives tasks to completion with aggressive parallel execution. It doesn't stop halfway."（`docs/guide/overview.md`）

主语变了：2026-08 这句挂在 Sisyphus 身上，2026-12 挂在 **main agent** 身上（Native 里 main agent 就是 session，不是某个具名 agent）。

与 [[concepts/agent-team-mailbox-protocol]] 的 mailbox IPC 仍对应——多 worker 并行时不能两 agent 改同一文件，所以 Team Mode 用 per-member worktree + file-locked task claim。

## 模型选择哲学

> "Every agent is tuned to its model's specific strengths. No manual model juggling."（2026-08 README）

现在的机制是**每 agent / 每 category 一条 provider 优先链**，取你已连接 provider 能服务的第一个 rung：「Provider selection is agent-specific. There is no single global provider priority」（`docs/guide/installation.md`）。

## "Discipline" 这个词

"Discipline agent" 强调**纪律性**——不会中途放弃。2026-12 上游文档已不再用 "discipline agents" 这个词，改说 builtin agent roster / curated agents / categories；本页保留旧文件名只为兼容既有 wikilink。

## 与 vault 已有概念的关系

| vault 已有 | 在 omo agents 中的体现 |
|---|---|
| [[entities/bmad-named-agent]] | "named agent" 哲学在 omo 的 10 个 builtin agent 上落地 |
| [[entities/claude-code-agent-teams-feature]] | main agent 协调 specialists = Claude Code Team lead |
| [[concepts/agent-team-cost-overhead]] | 每个 worker 独立 session + 独立模型链 = 成本按 category 分档 |
| [[concepts/ai-tool-specialization]] | 每 agent tuned to its model's strengths = 工具专业化 |
| [[concepts/claude-code-three-modes]] | 四个 primary agent = 可 Tab 切换的"模式" |
| [[skills/claude-code-token-optimization]] | Skill-Embedded MCPs 让 worker 不重复加载 MCP context |

## Open Questions

- `hyperplan` SKILL.md 仍写旧配置路径 `~/.config/opencode/oh-my-opencode.jsonc`，且 category 模型表过期（`deep` = `gpt-5.6-sol` medium、`unspecified-low` = `gpt-5.6-luna` xhigh）ambiguous
- `hephaestus/model-support.ts` 的错误文案只说「GPT-5.3 Codex, GPT-5.4, GPT-5.5, and GPT-5.6」，但谓词同时接受 `gpt-6*`——上游文案滞后于代码 ambiguous

## Related

- [[entities/oh-my-openagent]] — 框架本体
- [[entities/sisyphus-agent]] — 主 orchestrator
- [[entities/hephaestus-agent]] — Deep Worker
- [[concepts/omo-ultrawork-mode]] — 触发机制
- [[concepts/omo-team-mode]] — Team Mode 是并行升级版
- [[concepts/omo-agent-category-routing]] — Native 的 category 路由
