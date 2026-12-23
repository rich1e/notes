---
title: >-
  Sebastian Raschka — Build a Large Language Model (From Scratch)
category: references
tags: [llm, book, education]
sources:
  - "https://github.com/rasbt/LLMs-from-scratch"
  - "https://www.manning.com/books/build-a-large-language-model-from-scratch"
source_url: "https://github.com/rasbt/LLMs-from-scratch"
created: 2026-07-27T07:30:00Z
updated: 2026-12-23T10:00:35Z
summary: >-
  Raschka 的「Build a Large Language Model (From Scratch)」Manning 书（2024-09，368 页，ISBN 9781633437166）与同名官方代码仓库（2026-12-23 实测 110,414 stars），从零用 PyTorch 实现 GPT 全流程：数据 → 注意力 → 模型 → 预训练 → 指令微调；仓库持续追加 bonus 章节与一套姊妹续作《Build A Reasoning Model (From Scratch)》。
provenance:
  extracted: 0.92
  inferred: 0.06
  ambiguous: 0.02
base_confidence: 0.86
lifecycle: reviewed
tier: core
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照仓库 README 与 Manning 书页逐条刷新；修正 stars 数量级错误、PyTorch 与分布式训练的相反结论、Gradio 无源等断言，移入源未覆盖小节"
---

# Sebastian Raschka — Build a Large Language Model (From Scratch)

## URL

- GitHub: https://github.com/rasbt/LLMs-from-scratch
- Manning: https://www.manning.com/books/build-a-large-language-model-from-scratch

## 内容概述

Manning 2024 年 9 月出版的实战书（ISBN 978-1633437166，368 页，黑白印刷；Manning 页面列出繁体中文、德、意、日、韩、波兰、俄、简体中文、西班牙文译本）。GitHub 仓库是书的**官方代码仓库**，持续迭代加入新架构与新主题。

书的定位（README 原话）：从零开始一步步写代码，理解 LLM 内部如何工作；书里训练与开发小型可用模型的方法**镜像了打造 ChatGPT 这类大规模基础模型的做法**，并且包含加载更大预训练模型权重做微调的代码。**全书用 PyTorch 从零实现，不使用任何外部 LLM 库**。

## 章节结构（provenance: extracted，README 表格原样）

**Setup & Preliminaries**
- Setup recommendations（Python / 包安装 / 可选 Docker 环境）
- Ch 1: Understanding Large Language Models（无代码）

**主体**
- Ch 2: Working with Text Data — `ch02.ipynb` + `dataloader.ipynb` + 练习答案
- Ch 3: Coding Attention Mechanisms — `ch03.ipynb` + `multihead-attention.ipynb` + 练习答案
- Ch 4: Implementing a GPT Model from Scratch — `ch04.ipynb` + `gpt.py` + 练习答案
- Ch 5: Pretraining on Unlabeled Data — `ch05.ipynb` + `gpt_train.py` + `gpt_generate.py` + 练习答案
- Ch 6: Finetuning for Text Classification — `ch06.ipynb` + `gpt_class_finetune.py` + 练习答案
- Ch 7: Finetuning to Follow Instructions — `ch07.ipynb` + `gpt_instruction_finetuning.py` + `ollama_evaluate.py` + 练习答案

**附录**
- A: Introduction to PyTorch（含 `DDP-script.py`，即分布式训练脚本）
- B: References and Further Reading（无代码）
- C: Exercise Solutions
- D: Adding Bells and Whistles to the Training Loop
- E: Parameter-efficient Finetuning with LoRA

## 配套资源（provenance: extracted）

- **17 小时 15 分钟的配套视频课**（Manning liveVideo），章节与小节结构镜像原书，可独立使用或配合代码跟练。
- **每章都有练习**：答案汇总在附录 C，对应 notebook 放在各章主目录（如 `ch02/01_main-chapter-code/exercise-solutions.ipynb`）。
- **免费 170 页 PDF**《Test Yourself On Build a Large Language Model (From Scratch)》，每章约 30 道问答题与解答。

## 增量扩展（provenance: extracted）

仓库在正文章节之外挂了大量 bonus 目录：

- **Ch 2**：BPE tokenizer 从零实现、各家 BPE 实现对比、embedding 层 vs 线性层的区别、dataloader 直觉、SimpleTokenizerV3 变体、基于 PyTorch tensor view 的滑动窗口数据加载。
- **Ch 3**：高效多头注意力实现对比、理解 PyTorch buffers。
- **Ch 4**：FLOPs 分析、**KV Cache**、注意力替代方案（**Grouped-Query / Multi-Head Latent / Sliding Window / Gated DeltaNet / DeepSeek Sparse Attention (DSA) / Cross-Layer KV Sharing**）、**Mixture-of-Experts (MoE)**。
- **Ch 5**：替代权重加载方式、Project Gutenberg 预训练、学习率调度器、CPU 与 MPS 设备差异、预训练超参调优、预训练模型的交互界面、**GPT 转 Llama**、内存高效的权重加载、扩展 tiktoken BPE tokenizer、PyTorch 训练提速技巧；以及「从零实现各架构」专区：**Llama 3.2 / Qwen3（dense 与 MoE）/ Gemma 3 / Olmo 3 / Tiny Aya / Qwen3.5 / Gemma 4（E2B 与 E4B）**，另有「用其他 LLM 替换 Ch 5」的版本。
- **Ch 6**：不同层与更大模型的额外实验、50k IMDb 影评分类、垃圾邮件分类器交互界面。
- **Ch 7**：查近重复与构造被动句的数据工具、用 OpenAI API 与 Ollama 评估指令回复、用 Llama 3 + Ollama 生成指令微调数据集、用 reflection-GPT4 改进数据集、用 Llama 3.1 70B + Ollama 生成偏好数据集、**DPO 从零实现**、指令微调模型交互界面。

