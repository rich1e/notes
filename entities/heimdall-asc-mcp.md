---
title: Heimdall（App Store Connect MCP）
category: entities
tags: [mcp, ios, ai-agents, entity, open-source]
aliases: [Heimdall, asc-mcp, app-store-connect-mcp]
sources:
  - "repo:github.com/erayendes/app-store-connect-mcp"
summary: >-
  Eray Endeş 的 MIT 开源 MCP server：把 App Store Connect 与 StoreKit 2 的 1040 个 API 操作切成 14 个按工作划分的 profile、共 790 个工具，本地签名、默认写前确认，并支持只读与 dry-run。
valid_from: 2026-11-26
provenance:
  extracted: 0.90
  inferred: 0.08
  ambiguous: 0.02
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
created: 2026-12-02T09:21:46Z
updated: 2026-12-02T09:21:46Z
relationships:
  - target: "[[concepts/mcp-tool-profile-scoping]]"
    type: implements
  - target: "[[references/app-store-connect-api-pitfalls]]"
    type: related_to
  - target: "[[concepts/mcp-multi-tool-installer]]"
    type: related_to
  - target: "[[skills/ios-app-store-publishing]]"
    type: related_to
---

# Heimdall（App Store Connect MCP）

Heimdall 是一个本地运行的 MCP server，让 AI 客户端（Claude Code、Codex、Cursor、VS Code、Windsurf、Antigravity、Xcode 27）直接操作 App Store Connect 与 App Store Server API（StoreKit 2）。它由 Eray Endeş 独立开发，MIT 许可，npm 包名 `@erayendes/asc-mcp`，通过 `npx` 运行，无需 clone 或 build。

- 仓库：<https://github.com/erayendes/app-store-connect-mcp>
- 版本：3.4.0（2026-11-26）
- 运行时：Node.js ≥ 20.19；macOS / Linux / Windows
- README 自述：发布约 4 个月，npm 下载 1 万+、GitHub 60+ stars、41 个 release（2026-12-02 读取时的仓库快照）^[ambiguous]

## 它解决的问题

App Store Connect 的官方 API 有 **1040 个操作**。把这些操作原样交给模型，仅工具定义就会挤爆多数上下文窗口；而很多日常问题（“这个订阅在每个国家多少钱？”）需要 app → group → subscription → price point 再逐国查询，一条链可能花掉百万 token。Heimdall 的做法是：

1. **按工作切分**：14 个 profile、51 个 sub-profile，每个 profile 是一个独立的小 MCP server。
2. **加一层跨领域的 ASC-Core**：找 app、搜工具、媒体上传/排列/删除，不重复塞进每个 profile。
3. **把常见链写成 52 个手写宏**：一次调用返回结果，而不是让模型自己走链。

## Profile 全景

| Profile | Server | 用途 | 工具数 | Sub-profiles |
|---|---|---|---:|---|
| `access` | ASC-Access | 团队、邀请、沙盒账号 | 17 | sandbox, user-invitations, user-management |
| `analytics` | ASC-Analytics | 销售、财务、分析报告 | 19 | — |
| `app-clips` | ASC-AppClips | App Clips | 34 | — |
| `background-assets` | ASC-BackgroundAssets | 后台资源包 | 13 | — |
| `distribution` | ASC-Distribution | 版本、构建、送审、发布 | 81 | app-encryption, app-review-information, builds, dma-distribution, phased-releases, publish, version |
| `game-center` | ASC-GameCenter | Game Center | 149 | achievements, activities, challenges, groups, leaderboards, matchmaking, setup |
| `general` | ASC-General | App 名称、分类、可用国家、年龄分级 | 49 | android-link, app-accessibility, app-availabilities, app-categories, app-information, app-tags, legal |
| `marketing` | ASC-Marketing | 商店页、评论、in-app events | 61 | app-events, custom-pp, customer-reviews, nominations, pp-optimization |
| `monetization` | ASC-Monetization | 订阅、IAP、价格、StoreKit 交易 | 190 | app-price, iap-offers, in-app-purchases, plan-promote, subscription, subscription-codes, subscription-offers, subscription-retention, subscription-win-back, transactions |
| `provisioning` | ASC-Provisioning | 证书、设备、描述文件 | 41 | bundle, certificates, devices, profiles, wallet |
| `testflight` | ASC-TestFlight | Beta 测试 | 82 | external-testing, feedbacks, groups, test-builds, testers |
| `webhooks` | ASC-Webhooks | 事件推送 | 9 | — |
| `xcode-cloud` | ASC-XcodeCloud | Xcode Cloud 构建 | 44 | repositories, workflows |
| `core` | ASC-Core | 找 app、搜工具、媒体工具 | 16 | — |

