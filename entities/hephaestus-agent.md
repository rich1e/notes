---
title: "Hephaestus Agent"
category: entities
tags:
  - omo
  - agent-orchestration
  - gpt-5.6-sol
  - openai
  - entity
sources:
  - "https://github.com/code-yeongyu/oh-my-openagent"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/packages/omo-opencode/src/agents/hephaestus/model-support.ts"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/packages/omo-opencode/src/agents/hephaestus/AGENTS.md"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/packages/model-core/src/agent-model-requirements.ts"
created: "2026-08-05T07:30:00Z"
updated: 2026-12-23T06:43:40Z
summary: "omo OpenCode edition 的自主 deep worker（primary）：给目标不给 recipe。默认链 gpt-6-sol(medium) → gpt-5.6-sol(medium)，providers 为 openai / chatgpt-subscription / github-copilot / opencode（Vercel 已移除）；只接受 GPT-5.3 Codex / 5.4 / 5.5 / 5.6 / GPT-6 全系。"
provenance:
  extracted: 0.93
  inferred: 0.05
  ambiguous: 0.02
base_confidence: 0.80
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "refreshed against upstream dev source (hephaestus/model-support.ts, hephaestus/AGENTS.md, agent-model-requirements.ts) on 2026-12-23"
tier: supporting
relationships:
  - target: "[[entities/sisyphus-agent]]"
    type: related_to
  - target: "[[entities/oh-my-openagent]]"
    type: related_to
  - target: "[[concepts/omo-agent-category-routing]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-code-yeongyu-oh-my-openagent.md|github-code-yeongyu-oh-my-openagent]]"
---

# Hephaestus Agent

> omo **OpenCode edition（Ultimate）的自主 deep worker**——Hephaestus（希腊神话锻造之神）。**给目标不给 recipe**：自主探索 codebase、研究 patterns、端到端执行。mode = `primary`，温度不设。**OmO Native 里的对应物是 `deep` category**（`gpt-6.3-astra` medium）。

## 命名

**Hephaestus**——希腊神话中的锻造之神，为诸神打造武器与装备。2026-08 的 "The Legitimate Craftsman" 与「Anthropic blocked OpenCode because of us. That's why Hephaestus is called 'The Legitimate Craftsman.' The irony is intentional.」**已不在 2026-12 的 README / docs 中**，只剩 2026-08 快照孤证。

## 模型链（`agent-model-requirements.ts`）

| # | 模型 | variant | providers |
|---|---|---|---|
| 1 | `gpt-6-sol` | medium | openai / chatgpt-subscription / github-copilot / opencode |
| 2 | `gpt-5.6-sol` | medium | openai / chatgpt-subscription / github-copilot / opencode |

`requiresProvider: ["openai", "chatgpt-subscription", "github-copilot", "opencode"]` + `requiresAnyModel: true`。

> **Vercel 已从 provider 列表移除**。2026-08 README 的「through OpenAI, GitHub Copilot, Vercel, or OpenCode」不再成立。

## 支持模型判定（`hephaestus/model-support.ts`）

`isHephaestusSupportedModel()` 先剥掉 provider 前缀与 hosted-vendor 前缀，再匹配：

| 正则 | 覆盖 |
|---|---|
| `^gpt-5[.-]3-codex(?:$\|[.-])` | GPT-5.3 Codex |
| `^gpt-5[.-]4` / `^gpt-5[.-]5` / `^gpt-5[.-]6` | GPT-5.4 / 5.5 / 5.6 |
| `^gpt-6(?:$\|[.-])` | **GPT-6 全系**（Sol / Sol Fast / Astra / Luna / GPT-6.1 / 6.2 / 6.3） |

不支持时抛 `UnsupportedHephaestusModelError`。**注意上游文案滞后**：错误文案只写「GPT-5.3 Codex, GPT-5.4, GPT-5.5, and GPT-5.6」，没提 GPT-6，但谓词接受 `gpt-6*`。

## Prompt 机制

