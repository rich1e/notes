---
title: >-
  Research: 学习 AI 大模型 — 系统化路径与资源地图
category: synthesis
tags: [llm, education, research, career]
sources:
  - "https://github.com/karpathy/nn-zero-to-hero"
  - "https://github.com/rasbt/LLMs-from-scratch"
  - "http://cs336.stanford.edu/spring2025/"
  - "https://speech.ee.ntu.edu.tw/~hylee/genai/2025-spring.php"
  - "https://github.com/Dakingrai/awesome-mechanistic-interpretability-lm-papers"
created: 2026-07-27T07:30:00Z
updated: 2026-12-23T10:00:35Z
summary: >-
  2026-12-23 对照五个上游源刷新的资源地图：Karpathy 8 讲视频仓库、Raschka 书与仓库、Stanford CS336 Spring 2025 课程构成三套互补资源；mech-interp 论文清单提供「打开黑箱」方向。其中 NTU 2025 春季课程页 404 不可核实，薪资、RAG/FT 决策顺序、四阶段时间预算等断言无源已移入源未覆盖小节。
provenance:
  extracted: 0.72
  inferred: 0.22
  ambiguous: 0.06
base_confidence: 0.68
lifecycle: reviewed
lifecycle_reason: "对照 karpathy / rasbt 仓库 README、CS336 官网与 mech-interp 清单刷新；NTU 2025 课程页 404 不可核实，删除薪资、RAG-FT 决策顺序、四阶段时间预算、o1/DeepSeek-R1 等无源断言并移入源未覆盖小节"
lifecycle_changed: "2026-12-23"
---

# Research: 学习 AI 大模型 — 系统化路径与资源地图

## Overview

本页在 2026-12-23 对照五个上游源重新核实。**四个源可完整核实**（Karpathy 仓库 README、Raschka 仓库 README + Manning 书页、Stanford CS336 Spring 2025 官网、mechanistic interpretability 论文清单仓库），**一个源不可达**（NTU 2025 春季生成式 AI 课程页返回 404，且 Wayback 无快照）。因此本轮只保留源能支撑的结论；原页里大量「共识性」断言（薪资区间、Prompt→RAG→FT 决策顺序、四阶段时间预算、o1/DeepSeek-R1 等）在本轮源内**找不到依据**，已移入 `## 源未覆盖（勿当结论用）`。

## Key Findings

### F1. 三阶段训练流程在课程侧被反复当作主框架（源支持）

CS336 Spring 2025 的日程里，Alignment 主题占三讲：**Alignment - SFT/RLHF**（5/20）、**Alignment - RL**（5/22）、**Alignment - RL**（5/27）；作业 5 名为 **Alignment and Reasoning RL**，要求「用监督微调与强化学习训练 LM 在解数学题时进行推理」，可选 Part 2 是实现并应用 DPO 之类的安全对齐方法。NTU 2024 春季《生成式AI導論》把 LLM 训练史讲成三阶段——「第一階段：自我學習，累積實力」「第二階段：名師指點，發揮潛力」「第三階段：參與實戰，打磨技巧（RLHF）」。两条独立课程线索都把 **预训练 → SFT → RL** 当作主干。

### F2. 三套资源构成互补坐标系（源支持）

- **Karpathy「Neural Networks: Zero to Hero」**——视频 + notebook，共 **8 讲**，从 micrograd 手写反向传播到 GPT 与 BPE tokenizer；先修最轻（第 1 讲原话：Python 基础 + 高中微积分的模糊记忆）。仓库 26,666 stars / 3,864 forks，**最近推送 2024-08-18**（README 是 2024 快照，结尾标 Ongoing...）。详见 [[sources/andrej-karpathy-zero-to-hero]]。
- **Raschka《Build a Large Language Model (From Scratch)》**——Manning 2024-09 出版，368 页，ISBN 9781633437166；仓库 110,414 stars / 17,084 forks（2026-12-23 实测）。Ch 1–7 + 附录 A–E，**正文代码设计为常规笔记本可跑、无需专门硬件、有 GPU 时自动用 GPU**；先修最重要的是**扎实的 Python**。另有 17 小时 15 分钟配套视频课、每章练习 + 170 页免费自测 PDF。详见 [[sources/sebastian-raschka-llms-from-scratch-book]]。
- **Stanford CS336 Spring 2025「Language Modeling from Scratch」**——Hashimoto 与 Liang 主讲，**5 学分、极度实现密集**（官方原话：学生要写的代码量至少比其他课多一个数量级，且给的脚手架极少）。5 次作业：**Basics**（tokenizer / 模型架构 / optimizer + 训一个最小 LM）、**Systems**（profile 与 benchmark、**自己用 Triton 实现 FlashAttention2**、做内存高效的分布式训练）、**Scaling**（理解 Transformer 各组件作用、查询训练 API 拟合 scaling law）、**Data**（把 Common Crawl 原始 dump 转成可用预训练数据，做过滤与去重）、**Alignment and Reasoning RL**。19 次课从 2025-04-01 到 2025-06-03，覆盖 tokenization、PyTorch 与 resource accounting、架构与超参、MoE、GPU、Kernels/Triton、Parallelism（两讲）、Scaling laws（两讲）、Inference、Evaluation、Data（两讲）、Alignment（两讲）与两场客座讲。详见 [[sources/stanford-cs336-spring2025]]。

