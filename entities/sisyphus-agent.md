---
title: "Sisyphus Agent"
category: entities
tags:
  - omo
  - opus-5
  - kimi-k3
  - glm-5
  - entity
sources:
  - "https://github.com/code-yeongyu/oh-my-openagent"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/packages/model-core/src/agent-model-requirements.ts"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/packages/omo-opencode/src/agents/AGENTS.md"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/reference/opencode-config.md"
created: "2026-08-05T07:30:00Z"
updated: 2026-12-23T06:43:40Z
summary: "omo OpenCode edition 的主 orchestrator agent（primary）：规划、委派 specialists、激进并行执行。默认链 claude-opus-5-6(max) → claude-opus-5-5(max) → kimi-k3.1-pro → kimi-k3 → gpt-5.6-sol(medium) → glm-5.2 → big-pickle；prompt 每次请求按实际模型整体重建。"
provenance:
  extracted: 0.93
  inferred: 0.05
  ambiguous: 0.02
base_confidence: 0.80
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "refreshed against upstream dev source + docs (agent-model-requirements.ts / agents AGENTS.md / opencode-config.md) on 2026-12-23"
tier: supporting
relationships:
  - target: "[[entities/oh-my-openagent]]"
    type: related_to
  - target: "[[entities/hephaestus-agent]]"
    type: related_to
  - target: "[[concepts/omo-discipline-agents]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-code-yeongyu-oh-my-openagent.md|github-code-yeongyu-oh-my-openagent]]"
---

# Sisyphus Agent

> omo **OpenCode edition（Ultimate）的主 orchestrator agent**——Sisyphus 推石上山，"doesn't stop halfway"。规划、委派 specialists、激进并行执行直到任务完成。mode = `primary`；温度不设（用所选模型的默认值）。**OmO Native 里没有 Sisyphus**，对应物是「main agent = 你的 session model」。

## 命名

**Sisyphus 推石上山**——希腊神话中永远推石上山的国王。比喻：任务永远不半途停下。

2026-12 上游把这句话挂到了 main agent 身上：

> "The main agent is your session. It runs on your session model … plans the work, fans out delegation, and drives tasks to completion with aggressive parallel execution. It doesn't stop halfway. It doesn't get distracted. It finishes."（`docs/guide/overview.md`）

> 2026-08 README 的原句「Sisyphus (`claude-opus-5` / `kimi-k3` / `glm-5`) is your main orchestrator … Claude Opus 5 and Kimi K3 are the recommended defaults.」已不在上游文档中——保留为历史口径。

## 角色

**主协调者**——不是 worker，是 leader：

1. **理解任务** —— 用户说 `ultrawork` / `ulw` 或具体目标
2. **拆任务 + 委派** —— 通过 `task` 工具派给 category worker / subagent
3. **并行执行** —— `run_in_background: true` 是默认姿态
4. **持续推进** —— 不停直到 gate / 审计说 done

## 模型链（`agent-model-requirements.ts`）

| # | 模型 | variant | providers |
|---|---|---|---|
| 1 | `claude-opus-5-6` | max | anthropic / github-copilot / opencode |
| 2 | `claude-opus-5-5` | max | anthropic / github-copilot / opencode |
| 3 | `kimi-k3.1-pro` | — | opencode-go / kimi-for-coding / moonshotai / moonshotai-cn |
| 4 | `kimi-k3` | — | opencode / bailian-coding-plan / firmware / ollama-cloud / aihubmix |
| 5 | `gpt-5.6-sol` | medium | openai / chatgpt-subscription / github-copilot / opencode |
| 6 | `glm-5.2` | — | zai-coding-plan / opencode / bailian-coding-plan |
| 7 | `big-pickle` | — | opencode |

`requiresAnyModel: true`。**Sisyphus 取 UI 选中的模型**（除非用户显式配置了 `agents.sisyphus.model`）；只有 Hephaestus 与 subagent 才从自己的链解析。

Quick Start 示例（`docs/reference/opencode-config.md`）：

```jsonc
{
  "[opencode]": {
    "agents": {
      "sisyphus": {
        "model": "kimi-for-coding/kimi-k3",
        "ultrawork": { "model": "anthropic/claude-opus-5-6", "reasoning": "max" }
      }
    }
  }
}
```

