---
title: "Research: Kimi K3"
category: synthesis
tags: [chinese-ai, open-source, large-scale-model, research]
sources:
  - "https://artificialintelligence-news.com/2025/07/kimi-k3-3-trillion-parameters/"
  - "https://artificialintelligence-news.com/2025/07/kimi-k3-deepseek-western-compute/"
  - "https://the-decoder.com/kimi-k3/"
  - "https://huggingface.co/moonshotai/Kimi-K3"
  - "https://www.kimi.com/"
  - "https://www.kimi.com/blog/kimi-k3"
  - "https://www.youtube.com/watch?v=8_JZehVSRAI"
created: 2026-07-23T08:00:00Z
updated: 2026-12-23T10:00:35Z
summary: >-
  Kimi K3 研究综合（2026-12-23 对照官方博客与 HF model card 重刷）：全球首个 3T 级开权重
  原生多模态 agentic 模型，2.8T 参数 MoE（896 专家激活 16 个 / 104B 激活），KDA + AttnRes
  + Stable LatentMoE，MXFP4 QAT，1M 上下文；Code Arena: Frontend 1,679 分领先但多数编码基准
  落后 Fable 5 / GPT-5.6 Sol，官方自承用户体验仍有明显差距。
provenance:
  extracted: 0.86
  inferred: 0.10
  ambiguous: 0.04
base_confidence: 0.70
lifecycle: reviewed
tier: core
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照 kimi.com 官方博客、HF moonshotai/Kimi-K3 model card、YouTube 8_JZehVSRAI、the-decoder Kimi K3 专题文章核实重写；删掉硬错误（代码评测第一→仅 Code Arena Frontend 领先；DeepSeek V4 Pro 对比；Anthropic 禁令；6.3x 解码加速；LiveBench/Artificial Analysis 分数），补入完整架构规格表、评测明细、官方 Limitations 与定价"
---

# Research: Kimi K3

## 概览

[[entities/kimi-k3]] 是 [[entities/moonshot-ai]] 的大语言模型。**2026 年 7 月中旬公告**（官方博客与 the-decoder 均称 "initial announcement in mid-July 2026"），**2026-07-27 开权重**（官方博客预告 "The full model weights will be released by July 27, 2026"；the-decoder 2026-07-27 报道确认权重与技术报告同日发布）。

官方定位（HF model card 首段）：

> Kimi K3 is an open-weight, native multimodal agentic model and our most capable model to date. It is a 2.8T-parameter model built on Kimi Delta Attention (KDA) and Attention Residuals (AttnRes), with native vision capabilities and a 1-million-token context window. It is the world's first open 3T-class model.

**核心发现**：K3 用**架构创新**弥补**算力限制**——KDA + AttnRes + Stable LatentMoE（896 专家激活 16 个）+ MXFP4 量化感知训练，使 2.8T 参数模型在算力受限环境下仍可运行；官方声称相对 K2 获得约 **2.5× 的整体 scaling efficiency** 提升。但**它并不是全面领先**：在官方自己的评测表里，K3 只在部分 agentic / vision 项目上领先，多数编码与知识基准仍落后 Claude Fable 5 与 GPT-5.6 Sol，且官方在 Limitations 里明确承认用户体验存在「noticeable gap」。

## 架构规格（HF model card「Model Summary」，2026-12-23 抓取）

| 项 | 值 |
| --- | --- |
| Architecture | Mixture-of-Experts (MoE) |
| Total Parameters | **2.8T** |
| Activated Parameters | **104B** |
| Number of Layers | 93（其中 Dense Layers = 1） |
| Attention-Layer Composition | **69 KDA + 24 Gated MLA** |
| Attention Hidden Dimension | 7168 |
| Number of Attention Heads | 96 |
| Latent MoE Dimension | 3584 |
| MoE Hidden Dimension (per Expert) | 3072 |
| Number of Experts | **896** |
| Selected Experts per Token | **16**（稀疏率 ~1.8%） |
| Number of Shared Experts | 2 |
| Vocabulary Size | 160K |
| Context Length | **1,048,576**（1M） |
| Attention Mechanism | KDA & Gated MLA |
| Activation Function | SiTU-GLU |
| Vision Encoder | **MoonViT-V2**（401M 参数） |
| Quantization | **MXFP4 weights / MXFP8 activations**（quantization-aware training） |
| Modality | Text, Image |
| License | **Kimi K3 License**（代码仓库与权重同） |

