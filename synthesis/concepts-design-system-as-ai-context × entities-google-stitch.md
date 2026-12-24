---
title: 设计系统作为 AI 上下文 × Google Stitch
category: synthesis
tags:
  - ai-coding
  - design-systems
  - ai-context
  - stitch
  - synthesis
sources:
  - "[[concepts/design-system-as-ai-context]]"
  - "[[entities/google-stitch]]"
  - "[[concepts/design-md-shared-memory]]"
  - "[[concepts/design-md-anti-patterns]]"
  - "[[concepts/ai-tool-specialization]]"
  - "[[entities/awesome-design-md]]"
  - "[[skills/claude-code-token-optimization]]"
  - "[[skills/stitch-upload-design-md]]"
  - "[[projects/figwright/figwright]]"
  - "[[skills/claude-code-mcp-auth-patterns]]"
  - "[[concepts/design-md-format-spec]]"
  - "[[entities/google-labs-code-design]]"
created: 2026-09-05T07:00:00Z
updated: 2026-12-24T06:30:41Z
summary: 设计系统作为 AI 上下文(把 design tokens 外化成 agent 可读的 DESIGN.md 硬约束,并落进提示缓存前缀)× Google Stitch(Google Labs 的 Web 工具 stitch.withgoogle.com,Gemini 2.5 Pro,输出结构化 HTML/CSS + DESIGN.md,经远程 MCP 或 OAuth proxy 接入 agent)。2026-12-23 复核:Stitch 不是 Figma plugin 也不产出 Figma 原型;figwright 与 Stitch 是可串联而非复用协议;共现页 10→14。
provenance:
  extracted: 0.20
  inferred: 0.65
  ambiguous: 0.15
base_confidence: 0.55
lifecycle: draft
lifecycle_changed: 2026-09-05
tier: supporting
---

# 设计系统作为 AI 上下文 × Google Stitch

## The Connection

**设计系统作为 AI 上下文**(concepts/design-system-as-ai-context,2026-12-21 复核)是范式:把设计系统(颜色 token / 字号 / 布局规则)从"散落在 CSS 变量和人类脑中"外化成 agent 可读的 markdown / JSON(如 `DESIGN.md`),作为**硬约束输入**而不是模糊偏好;它还与提示缓存协同 —— DESIGN.md 放进项目根并由 CLAUDE.md 引用后自然落在缓存前缀,读成本只有重新计算的 1/10。

**Google Stitch**(entities/google-stitch,2026-10-27,`lifecycle: draft` / `base_confidence: 0.45`)是 Google Labs 的 **Web 工具**(`stitch.withgoogle.com`),由 Gemini 2.5 Pro 驱动,自然语言 → 屏幕 + 组件 + design system。它比"只输出好看截图"的 AI 设计工具多做两件事:**结构化 HTML/CSS 输出**(可直接喂给编码 agent)与 **`DESIGN.md` 导出**(颜色 token / typography scales / 布局规则,随项目携带)。**它不是 Figma plugin,也不产出 Figma 原型** —— 源页原话是「无须 Figma 技能,无须手调 auto-layout」;旧页写的「Figma plugin + Gemini 多模态 + MCP 协议 → 从设计 prompt 到 Figma 原型」与源页不符。

接入 agent 的两条路径:远程 MCP `https://stitch.googleapis.com/mcp` + `X-Goog-Api-Key` 头,或 OAuth + 社区 proxy `@_davideast/stitch-mcp`(直接 API token 约 1 小时失效,必须走 proxy 自动 refresh;项目根 `.env` 会与 proxy 冲突)。鉴权细节见 [[skills/claude-code-mcp-auth-patterns]]。

**共现规模(2026-12-23 重算)**:框架 `iter_pages` + `parse_vault_graph`(694 页)统计,同时链接两者的页面是 **14 个**(旧页写 10;含本页自身,不含自身为 13)。

## What This Synthesis Covers