## Prompt 机制

- Sisyphus 有 **model-specific role**，所以**整个 prompt 每次请求都重建**（`plugin/system-transform.ts` + `sisyphus-runtime-prompt-reconciler.ts`）；其他 agent 只重建 frame，role 保留。
- prompt = framed Native core（来自 `@code-yeongyu/senpi/prompt-presets`）+ OpenCode role；`per-agent-prompt-parity.test.ts` 会比对渲染结果与 Native 是否一致。
- 相关文件：`sisyphus/default.ts`（role）、`sisyphus-agent-factory.ts`、`sisyphus-agent-config.ts`、`config/schema/sisyphus.ts`。

## 相关 hooks

| Hook | 作用 |
|---|---|
| `no-sisyphus-gpt` | Sisyphus 不许跑 GPT（含 `unregistered-hephaestus` 测试） |
| `sisyphus-junior-notepad` | sisyphus-junior 的 notepad 写入守卫 |
| `sisyphus-runtime-prompt-reconciler` | 按实际选中的模型重建 Sisyphus prompt |
| `runtime-fallback` + `model-fallback` | 运行时失败（429 / 500 / 502 / 503 / 504、provider key 配错、provider retry signal）时切备用模型，并把待用链应用到下一条 `chat.message` |

## 与 Hephaestus 的关系

| 角色 | Sisyphus | Hephaestus |
|---|---|---|
| 身份 | Orchestrator / Lead | Autonomous Deep Worker |
| 模型链首 | `claude-opus-5-6`（max） | `gpt-6-sol`（medium） |
| 工作模式 | 调度 + 规划 | 自主探索 + 端到端执行 |
| 触发 | 用户说 `ultrawork` / `ulw` | Sisyphus 或 main agent 委派 |
| 关键行为 | "drives tasks to completion" | "explores codebase, researches patterns, executes end-to-end" |

详见 [[entities/hephaestus-agent]]。

## 推石哲学与 vault 概念

2026-08 的「Anthropic blocked OpenCode because of us. That's why Hephaestus is called 'The Legitimate Craftsman.'」已不在 2026-12 的 README / docs 中——**只剩 2026-08 快照孤证**，本页不再当现行事实引用。

## 推荐订阅成本

2026-08 口径是「ChatGPT $20 + Kimi Code $19 + GLM $10 = $49/月 vs Claude Code $200/月」。**上游 2026-12 已不列这些价格**，`installation.md` 只问订阅（唯一带价的是 OpenCode Go $10/月）。原判断仍是 vault [[concepts/agent-team-cost-overhead]] 的可用案例，但价格数字属历史记录。

## 与 vault 已有概念的关系

| vault 已有 | 在 Sisyphus 中的体现 |
|---|---|
| [[entities/bmad-named-agent]] | Sisyphus = BMad "named agent" 哲学的 omo 实现（persona + 可换模型） |
| [[entities/claude-code-agent-teams-feature]] | Sisyphus 的协调 = Claude Code Team lead |
| [[concepts/agent-team-cost-overhead]] | 「Opus 5.6 vs Kimi K3.1 Pro + GPT-6 Sol」是成本对比的实战数据 |
| [[concepts/ai-tool-specialization]] | Sisyphus 知道每个 specialist 擅长什么，按需委派 |

## Open Questions

- ~~Sisyphus 是否会自动切换模型~~ → 已解决：`runtime-fallback` / `model-fallback` hook 在可重试错误时切备用模型；mid-session 失败走 harness 自己的 retry chain，不走 profile
- ~~「Hephaestus + Prometheus + Sisyphus 三角关系」的精确工作流~~ → 已解决：Prometheus 是 sticky plan mode 的 planning consultant（只写 `.omo/` 下 `.md`），执行由 `/ulw-execute` 在独立 worker session 里跑；Sisyphus / Atlas 是 primary orchestrator

## Related

- [[entities/oh-my-openagent]] — 框架本体
- [[entities/hephaestus-agent]] — 自主 deep worker
- [[concepts/omo-discipline-agents]] — 10 个 builtin agent 全表
- [[concepts/omo-ultrawork-mode]] — 触发机制