**MoE 稀疏度与效率**：官方博客写 *"scales up MoE sparsity with a Stable LatentMoE framework that activates 16 out of 896 experts — yielding an approximate 2.5× improvement in overall scaling efficiency over Kimi K2"*。the-decoder 2026-07-27 转述为「Moonshot AI claims the new architecture delivers 2.5 times more intelligence per unit of compute」。

**架构组件语义**（官方博客 Architecture 段）：

- **KDA（Kimi Delta Attention）** —— 为 scaling attention 提供高效基础
- **AttnRes（Attention Residuals）** —— *"selectively retrieves representations across depth rather than accumulating them uniformly"*（有选择地跨深度提取表示，而非均匀累积）
- **Stable LatentMoE** —— 16/896 专家激活；配套 **Quantile Balancing**（直接从 router score 分位数推导专家分配，消除启发式更新与敏感的超参数）、**Per-Head Muon**（把 Muon 扩展为逐 attention head 独立优化）、**SiTU**（Sigmoid Tanh Unit）、**Gated MLA**

**量化与部署**：

- QAT 从 **SFT 阶段**就开始，MXFP4 权重 + MXFP8 激活，理由是 *"for broad hardware compatibility"*
- 为防专家失衡拖垮大 expert-parallel 规模下的吞吐，引入「fully balanced expert-parallel training method with static shapes and no host synchronization on the critical path」
- **官方推荐部署形态：64 张以上加速卡的 supernode 配置**
- KDA 给传统 prefix caching 带来新挑战，官方已向 **vLLM 社区**贡献对应实现（随模型发布）
- 官方推荐推理引擎：**vLLM / SGLang / TokenSpeed**

## 关键发现

### 评测：只在部分项目领先（重要修正）

官方 model card 的对比对象是 **Claude Fable 5（max, w/ fallback）/ GPT-5.6 Sol（max）/ Claude Opus 4.8（max）/ GPT-5.5（xhigh）/ GLM-5.2（max）**。逐项看（K3 / Fable 5 / GPT-5.6 Sol）：

**Coding**（K3 多数落后）

| 基准 | K3 | Fable 5 | GPT-5.6 Sol |
| --- | --- | --- | --- |
| DeepSWE | 67.5 | 70.0 | **73.0** |
| ProgramBench | **77.8** | 76.8 | 77.6 |
| Terminal-Bench 2.1 | 88.3 | 88.0 | **88.8** |
| FrontierSWE | 81.2 | **86.6** | 71.3 |
| SWE-Marathon | **42.0** | 35.0 | 39.0 |
| PostTrainBench | 36.6 | **41.4** | 34.6 |
| MLS-Bench-Lite | 48.3 | **49.9** | 46.2 |
| SciCode | 58.7 | **60.2** | 56.1 |
| Kimi Code Bench 2.0（自研） | 72.9 | **76.9** | 64.8 |

**Reasoning & Knowledge**：GPQA Diamond 93.5（与 GPT-5.5 并列最高）/ CritPt 23.4（**垫底之一**，GPT-5.6 Sol 32.3）/ AA-LCR 74.7（最高）/ HLE-Full 43.5 / 56.0（Fable 5 为 53.3 / 63.0）。

