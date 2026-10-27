---
title: Moonshot AI (月之暗面)
category: entities
tags: [chinese-ai, research-lab]
sources:
  - "https://artificialintelligence-news.com/2025/07/kimi-k3-3-trillion-parameters/"
  - "https://www.kimi.com/"
  - "[[references/kimi-k3-geopolitical-context]]"
created: 2026-07-23T08:00:00Z
updated: 2026-10-27T00:00:00Z
summary: >-
  中国 AI 研究公司，以 Kimi 品牌发布大语言模型；K 系列走超大规模开权重路线，2026 年推出全球首个 3T 级开权重模型 Kimi K3。
lifecycle: draft
tier: supporting
lifecycle_changed: 2026-07-23
base_confidence: 0.65
provenance:
  extracted: 0.55
  inferred: 0.35
  ambiguous: 0.10
relationships:
  - target: "[[entities/kimi-k3]]"
    type: related_to
  - target: "[[concepts/mixture-of-experts]]"
    type: related_to
  - target: "[[concepts/kimi-delta-attention]]"
    type: related_to
  - target: "[[references/kimi-k3-geopolitical-context]]"
    type: related_to
---

# Moonshot AI (月之暗面)

> 中国大模型公司，Kimi 是其对外的产品与模型品牌。vault 里关于它的内容几乎全部集中在 K3 这一代。

## 定位

Moonshot 在 vault 记录里的核心标签是 **「开权重 + 超大规模」**：K 系列不是走闭源、走小尺寸的高频路线，而是把参数量堆到开源生态没人到过的量级（K3 为 2.8T 参数，对外称 3T 级），再把权重放出来。

这条路线让它被媒体拿来和 DeepSeek 并列，视为**第二个打破「西方算力护城河」假设**的中国 AI 里程碑。^[ambiguous]

## 产品与模型

| 层 | 内容 |
|---|---|
| 消费产品 | Kimi（`kimi.com`），面向终端用户的对话/知识工作入口 |
| 模型品牌 | K 系列，当前 vault 记录到 **Kimi K3** |
| 技术路线 | 超大规模 MoE + 自研 Attention 变体 + 4-bit QAT |

## 为什么 K3 的「开权重」特别关键

2026-06-12 美国政府对 Anthropic 下达出口管制令，要求禁止所有外国国籍用户访问 Fable 5 与 Mythos 5，Anthropic 因此对全体客户禁用了这两个模型。

在这个背景下，一个**不受出口管制的开权重 3T 级模型**提供的不只是「能力接近」，还有**可持续访问**——用户不用担心某天醒来失去访问权。这条地缘因素对 K3 的吸引力贡献，可能不亚于它的基准分数。^[inferred]

详见 [[references/kimi-k3-geopolitical-context]]。

## vault 里的 K3 页群

Moonshot 这一支的知识在 vault 里已经长成了一个簇，本页只做入口：

| 页面 | 内容 |
|---|---|
| [[entities/kimi-k3]] | 模型实体：规模、基准、定价、硬件 |
| [[concepts/mixture-of-experts]] | 896 专家 / 16 激活的架构侧 |
| [[concepts/kimi-delta-attention]] | KDA 注意力变体与 6.3× 解码加速 |
| [[references/kimi-k3-technical-overview]] | AI News 技术综述（数字的主要出处） |
| [[references/kimi-k3-official-blog]] | Moonshot 官方博客 |
| [[references/kimi-k3-geopolitical-context]] | 出口管制与市场背景 |
| [[synthesis/Research: Kimi K3]] | 综合研究报告 |
| [[synthesis/concepts-mixture-of-experts × entities-kimi-k3]] | MoE 教科书 vs K3 实证 |
| [[synthesis/concepts-kimi-delta-attention × entities-kimi-k3]] | KDA 嵌入全栈后的角色 |

## Open Questions

- vault 里没有任何 K3 之前的 K 系列（K1/K2）页面 —— 这条产品线是怎么演进到 3T 级 MoE 的，目前是空白。
- Moonshot 的商业模式（API 定价 $3/$15 每百万 token）与开权重策略如何并存，vault 未记录。
- 权重发布后（2026-07-27）的第三方复现结果，vault 尚未跟进。

## Related

- [[entities/kimi-k3]] — 该公司在 vault 里唯一有实体页的模型
- [[concepts/mixture-of-experts]] — 主干架构
- [[concepts/kimi-delta-attention]] — 自研注意力变体

## Sources

- https://artificialintelligence-news.com/2025/07/kimi-k3-3-trillion-parameters/
- https://www.kimi.com/
- [[references/kimi-k3-geopolitical-context]] — 出口管制与市场定位的出处
