---
title: Transformer 架构 — 自注意力驱动的序列建模骨架
category: concepts
tags:
  - llm
  - deep-learning
  - concept
summary: >-
  《Attention Is All You Need》（Vaswani 等 2017）提出的 Transformer：完全基于注意力、彻底去掉循环与卷积的 encoder-decoder 序列转换架构；N=6 层、d_model=512、h=8 头、d_ff=2048，缩放点积注意力 + 多头 + 正弦位置编码 + 残差与 LayerNorm，在 WMT 2014 英德/英法上分别拿到 28.4 / 41.8 BLEU。
sources:
  - "https://arxiv.org/abs/1706.03762"
created: 2026-07-31T07:10:00Z
updated: 2026-12-23T10:00:35Z
tier: core
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照 arXiv 1706.03762 摘要与 v7 全文 HTML 逐条刷新；补入论文的具体超参与复杂度论证，删除 RoPE、decoder-only/encoder-only 范式、scaling 经验基础等本源未覆盖的断言，移入源未覆盖小节"
base_confidence: 0.87
provenance:
  extracted: 0.93
  inferred: 0.05
  ambiguous: 0.02
relationships:
  - target: "[[concepts/llm-training-pipeline]]"
    type: related_to
  - target: "[[concepts/mechanistic-interpretability]]"
    type: related_to
---

# Transformer 架构 — 自注意力驱动的序列建模骨架

> 源论文：Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Lukasz Kaiser, Illia Polosukhin，《Attention Is All You Need》，arXiv:1706.03762，2017-06-12 提交（v1），2023-08-02 修订（v7），15 页 5 图，cs.CL / cs.LG。

论文的出发点：当时主流的序列转换模型是**复杂的循环或卷积神经网络**，采用 encoder-decoder 配置，并通过注意力机制连接编码器与解码器。Transformer 提出的新架构**完全基于注意力机制，彻底不用循环与卷积**。

## 核心组件

| 组件 | 论文里的定义与数值 |
|------|------|
| **缩放点积注意力** | `Attention(Q,K,V) = softmax(QKᵀ/√d_k)·V`；输入 queries / keys 维度 `d_k`、values 维度 `d_v` |
| **多头注意力** | 不用单次 `d_model` 维的注意力，而是把 Q/K/V 用**不同的学习到的线性投影**各投 `h` 次到 `d_k`、`d_k`、`d_v`；论文用 `h = 8`，`d_k = d_v = d_model/h = 64` |
| **位置编码** | 因为没有循环与卷积，必须注入位置信息；加在 encoder / decoder 栈底部的输入嵌入上，维度同为 `d_model`。论文用**正弦**版本，波长构成从 `2π` 到 `10000·2π` 的几何级数 |
| **前馈网络（FFN）** | 逐位置的全连接网络：`d_model = 512`，内层 `d_ff = 2048`，两层线性变换中间夹 ReLU；不同位置共享同一变换、层与层参数不同；等价于**两个 kernel size 为 1 的卷积** |
| **残差 + LayerNorm** | 每个子层外包一个残差连接再接层归一化，输出为 `LayerNorm(x + Sublayer(x))`；为配合残差，所有子层与嵌入层输出维度统一为 `d_model = 512` |

### 为什么点积要除以 √d_k

论文给出了明确理由：加法注意力与点积注意力理论复杂度相近，但点积在实践中**快得多也更省空间**（可用高度优化的矩阵乘法实现）；而 `d_k` 较大时，不加缩放的点积注意力会被加法注意力超过。作者推测原因是 `d_k` 大时点积的**量级会变大**，把 softmax 推到**梯度极小**的区域。若 q、k 各分量是独立、均值 0 方差 1 的随机变量，则 `q·k` 的均值为 0、**方差为 `d_k`**——所以用 `1/√d_k` 缩放来抵消这个效应。

### 编码器与解码器

- **编码器**：`N = 6` 个相同层堆叠，每层两个子层——多头自注意力、逐位置前馈网络。
- **解码器**：同样 `N = 6` 层，但每层多插入**第三个子层**，对编码器栈的输出做多头注意力；并修改自注意力子层，**禁止位置关注后续位置**（把非法连接在 softmax 输入里置为 `-∞`），配合输出嵌入偏移一位，保证位置 `i` 的预测只依赖 `< i` 的已知输出，从而维持自回归性质。
- **嵌入**：输入/输出 token 用学习到的嵌入转成 `d_model` 维向量；两个嵌入层与 pre-softmax 线性变换**共享同一个权重矩阵**；嵌入层权重乘以 `√d_model`。

### 位置编码为什么选正弦

论文说位置编码「有很多选择，学习的和固定的都有」。选正弦的假设是：它让模型容易学会按**相对位置**注意力——对任意固定偏移 `k`，`PE_{pos+k}` 可以表示为 `PE_{pos}` 的线性函数。作者也试过**学习到的位置嵌入**，结果**几乎相同**（Table 3 row E）；仍然选正弦是因为它**可能让模型外推到比训练时更长的序列**。

## 为什么重要（论文自己的论证）