- **DESIGN.md shared memory**(concepts/design-md-shared-memory,2026-12-23 批 7 已按 open-codesign 上游刷新):DESIGN.md 是 **open-codesign** 的 shared memory 文件,README 原话是 "Brand tokens and design-system decisions become editable files, not model memory.";**源里没有 DESIGN.md 的 schema**,该页的字段清单与示例是示意。所以"设计决策也编译成可机读 markdown"这条成立,但不要把它当成 Stitch 的 DESIGN.md 规范 —— Stitch 侧规范在 [[concepts/design-md-format-spec]] 与 [[entities/google-labs-code-design]]。
- **DESIGN.md anti-patterns**(concepts/design-md-anti-patterns)是该范式在文本层的失败模式:第 8 必备章节 "Do's and Don'ts" 用来挡 "AI taste" 漂移(渐变背景 / glassmorphism / emoji 装饰 / 蓝紫渐变高光 / 现场编 token);来源是第三方中文社区综述 + VoltAgent/awesome-design-md + google-labs-code/design.md。
- **AI 工具专业化分工**(concepts/ai-tool-specialization)把 Stitch 定位为视觉侧代表:Stitch = 视觉、Claude Code = 逻辑,通过 MCP 做协议级协作;两个上下文重叠越少 token 利用率越高,`DESIGN.md` 是这条原则的具体实现(共享一份硬约束文件,各自会话上下文保持精简)。
- **Awesome Design.md**(entities/awesome-design-md)是 DESIGN.md 范式的下游样本集:**74 个真实站点**的 DESIGN.md "inspired interpretation"(VoltAgent 维护,MIT,配套 getdesign.md 目录站),是 Stitch DESIGN.md 规范的最大下游样本集。
- **Claude Code Token 优化**(skills/claude-code-token-optimization):真实约束是**提示缓存**与 **MCP 工具定义本身占 token**(命令行优先于 MCP);Sachin Sharma 的经验值是 4–5 个会话烧光上下文、几乎全花在 padding / 间距 / 猜字体上,对策是让 DESIGN.md 落进缓存前缀。旧页写的「MCP 鉴权 token 与 AI 生成 token 的双层经济」把**凭证 token(API key / OAuth)**与 **LLM token 成本**混为一谈,源页没有这个说法。
- **Stitch 上传 DESIGN.md**(skills/stitch-upload-design-md)是该范式的具体 skill 化:把本地 `.stitch/DESIGN.md` 上传到 Stitch 项目(API Key `AQ.` 前缀,含 Auto Mode 凭证检测的绕过办法);但它的源已丢(`sources: gone:dayfold/.stitch/designs/stitch-use.txt`),`tier: peripheral`（2026-12-24 核实：dayfold `.stitch/` 下仅剩 `DESIGN.md`，git 历史无该路径，源不可恢复）。

## Strongest Objection

> "Stitch 只是 Figma + Gemini 的 UI 包装,没有真正的"AI 消费设计系统"创新 — 把 design tokens 当 JSON 喂给 LLM 任何团队都能做,算不上范式突破。"

### Testable 反驳

1. **MCP 集成是范式级的**:Stitch 不是把 tokens 当 JSON 喂,而是提供官方托管的远程 MCP 端点(`https://stitch.googleapis.com/mcp` + `X-Goog-Api-Key`)与 OAuth + 社区 proxy 两条接入路径,让 agent 在协议层取屏幕与设计系统;鉴权细节见 [[skills/claude-code-mcp-auth-patterns]](旧页写的"参考 entities/claude-code 描述"指向的不是鉴权页)。
2. **DESIGN.md 样本集**:awesome-design-md(74 站点)是 Stitch DESIGN.md 规范的最大下游样本集 —— 这条有源页支撑;但"规范 → 产品 → 样本 → 校准规范"的**飞轮**是推断,源页只说了"最大下游样本集",没有写校准回路。相关对照见 [[synthesis/concepts-design-md-format-spec × entities-awesome-design-md]]。
3. **figwright 是可串联而非复用协议**:`projects/figwright` 是**独立的 Figma 双向 MCP server**(`@figwright/mcp`,147 个 MCP tool,Figma 端 plugin + 本地 WebSocket relay,leader/follower 选举),与 Stitch 无关;figwright 页自己写的是「Stitch 是 AI 生成设计,Figwright 是 design ↔ code 双向,两者**可串联**(用 Stitch 出设计 → 用 Figwright 落代码,或反向)」。旧页写的"把 Stitch 协议复用到 Claude Code → Figma 的反向 codegen 链路"与源页不符。

