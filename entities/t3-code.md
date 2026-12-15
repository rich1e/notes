---
title: T3 Code
category: entities
tags: [t3-code, ai-agents, open-source, cli]
sources:
  - "https://t3.codes"
  - "https://github.com/pingdotgg/t3code"
  - "https://yardlet.app/blog/what-agent-apps-add.html"
created: 2026-11-23T09:41:41Z
updated: 2026-12-02T09:14:35Z
summary: >-
  MIT 开源的 coding agent 控制平面：本机跑 Claude Code / Codex / OpenCode 等 agent，经一个 server
  用桌面、网页或手机统一控制；不自售 token，免费但依赖已有 agent 订阅。
provenance:
  extracted: 0.89
  inferred: 0.08
  ambiguous: 0.03
base_confidence: 0.87
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: core
---

# T3 Code

## 一句话

**把「在终端里跟一个 agent 对话」升级成「一个 server 管多种 agent、多端接入、带 worktree 与 PR 流程」的控制平面。** 它不提供模型，也不卖 token；模型能力来自你已登录的 agent CLI。

## 基本事实

| 项 | 值 |
|---|---|
| 许可 | MIT，可 fork / 自托管 |
| 维护方 | T3 Tools Inc. / pingdotgg |
| 仓库 | https://github.com/pingdotgg/t3code |
| 本机版本 | t3 v0.1.11（2026-11-23 实测） |
| 应用包 ID | `com.t3tools.t3code` |
| 费用 | 免费；T3 Connect 免费 3 台，Pro 10，Premier 100 |
| 平台 | macOS / Windows / Linux（含 WSL）、iOS、Android、Web |

## 支持的 agent

Claude Code、Codex、OpenCode、Cursor、Grok Build、Antigravity、Kiro、Pi、Muse Code、fx，以及任意 ACP 兼容 agent。至少一个已安装并登录。

## 它解决的问题

| 终端里多开 agent 的痛点 | T3 Code 的做法 |
|---|---|
| 每个终端一个会话，切来切去 | 一个 server，多端同视图 |
| 改坏工作区难回滚 | 每 thread 独立 worktree，可丢弃 |
| diff / commit / PR 手动拼 | 行内 diff + 一键 PR + stacked PR |
| 出门就断 | T3 Connect / LAN / Tailscale 远程 |
| 多 agent 结果难比较 | 同 thread 切模型，多 provider 并存 |

## 不做什么

- 不转售 token、不做配额
- 不支持本地模型
- 不管理多个 provider 账号（官方建议自建代理，但有封号风险）
- Intel Mac 无 `t3` 二进制

## 运行方式与对 agent 的侵入

2026-11-13 的外部评测（Yardlet 作者，基于 T3 Code 0.1.9 的代码）补充了 T3 Code 如何驱动 agent：

- **状态发现走 agent 自有协议**：Claude 用 Agent SDK 的事件，Codex 用 App Server 事件；对话由 T3 自己渲染，而不是展示 agent 的终端 UI。
- **按会话传参，不写 agent 配置**：SDK options 与 thread config 都只作用于当前会话，不修改 `~/.claude` 或 `~/.codex`。
- **会注入自己的提示文本**：Claude 会话会收到 runtime notes、PR 规则；正常使用下还会附加 T3 的 MCP server，于是再注入 delegation 规则。Codex 把同样内容作为每轮 context，ACP agent 的 prompt 则包在 `<t3_code_instructions>` 里。评测未找到关闭该注入的设置。
- **内存**：空载 532 MiB；同时跑 10 个任务时 867 MiB（2026-11-09/10 在 M1 Pro / 16 GB 上测得；agent CLI 用替身，不计入）。

## 与相邻产品的定位差异

- 相比纯 CLI：多了多端、worktree、PR、远程
- 相比云端 IDE：agent 跑在**你自己机器**上，代码与 prompt 只去模型 provider
- 相比 chat 前端（T3 Chat）：它是执行层，不是聊天界面

## 关联

- [[concepts/agent-app-state-discovery]] — 桌面应用获知 agent 状态的四种机制
- [[misc/web-yardlet-app-blog-what-agent-apps-add]] — 九款应用横向评测
- [[entities/t3-cli]]
- [[entities/t3-connect]]
- [[concepts/t3-code-project-thread-worktree-model]]
- [[concepts/t3-code-permission-modes]]
- [[synthesis/Research: T3 Code]]