- **可并行**：自注意力层把**所有位置用常数个串行操作**连起来，而循环层需要 `O(n)` 个串行操作；论文摘要也强调模型「more parallelizable」，训练时间显著更少。
- **复杂度占优的区间**：当序列长度 `n` 小于表示维度 `d` 时（机器翻译里用 word-piece / BPE 的句子表示通常如此），自注意力层比循环层**更快**。若要改善超长序列的性能，可以把自注意力限制在以输出位置为中心、大小 `r` 的邻域内，代价是最大路径长度升到 `O(n/r)`。
- **卷积的对照**：单个 kernel 宽度 `k < n` 的卷积层连不上所有位置对，需要 `O(n/k)` 层（连续 kernel）或 `O(log_k n)` 层（膨胀卷积）；卷积层通常比循环层贵 `k` 倍，而可分离卷积把复杂度降到 `O(k·n·d + n·d²)`。
- **翻译质量**：WMT 2014 英德 **28.4 BLEU**，比此前最好结果（含集成模型）高出 2 BLEU 以上；WMT 2014 英法单模型 SOTA **41.8 BLEU**，8 张 GPU 训练 3.5 天——摘要称这是「文献中最好模型训练成本的一小部分」。基础模型 100,000 步约 12 小时即可达到翻译 SOTA 水平。
- **可迁移**：论文把 Transformer 成功用到英语成分句法分析上，在大规模与有限训练数据下都成立，说明它能泛化到其他任务。

## 训练配置（论文 §5）

- 单机 8 张 NVIDIA P100 GPU；基础模型每步约 0.4 秒、共 100,000 步（12 小时）；big 模型每步 1.0 秒、共 300,000 步（3.5 天）。
- dropout `P_drop = 0.1`，加在每个子层输出（进入残差与归一化之前）以及嵌入与位置编码之和上。
- 推理用 beam search，beam size 4，长度惩罚 `α = 0.6`；最大输出长度为输入长度 + 50；基础模型平均最后 5 个 checkpoint（每 10 分钟写一次），big 模型平均最后 20 个。
- 论文用到的硬件算力参考：K80 / K40 / M40 / P100 分别约 2.8 / 3.7 / 6.0 / 9.5 TFLOPS。

## 消融要点（Table 3）

- 减小注意力 key 维度 `d_k` 会**损害**模型质量，作者据此推测「判断兼容性并不容易」，比点积更复杂的兼容性函数可能更好。
- 更大的模型更好，dropout 对避免过拟合很有帮助。
- 把正弦位置编码换成学习到的位置嵌入，结果与基础模型**几乎一致**。

## 源未覆盖（勿当结论用）

以下断言在本次核实的源（arXiv:1706.03762 摘要 + v7 全文）里**找不到依据**，已从正文删除，仅在此留档：

- **「位置编码（正弦 / 可学习 / RoPE）」里的 RoPE**：论文只讨论正弦与学习到的位置嵌入两类，RoPE 不在其中。
- **「两大范式：Decoder-only（GPT 系）/ Encoder-only（BERT 系）」**：论文提出的是 **encoder-decoder** 架构，实验是机器翻译与成分句法分析；GPT、BERT 及其变体范式都不在源内。
- **「是当代 LLM（GPT/BERT 等）的统一骨架」**：源是 2017 年的序列转换模型，没有对后续 LLM 生态做任何判断。
- **「可扩展：堆叠层数 / 加宽维度 / 堆数据，性能可预测提升——这正是 scaling-laws 的经验基础」**：Table 3 只说「更大的模型更好」，没有「可预测提升」的结论，也不涉及 scaling laws。
- **「长程依赖：任意两 token 一跳可达，弱化了梯度消失对长依赖的限制」**：源支持的是「常数个串行操作连接所有位置」与最大路径长度 `O(1)` 的复杂度论证；**没有**关于梯度消失或长程依赖学习难度的表述。
- **「残差 + LayerNorm 稳定深层堆叠的训练」**：源只说明采用了残差连接与层归一化，没有把「稳定深层训练」作为动机写出来。
- **「可并行……契合 GPU」**：源说的是 more parallelizable 与训练时间更少；「契合 GPU」是引申。
- **「多头：并行多组 Q/K/V，捕捉不同关系子空间」**：源支持「让模型在**不同位置**上联合关注来自**不同表示子空间**的信息」，措辞应保持为「不同表示子空间」，而非泛化的「不同关系」。

## 相关页面

- [[concepts/llm-training-pipeline]] — Transformer 是训练流水线的模型主体
- [[concepts/scaling-laws]] — 描述 Transformer 规模与性能的经验规律
- [[concepts/mechanistic-interpretability]] — 逆向解析 Transformer 内部计算
- andrej-karpathy-zero-to-hero — 手写 GPT 讲透注意力
- sebastian-raschka-llms-from-scratch-book — 从零实现 Transformer
- dakingrai-mech-interp-papers — 以 Transformer 为解析对象
- [[synthesis/concepts-llm-training-pipeline × concepts-transformer-architecture]] — synthesis:架构(静态容量)与训练(动态能力)的正交分工
