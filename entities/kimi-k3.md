---
title: Kimi K3
category: entities
tags: [chinese-ai, open-source, large-scale-model]
sources:
  - "https://artificialintelligence-news.com/2025/07/kimi-k3-3-trillion-parameters/"
  - "https://the-decoder.com/kimi-k3-first-open-model-with-3-trillion-parameters/"
  - "https://huggingface.co/moonshotai/Kimi-K3"
  - "https://www.kimi.com/"
  - "https://www.kimi.com/blog/kimi-k3"
  - "https://www.youtube.com/watch?v=8_JZehVSRAI"
  - "https://www.douyin.com/video/7664590818786692402"
  - "[[references/kimi-k3-technical-overview]]"
created: 2026-07-23T08:00:00Z
updated: 2026-10-27T00:00:00Z
summary: >-
  Moonshot AI 发布的全球首个 3T 级开权重 LLM（2.8T 参数，MoE 896 专家、每 token 激活 16 个）。面向 Agent 编程与知识工作，前沿代码评测领先，整体能力接近 Fable 5 但官方承认略弱。
lifecycle: draft
tier: core
lifecycle_changed: 2026-07-23
base_confidence: 0.70
provenance:
  extracted: 0.80
  inferred: 0.15
  ambiguous: 0.05
relationships:
  - target: "[[entities/moonshot-ai]]"
    type: related_to
  - target: "[[concepts/mixture-of-experts]]"
    type: uses
  - target: "[[concepts/kimi-delta-attention]]"
    type: uses
  - target: "[[references/kimi-k3-technical-overview]]"
    type: derived_from
---

# Kimi K3

> 一个 2.8T 参数的稀疏 MoE 模型，把「3T 级开权重」从宣传语变成可下载的权重 —— 代价是所有技术声明在发布时都只有第一方证据。

## 规格

| 维度 | 数值 |
|---|---|
| 总参数 | 2.8T（对外称 3T 级） |
| 架构 | MoE，896 专家，每 token 激活 16 个（约 1.8% 稀疏率） |
| 上下文 | 100 万 token |
| 注意力 | Kimi Delta Attention（KDA） |
| 训练 | Attention Residuals（AttnRes）+ 4-bit 量化感知训练（QAT） |
| 权重体积 | ~1.4TB（4-bit）vs ~5.6TB（FP16 等效） |
| 权重发布 | 2026-07-27 |

## 四件套缺一不可

K3 不是「更大的 MoE」，而是四个组件互相兜底：

- **Stable LatentMoE** —— 896 专家 16 激活，配 Quantile Balancing 做路由；把长上下文结果装进 2.8T 参数而不爆显存。
- **KDA** —— 削 KV 缓存，让 1M token 上下文的推理经济上可行（1M 下 6.3× 解码加速）。
- **AttnRes** —— <2% 额外成本换约 25% 训练效率，覆盖「模型深度」这个维度。
- **4-bit QAT** —— 把 5.6TB 压到 1.4TB，否则「开权重」在工程上等于不可部署。

单独优化任何一项都复现不出 K3 的 Agent 能力。^[inferred]

## 基准与定位

- **Chatbot Arena Frontend Code：1,679 分，排名第一** —— 这是它最强的一张牌。
- **整体能力落后于 Fable 5 与 GPT 5.6 Sol** —— Moonshot 官方承认，不是第三方苛刻评价。
- **SWE Marathon 的对比存在方法论质疑**：Fable 5 一侧有约 35% 的 fallback，直接比分会失真。

也就是说：K3 的定位是「在特定前沿编码任务上第一，整体第二梯队上沿」，而不是「全面领先」。

## 定价与硬件

- 输入 $3 / M token，输出 $15 / M token，缓存命中 $0.30 / M token。
- 推荐 64+ 加速器的内存池化部署；Moonshot 公布的测试平台为 H200S、L20，以及未披露供应商的 GPU。

## 已知边界

- 所有技术声明为第一方，权重 2026-07-27 才发布，独立复现尚需时间。^[ambiguous]
- Delta Attention 的具体算法机制未公开。
- 发布时标准推理框架（vLLM 等）不支持这些新特性，自建服务栈有额外成本。

## Open Questions

- 权重发布后的第三方复现结果如何？6.3×、25% 训练效率这些数字有没有被独立验证？
- 1.4TB 的 4-bit 权重在消费级/单机多卡上到底能不能跑起来，还是必须 64+ 加速器？
- 与 DeepSeek V4（1.6T，同为开权重 MoE）的实际使用体验差异？

## Related

- [[synthesis/concepts-mixture-of-experts × entities-kimi-k3]] — K3 的 MoE 实证：Per-Head Muon / Gated MLA
- [[synthesis/concepts-kimi-delta-attention × entities-kimi-k3]] — KDA 单独 6.3×，嵌入全栈后的角色
- [[entities/moonshot-ai]] — 背后的公司
- [[concepts/mixture-of-experts]] — 主干架构概念页
- [[concepts/kimi-delta-attention]] — 注意力变体概念页
- [[references/kimi-k3-technical-overview]] — 本页数字的主要出处

## Sources

- https://artificialintelligence-news.com/2025/07/kimi-k3-3-trillion-parameters/
- https://the-decoder.com/kimi-k3-first-open-model-with-3-trillion-parameters/
- https://huggingface.co/moonshotai/Kimi-K3
- https://www.kimi.com/
- https://www.kimi.com/blog/kimi-k3
- https://www.youtube.com/watch?v=8_JZehVSRAI
- https://www.douyin.com/video/7664590818786692402
- [[references/kimi-k3-technical-overview]]
