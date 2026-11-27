---
title: T3 Code 官方文档 — 外部 agent 通过 MCP 接入
category: sources
tags: [t3-code, mcp, ai-agents]
sources:
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/outside-agents.md"
source_url: "https://raw.githubusercontent.com/pingdotgg/t3code/main/docs/user/outside-agents.md"
created: 2026-11-23T09:41:41Z
updated: 2026-11-23T09:41:41Z
summary: >-
  T3 Code 自身暴露一个远程 MCP server（环境地址 + /mcp），Claude Code / Codex / ChatGPT 等外部 agent
  可按能力分级接入：只读、受监督或完全访问，并受 thread 级权限约束。
provenance:
  extracted: 0.9
  inferred: 0.07
  ambiguous: 0.03
base_confidence: 0.9
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: supporting
---

# T3 Code 官方文档 — 外部 agent 通过 MCP 接入

## URL

https://github.com/pingdotgg/t3code/blob/main/docs/user/outside-agents.md

## 要点

外部 agent（Claude Code、Codex 等）通过 T3 环境的 **MCP server** 接入。登录一次，之后由你控制它能做什么。

## 能力分级

- **只读**（未提供配对码时批准的默认）：看项目、thread、provider、模型
- **Supervised → Full access**：可启动、发消息、停止任意项目的 thread；但它启动的 thread 不能超过所选模式的权限
- 一些工具**只能在线程内使用**，外部调用会报错：subagent、secret 请求、渲染 HTML、浏览器预览、devices、worktree handoff
- 交接工作用 `t3_thread_launch` + `t3_thread_wait` / `t3_thread_read`
- 默认用调用方自身 project/thread 的工具，外部调用需显式传 `projectId` / `threadId`
- 跨项目看 thread：`t3_thread_list` 加 `allProjects: true`，或 `t3_thread_search`

## MCP 事件

支持 MCP Events 的 bot 可订阅 thread / workflow 事件（轮询、流或 webhook）。webhook 只发往公网 HTTPS 地址，且至少每小时续期一次。

## 获取 URL

- **Settings → Environments → Copy MCP URL**，形如「环境地址 + `/mcp`」
- 托管 agent（ChatGPT、云端 bot）必须用 **T3 Connect** 地址（处处可达）；Tailscale 地址只在本 tailnet 内有效
- 本地 agent 可用 `localhost`、T3 Connect 或 HTTPS 地址。**登录只在 HTTPS 或 localhost 下能完成**，纯 HTTP 地址能找到环境但登不进去

## 审批

- 首次登录打开一个页面，写明 agent 名称与回调地址
- 用 T3 Connect 账号或配对码批准；配对码一次性、5 分钟过期、只在旧环境有效
- ChatGPT 云应用通过 T3 Code web app 批准，无需配对码
- 访问有效期 30 天；在 **Settings → Sharing & access** 撤销

## 配置命令

```sh
# Claude Code
claude mcp add --transport http t3 <url>
claude mcp login t3            # headless 加 --no-browser

# Codex
codex mcp add t3 --url <url>
codex mcp login t3

# ChatGPT：添加自定义 MCP app，填 T3 Connect URL + OAuth（无需 client id/secret）
```

不支持 OAuth 的 agent 无法接入。

## Host 脚本

在跑环境的机器上，`t3 thread start/send/show/list` 提供同样能力且**无需登录**。

## 关联

- [[concepts/t3-code-outside-agent-mcp-bridge]]
- [[entities/t3-cli]]
- [[sources/t3-code-docs-remote-access]]
- [[synthesis/Research: T3 Code]]