## 本次复核(2026-12-23)修掉的硬错误

1. Stitch 的形态:旧页写「Figma plugin + Gemini 多模态 + MCP 协议 → 从设计 prompt 到 Figma 原型」,源页写的是 Web 工具 + Gemini 2.5 Pro + 结构化 HTML/CSS + DESIGN.md 导出,且明确"无须 Figma 技能"。
2. token 经济:旧页写「MCP 鉴权 token 与 AI 生成 token 的双层经济」,把凭证 token 与 LLM token 成本混为一谈;源页给的是提示缓存(1/10 读成本)+ MCP 工具定义占 token。
3. figwright:旧页写"把 Stitch 协议复用到 Claude Code → Figma 的反向 codegen",源页写的是独立的 Figma 双向 MCP server,与 Stitch **可串联**。
4. DESIGN.md shared memory 的归属:该页 2026-12-23 已按 open-codesign 刷新,讲的是 open-codesign 的 shared memory(且源无 schema),不是 Stitch 的 DESIGN.md 规范。
5. 共现页数 10 → **14**(框架重算,694 页)。

## 未核实 / 未解决

- Stitch 是否仍是实验性、API 是否已收费:源页只到「截至 2026 年 4 月仍是实验项目,API 免费但会变」,2026-12 未复核;`entities/google-stitch` 本身是 draft / 0.45。
- Stitch 的 DESIGN.md 与 open-codesign 的 DESIGN.md 是否同一 schema:本地源没有对齐,Stitch 侧规范看 [[concepts/design-md-format-spec]] 与 [[entities/google-labs-code-design]]。
- 「第一个大规模实现该范式的 AI 设计工具」在本地源里没有依据,已从正文删除。
- `skills/stitch-upload-design-md` 的源已丢(`gone:`),该 skill 的操作步骤无法回放核对。

## Related Pages

- [[concepts/design-system-as-ai-context]]
- [[entities/google-stitch]]
- [[concepts/design-md-shared-memory]]
- [[concepts/design-md-anti-patterns]]
- [[concepts/ai-tool-specialization]]
- [[entities/awesome-design-md]]
- [[skills/claude-code-token-optimization]]
- [[skills/stitch-upload-design-md]]
- [[projects/figwright/figwright]]
- [[projects/dayfold/references/stitch-design-system]]
- [[concepts/design-md-format-spec]] — Stitch 侧 DESIGN.md 的 schema 与章节
- [[entities/google-labs-code-design]] — 官方规范仓库(DESIGN.md schema + lint CLI)
- [[skills/claude-code-mcp-auth-patterns]] — 远程 MCP / OAuth proxy 两条鉴权路径
- [[misc/web-medium-com-devsecops-ai-how-google-stitch-claude-codes-mcp-integration]] — 实操来源原文
- [[synthesis/Research: DESIGN.md 工作流]] — DESIGN.md 生态的综合研究页
- [[synthesis/concepts-design-system-as-ai-context × entities-claude-code]] — 同一范式的消费侧(Claude Code)

## Provenance Note

本合成基于 vault 共现页面的模式归纳;共现数在 2026-12-23 用框架 `iter_pages` + `parse_vault_graph`(694 页)重算为 **14**(旧页写 10;`co=15 顶级未覆盖对` 是 2026-09-05 的口径,已过时)。Strongest Objection 来自"Stitch 是 UI 包装"的常见质疑;3 个 testable 反驳里,MCP 接入与 74 站点样本集有源页支撑,"校准飞轮"是推断,figwright 一条已按源页改正(可串联而非复用协议)。`base_confidence: 0.55` 保留:范式-产品合成推断成分高,且 `entities/google-stitch` 本身是 draft / 0.45。
