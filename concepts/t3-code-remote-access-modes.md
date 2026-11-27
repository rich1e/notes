---
title: T3 Code 的四种远程访问模式
category: concepts
tags: [t3-code, ai-agents, security]
sources:
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md"
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/faq.md"
created: 2026-11-23T09:41:41Z
updated: 2026-11-23T09:41:41Z
summary: >-
  T3 Connect、LAN、Tailscale、SSH 转发四选一：暴露面与信任模型各不同，配对码是唯一门锁，
  scope 决定 token 能做什么，改权限必须重新配对。
provenance:
  extracted: 0.88
  inferred: 0.09
  ambiguous: 0.03
base_confidence: 0.88
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: supporting
---

# T3 Code 的四种远程访问模式

## 一句话对比

| 模式 | 信任边界 | 适合 |
|---|---|---|
| **T3 Connect** | T3 账号 + Cloudflare 隧道 | 想在任意网络/手机上用，不折腾网络 |
| **LAN** | 仅配对码 | 同一 Wi-Fi 下的第二台设备 |
| **Tailscale** | tailnet + HTTPS 证书 | 已有 tailnet 的团队/个人 |
| **SSH 转发** | SSH 本身 | 远程 Linux / Apple Silicon Mac |

## 共同前提

host 常开且可达；一台设备每次配对生成**一次性链接**，授权后长期有效（30 天闲置需重配）。

## T3 Connect 的真实边界

- 免费 3 台机器，Pro 10，Premier 100
- 流量经 Cloudflare，但 FAQ 说 relay **不代理** HTTP/WebSocket 会话 —— 即只做可达性，不做内容中转 ^[extracted]
- 托管客户端（ChatGPT 云应用等）必须用它，因为 Tailscale 地址出不了 tailnet

## scope 是第二道锁

配对码决定「能不能进」，`--scope` 决定「进来能做什么」：

- `filesystem:read/write` 控制文件
- `terminal:operate` ≈ server 账号的任意文件访问
- `relay:configure` 是 T3 Connect 换链路的必要条件
- **改 scope 必须重新配对**；重连不继承新权限

## headless 场景

CLI 打印 URL + 短码，OAuth 不必回连本机端口；设备审批走 `t3 auth connect-device list/approve/revoke`，10 分钟过期。这让「云服务器跑 agent、本地只做客户端」成为可行路径。

## 风险提示

- 配对链接等同密码，不能进截图/日志
- LAN 模式「仅配对码保护」，同网段的人可扫端口 —— 不建议在不可信网络长期开 ^[inferred]
- scope 给宽了（尤其 terminal:operate）等于把整台机器交给客户端

## 关联

- [[sources/t3-code-docs-remote-access]]
- [[concepts/t3-code-permission-modes]]
- [[entities/t3-connect]]
- [[sources/t3-code-docs-outside-agents]]
- [[synthesis/Research: T3 Code]]
