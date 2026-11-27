---
title: T3 Code 官方文档 — 远程访问
category: sources
tags: [t3-code, ai-agents, security]
sources:
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md"
source_url: "https://raw.githubusercontent.com/pingdotgg/t3code/main/docs/user/remote-access.md"
created: 2026-11-23T09:41:41Z
updated: 2026-11-23T09:41:41Z
summary: >-
  四种远程访问模式（T3 Connect / LAN / Tailscale / SSH 转发）的暴露面与前提、配对与 scope 规则、
  headless 服务器做法；核心约束是 host 必须常开可连。
provenance:
  extracted: 0.92
  inferred: 0.05
  ambiguous: 0.03
base_confidence: 0.92
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: supporting
---

# T3 Code 官方文档 — 远程访问

## URL

https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md

## 总前提

**host 机器必须保持运行且可达。** 所有模式都建立在这条上。

## 引导命令

- `t3 up`：询问「其他设备怎么连」，配好后把 T3 Code 装成后台服务
- `t3 connect` = `t3 up --connect`
- `t3 up --lan` 选局域网；未指定的路由保持原设置
- `t3 status` / `t3 status --json` 查看当前选择

无终端时：登录会打印 URL + 短码，在别处批准；重启会中断进行中的 agent turn。

## 四种模式

| 模式 | 暴露什么 | 需要什么 |
|---|---|---|
| **T3 Connect** | 经云端可达，无需路由器端口转发 | 账号；Settings → Sharing & access 开启。每账号最多 3 台（Pro 10 / Premier 100） |
| **LAN / 私有网络** | 局域网与 tailnet 可连 | 仅配对码保护；`t3 up --lan` 或 `t3 serve --lan`，再 `t3 pair` |
| **Tailscale HTTPS** | `https://machine.tailnet.ts.net/` | 同一 tailnet、开启 MagicDNS 与 HTTPS 证书、Linux 需 operator 权限 |
| **桌面托管 SSH** | 通过 SSH 端口转发连远程 server | Linux 或 Apple Silicon Mac host，curl/wget/tar/sha256sum，provider CLI 在登录 shell 的 PATH 中 |

## 配对

- 每台设备生成一个**一次性链接**；设备授权后长期有效，30 天闲置需重新配对
- 地址必须是对方可达的；`127.0.0.1` 只在同机可用
- 桌面端：扫二维码或 `t3code://pair` 链接
- **配对凭据等同密码**：不要放进截图、日志、issue

## Headless 服务器

- CLI 打印浏览器链接 + 短码，server 自己继续跑，不用转发 OAuth 回调端口
- 设备审批：host 上 `t3 auth connect-device list`，再 `approve <code>` / `revoke <code>`；请求 10 分钟过期
- 会话清理：`t3 auth session list` / `revoke <id>`

## 权限 scope

`--scope` 替换默认 scope 集合。要点：

- `filesystem:read` / `filesystem:write` 控制文件访问
- `terminal:operate` 等于间接访问 server 账号能触达的任何文件
- T3 Connect 客户端需要 `relay:configure` 才能建立/替换链路
- 改权限要**重新配对**，单纯重连不改变权限

## 关联

- [[concepts/t3-code-remote-access-modes]]
- [[entities/t3-connect]]
- [[sources/t3-code-docs-permission-modes]]
- [[synthesis/Research: T3 Code]]