三者**互不替代**：Karpathy 给手写直觉，Raschka 给可运行的工程实现，CS336 给系统视角（并行、Triton kernel、scaling law 拟合、数据清洗）。

### F3. 「打开黑箱」方向有现成的论文地图（源支持）

mechanistic interpretability 论文清单仓库按**分类法（taxonomy，Figure 1）**组织论文，并另给一份**新手路线图（Beginner's Roadmap，Figure 2）**，配套综述是 arXiv:2407.02646《A Practical Review of Mechanistic Interpretability for Transformer-Based Language Models》。清单分区为：Techniques、Evaluation、Findings and Applications（features / circuits / universality / model capabilities / learning dynamics / applications of MI）、Tools。

- **技术**一栏收录：logit lens、tuned lens、sparse probing、**SAE**（Towards Monosemanticity 的字典学习训练建议）、自动特征解释、mean-ablation 与 **path patching**、causal scrubbing、activation patching、ACDC、attribution patching（AtP / AtP*）、edge attribution patching（EAP）。
- **评估**一栏用 faithfulness / completeness / minimality / plausibility 四类指标。
- **induction heads 与 ICL**：清单把《In-context learning and induction heads》同时收在 circuits、universality、model capabilities、learning dynamics 四处——它论证了 induction heads 对 ICL 的重要性、跨多个 LM 的普遍性，以及训练早期 induction heads 形成与 ICL 能力同时陡升的「phase change」。
- **工具**一栏直接列出：**TransformerLens**、**CircuitsVis**、Neuronpedia、Transformer Debugger、LM Debugger、Neuroscope、Pyvene、nnsight、Penzai。
- 仓库事实（2026-12-23 实测）：279 stars / 20 forks，创建 2024-06-28，最近推送 2024-11-22；README 的 Updates 记「2024-07 完成第一轮论文收集」与「2024-06 仓库上线」。

### F4. 推理能力有一条从零实现的续作路径（源支持）

Raschka 仓库 README 明确《**Build A Reasoning Model (From Scratch)**》是本书的**续作**：从预训练模型出发，从零实现 **inference-time scaling、强化学习、蒸馏**。其配套仓库的 bonus 按主题分为 Qwen3 基础、**Evaluation**（verifier-based MATH-500、MMLU、LLM 榜单、LLM-as-a-Judge）、**Inference Scaling**（self-consistency、self-refinement）、**Reinforcement Learning**（**RLVR with GRPO**）。

### F5. 系统视角的门槛在 CS336 是明写的（源支持）

CS336 的先修要求逐条列出：**Python 熟练**（作业以 Python 为主，脚手架极少）、**深度学习与系统优化经验**（要求对 PyTorch 强熟悉、懂内存层次这类系统概念）、**大学微积分与线性代数**、**基础概率统计**、**机器学习基础**。官方还给出自学 GPU 参考价（单张 H100 80GB，**2025-06-06** 的报价）：RunPod $1.99–$2.99/小时、Lambda Labs $2.49–$3.29/小时、Paperspace $2.24/小时、Together $2.85/小时（最少 8 卡）；并建议先在 CPU 上验证实现正确性，再上 GPU 做训练（A1/A4/A5）或 benchmark（A2）。课程算力由 Together AI 赞助。

## Core Concepts

