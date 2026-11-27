---
title: T3 Code 官方文档 — FAQ
category: sources
tags: [t3-code, ai-agents, security]
sources:
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/faq.md"
source_url: "https://raw.githubusercontent.com/pingdotgg/t3code/main/docs/user/faq.md"
created: 2026-11-23T09:41:41Z
updated: 2026-11-23T09:41:41Z
summary: >-
  官方 FAQ：T3 Code 是 agent 外壳而非模型来源、与终端跑 agent 的差异、数据与遥测边界、
  账号与定价、以及 5 条已知限制。
provenance:
  extracted: 0.9
  inferred: 0.07
  ambiguous: 0.03
base_confidence: 0.9
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: supporting
---

# T3 Code 官方文档 — FAQ

## URL

https://github.com/pingdotgg/t3code/blob/main/docs/user/faq.md

## 它是什么

**套在已有 coding agent 之上的界面**。没有 Claude Code / Codex 等 harness 就完全不能用。也支持 Cursor、Grok Build、OpenCode、Antigravity、Kiro 等。Windows / Mac / Linux（含 WSL）。

## 主卖点

- 用已有订阅，换 agent 体验基本一致
- 远程使用是重点：`t3 up` 后可从别处（含 iOS/Android）控制
- MIT 开源，可 fork

## 与「终端里直接跑 agent」的差异

内置远程方案（T3 Connect + LAN 配对 + Tailscale）、专用手机 app、worktree 管理与自动清理、移动端/桌面/网页听写、各 provider 有限的账号管理、用量限额池化等 UI 能力。

## 安全与数据

- 代码与 prompt 去**模型 provider**，不去 T3 服务器
- T3 Connect 经 Cloudflare 隧道；但 relay **不代理** HTTP / WebSocket 会话
- 遥测只收 provider、模型、token 数，不收 prompt 或文件内容；`T3CODE_TELEMETRY_ENABLED=false` 关闭
- 官方称在 app 内用订阅符合各家条款，但提醒多账号有风险

## 账号与费用

- 自带 provider 订阅或 API key（含 OpenRouter）；Claude Code 订阅可用
- T3 Connect 免费 3 台机器；T3 Chat Pro → 10 台，Premier → 100 台
- T3 Code 免费，T3 Chat 可选付费

## 已知限制

1. 必须有一台装了 harness、已登录、且在 server `PATH` 里的机器
2. **Intel Mac 没有 `t3` 二进制** → 只能桌面 app 或源码构建
3. **不支持本地模型**
4. 刻意不做多账号管理；该场景留给自建代理，且有封号风险
5. T3 Connect 可能掉线（有分步排查）；worktree 不清理会吃大量磁盘

## 关联

- [[sources/t3-code-official-site]]
- [[sources/t3-code-docs-permission-modes]]
- [[entities/t3-code]]
- [[synthesis/Research: T3 Code]]
