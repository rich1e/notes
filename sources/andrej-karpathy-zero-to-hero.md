---
title: >-
  Andrej Karpathy — Neural Networks: Zero to Hero
category: references
tags: [llm, education, research]
sources:
  - "https://github.com/karpathy/nn-zero-to-hero"
source_url: "https://github.com/karpathy/nn-zero-to-hero"
created: 2026-07-27T07:30:00Z
updated: 2026-12-23T10:00:35Z
summary: >-
  Karpathy 的「Neural Networks: Zero to Hero」视频系列仓库：从 micrograd 手写反向传播一路推到 GPT 与 BPE tokenizer，共 8 讲；每讲配套 Jupyter notebook 放在 lectures/ 目录，练习题放在视频描述里。仓库 README 停在 2024-08，2025 年的后续讲座无法从本源核实。
provenance:
  extracted: 0.90
  inferred: 0.07
  ambiguous: 0.03
base_confidence: 0.80
lifecycle: reviewed
tier: core
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照仓库 README 与 API 元数据逐条刷新；改用 README 的官方讲次标题，删除作者履历、2025 后续讲座、nanoGPT 90% 等无源断言，移入源未覆盖小节"
---

# Andrej Karpathy — Neural Networks: Zero to Hero

## URL

https://github.com/karpathy/nn-zero-to-hero

## 内容概述

一个「从最基础开始」的神经网络课程：一系列 YouTube 视频，边写代码边训练神经网络；视频里搭出来的 Jupyter notebook 收在仓库的 `lectures/` 目录。README 明确说明**每讲的练习题放在视频描述里**，并自嘲这个项目「maybe grow into something more respectable」。README 结尾状态是 **Ongoing...**。

## 关键事实（provenance: extracted）

- **先修要求**（第 1 讲的原话）：只需要 Python 基础，以及对高中微积分的「模糊记忆」（"Assumes basic knowledge of Python and a vague recollection of calculus from high school"）。
- **8 讲（README 的官方标题）**：
  1. **The spelled-out intro to neural networks and backpropagation: building micrograd** — 反向传播与训练；配套 `lectures/micrograd` 与 micrograd 仓库。
  2. **The spelled-out intro to language modeling: building makemore** — 字符级 bigram 语言模型；重点是引入 `torch.Tensor` 及其微妙之处，以及语言建模的整体框架（训练、采样、loss 评估，如分类的负对数似然）。
  3. **Building makemore Part 2: MLP** — 多层感知机字符级语言模型；同时引入大量机器学习基础（训练、学习率调参、超参、评估、train/dev/test 拆分、欠拟合/过拟合）。
  4. **Building makemore Part 3: Activations & Gradients, BatchNorm** — 审视多层 MLP 前向激活与反向梯度的统计量、缩放不当的坑、诊断工具与可视化；引入第一个让深层网络变好训的现代创新 **Batch Normalization**。README 注明「残差连接与 Adam 优化器留待后续视频」。
  5. **Building makemore Part 4: Becoming a Backprop Ninja** — 不用 PyTorch autograd 的 `loss.backward()`，手动穿过 cross entropy loss、第二层线性层、tanh、batchnorm、第一层线性层与 embedding table 做反向传播；目标是建立「梯度如何在计算图上反向流动」的直觉。README 强调这讲**不是拿来只看的**，练习在 Google Colab。
  6. **Building makemore Part 5: Building WaveNet** — 把 2 层 MLP 加深成树状结构，得到类似 DeepMind **WaveNet (2016)** 的卷积架构；README 注明原论文用因果膨胀卷积更高效地实现同一层次结构，**本讲尚未覆盖**。同时建立对 `torch.nn` 的理解。
  7. **Let's build GPT: from scratch, in code, spelled out.** — 按《Attention Is All You Need》与 OpenAI GPT-2 / GPT-3 构建 GPT；讲中提到与 ChatGPT 的联系，并让本身是 GPT 的 GitHub Copilot 帮忙写 GPT。README 建议先看完前面的 makemore 系列。
  8. **Let's build the GPT Tokenizer** — tokenizer 是 LLM 里必要且无处不在的组件，负责字符串与 token 互转；它是 LLM 流水线里**完全独立的一环**，有自己的训练集、训练算法（**Byte Pair Encoding**）与两个基本函数 `encode()` / `decode()`。本讲从零实现 OpenAI GPT 系列用的 tokenizer，并展示 LLM 的很多怪异行为其实都追溯到 tokenization；README 最后一句是「理想情况下希望有人能把这个阶段整个删掉」。

- **配套代码与练习**：每讲的 notebook 在 `lectures/` 下；每讲练习在视频描述里，第 5 讲另给 Colab 链接；配套独立仓库包括 micrograd、makemore、minBPE。
- **许可**：MIT。
- **仓库事实（2026-12-23 实测）**：26,666 stars / 3,864 forks / 56 open issues，默认分支 `master`，创建于 2022-09-08，**最近一次推送 2024-08-18**——即 README 是 2024 年的快照。

## 价值判断（provenance: inferred）

- 系列的方法论是「先手写、再用库」：第 5 讲明确要求关掉 autograd 自己推梯度，第 6 讲要求理解 `torch.nn` 底层。
- 第 2、3、6 讲确实在**引入并讲透 PyTorch**（`torch.Tensor` 的微妙之处、`torch.nn` 的内部机制），所以「这个系列不教 PyTorch」的说法与 README 相反。

## 局限性

- 源（README）本身停在 2024-08，因此**任何 2025 年的后续内容都无法从本源核实**，见下方源未覆盖小节。
- 第 6 讲明确写了「因果膨胀卷积尚未覆盖」，第 4 讲写了「残差连接与 Adam 留待后续视频」——README 自己标出的未覆盖项。

## 源未覆盖（勿当结论用）

以下断言在本次核实的唯一源（仓库 README + API 元数据）里**找不到依据**，已从正文删除：

- **「Karpathy（前 Tesla AI 总监、OpenAI 创始成员）」**：README 没有任何作者履历。
- **「Let's reproduce GPT-2 (124M) — 4 小时现场训练复现 GPT-2」**：README 无此讲。
- **「Deep Dive into LLMs like ChatGPT（2025-02，3.5 小时）」**：README 无此讲。
- **「nanochat（2025-11）— 全栈 ChatGPT 克隆，比 nanoGPT 多了完整训练+推理管道」**：README 无此条，仓库元数据也无从体现。
- **「第 7 讲 ≈ nanoGPT 90%」**：README 只说该讲遵循 GPT-2 / GPT-3 与《Attention Is All You Need》，没有 nanoGPT 也没有百分比。
- **「8 讲顺序（截至 2025）」**：README 只标 **Ongoing...**，讲次数量是当前快照事实，不是「截至 2025」的结论。
- **「用 PyTorch 但不教 PyTorch，需要读者自行补充」**：与 README 第 2、3、6 讲的描述相反，已删除。
- **「系列不覆盖 MoE / Mamba-SSM / 多模态 / RLVR / 分布式训练」**：README 没有做过这种覆盖范围声明；能核实的只有它自己标注的两处「留待后续 / 尚未覆盖」。
- **「在所有学习路径推荐中反复出现的通用前置资源 / Karpathy 风格已成为事实标准」**：README 无此判断。
- **「与 Raschka 形成视频+书籍对照」**：本仓库 README 未提及 Raschka。

## 关联

- [[entities/andrej-karpathy]]
- [[sources/sebastian-raschka-llms-from-scratch-book]]
- [[concepts/transformer-architecture]]
- [[concepts/llm-training-pipeline]]