**Agentic**（K3 相对最强的一档）：BrowseComp **91.2**（最高）、DeepSearchQA F1 **95.0**（最高）、ResearchRubrics **76.2**（最高）、MCPMark-Verified **94.5**（最高）、AutomationBench **30.8**（最高）、τ³-Banking **33.4**（最高）、Harvey Lab-AA **94.6**（最高）、SpreadsheetBench 2 **34.8**（最高）；但 GDPval-AA v2 Elo 1686（落后 Fable 5 的 1747 与 GPT-5.6 Sol 的 1736）、Agents' Last Exam 28.3（落后 Opus 4.8 的 29.6）、OSWorld 2.0 58.3（落后 Fable 5 的 66.1）、Legal Research Bench 44.2（落后 Fable 5 的 49.5）。

**Vision**：OmniDocBench **91.1**（最高）、Video-MME (w. sub) **90.0**（最高）、MMVU **82.1**（最高）；但 WorldVQA ForceAnswer 51.0（落后 Fable 5 的 56.7）、BabyVision w/ python 85.7（落后 Fable 5 的 90.5）。

### 前端代码领先是真的，但只是「前端」这一项

the-decoder（2026-07-19）报道：在 **Code Arena: Frontend** 基准（按人类偏好评分排名）上，Kimi K3 得分 **1,679**，击败 Claude Fable 5（1,631）、GPT-5.6 Sol（1,618）以及所有其他受测模型，**这是首次有中国模型在该基准登顶**。同一篇文章同时指出 K3 在高难度数学上大幅落后：据 **Epoch AI** 数据，K3 在 **FrontierMath Tier 4**（该基准最难的专家级数学题）上准确率仅约 **39%**，而 OpenAI 与 Anthropic 的模型在某些情况下接近 **90%**。

### 官方自承落后

官方博客 Limitations 段：

> Despite being a highly competitive model overall, K3 nonetheless exhibits a noticeable gap in user experience compared with Claude Fable 5 and GPT 5.6 Sol.

同段还有两条**工程上必须知道**的限制：

1. **Sensitivity to thinking history** —— K3 在 preserved thinking history 模式下训练。若 agent harness 没有把全部历史 thinking 内容原样传回，或把一个正在用别的模型的会话中途切到 K3，生成质量可能变得**极不稳定**。官方建议使用验证过兼容性的 harness（如 Kimi Code），并避免在会话中途切到 K3。
2. **Excessive proactiveness** —— K3 训练强调长程困难任务，遇到小问题或用户意图模糊时可能**替用户做意外决定**。需要在 system prompt 或 `AGENTS.md` 里施加更明确的行为约束。

### 定价与缓存

官方博客 Availability 段：**$0.30/MTok 缓存命中输入、$3.00/MTok 缓存未命中输入、$15.00/MTok 输出**。同段：*"Powered by Mooncake's disaggregated inference architecture, the official Kimi API achieves a cache hit rate above 90% in coding workloads."*（即实际编程负载的平均输入成本远低于标价）。

### 模型使用约束（HF model card）

- K3 **始终开启 thinking**，返回 `reasoning_content`
- `reasoning_effort` 支持 `"low"` / `"high"` / `"max"`（默认 `"max"`）；发布时默认 max，low/high 模式在后续更新中引入
- 多轮对话与工具调用时，**必须把 API 返回的完整 assistant message（含 `reasoning_content` 与 `tool_calls`）原样传回 `messages`**，不能只传 `content`
- API：`platform.kimi.ai` 选 `kimi-k3`，提供 OpenAI / Anthropic 兼容接口
- 官方推荐 agent 框架：**Kimi Code CLI**（终端里用 `/model` 选 K3）

### 能力案例（官方博客）

