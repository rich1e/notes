---
title: T3 Connect
category: entities
tags: [t3-code, ai-agents, security]
sources:
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md"
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/faq.md"
created: 2026-11-23T09:41:41Z
updated: 2026-11-23T09:41:41Z
summary: >-
  T3 Code 的云中转访问服务：用账号把本机环境发布到任意网络，免端口转发；免费 3 台机器，
  流量经 Cloudflare 但 relay 不代理会话内容。
provenance:
  extracted: 0.87
  inferred: 0.1
  ambiguous: 0.03
base_confidence: 0.87
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: supporting
---

# T3 Connect

## 是什么

T3 Code 的可选云服务：把本机（或服务器）上的 T3 环境发布出去，让任意网络里的桌面、浏览器、手机可达，不需要路由器端口转发，也不需要 Tailscale。

## 容量

| 账号 | 机器数 |
|---|---|
| 免费 | 3 |
| T3 Chat Pro | 10 |
| T3 Chat Premier | 100 |

T3 Code 本身免费；这里的付费点是 T3 Chat 订阅。

## 网络模型

- 出站隧道，经 Cloudflare
- FAQ 明确：relay **不代理**你的 HTTP / WebSocket 会话 —— 它解决可达性，内容仍在 agent 与你的客户端之间 ^[extracted]
- 托管 agent（ChatGPT 云应用、云端 bot）**只能**用 Connect 地址，因为 Tailscale 地址出不了 tailnet

## 开启与管理

```sh
t3 connect            # = t3 up --connect
t3 connect status     # 检查其他设备能否到达
t3 connect publish    # 推送 agent 活动（通知 / Live Activities）
t3 connect unlink     # 停用但保留授权
t3 connect logout     # 停用并清除 CLI 授权
```

也可在 **Settings → Sharing & access** 管理授权设备与撤销。

## 风险与注意

- 它把「本机可达」变成「账号可达」：账号被盗等于 host 暴露
- 撤销在两端都要做：本环境 unlink + Connect 控制台里注销设备
- 掉线有分步排查文档（`t3-connect-troubleshooting.md`）
- 配对码/链接等同密码，别外泄

## 关联

- [[concepts/t3-code-remote-access-modes]]
- [[entities/t3-cli]]
- [[sources/t3-code-docs-remote-access]]
- [[synthesis/Research: T3 Code]]
