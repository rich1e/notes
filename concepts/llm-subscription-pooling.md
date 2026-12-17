---
title: "LLM 订阅池化（Subscription Pooling）"
category: concepts
tags: [llm, ai-agents, ai-tools, concept]
sources:
  - "url:https://github.com/yetone/magpie"
summary: >-
  把一个 agent 的登录态反过来当成 provider 供给所有 agent：订阅不再锁定在买它的那个 CLI 上，多账号之间还能 failover；代价是必须驱动真实的本地二进制并桥接工具。
valid_from: 2026-12-17
provenance:
  extracted: 0.82
  inferred: 0.15
  ambiguous: 0.03
base_confidence: 0.58
lifecycle: draft
lifecycle_changed: 2026-12-17
tier: supporting
created: 2026-12-17T03:12:37Z
updated: 2026-12-17T03:12:37Z
relationships:
  - target: "[[entities/magpie]]"
    type: derived_from
  - target: "[[skills/claude-code-token-optimization]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]"
---

# LLM 订阅池化（Subscription Pooling）

## 核心命题

订阅制 AI 产品把两样东西捆死了：**你买的容量**（配额）与**能用的客户端**（agent）。你付了 ChatGPT Pro，只有 ChatGPT 和 Codex 能吃到；你付了 Claude Max，只有 Claude Code 能吃到。当一个人同时用三四个 agent 时，这个绑定就开始浪费——某个窗口内这家配额闲着，另一家已经打满。

订阅池化把方向掉过来：**不再让 agent 去找 provider，而是把 agent 的登录态当成 provider 供给所有 agent。**

## 为什么可行

关键观察是：订阅的「凭证」和「模型」在协议层是分开的。把一个已登录的 agent 当成 provider，需要三样东西：

1. **拿到它背后的模型列表** —— 订阅本身不给 API，但凭据能换到模型目录；
2. **用它的身份发请求** —— 要么走它自己的 HTTP 端点，要么直接驱动它的二进制；
3. **把它能用的工具桥接过去** —— 这是最难的一步，见下。

## 两条实现路径

| 路径 | 做法 | 代价 |
|---|---|---|
| 直接调端点 | 复用订阅账号的 token 打官方 API | 简单，但工具调用、系统提示、缓存语义都要自己复刻 |
| 驱动本机二进制 | 起一个真的 `claude` 进程，把调用方的工具经 MCP 桥进去 | 重，但行为与原生一致 |

magpie 对 Claude 走的是第二条：**"drives the real local `claude` binary and bridges your agent's tools over MCP"**。对 Codex / ChatGPT 走的是 plan 模型直接供出。Copilot、Gemini Code Assist、Antigravity（通过用户自己的 `agy` CLI）、Grok 也都在这条线上；任何 OpenCode auth 插件或 npm 上的 pi package 也能当 provider 接进来。

> 这条分工解释了一个反直觉的现象：**「最贵的订阅」往往需要最重的实现**。Claude 订阅之所以要驱动真二进制，是因为它的工具协议、缓存标记和上下文管理都长在客户端里，不在 API 表面^[inferred]。

## 多账号与配额窗口

- 同一定阅可以挂**多个账号**，在它们之间 failover。
- **Daily warm-up**：可以指定时间提前「点燃」每个 Claude / ChatGPT 账号的 5 小时窗口，或干脆在最后一个窗口 reset 的瞬间点火，避免窗口空转。
- 配额是有形状的（5 小时窗口 / 周窗口），所以「谁先用」是一个调度问题而不是随机问题 → [[concepts/llm-gateway-routing-modes]]。

## 隐私与开关

池化意味着**网关会读你的登录态**——这是它最敏感的一步。magpie 的处理：

- 读取 Claude Code / Codex 的登录文件与系统 Keychain；
- `magpie accounts discovery off`（或 Settings → Privacy）彻底不读；
- `MAGPIE_NO_ACCOUNTS=1` 只对当次运行生效，不改已存设置；
- `MAGPIE_NO_KEYCHAIN=1` 当次不碰系统钥匙串（macOS Keychain / Linux Secret Service / Windows Credential Manager），文件型凭据（如 Codex 的 `auth.json`）照常读；
- 纯 API key 的 provider 不受这些开关影响。

## 边界与风险

- **服务条款**：把 A 订阅的容量供 B 客户端用，是否违反各家的 ToS 因厂商而异，README 不做说明^[ambiguous]。自用时风险主要是封号，不是技术。
- **缓存经济**：跨账号路由会让 prompt cache 失效——每次切账号都是冷启动。所以池化的收益下限取决于路由层会不会尊重缓存（见 [[skills/claude-code-token-optimization]]）。
- **单点**：网关挂了，所有 agent 一起挂。

## Related

- [[entities/magpie]] — 该模式最主要的实现
- [[concepts/llm-gateway-routing-modes]] — 池子里怎么挑
- [[concepts/ai-tool-specialization]] — 池化是「接线统一」，不是「能力统一」

## Sources

- https://github.com/yetone/magpie（Subscriptions / Privacy 两节）
- 快照：[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]