- **GPU Kernel 优化** —— 4 个任务横跨 AttnRes、KDA 与一个 512-head-dimension MLA kernel，跑在 NVIDIA Hopper GPU 与「另一家厂商的 GPGPU」上，每个模型有最多 24 小时独立 profile / 重写 / benchmark。结论：K3 与 Fable 5（带 fallback）**竞争力相当**，并**大幅超过** Opus 4.8、GPT 5.6 Sol、GPT 5.5。官方注明 Fable 5 结果由第三方测得、可能含 fallback 行为。K3 开发后期，团队的大部分 kernel 优化工作已由早期版 K3 承担。
- **MiniTriton（从零写 GPU 编译器）** —— *"a compact Triton-like compiler with its own tile-level IR layer over MLIR, optimization passes, and a PTX code-generation pipeline"*。在支持的 roofline 基准上性能与 Triton、torch.compile 持平或更好，**在部分负载上超过 Triton**；并能维持端到端 nanoGPT 训练的稳定收敛（loss 曲线紧贴参考实现、仅有轻微偏离）。
- **48 小时自主芯片设计** —— 用开源 EDA 工具在 **Nangate 45nm** 库上，**单次 48 小时自主运行**完成建、优化、验证。芯片面积 **< 4 mm²**，**100 MHz** 收敛时序，仿真下 **8,700+ tokens/s** 解码吞吐，含 **1.46M 标准单元、0.277 MB SRAM、INT4 MAC 阵列（带融合反量化）**。
- **科研复现** —— 复现计算天体物理的 I–Love–Q 普适关系：交叉验证 20+ 篇论文、实现完整数值管线、评估 300+ 状态方程、找出已发表公式中的不一致、生成 3,000+ 行 Python 代码并产出可交互 HTML dashboard。官方称这通常需要一位资深研究者 1–2 周，K3 约 2 小时完成。
- **知识工作** —— ASIC 行业报告案例：*42 years of the ASIC industry*，通过 **120+ 轮递归自我改进**生成，**2.8k+ 次网页搜索/抓取 + 1.1k+ 次终端数据拉取**，横跨 **11k+ 页、87 份季报与 99 份原始 PDF**。另有 GWTC-5 引力波分析（**391 个事件、20+ 并发 subagent、7 张科学可视化、2 张表、10+ 篇文献综述**）与聚变行业报告。
- **视频编辑 / 动效** —— K3 用 56 段素材剪出自己的预告片（片段选择、动作匹配剪辑、帧级节拍同步、音频处理、多轮修订）；官方称这类高密度短视频通常需要资深剪辑师 1–2 个工作日。
- **Widgets / Dashboard** —— Kimi Work 3.1.0+（Windows 与 Apple silicon Mac）新增两个特性：Widgets（在对话内生成可交互组件，可连本地数据或外部插件持续更新）与 Dashboard（把常用 widget 汇成持久个性化视图）。

### 越狱

零度解说的实测视频标题即写明「100%开源，模型已被越狱」（发布于 **2026-07-20**，截至 2026-12-23 抓取为 **183,045 次播放**，频道 **零度解说** 1.16M 订阅）。源未给出越狱的具体原理或 Moonshot 的修复计划。

## 核心概念

- [[concepts/mixture-of-experts]] — K3 的基础架构；MoE 的"算力低、内存高"权衡解释了 K3 的可行性与部署门槛
- [[concepts/kimi-delta-attention]] — 推理端优化；解决 MoE 超大模型在长上下文下的内存爆炸问题
- [[concepts/llm-speculative-decoding]] — 相关推理加速思路（K3 未采用，但可对比）
- [[concepts/prompt-caching]] — 与 Delta Attention 互补的跨请求 KV 复用方案

## 相关实体

- [[entities/kimi-k3]] — 模型详细技术规格、基准、定价、已知限制
- [[entities/moonshot-ai]] — 开发商；K 系列发展路线；技术理念（架构创新 > 暴力算力）

## 矛盾与开放问题

### 已知矛盾