- [[concepts/llm-training-pipeline]] — 预训练 → SFT → RLHF/RLVR 三阶段（最重要的概念框架）
- [[concepts/llm-learning-path]] — 双轨选择 + 四阶段路径 + 时间预算 + 资源映射
- [[concepts/rag-vs-finetuning]] — Prompt vs RAG vs Fine-tuning 的决策矩阵
- [[concepts/test-time-compute]] — 2025 范式转向：推理时扩展 + RLVR
- [[concepts/mechanistic-interpretability]] — SAE、induction heads、circuit discovery
- concepts/transformer-architecture — 通用 Transformer 概念（已存在于 vault）
- [[concepts/mixture-of-experts]] — MoE 架构（已存在；CS336 第 4 讲与 Raschka bonus 均覆盖）
- concepts/scaling-laws — scaling law（CS336 第 9、11 讲与作业 3 覆盖）

## Entities & Tools

- [[entities/andrej-karpathy]] — Karpathy，Zero to Hero 系列作者
- [[entities/sebastian-raschka]] — Raschka，LLMs from Scratch 书/仓库作者
- [[entities/li-hongyi]] — 李宏毅，中文 ML/GenAI 课程主讲
- 工具（本轮源内可核实的部分）：
  - **TransformerLens** / **CircuitsVis** / **Neuronpedia** — mech-interp 清单 Tools 一栏明确列出
  - **PyTorch** / **Triton** — CS336 先修与第 6 讲（Kernels, Triton）、作业 2 明确要求
  - **Ollama** — Raschka Ch 7 bonus 用它做指令回复评估与数据集生成
  - HuggingFace Transformers / Datasets、vLLM、TensorRT-LLM、LangChain / LlamaIndex — **本轮四个可达源均未提及**，仅在此留名

## Contradictions & Open Questions

### C1. NTU 课程年份与内容无法核实

frontmatter 里的 `https://speech.ee.ntu.edu.tw/~hylee/genai/2025-spring.php` **返回 404**，Wayback CDX 对该精确 URL 无任何 statuscode:200 快照。同域下 `2024-spring.php`（Introduction to Generative AI 2024 Spring）可访问，其站内课程导航列出的是 **GenAI-ML 2025 Fall** 与 **Generative AI 2024 Spring**——**导航里没有「Generative AI 2025 Spring」这一项**。详见下方 `## 源不可核实（2026-12-23 实测）`。

### C2. 二手来源可信度判据（方法论，保留）

原页记录的判据仍成立：与多个独立来源交叉验证；优先 GitHub 仓库、Manning / Stanford 等可验证一手来源；对模糊二手汇编降低权重。本轮刷新本身就是按这条做的——凡是四个可达源里找不到的断言，一律移入源未覆盖小节。

## Sources Consulted

### 一手来源（高置信度）

- [[sources/andrej-karpathy-zero-to-hero|andrej-karpathy-zero-to-hero]] — Karpathy GitHub Zero to Hero 仓库
- sebastian-raschka-llms-from-scratch-book — Raschka LLMs from Scratch GitHub + Manning
- stanford-cs336-spring2025 — Stanford CS336 官方课程页面
- [[sources/dakingrai-mech-interp-papers|dakingrai-mech-interp-papers]] — Mechanistic Interpretability 论文清单

### 中文与教学来源（中等置信度）

- [[sources/li-hongyi-genai-2025|li-hongyi-genai-2025]] — 李宏毅 2025《生成式AI导论》课程大纲 —— **本轮 404 不可核实**，见 C1

### 二手汇编（低置信度，仅作背景）

- 知乎、CSDN、搜狐等中文社区的"大模型学习路线"文章——反复出现的**共识信息**已纳入正文；**独有信息**因无法一手验证未单独引用

## 学习路线总图（仅保留源可核实的资源映射）

```
[零基础] → Python + 数学基础
          ↓
        深度学习 + Transformer
          ↓ Karpathy Zero to Hero（8 讲，micrograd → makemore → GPT → tokenizer）
        LLM 全栈
          ↓ Raschka Ch 2-7（数据 → 注意力 → GPT → 预训练 → 分类微调 → 指令微调）
          ↓ + Raschka 附录 A（PyTorch 入门，含 DDP 脚本）/ 附录 E（LoRA）
        [分叉] ─── 工程 / 应用路径 ──── 研究路径
          CS336 作业 2（Systems：Triton FlashAttention2、分布式）
          + CS336 作业 4（Data：Common Crawl 过滤去重）
          + CS336 作业 1（Basics）
                            CS336 全部 5 次作业
                            + 作业 3（Scaling：拟合 scaling law）
                            + mech-interp 清单（SAE / path patching / induction heads）
                            + Raschka 续作（RLVR with GRPO、inference scaling）
```

