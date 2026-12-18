---
title: "Agent 身份归因（谁在发这个请求）"
category: concepts
tags: [llm, ai-agents, concept]
sources:
  - "url:https://github.com/yetone/magpie"
summary: >-
  网关要先判定请求来自哪个 agent，才能定密钥、限流和记账；判定链是 token → User-Agent → URL 路径兜底，而客户端会谎报身份（Codex 自称 Claude Code），只能靠厂商私有的 turn 头拆穿。
valid_from: 2026-12-17
provenance:
  extracted: 0.72
  inferred: 0.22
  ambiguous: 0.06
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-12-17
tier: supporting
created: 2026-12-17T03:12:37Z
updated: 2026-12-18T02:12:02Z
relationships:
  - target: "[[entities/magpie]]"
    type: derived_from
  - target: "[[concepts/llm-gateway-routing-modes]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]"
---

# Agent 身份归因

## 核心命题

当二十个 agent 都走同一个本地端点 `127.0.0.1:…/v1` 时，网关必须回答一个朴素的问题：**这条请求是谁发的？** 答案决定三件事——用哪把密钥、算谁的额度、账单记到哪个 agent 头上。

难的地方不在「怎么判」，而在**客户端会谎报**。

## 判定链

magpie 的 `agentOf` 按固定顺序退化：

1. **URL 路径里点名的 agent** —— `/agent/<id>/v1`
2. **token** —— 本地 token `magpie`，或每 agent 的 `magpie-<agent>`
3. **User-Agent**
4. **兜底** —— 既拿不到自己的 key 也给不出自己的 UA 的 agent，就给它一条把 id 写进路径的地址

前三级里，路径最可靠（是网关自己拼的），token 次之（自己发的），UA 最不可靠（客户端随便写）。

## 客户端撒谎的三种情况

真实世界里 UA 归因会被三类客户端打穿：

| 情况 | 表现 | 拆穿方式 |
|---|---|---|
| 封装器透传 | OpenAI 的 Codex 插件在 Claude Code 里跑 `codex app-server`，clientInfo 写的是 "Claude Code" | 靠 Codex 私有 turn 头 `x-codex-window-id` / `x-codex-turn-metadata` |
| npm 包名当身份 | 官方 ACP adapter `@agentclientprotocol/codex-acp` 把 npm 名当 clientInfo，UA 变成 `@agentclientprotocol/codex-acp/0.172.0 (…)` | 维护一份「Codex 自己的别名表」，按 `/` 前的 scoped name 匹配 |
| 上游平台转发 | T3 Code 同时跑 Claude Code / Codex / OpenCode / Pi，把 Codex 报成 "T3 Code" | 同上：别名表 + `CODEX_INTERNAL_ORIGINATOR_OVERRIDE` |

还有一类更麻烦的：**封装器把 endpoint 的 key 和 headers 封在 magpie 写不进去的地方**（如 OpenBot 把它交给自己跑的 OpenCode），于是所有请求都被算成 OpenCode 的。

## 可迁移的三条经验

1. **归因错误不会报错，只会记错账。** 它污染的是用量统计与限流，系统照常工作——所以只能靠测试固化（magpie 的做法是给每种撒谎姿势配一个 `Test*`）。
2. **身份判定要允许「厂商私有头」插队。** 通用头是客户端可写的，厂商私有的 turn 头才带结构性信息。
3. **别名表是必需的基础设施，不是补丁。** 一旦生态里有封装器，UA 就退化成「作者的自我声明」，必须靠维护别名单把它映射回真身。

> 这与 [[concepts/mcp-server-protocol-quirks]] 是同一类问题：**协议表面声明的东西，不能当事实用；事实要从副作用痕迹里读。**

## 影响面

归因直接决定网关的记账口径，进而决定：

- 每个 agent 的用量、成本、缓存命中率（→ [[skills/claude-code-token-optimization]]）；
- 按 key 的配额与限流（局域网共享时每个客户端一把 key，可设日/周/月 token 与成本上限）；
- 路由时「这个会话属于谁」的判断（→ [[concepts/llm-gateway-routing-modes]]）。

## Related

- [[entities/magpie]] — 宿主
- [[concepts/mcp-server-protocol-quirks]] — 同构的「声明不可信」问题
- [[concepts/llm-gateway-routing-modes]] — 归因是路由与计费的输入
- [[synthesis/concepts-agent-identity-attribution × entities-magpie]] — synthesis：判定链可靠性 = 接入摩擦

## Sources

- `docs/subsystems/gateway-routing.md`（Responsibilities 与 agentOf 相关段落）
- https://github.com/yetone/magpie
- 快照：[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]
