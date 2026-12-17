---
title: "本地脱敏代理（占位符替换与回填）"
category: concepts
tags: [llm, ai-integration, concept]
sources:
  - "url:https://github.com/yetone/magpie"
summary: >-
  请求出本机前把 .env、token、日志里的敏感值换成占位符，回包再换回来——agent 与本地文件仍是明文，厂商只看见占位符。magpie 另配基于 ggml 的本地 NER 兜底。
valid_from: 2026-12-17
provenance:
  extracted: 0.80
  inferred: 0.16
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
  - target: "[[concepts/deterministic-agent-memory]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]"
---

# 本地脱敏代理

## 核心命题

Agent 会把「它读到的东西」塞进 prompt：一个 `.env`、一份配置、一条带 token 的日志。这些内容一旦发出去就收不回来。而当网关本身就在请求路径上时，它获得了一个独特的窗口：**在出网前的那一瞬间做替换。**

magpie 的做法是**占位符双向替换**：

1. 在本机把敏感值换成占位符，请求才离开机器；
2. 模型看到的是占位符；
3. 回包里把占位符换回真值。

结果：「Your agent and your files keep the real values; the vendor never sees them.」

## 为什么这个方向比「发之前拦」更实用

对 agent 场景，**阻断式 DLP 基本不可用**——agent 的工作就是读文件，拦掉 `.env` 等于让它没法干活。占位替换的特殊之处在于它**不改变语义可用性**：模型仍然知道「这里有一个 API key，长度为 N，格式像 sk-…」，仍然能写出正确使用它的代码，只是不知道具体值^[inferred]。

> 这是「**保结构、去取值**」的脱敏哲学，和差分隐私的思路相近：保留下游任务需要的形状，去掉标识性。

## 实现要点

- 只换「值」，不换键名与上下文 → 模型能继续推理。
- 回填必须是**幂等且确定**的：同一个值在一轮里对应同一个占位符，否则模型引用不了自己前面说过的东西。
- 回填作用在完整答复上（对应中间件的 `onResponse` 位置，见 [[concepts/llm-gateway-middleware-hooks]]），流式场景需要跨事件维护映射表。
- 环境分两块：`internal/redact`（115 文件 / 0.9MB）与 `internal/pii`（81 文件 / 0.5MB）。

## 本地 NER 兜底

正则与已知键名只能抓「你预料到的」敏感值。`native/privacy-filter` 是一个 C++（CMake 构建）的本地实体识别服务，基于 **ggml**（llama.cpp 的推理后端），带 mingw 与「权重分页 / 权重只加载一次」的补丁：

- 完全本机推理，不出网；
- 用来抓正则抓不到的姓名、地址、自由文本里的凭据；
- 与 `pii` 包配合，把「规则命中」与「模型命中」合并成同一套占位符。

> 这条路径值得注意的地方是**它把 NER 从云端拉回了本机**：脱敏若依赖远程调用，本身就构成了新的泄露面。

## 边界

- 占位替换依赖「模型不会破坏占位符」——强模型一般会原样复制，但**不能保证**；一旦模型改写占位符，回填就失效，敏感值会以明文残留在答复里^[ambiguous]。
- 对**编码 / 分片**的敏感值（base64 的 key、被拆成两行的 token）正则与 NER 都可能漏。
- 它防的是「发给厂商」，不防「写进日志 / 存进会话记录」。

## Related

- [[entities/magpie]] — 宿主
- [[concepts/llm-gateway-middleware-hooks]] — 回填发生在 onResponse 位置
- [[concepts/deterministic-agent-memory]] — 会话记录本身是另一条泄露路径

## Sources

- https://github.com/yetone/magpie（Privacy masking 一节）
- 仓库 `native/privacy-filter/`、`internal/redact`、`internal/pii`
- 快照：[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]