不带 profile 参数时启动 **ASC-Default**：`core + general + analytics` 合在一个进程，**强制只读**（即使 `ASC_READ_ONLY=false` 也不列出任何写工具）。未知或已退休的 profile 名只返回一个 `asc__profile_unknown` 提示，不会映射到新名字。

## 安全模型

| 层级 | 行为 |
|---|---|
| `--read-only` | 从工具列表移除所有写操作，模型看不到也调不到 |
| `--dry-run` | 不向 Apple 发送任何变更，返回“本会发送什么”与风险等级；读操作照常 |
| 默认确认 | 收入、删除、基础设施、访问四类写操作要求**输入 CONFIRM**；面向客户/测试者的变更要求 yes/no；其余交给 AI 客户端自身的审批 |
| 不可逆步骤 | 发布版本、结束预购、让 build 过期，即使 `--no-confirm` 也仍要确认；`release__submit` / `release__submit_items` 永远询问 |
| 客户端无法弹问 | macOS 上弹出独立系统对话框，AI 看不见也点不到；Return 不再批准，必须点击按钮（3.4.0 起） |

凭据边界是刻意设计的：`setup` 在 macOS 上把 `.p8` 存进 Keychain（其它平台只保存路径），JWT 在 server 内按请求签发、有效期约 20 分钟；密钥不进入 AI 对话，也不写进客户端配置。非敏感配置在 `~/.config/asc-mcp/config.json`，所有 profile 共享。

## 本地状态与限流

- `audit.jsonl`：每次真实写入或被拒绝的写入（时间、工具、确认方式、Apple 回答）；`asc audit` 在浏览器打开可筛选的写日志页。
- `failures.jsonl`：Apple 拒绝的调用及 `x-request-id`。
- `report-cache/`：已完成周期的销售/财务报告。
- 限流：Apple 每 key 每小时 3,600 次，另有未公开的每分钟约 300 次上限；每个 server 按两个窗口主动节流，而不是等 429。
- 响应整形：默认去掉 Apple 返回中的链接噪声，列表体积约缩小 85%；单次回答上限 10 万字符，超长列表截断并保留完整副本为 MCP resource。

## 安装与注册

- `npx -y @erayendes/asc-mcp setup`：浏览器或终端向导，选 profile → 给出最窄 key role → 收 `.p8` → 写入各 AI 客户端。
- `register <profiles>`：只改客户端 MCP 配置，不碰密钥；默认遍历所有找到的客户端（`--clients=claude,codex` 可限制）。
- ASC-Core 随每个 profile 自动添加；任一同客户端 Heimdall server 为只读时它也只读；无法确认与 profile 使用同一账号时不添加并说明原因。
- Xcode 27：通过 **Add Plug-in from URL** 安装，每个插件自带 ASC-Core 工具。

## 操作要点

- **优先用宏，而不是走链**：`pricing__get_subscription_price`、`pricing__equalize_price`、`release__submit`、`preflight__check_version`、`listing__diff_metadata`、`media__upload`、`analytics__get_report`、`testflight__feedback_digest`、`ci__diagnose_run` 等，把多步操作压成一次调用。
- **按名字找 app**：app 相关工具接受名称或 bundle ID，自动解析数字 Apple ID；其它记录多数仍要自己的 ID。
- **国家代码**：App Store 用 ISO-3166 **alpha-3**（`USA` / `TUR` / `DEU`）；Heimdall 会把两位或小写形式转成三位，因为 Apple 对两位代码返回 200 + 空列表。
- **订阅与 IAP 只用 v2**：Apple 已下线的 v1 localization / image / submission 端点不再提供。
- **会话中途无法新增工具**：需要 `register` 后重启客户端；未加载 sub-profile 的**读**操作可先用 `asc__call` 代理。

## 已知边界

App Privacy 问卷、EU trader 状态、协议状态、审核拒绝原因、创建全新 app 记录等只能去 App Store Connect 网站；分析报告类型的**首次**请求需要 Admin key 且 UI 无入口。更多 API 陷阱见 [[references/app-store-connect-api-pitfalls]]。

## Related

- [[concepts/mcp-tool-profile-scoping]] — 从本工具抽象出的 MCP 工具分组模式
- [[references/app-store-connect-api-pitfalls]] — Apple API 的“看似正常其实错误”
- [[concepts/mcp-multi-tool-installer]] — 多客户端注册的同类问题
- [[concepts/omo-skill-embedded-mcps]] — 用按需加载控制 MCP 上下文成本
- [[skills/ios-app-store-publishing]] — 手工发布流程与自动化路径的对照

## Sources

- <https://github.com/erayendes/app-store-connect-mcp> — 仓库 README、AGENTS.md、docs/ 与 package.json（2026-12-02 克隆读取，v3.4.0；无本地快照）