1. **SWE Marathon 基准可信度**：K3 领先结论（42.0 vs Fable 5 的 35.0）中，官方脚注披露 *"Claude Fable 5 hit fallbacks on 35% of the tasks in our evaluation, which may have negatively impacted its measured performance"*。若移除 fallback，对比结果未知。同一份脚注还说明该评测基于「H20-calibrated branch」的官方 v1.1 任务（Docker 镜像、性能门槛、GPU 任务的参考 oracle 都针对 H20 重校准，正确性与反作弊校验器未变）。
2. **"开源" vs "开权重"**：媒体普遍称 K3 为"开源"（零度解说标题即「100%开源」），HF model card 的措辞是 **open-weight**；license 是自定义的 **Kimi K3 License**（代码仓库与权重同一 license），并非 OSI 认可的开源许可。the-decoder 2026-07-27 报道：除权重外 Moonshot 还开源了部分基础设施（高性能 attention kernel、MoE 通信库、大规模运行 AI agent 的工具），技术报告在 GitHub。
3. **"3T 级" vs "2.8T"**：官方同时使用 "world's first open 3T-class model" 与 "first open model to reach 2.8 trillion parameters" 两种说法——「3T 级」是分档表述，实际参数 2.8T。

### 开放问题

- Delta Attention 的实际内存压缩曲线（真实场景可重现性）
- MXFP4 QAT 对代码生成、推理任务的质量损失量化
- 官方推荐「64+ 加速卡 supernode」之外的部署可行性；权重下限与长上下文内存需求的具体数字
- MiniTriton 的开源状态和实际可复现性（官方未明确是否开放代码）
- 越狱漏洞的具体原理及 Moonshot 的修复计划
- 技术报告发布后的独立复现（the-decoder 提到英国 Cyber Institute 的独立测试发现其网络攻击能力远落后于前沿模型）
- Agents' Last Exam 上 K3 与 Fable 5 的对比无法直接读：HF 表格里 Fable 5 那格标 `†`，脚注说明 *"The Claude Fable 5 entry runs at xhigh effort with 40% of tasks annotated as downgraded"*

### 结构性矛盾

- **开权重的基础设施独立性叙事 vs 部署现实**：2.8T 参数 + 1M 上下文 + 官方推荐的 64+ 卡 supernode，使真正的自托管是数据中心级承诺，多数企业仍需依赖云服务商
- **"2.5× scaling efficiency" 是官方自述**，未给出可独立复现的测量口径

## 时间线

| 日期 | 事件 |
| --- | --- |
| 2026-07 中旬 | Kimi K3 正式公告（the-decoder 称 "initial announcement in mid-July 2026"） |
| 2026-07-16 | FrontierSWE dominance score 重算基准日（官方脚注） |
| 2026-07-19 | the-decoder 报道 Code Arena: Frontend 1,679 登顶 + FrontierMath Tier 4 仅约 39% |
| 2026-07-20 | 零度解说发布实测视频（标题含「模型已被越狱」）；the-decoder 报道 Moonshot 因 GPU 需求在 48 小时内打满而暂停新订阅 |
| 2026-07-23 | 官方评测引用的 Artificial Analysis 分数快照日（多处脚注 "as of July 23, 2026"） |
| 2026-07-24 | the-decoder 报道 K3 在网络攻击利用上大幅落后前沿美国模型 |
| **2026-07-27** | 开权重 + 技术报告 + 部分基础设施发布（官方博客原计划日，the-decoder 同日确认） |
| 2026-12-23 | 本次刷新（HF 页面显示 "Downloads last month 342,816"） |

## 信息来源

- [[references/kimi-k3-official-blog]] — Kimi 官方发布博客（一手来源，代码案例、架构细节、基准注释最权威）
- [[references/kimi-k3-technical-overview]] — AI News 技术深度分析（第三方）
- [[references/kimi-k3-geopolitical-context]] — 地缘政治与市场背景分析
- [[references/kimi-k3-video-review-lingdu]] — 零度解说实测视频（能力演示、基准对比、越狱）
- [[references/kimi-k3-video-analysis-reportify]] — 哈佛老徐深度分析（Kimi 官方原文、Anthropic 禁令、国产芯片路径）
- HuggingFace `moonshotai/Kimi-K3` model card — 官方架构规格表、完整评测表、脚注与 License（2026-12-23 抓取）
- the-decoder.com Kimi K3 专题（`/tag/kimi-k3/`）— 2026-07-19 / 2026-07-27 等报道
- kimi.com/blog/kimi-k3 — 官方技术博客（`www.kimi.com` 会 302 到 `www.kimi.ai`）

