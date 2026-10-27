---
title: Mixture-of-Experts (MoE)
category: concepts
tags: [llm, model-architecture, deep-learning]
sources:
  - "https://artificialintelligence-news.com/2025/07/kimi-k3-3-trillion-parameters/"
  - "[[references/kimi-k3-technical-overview]]"
created: 2026-07-23T08:00:00Z
updated: 2026-10-27T00:00:00Z
summary: >-
  LLM 架构模式：把参数切成多个专家子网，每 token 只路由到少数几个，用极低的单 token 算力跑出超大总参数量；代价是显存必须装下全部专家。
lifecycle: draft
tier: core
lifecycle_changed: 2026-07-23
base_confidence: 0.65
provenance:
  extracted: 0.35
  inferred: 0.55
  ambiguous: 0.10
relationships:
  - target: "[[synthesis/concepts-mixture-of-experts × entities-kimi-k3]]"
    type: related_to
  - target: "[[entities/kimi-k3]]"
    type: related_to
  - target: "[[concepts/llm-training-pipeline]]"
    type: related_to
---

# Mixture-of-Experts (MoE)

> 用稀疏激活把「总参数」和「每 token 算力」解耦：模型可以很大，但每次前向只算其中一小块。

## 核心机制

Dense Transformer 里，每个 token 都会过全部 FFN 参数。MoE 把 FFN 换成 N 个并行专家 + 一个路由器（router / gating）：

1. 路由器给每个 token 打分；
2. 只取分数最高的 k 个专家（Top-k）做前向；
3. 按路由权重把 k 个输出加权求和。

于是**总参数量**和**单 token 计算量**变成两个独立旋钮：参数量可以堆到万亿级，而每 token 只激活 1%–6%。^[inferred]

## 三个绕不开的问题

| 问题 | 说明 |
|---|---|
| **显存 vs 算力** | 稀疏省的是算力，不是显存 —— 全部专家都得装进内存/显存，这是 MoE 的根本约束 |
| **负载均衡** | 路由器倾向反复选同几个专家（专家坍缩），需要用辅助损失或专门的均衡策略把流量摊开 |
| **训练稳定性** | Top-k 是离散选择，梯度稀疏；专家利用率抖动会让训练发散 |
| **通信开销** | 专家分散在多卡时，每层都要 all-to-all，专家并行度越高通信占比越大 |

## 稀疏率是一条可观测的设计选择

「k / N」这个比例直接决定 MoE 的性格：

- 常规配置约 4/64 ≈ 6%；
- 越激进（如 16/896 ≈ 1.8%）省算力越多，但路由难度与训练稳定性代价越大。

Kimi K3 走的是激进一侧：896 专家、每 token 激活 16 个、约 1.8% 稀疏率。^[inferred]

## 在 Kimi K3 上的具体落点

K3 不是把标准 MoE 直接放大，而是重写了路由器与激活控制：

| 教科书概念 | K3 的落点 |
|---|---|
| 路由器负载均衡 | **Quantile Balancing** —— 按路由器分数的分位数推导专家分配，替代启发式均衡超参 |
| 专家激活 | 896 专家 → 激活 16 个（1.8% 稀疏率） |
| Attention 与 MoE 的耦合 | **Per-Head Muon**（按 Attention Head 独立优化）+ **SiTU** + **Gated MLA** |
| 量化兼容 | 4-bit QAT 把权重从 ~5.6TB 压到 ~1.4TB，让 3T 级模型在数据中心硬件上可部署 |

以上四条均为 Moonshot 第一方声明，权重 2026-07-27 才发布，尚无独立复现。^[ambiguous]

## Open Questions

- Quantile Balancing 是否绑定 896 专家这个特定规模？扩展到 64 / 256 / 2048 是否失效？
- 1.8% 稀疏率对预训练收敛速度的代价——是否需要更多 token 才能追平 dense 基线？
- K3 与 DeepSeek V4（1.6T，同为开权重 MoE）的路由策略差异在哪？

## Related

- [[synthesis/concepts-mixture-of-experts × entities-kimi-k3]] — MoE 教科书 vs K3 实证（Quantile Balancing / SiTU / Gated MLA）
- [[entities/kimi-k3]] — 首个 3T 级开权重 MoE 实证
- [[concepts/kimi-delta-attention]] — 与 MoE 捆绑的注意力侧优化
- [[concepts/llm-training-pipeline]] — MoE 在训练流水线中的位置

## Sources

- https://artificialintelligence-news.com/2025/07/kimi-k3-3-trillion-parameters/
- [[references/kimi-k3-technical-overview]] — 本页 K3 具体数字的出处
