---
title: "网关中间件钩子模型（onRequest / onEvent / onResponse）"
category: concepts
tags: [llm, ai-agents, ai-integration, concept]
sources:
  - "url:https://github.com/yetone/magpie"
summary: >-
  网关把每个请求的三段（入站改写、流式事件、整包答复）开放成 JS 钩子，且采用 fail-open：钩子抛错或超时就当没挂过，请求原样放行。这套模型足以复刻 New API 的 channel 能力而无需改核心。
valid_from: 2026-12-17
provenance:
  extracted: 0.78
  inferred: 0.18
  ambiguous: 0.04
base_confidence: 0.56
lifecycle: draft
lifecycle_changed: 2026-12-17
tier: supporting
created: 2026-12-17T03:12:37Z
updated: 2026-12-17T03:12:37Z
relationships:
  - target: "[[entities/magpie]]"
    type: derived_from
  - target: "[[concepts/llm-gateway-routing-modes]]"
    type: related_to
  - target: "[[concepts/mcp-server-protocol-quirks]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]"
---

# 网关中间件钩子模型

## 核心命题

LLM 网关的差异化能力（模型别名、参数改写、敏感词过滤、思考标签清洗、统一系统提示）本质上都是**在请求路径上插入一段用户代码**。问题只剩一个：这段用户代码跑在哪儿、能看见什么、失败时怎么办。

magpie 的答案是：**三个粒度、一个失败策略、零核心改动。**

```js
// alias.middleware.js — magpie plugin add ./alias.middleware.js
export function onRequest(body, ctx) {
  if (body.model === "fast") return { ...body, model: "deepseek/deepseek-chat" };
}
```

## 三个钩子

| 钩子 | 看见什么 | 能做什么 |
|---|---|---|
| `onRequest` | 请求体（尚未发出） | 改写、别名替换、直接拒掉 |
| `onEvent` | 每个流式事件 | 边流边看：增量改写、拦截 |
| `onResponse` | 完整答复 | 事后处理、记录、重写 |

三个粒度对应三种需求：`onRequest` 管**输入整形**，`onEvent` 管**流式副产物**，`onResponse` 管**输出治理**。缺了 `onEvent` 就只能缓冲整包，流式就白流了——这是设计上必须切三个点而非一个的原因^[inferred]。

## 失败策略：fail-open

> "A hook that throws or runs too long leaves the request as it was."

中间件**抛错或超时**的后果是「请求原样放行」，而不是 500。这是一个明确的取舍：

- **好处**：用户装的中间件不会变成可用性单点；一个写坏的过滤器不会让整台机器断供。
- **代价**：中间件是**尽力而为**的——它不保证生效。对「敏感词必须拦住」这类**安全型**约束来说，fail-open 是错的语义，必须靠别的手段兜底^[inferred]。

> 设计规则可以抽象成：**整形类钩子可以 fail-open，拦截类钩子必须 fail-closed。** magpie 把两者放在同一套 API 里，靠使用者自己判断。

## New API 能力的平移

README 直接列出与 [New API](https://github.com/QuantumNous/new-api) 的对应关系，且**用同一份 JSON 配置形状**——这意味着迁移成本主要是路径而不是语义：

| 包 | 对应 New API | 作用 |
|---|---|---|
| `param-override` | `param_override` | 按条件设置 / 删除 / 移动 / 改写请求字段，或拒掉 |
| `model-map` | `model_mapping` | 换名转发；**回包保留调用方要的名字** |
| `system-prompt` | — | 给每个请求（或部分 agent / 模型）注入系统提示 |
| `word-guard` | 敏感词过滤 | 入站与回包双向拦或打码 |
| `think-tags` | — | 摘掉 `<think>…</think>`，或把 `reasoning_content` 塞进去 |

`model-map` 那句「回包保留调用方要的名字」是一个容易被忽略的细节：**改写必须对上层不可见**，否则客户端会按错名字解析^[inferred]。

## 插件运行时

中间件属于插件体系的一部分。magpie 的插件分几个层次开放（P1 窗口内核 → P2 页面外迁 → P3 网关扩展点：observer / router strategy / middleware / tool / budget → P4 社区插件 → P5 面板 → P6 菜单动作）。

- 插件跑在 **Bun** 上，第一次用到才下载；
- 一个插件既可以是 provider（自己登录、列模型、发请求），也可以是 middleware（看每个请求）；
- 社区已有现成的 middleware 集合：`magpie-community/plugins` / `@magpie-community/middleware-*`。

## Related

- [[entities/magpie]] — 宿主
- [[concepts/mcp-server-protocol-quirks]] — 另一类「协议层的可插拔点」，风格相反（显式声明 vs 钩子拦截）
- [[concepts/no-llm-hot-path]] — 同样是「把可失败的部分移出关键路径」的思路

## Sources

- https://github.com/yetone/magpie（Plugins 一节）
- `docs/subsystems/gateway-middleware.md`、`docs/subsystems/plugin-runtime.md`
- 快照：[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]