- 模型正文**只来自 Senpi**（`../native-model-prompt.ts` → `@code-yeongyu/senpi/prompt-presets`）；`gpt.ts` 只保留 OpenCode deep-worker role 与 context，**没有本地 Native model-core 副本**。
- **Standalone presets `gpt-6.2` / `gpt-6.3`**（`isStandaloneHephaestusPreset`）：这两个 preset 本身就是完整的 deep-work prompt，**不再追加 role**（#14186）。role 仍在 frame context 里，所以 per-request 换模型时：换成这两个 preset 会丢 role，换回其他受支持模型会恢复 role。
- 「refusal-is-final」规则由 frame 统一声明一次：model core 自己声明时用 core 的，否则紧跟 core 之后。
- role 的 delegation table **允许 `explore` 和 `oracle`，不允许 planning agents**。

## 注册期三次模型校验

Hephaestus 在三处检查模型是否受支持：**resolution 之后、category 之后、override 之后**。显式 Hephaestus override 会跳过 connected-provider 检查，但**不跳过 model 检查**。per-request 传入不支持的模型时，**保留上一份 prompt 不变**，这样允许的运行时 override 不会让这一轮失败。

## 相关 hooks / 资产

| 项 | 作用 |
|---|---|
| `no-hephaestus-non-gpt` | Hephaestus 不许跑非 GPT 模型 |
| `hephaestus-agents-md-injector` | 给 Hephaestus 注入 AGENTS.md |
| `packages/omo-codex/.../bundled-rules/hephaestus/` | Codex edition 的 bundled rules：`gpt-5.5.md` / `gpt-5.6.md` / `gpt-6.md` |

## 角色

**autonomous deep worker**——不是需要 hand-holding 的 subagent，是给目标就跑完的 worker：

1. **接收目标**（goal, not recipe）
2. **自主探索** codebase
3. **研究 patterns**
4. **端到端执行**——不间断

## 与 Sisyphus 的关系

Sisyphus / main agent 委派 → Hephaestus 干。详见 [[entities/sisyphus-agent]]。

| | Sisyphus | Hephaestus |
|---|---|---|
| 角色 | Orchestrator | Deep Worker |
| 模型链首 | `claude-opus-5-6`（max） | `gpt-6-sol`（medium） |
| 工作 | 规划 + 委派 + 持续推进 | 自主探索 + 端到端执行 |
| 模型来源 | UI 选中模型（除非配置） | 自己的 fallback chain |

## 与 vault 已有概念的关系

| vault 已有 | 在 Hephaestus 中的体现 |
|---|---|
| [[entities/openlore]] | "端到端执行"哲学与 OpenLore "确定性 fact layer" 互补 |
| [[concepts/deterministic-agent-memory]] | Hephaestus 的工作记忆需求 |
| [[concepts/ai-tool-specialization]] | Hephaestus 是"深度 worker"专精 |
| [[concepts/agent-team-cost-overhead]] | GPT-6 Sol / GPT-5.6 Sol 的成本/性能权衡 |

## Open Questions

- ~~4 个 provider 的性能差异~~ → 上游不给 benchmark；且 provider 列表已从 4 家变 4 家但**换了成员**（Vercel → chatgpt-subscription）ambiguous
- ~~"medium effort" 在 OpenCode 中的具体定义~~ → 已解决：`reasoning` 在 build 时降级成 OpenCode 的 `variant`，`medium` 就是 `variant: "medium"`
- ~~Hephaestus 失败时的 fallback 链~~ → 已解决：链只有两档（`gpt-6-sol` → `gpt-5.6-sol`），不会降级到 Sonnet / Haiku；不支持的模型直接抛 `UnsupportedHephaestusModelError`

## Related

- [[entities/oh-my-openagent]] — 框架本体
- [[entities/sisyphus-agent]] — Orchestrator
- [[concepts/omo-discipline-agents]] — 10 个 builtin agent 全表
- [[concepts/omo-agent-category-routing]] — Native 的 `deep` category
