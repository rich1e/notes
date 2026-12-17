---
title: "LLM 网关路由策略（五种模式与会话粘性）"
category: concepts
tags: [llm, ai-agents, token-optimization, concept]
sources:
  - "url:https://github.com/yetone/magpie"
summary: >-
  路由组把多个模型当成一个来选，五种策略（smart / order / rotate / usage / pace）各自优化不同的资源；真正决定成败的是会话粘性——缓存还值钱时不能换账号。
valid_from: 2026-12-17
provenance:
  extracted: 0.85
  inferred: 0.12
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
  - target: "[[concepts/llm-subscription-pooling]]"
    type: related_to
  - target: "[[skills/claude-code-token-optimization]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]"
---

# LLM 网关路由策略

## 核心命题

有了模型池（[[concepts/llm-subscription-pooling]]）之后，「这一轮给谁」就不再是配置问题而是**调度问题**。而 LLM 调度与普通负载均衡的根本区别是：**同一个会话换节点 = 丢掉 prompt cache**，缓存未命中会把成本抬回去，抵消掉均衡带来的收益。

所以一个实用的路由层要同时回答两个问题：**组内怎么挑**，以及**什么时候允许换**。

## 五种组内策略

路由组（routing group）是「几个模型，agent 把它们当成一个来选」，例如 `group/daily-coding`。网关把请求分摊到每个成员的 key 和账号上：

| 模式 | 规则 | 优化的东西 |
|---|---|---|
| `smart` | 在有余额的订阅里，选**最快 reset**的那个 | 少浪费——把窗口末端的额度先用掉 |
| `order` | 用第一个直到它答不了，再下一个 | 可预测性 / 主备关系 |
| `rotate` | 每轮换下一个成员 | 摊平、避免单账号热 |
| `usage` | 用得最少的先上 | 长期均衡 |
| `pace` | 选「本周剩余额度 ÷ 距 reset 小时数」最大的账号 | 速率可持续性 |

`smart` 的直觉值得单独记：**配额是会在 reset 时刻蒸发的资产**，所以「快过期的额度」边际价值最低、最该先花。这是把「缓存回收」的经济学搬到了配额上^[inferred]。

组可以包含组（groups can contain groups），于是可以叠出「按厂商分组 → 再按策略聚合」的两层结构。

## 会话粘性

> "A conversation stays with the account that answered it while the vendor's prompt cache is worth keeping."

这是一条硬约束，不是优化：**在缓存还有价值期间，对话锁在答复过它的账号上**。否则每轮换号都写成冷启动，路由越「均衡」越贵。

具体到 Claude 订阅桥接，缓存保值靠的是**让同一轮对话留在同一个进程里**：新起的 run 要把整段历史塞进一条 user message（前缀缓存从没见过 → 全量重写，图片重发）；而续在同一个 run 里的 turn 只需发增量，其余由 Anthropic 从缓存读。magpie 默认把历史按 `historyChunk` 分块，只在自己那一块上打一个缓存标记（Claude Code 保留了 Anthropic 四个标记中的三个），落点在 Anthropic 的 20 块回看窗口内。run 的存活时长跟用户给 Claude Code 主对话选的 TTL 一致。

## 意图路由（intent routing）

除了「组内挑」，还有一层是**按每一轮的内容挑模型**：用一个小模型读每个新 turn，把测试类请求派给强模型、把快问快答派给便宜模型。Routing 视图实时显示每一次决策。

这一层与组策略的区别是：组策略看**资源状态**（余额、reset 时间），意图路由看**请求内容**。两者可以叠加：先按意图定「强/弱」，再在对应组里按余额挑账号^[inferred]。

## 其他路由相关的坑（来自子系统文档）

- **一个组可以被钉在指定账号上**，成员也可以绑定自己的账号——用于「这个组只能用公司那两张卡」；
- **组可以绑定到指定的 gateway key**，配合局域网共享，让每个客户端 key 只能看见自己的路由；
- **组可以对最终答复做复核**（a route group's review of its final answers）——用一个模型审另一个模型的输出；
- **Codex titles / descriptions / summaries / predictions** 是独立于主对话的辅助请求，调度时不应与主对话抢账号；
- **流式**：Gemini 走 Chat 协议时的 function arguments 需要分片转发，不能缓冲整包。

## Related

- [[concepts/llm-subscription-pooling]] — 池子里有哪些成员
- [[concepts/agent-identity-attribution]] — 路由前先要知道是谁在问
- [[skills/claude-code-token-optimization]] — 缓存经济是粘性策略的理由

## Sources

- https://github.com/yetone/magpie（Routing groups 一节）
- `docs/subsystems/gateway-routing.md`、`docs/subsystems/claude-subscription-bridge.md`
- 快照：[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]
