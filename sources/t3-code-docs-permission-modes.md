---
title: T3 Code 官方文档 — 权限模式
category: sources
tags: [t3-code, ai-agents, security]
sources:
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/permission-modes.md"
source_url: "https://raw.githubusercontent.com/pingdotgg/t3code/main/docs/user/permission-modes.md"
created: 2026-11-23T09:41:41Z
updated: 2026-11-23T09:41:41Z
summary: >-
  四种权限模式（Supervised / Auto-accept edits / Auto / Full access）的作用域、设置入口、
  初始默认是 Full access，以及各 provider 无法完整支持时的降级行为。
provenance:
  extracted: 0.92
  inferred: 0.05
  ambiguous: 0.03
base_confidence: 0.92
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: supporting
---

# T3 Code 官方文档 — 权限模式

## URL

https://github.com/pingdotgg/t3code/blob/main/docs/user/permission-modes.md

## 作用域

模式**只作用于当前 thread**。选择方式：

- 在消息输入框（composer）里选
- 默认模式 thread 中，打开模型选择器 → 底部 **Permissions**，或 `mod+shift+a`
- 新 thread 的默认值：**Settings → Threads → New threads → Permissions**；项目可覆盖环境默认值

**初始默认是 Full access** —— 新 thread 用默认值，而不是你刚才看的 thread 的模式。这是使用前必须知道的一点。

## 四种模式

| 模式 | 允许什么 |
|---|---|
| **Supervised**（= approval-required） | 命令与文件编辑都要你批准；部分只读操作可能直接放行 |
| **Auto-accept edits** | 文件编辑不问；其他操作仍可能要批准 |
| **Auto** | 依赖 provider 的自动审查放行常规操作，其余再问你 |
| **Full access** | 命令与编辑都不弹批准 |

## 不是 Plan mode

文档没有 plan mode。计划能力通过 `interactionMode`（如前所述的工具参数）另行表达，不在权限模式里。

## Provider 差异

- **Grok**：无 auto-accept edits，退化为 Supervised，提供「本会话允许全部编辑」
- **Antigravity**：登录态包含时才可用 Auto，否则 Supervised
- **OpenCode**：无自动审查，Auto 退化为逐次询问
- **Muse Code / Kiro**：只有 Supervised 与 Full access；Kiro 在 Supervised 下还要求复核文件变更
- **Claude**：即使 Full access，若其自身设置禁止 bypass 仍可能询问
- **Codex**：Full access 下危险命令不再问，但被禁止的网络访问仍会问

## 与管理策略的关系

管理员可用 managed policy 限制可选模式集合（见 [[entities/t3-cli]] 的 `t3 policy`）。

## 关联

- [[concepts/t3-code-permission-modes]]
- [[sources/t3-code-docs-install]]
- [[sources/t3-code-docs-faq]]
- [[synthesis/Research: T3 Code]]
