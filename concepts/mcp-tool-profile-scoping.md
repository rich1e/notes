---
title: MCP 工具的 profile 化分组
category: concepts
tags: [mcp, ai-agents, token-optimization, concept]
aliases: [MCP profile scoping, tool profile pattern, 工具分组]
sources:
  - "repo:github.com/erayendes/app-store-connect-mcp"
summary: >-
  当底层 API 有上千个操作时，把工具按“用户的工作”而非 API 资源切成多个小 MCP server（profile + sub-profile），再加一个跨领域的 core server，用发现工具与可安装提示控制上下文成本。
valid_from: 2026-11-26
provenance:
  extracted: 0.45
  inferred: 0.50
  ambiguous: 0.05
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
created: 2026-12-02T09:21:46Z
updated: 2026-12-02T09:21:46Z
relationships:
  - target: "[[entities/heimdall-asc-mcp]]"
    type: derived_from
  - target: "[[concepts/omo-skill-embedded-mcps]]"
    type: related_to
  - target: "[[concepts/mcp-multi-tool-installer]]"
    type: related_to
  - target: "[[concepts/ai-tool-specialization]]"
    type: related_to
---

# MCP 工具的 profile 化分组

一个 MCP server 如果直接映射一个大 API，会很快撞上上下文墙：**每个工具的定义都会在每轮对话里重新发给模型**。App Store Connect 的 OpenAPI 规范有 1040 个操作，全量暴露既昂贵又让模型难以选择。Heimdall 的解法不是压缩描述，而是**按用户的工作切分工具**，让一个会话只携带当下需要的那一小部分。

## 模式

```text
AI client ──stdio──► ASC-Distribution   (81 tools)
          ──stdio──► ASC-Monetization   (190 tools → 可选 sub-profile)
          ──stdio──► ASC-Core           (16 tools: app 查找、工具搜索、媒体)
                          │
                          ▼
                  限流 → 本地 JWT 签名 → Apple API
```

五条设计规则：

1. **按工作切，不按 API 资源切。** profile 是 `distribution`、`testflight`、`monetization`，不是 `/v1/appStoreVersions`、`/v1/betaGroups`。用户说“我要发版”，而不是“我要调 appStoreVersions 端点”。
2. **大 profile 再拆 sub-profile。** `monetization` 190 个工具，但只做订阅与 offer 时用 `monetization:subscription,subscription-offers` 是 69 个；server 名仍是 `ASC-Monetization`。
3. **跨领域能力单独成 core。** 找 app、搜索工具、媒体上传在每个 profile 都会用到，重复放进每个 server 只会放大定义体积。ASC-Core 独立注册，或用 `--with-core` 折进单 server 场景。
4. **提供发现与安装路径，而不是预加载。** `asc__search_tools` / `asc__discover_domains` 覆盖未加载的操作，并打印“安装这个 profile 的确切命令”；模型可以引用，用户确认后执行 `register`，重启客户端。
5. **默认最窄、最安全。** 无参数启动是强制只读的 `core + general + analytics`；只读 server 直接不列出写工具，而不是列出后拒绝调用。

## 为什么有效

- **成本随使用面线性下降。** 只装 `marketing:customer-reviews` + `monetization:transactions` 是 51 个工具，而不是 790 个；每个 token 都在每轮对话中重复付费。^[inferred]
- **选择更准确。** 工具少且同质，模型选错的范围小；跨领域的“找 app”只有一个入口。^[inferred]
- **权限边界天然对齐。** 每个 profile 有对应的最窄 key role（如 `testflight` 只需 Developer），只读/确认设置也能按 server 落地。
- **失败可恢复。** 工具不存在时，搜索工具告诉模型它在哪个 profile、怎么安装，而不是让模型断言“这个操作不存在”。

## 代价

| 代价 | 说明 |
|---|---|
| **客户端重启** | 多数 MCP 客户端不会热更新工具列表；`register` 后必须重启，会话中途无法新增工具 |
| **配置分散** | 一个 profile 一个 server 条目，多客户端 × 多 profile 会产生大量配置；需要批量注册工具 |
| **状态与账号歧义** | core server 用共享凭据；多账号并存时无法确认 core 属于哪个账号，只能不注册并说明原因 |
| **发现依赖模型自律** | 模型必须记得先搜索再下结论，否则会把“没加载”误判为“不存在” |
| **版本漂移** | 插件/包若 pin 住版本可避免意外升级；否则 profile 名在 major 版本间重命名会造成旧条目失效 |

## 适用边界

这套模式适合**操作数远超会话所需**的 API：云厂商、支付、CRM、分析与 App Store Connect。对于只有十几个工具的窄服务，直接一个 server 更简单；对需要强事务一致性的操作，拆成多个 server 反而增加跨 server 协调成本。^[inferred]

## Related

- [[entities/heimdall-asc-mcp]] — 本模式的完整实现（14 profiles / 51 sub-profiles / 790 tools）
- [[concepts/omo-skill-embedded-mcps]] — 另一种控制 MCP 上下文成本的做法：随 skill 按需启停
- [[concepts/mcp-multi-tool-installer]] — profile 化的配套问题：把配置分发到多个客户端
- [[concepts/ai-tool-specialization]] — 窄工具 + 协议协作的更大背景

## Sources

- <https://github.com/erayendes/app-store-connect-mcp> — profile 划分、ASC-Core、默认只读与 register 流程（2026-12-02 克隆读取）