## 姊妹续作：Build A Reasoning Model (From Scratch)

README 明确说明《**Build A Reasoning Model (From Scratch)**》虽可独立阅读，但**可以视为本书的续作**：它从一个预训练模型出发，从零实现**推理时扩展（inference-time scaling）、强化学习、蒸馏**等推理能力提升方法。配套仓库的 bonus 内容按主题分：

- **Qwen3 基础**：源码走读、优化版 Qwen3。
- **评估**：verifier-based 评估（MATH-500）、多选评估（MMLU）、LLM 榜单评估、LLM-as-a-Judge。
- **推理扩展**：self-consistency、self-refinement。
- **强化学习**：**RLVR with GRPO 从零实现**。

## 先修要求（provenance: extracted）

- **最重要的先修是扎实的 Python 基础**（README 原话）。
- 有深度神经网络经验会让某些概念更熟悉（LLM 建立在这些架构之上）。
- **PyTorch 熟练度不是先修**，但熟悉基础很有帮助；新手可读附录 A 的简明 PyTorch 入门，作者另推荐自己的《PyTorch in One Hour》。

## 硬件要求（provenance: extracted）

正文章节的代码**设计为能在常规笔记本上于合理时间内跑完，不需要专门硬件**；同时会在有 GPU 时自动利用 GPU。

## 仓库事实（2026-12-23 实测）

- 110,414 stars / 17,084 forks / 16 open issues，默认分支 `main`，创建于 2023-07-23，最近推送 2026-12-17。
- 仓库 README 注明：因为对应的是一本纸质书，**当前不接受扩展正文章节代码的贡献**（会与纸质书产生偏差），以保持体验一致。
- 引用格式：Chicago「Raschka, Sebastian. *Build A Large Language Model (From Scratch)*. Manning, 2024. ISBN: 978-1633437166.」；README 另给出 BibTeX 条目。

## 局限性

- 仓库明确拒绝扩展正文章节代码的 PR，因此正文部分与纸质书严格对齐，扩展全在 bonus 目录。
- 附录 A 的分布式训练只有一个 `DDP-script.py`，属于入门级脚本；仓库 README 未出现 DeepSpeed / FSDP / Megatron / vLLM / TensorRT-LLM 等字样。

## 源未覆盖（勿当结论用）

以下断言在本次核实的两个源（仓库 README + Manning 书页）里**找不到依据**，已从正文删除：

- **「≈9k+ stars」**：实测为 110,414 stars（2026-12-23），量级差了一个数量级以上。
- **「UI：Gradio 界面（预训练 / 分类 / 指令微调）」**：README 只写了三处「Building a User Interface to Interact With ...」，**没有出现 Gradio**。
- **「不教 PyTorch 本身（要查附录 A）」**：README 的原话是 PyTorch 熟练度**不是**先修、附录 A 提供简明入门——与「不教」相反。
- **「截至 2025 仍未单独成章讲：分布式训练（DeepSpeed/FSDP/Megatron）」**：附录 A 明确含 `DDP-script.py`；README 未提及 DeepSpeed / FSDP / Megatron 是事实，但不能据此断言「未讲分布式训练」。
- **「截至 2025 仍未覆盖 RLVR」**：续作仓库明确含「RLVR with GRPO From Scratch」，已从局限性中删除。
- **「推理优化（vLLM/TensorRT-LLM）、agent/工具调用未覆盖」**：README 未出现这些词，属于「未见」而非「明确未覆盖」，已删除。
- **「Karpathy = 手写直觉，Raschka = 工程化实现，每行代码都在建立心智模型」**：本仓库 README 与 Manning 页均无此对比。
- **「普通笔记本可跑这一点是该书最重要的实用卖点」**：硬件要求是 README 事实，但「最重要的卖点」是价值判断。
- **「增量架构扩展使其长期保持新鲜度」**：bonus 目录清单是事实，「长期保持新鲜度」是价值判断。
- **「与 Stanford CS336 形成『工程实现 × 系统设计』对照」**：两个源都未提及 CS336。

## 关联

- [[entities/sebastian-raschka]]
- [[sources/andrej-karpathy-zero-to-hero]]
- [[sources/stanford-cs336-spring2025]]
- [[concepts/transformer-architecture]]
- [[concepts/llm-training-pipeline]]