## 源未覆盖（勿当结论用）

本次刷新中，以下断言在**可核实的 5 个源**（官方博客、HF model card、YouTube 视频页、the-decoder Kimi K3 专题文章、kimi.com 首页）里找不到依据，或与源冲突，已从正文移出：

- **「代码评测第一」** —— 硬错误。官方评测表里 K3 在 9 项编码基准中只领先 ProgramBench 与 SWE-Marathon，其余 7 项落后 Fable 5 或 GPT-5.6 Sol。领先的是 **Code Arena: Frontend** 这一项（1,679 vs 1,631 / 1,618）。
- **「Chatbot Arena Frontend Code 1,679 分」** —— 基准名错误，the-decoder 原文是 **Code Arena: Frontend**（按人类偏好评分）。
- **「超过 DeepSeek V4 Pro（1.6T）约 75%」** —— 源未提及 DeepSeek V4 Pro。
- **「Delta Attention 解码速度最高提升 6.3×」** —— 源未给出 6.3× 这个数字。
- **「LiveBench 性价比中游：每成功任务成本 $0.379」** —— 源未提及 LiveBench 或该成本数字。
- **「Artificial Analysis 综合排名第 3：56 分（Fable-5 60 / GPT-5.6-Sol 59），9 项综合评测」** —— 源未给出该综合分；官方只在脚注里说明部分分数引自 Artificial Analysis（快照日 2026-07-23）。
- **「Agent 虚拟机亮点：内置 Windows XP / macOS 27 浏览器模拟器（windows-xp.kimi.site / macos27.kimi.page）」** —— 源未提及。
- **「3D 内容生成强项：单次 prompt 可生成可交互 3D 场景（开放世界、发动机演示、历史建筑复原）」** —— 官方博客只说 K3 结合 3D 推理 + 编码 + 视觉把概念/图像/视频变成可玩交互体验，并提到 "vision in the loop"；具体场景清单来自视频，本次无法核实。
- **「Anthropic Fable-5 禁令（2026-06-12）：美国政府强制禁止 Anthropic 向所有外国用户提供 Fable-5/Mythos-5」** —— 源未提及该禁令；官方评测只反复出现「Fable 5 with fallback / hit fallbacks」的表述。
- **「国产芯片全球化路径：4-bit 低精度开权重 → 昇腾/壁仞/摩尔线程适配 → 全球部署机会」** —— 官方只说 MXFP4 QAT 是「for broad hardware compatibility」，未点名任何国产芯片厂商。
- **「4-bit QAT 将权重压至 1.4TB」** —— 源未给出 1.4TB；该数字可由 2.8T × 4 bit 算术推出，但官方未如此表述。
- **「安全对齐薄弱：发布即被越狱，2026-07-20 已有公开越狱教程」** —— 视频标题支持「模型已被越狱」与 2026-07-20 这个日期，但「公开越狱教程」的具体内容本次无法核实（视频正文未抓取）。

### 本次抓取失败的源

- `artificialintelligence-news.com/2025/07/kimi-k3-3-trillion-parameters/` —— 直连返回连接失败；`r.jina.ai` 代理被站点 CAPTCHA（`/.well-known/sgcaptcha/`）拦截；Wayback CDX 查询返回空、archive.org 当时返回 "Temporarily Offline"。**该源的全部断言无法核实。**
- `artificialintelligence-news.com/2025/07/kimi-k3-deepseek-western-compute/` —— 同上。**该源的全部断言无法核实。**
- `the-decoder.com/kimi-k3/` —— 该 URL 已 404 并回落到站点首页；改用同站 `/tag/kimi-k3/` 专题下的具体文章（2026-07-19 / 2026-07-27）作为替代。
- `www.youtube.com/watch?v=8_JZehVSRAI` —— 页面为 JS 渲染，仅取得标题、频道、发布时间、播放数；**视频正文内容无法核实**。

因此本页 `base_confidence` 取 0.70（源部分不可达），而非源完整核实时的 0.78–0.88。
