---
title: T3 Code 的外部 agent MCP 桥
category: concepts
tags: [t3-code, mcp, ai-agents]
sources:
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/outside-agents.md"
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md"
created: 2026-11-23T09:41:41Z
updated: 2026-11-23T09:41:41Z
summary: >-
  T3 环境本身暴露一个 MCP server，外部 Claude Code / Codex / ChatGPT 可按「只读 → 受监督 → 完全访问」
  接入；但一批线程内工具（subagent、secret、浏览器、devices）对外部调用不可用。
provenance:
  extracted: 0.86
  inferred: 0.11
  ambiguous: 0.03
base_confidence: 0.86
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: supporting
---

# T3 Code 的外部 agent MCP 桥

## 方向反转

通常的理解是「T3 驱动别的 agent」；MCP 桥提供反向通道：**别的 agent 驱动 T3**。T3 环境在「环境地址 + `/mcp`」暴露一个远程 MCP server，Claude Code、Codex、ChatGPT 等可接入。

```sh
claude mcp add --transport http t3 <url> && claude mcp login t3
codex mcp add t3 --url <url> && codex mcp login t3
```

## 三层能力

1. **只读**（默认）：看项目、thread、provider、模型
2. **受监督**：启动 / 发消息 / 停止任意项目的 thread，但新建 thread 不能超过所选权限模式
3. **完全访问**：同上且更宽

## 为什么有些工具不可用

文档给出一条边界：**依赖「用户在场」或「本机资源」的工具只在线程内可用**——subagent、secret 请求、渲染 HTML、浏览器预览、devices、worktree handoff。外部 agent 是「另一个进程」，没有 T3 的 UI 会话上下文，这些能力无处落地。

推论：MCP 桥适合**编排与读取**（排线程、发消息、看结果），不适合把 T3 当成无头执行器。^[inferred]

## 地址选择

| 调用方 | 可用地址 |
|---|---|
| 托管 agent（ChatGPT、云 bot） | 只能 T3 Connect 地址 |
| 本地 agent | `localhost` / T3 Connect / HTTPS |
| 纯 HTTP 地址 | 能找到环境，但**登录无法完成** |

## 授权生命周期

- 首次登录出示 agent 名与回调地址；用 T3 Connect 账号或一次性配对码批准
- 访问 **30 天**；在 Settings → Sharing & access 撤销
- ChatGPT 云应用经 web app 批准，不用配对码

## 与 host 脚本的关系

T3 机器上的 `t3 thread start/send/show/list` 提供同样能力且无需登录 —— 本地自动化优先用 CLI，跨机/跨产品才用 MCP。

## 关联

- [[sources/t3-code-docs-outside-agents]]
- [[concepts/t3-code-remote-access-modes]]
- [[entities/t3-cli]]
- [[synthesis/Research: T3 Code]]
