---
title: T3 Code 的权限模式：四档与「默认全权限」的取舍
category: concepts
tags: [t3-code, security, ai-agents]
sources:
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/permission-modes.md"
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/faq.md"
created: 2026-11-23T09:41:41Z
updated: 2026-11-23T09:41:41Z
summary: >-
  Supervised / Auto-accept edits / Auto / Full access 四档权限只作用于单条 thread，初始默认是 Full access；
  各 provider 支持不全时会降级，管理员可用 policy 收紧。
provenance:
  extracted: 0.88
  inferred: 0.09
  ambiguous: 0.03
base_confidence: 0.88
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: supporting
---

# T3 Code 的权限模式

## 四档语义

| 模式 | 文件编辑 | 命令执行 | 谁在审查 |
|---|---|---|---|
| Supervised | 每次问 | 每次问 | 人 |
| Auto-accept edits | 放行 | 可能问 | 人（少量） |
| Auto | 放行 | 常规放行、边界问 | provider 的自动审查 |
| Full access | 放行 | 放行 | 无 |

## 三个容易踩的点

1. **只作用于当前 thread**，不是全局开关。
2. **新 thread 的初始默认是 Full access**。默认在 Settings → Threads → New threads → Permissions；项目可覆盖。
3. **改权限要重新配对**（远程场景）——重连不会改 scope。

## provider 能力不等价

不是所有 provider 都能实现四档：

- Grok 没有 auto-accept edits → 退化 Supervised
- OpenCode 没有自动审查 → Auto 退化成逐次询问
- Muse Code / Kiro 只有两档
- Claude 即使 Full access，被自身设置禁止 bypass 时仍会问
- Codex 在 Full access 下不问危险命令，但被禁的网络访问仍问

**推论**：跨 provider 的「同样模式」体验并不一致，用 Auto 前应先确认该 provider 支持。^[inferred]

## 与 Plan 的关系

文档明确没有 plan mode。计划是 `interactionMode` 的事，权限只管「执行时问不问」。

## 安全建议

- 默认应改成 Supervised，尤其是跑陌生仓库或多仓项目时
- `terminal:operate` scope 等于把 server 账号能访问的文件都交出去（见 [[concepts/t3-code-remote-access-modes]]）
- 管理员用 `t3 policy` 限制可选模式（见 [[entities/t3-cli]]）

## 关联

- [[sources/t3-code-docs-permission-modes]]
- [[concepts/t3-code-remote-access-modes]]
- [[sources/t3-code-docs-faq]]
- [[synthesis/Research: T3 Code]]
