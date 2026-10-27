---
title: Kimi Delta Attention
category: concepts
tags: [chinese-ai, attention-mechanism, long-context]
sources:
  - "https://artificialintelligence-news.com/2025/07/kimi-k3-3-trillion-parameters/"
  - "https://www.kimi.com/blog/kimi-k3"
  - "[[references/kimi-k3-technical-overview]]"
created: 2026-07-23T08:00:00Z
updated: 2026-10-27T00:00:00Z
summary: >-
  Moonshot 在 Kimi K3 中引入的 Attention 变体，针对长上下文 KV 缓存内存爆炸，声称 100 万 token 上下文下解码最高 6.3× 加速；具体算法未公开。
lifecycle: draft
tier: supporting
lifecycle_changed: 2026-07-23
base_confidence: 0.60
provenance:
  extracted: 0.45
  inferred: 0.35
  ambiguous: 0.20
relationships:
  - target: "[[entities/kimi-k3]]"
    type: uses
  - target: "[[concepts/mixture-of-experts]]"
    type: related_to
  - target: "[[synthesis/concepts-kimi-delta-attention × entities-kimi-k3]]"
    type: related_to
---

# Kimi Delta Attention

> K3 唯一公开的注意力侧创新：把「全部历史 token 的 KV 都要留着」这件事，换成带衰减的增量记忆。

## 要解决的问题

标准 Attention 在解码时要为每个历史 token 保留 K/V，缓存随上下文线性增长。100 万 token 上下文下，KV 缓存本身就足以压垮显存 —— 模型再稀疏也救不了，因为缓存和专家参数是两笔账。^[inferred]

## KDA 的思路（公开层面）

Moonshot 的表述是「线性衰减路径 + 增量记忆」：历史信息不再逐 token 无差别保留，而是走一条可衰减的状态路径，把远距离历史压缩进增量记忆里。

**关键的诚实边界：** Delta Attention 的具体算法机制并未公开。目前能确认的是它的**目标**（削 KV 缓存）与**效果声明**（1M token 下 6.3× 解码加速、缓存命中率 >90%），不是它的推导。^[ambiguous]

## 单独看 vs 嵌入全栈

KDA 单独看是「6.3× 解码加速」；嵌进 K3 全栈后才是「长程 Agent 任务可行」：

| 组件 | 单独看 | 在 K3 全栈里的角色 |
|---|---|---|
| **KDA** | KV 缓存爆炸的解药 | 让 1M token 上下文的推理在经济上成立 |
| **AttnRes**（Attention Residuals） | <2% 额外成本换 ~25% 训练效率 | 覆盖「序列长度」之外的另一维度：模型深度 |
| **Stable LatentMoE** | 路由器与激活控制 | 让长上下文结果装进 2.8T 总参数而不爆显存 |
| **4-bit QAT** | 体积压缩 | 权重从 ~5.6TB 到 ~1.4TB，可下载可部署 |

也就是说：**单独优化 KDA 复现不出 K3 的 Agent 能力**，它是四件套里的一件。^[inferred]

## 已知限制

Moonshot 自己在限制说明里指出：KDA 的「丢弃部分历史」假设与「需要回溯第一轮指令」的 Agent 场景存在张力，因此 **harness 必须把完整历史思维链传回**。这等于承认衰减路径不能替代外部记忆。^[ambiguous]

## Open Questions

- KDA 与滑动窗口注意力（SWA）、Mamba 等长上下文方案的直接对比数据？
- 在非 MoE 的 Dense Transformer 上 KDA 是否仍然有效（还是它只在稀疏激活下才有意义）？
- 6.3× 是 Moonshot 自报，权重发布后（2026-07-27）有无第三方复现？
- AttnRes 与 KDA 的耦合是「深度 vs 序列长度」互补，还是部分冗余？

## Related

- [[synthesis/concepts-kimi-delta-attention × entities-kimi-k3]] — KDA 嵌入全栈后变成「长程 Agent 基础」
- [[entities/kimi-k3]] — 承载 KDA 的模型
- [[concepts/mixture-of-experts]] — 同时期的架构侧改动

## Sources

- https://artificialintelligence-news.com/2025/07/kimi-k3-3-trillion-parameters/
- https://www.kimi.com/blog/kimi-k3
- [[references/kimi-k3-technical-overview]] — 本页数字（6.3×、>90% 命中率）的出处