## 源未覆盖（勿当结论用）

以下断言在本次可达的四个源里**找不到依据**，已从正文删除，仅在此留档（原页 F3/F4/F5/F6 与 C1–C3 的内容）：

- **「LLM Engineer vs LLM Scientist 是首要分叉」**：四个源都没有做这种双轨划分；CS336 只说明先修与实现强度。
- **「2025 薪资范围：Engineer $130K-$300K，Scientist $180K-$400K+」**：无源。
- **「LangChain / LlamaIndex / vLLM / HuggingFace / TensorRT-LLM」作为工具清单**：四个源均未提及。
- **「Prompt → RAG → Fine-tuning 的默认顺序；Fine-tuning 改行为、RAG 改知识」**：四个源均无。Raschka 仓库有 Ch 6 分类微调与 Ch 7 指令微调，CS336 有 SFT/RL，但**没有**这个决策顺序或「行为 vs 知识」的区分。
- **「Test-Time Compute 是 2024 末–2025 关键转向；代表 OpenAI o1/o3、DeepSeek-R1」**：o1 / o3 / DeepSeek-R1 在四个源里**完全没有出现**。可核实的只有 Raschka 续作覆盖 inference-time scaling / RL / 蒸馏 / RLVR with GRPO，以及 CS336 作业 5 的「Alignment and Reasoning RL」。
- **「RLVR 用可客观验证的奖励取代 RLHF 的人类反馈——更便宜、更稳定、更开源友好」**：四个源只有「RLVR with GRPO」这个条目名，没有这套优劣论证。
- **「四阶段路径 + 6 个月 800 小时时间预算（4-8 周 / 8-12 周 / 12-16 周）」**：无源，属原页自拟推荐。
- **「2025 边界：消费级 4090（24GB）能 FT 7B 模型 + QLoRA；新模型首发往往只在 API 上，存在 3-12 个月开源滞后」**：无源。
- **「CoT 是否真在推理」的学术争议（正方 o1/DeepSeek-R1 实证，反方 Anthropic interpretability 团队）**：四个源均无。
- **「中文学习者可以加 李宏毅 2025《生成式AI导论》作为概念地图（覆盖多模态、Agent、Test-Time Compute、AI 安全）」**：2025 页面 404；2024 春季课程确实覆盖 Agent（第 9 講）、AI 安全（第 13/14 講）、多模态（第 17/18 講影像生成 + GPT-4o 語音），但**未检索到 Test-Time Compute**，且年份不是 2025。
- **「Karpathy 2025 的『教科书』类比（读课本→做例题→做练习）已成为标准解释方式」**：Karpathy 仓库 README 停在 2024-08，无此内容。
- **「本次研究中部分 WebSearch 返回了虚构 URL / 错误年代（例如声称 2026 年的 roadmap.sh/llm-2026）」**：无法从本轮源核实，保留为方法论提醒而非事实。

## 源不可核实（2026-12-23 实测）

- `https://speech.ee.ntu.edu.tw/~hylee/genai/2025-spring.php` —— **HTTP 404**（http / https 两种协议均 404）。
- `https://r.jina.ai/<同上>` —— 代理返回 "Warning: Target URL returned error 404: Not Found"。
- `http://web.archive.org/cdx/search/cdx?url=speech.ee.ntu.edu.tw/~hylee/genai/2025-spring.php&output=json&filter=statuscode:200` —— 返回空数组 `[]`，**无任何快照**。
- 同域 `https://speech.ee.ntu.edu.tw/~hylee/genai/` 返回 **403**；`https://speech.ee.ntu.edu.tw/~hylee/` 返回 200（站点存活）。
- 因此**无法核实**的断言：NTU 2025 春季《生成式AI导论》是否存在、其课程大纲内容、是否覆盖多模态 / Agent / Test-Time Compute / AI 安全。
- 替代可核实线索（**不同年份，不能当作 2025 的证据**）：`https://speech.ee.ntu.edu.tw/~hylee/genai/2024-spring.php` 返回 200，标题为「Introduction to Generative AI 2024 Spring」，主讲 李宏毅；其站内导航列出 **GenAI-ML 2025 Fall** 与 **Generative AI 2024 Spring**，未见 2025 Spring。

## 关联

- [[synthesis/Research: chezmoi]] — 同一研究模式的早期示例
- [[synthesis/Research: Kimi K3]] — 同一研究模式的另一个示例
- [[concepts/llm-training-pipeline]]
- [[concepts/llm-learning-path]]
