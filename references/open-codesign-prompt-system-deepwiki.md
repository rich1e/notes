---
title: "open-codesign Prompt System & Design Skills — DeepWiki 4.2"
category: references
tags: [open-codesign, skill, prompt-system, deepwiki, progressive-disclosure]
sources:
  - "https://deepwiki.com/OpenCoworkAI/open-codesign/4.2-prompt-system-and-design-skills"
source_url: "https://deepwiki.com/OpenCoworkAI/open-codesign/4.2-prompt-system-and-design-skills"
created: 2026-08-24
updated: 2026-12-23T10:00:35Z
summary: DeepWiki 4.2 章（2026-08-15 生成，锚定 commit b94d7156）：系统提示是 packages/core/src/prompts/ 下版本化 Markdown 的确定性组合（WORKFLOW/PRE-FLIGHT/EDITMODE/TWEAKS/ANTI-SLOP 五模块，按 create/tweak/revise 模式装配）；skill 走 progressive disclosure——skill(name) 加载指令、scaffold() 加载起始代码；markdown skill 校验 schemaVersion 1 与 1536 字符描述上限；context-prune 是 8KB/200KB 双阈值的安全阀。
base_confidence: 0.85
provenance:
  extracted: 0.86
  inferred: 0.10
  ambiguous: 0.04
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照 deepwiki 4.2 章 2026-12-23 抓取版（Published 2026-08-15，锚定 commit b94d7156）核实重写；删掉无源断言（12 个 markdown skill、12 skill 数千 token、Every skill is available in every generation、8 个工具 schema 缺失），补入系统提示五模块表、text-editor 工具三条约束、context-prune 压缩规则与 artifact 流式解析"
tier: supporting
---

# open-codesign Prompt System & Design Skills — DeepWiki 4.2

## 来源与版本锚点

- 页面：<https://deepwiki.com/OpenCoworkAI/open-codesign/4.2-prompt-system-and-design-skills>
- DeepWiki 标注 **Published Time 2026-08-15T17:18:08**，所有源码引用锚定 commit **`b94d7156`**
- 本次（2026-12-23）通过 `r.jina.ai` 代理成功抓取全文；直连返回 429

章节定位：Prompt System 是「把用户意图转成高保真、生产级 HTML artifact 的多层管线」，由四部分组成——**版本化核心系统提示** + **模块化 Skills 架构** + **给 agent 用的虚拟化文件系统** + **安全阀式的上下文压缩层**。

## 系统提示组合（System Prompt Composition）

系统提示**不是单个静态字符串**，而是 `packages/core/src/prompts/` 下版本化 Markdown 文件的组合：这些文件经 `loader.ts` 加载，由 `composeSystemPrompt` **确定性装配**（`prompts/index.ts` L4-7 / L41-49）。

`composeSystemPrompt` 按生成 **mode**（`create` / `tweak` / `revise`）决定装配哪些模块（`prompts/index.ts` L14-20）：

| 模块 | 用途 | 关键约束 |
| --- | --- | --- |
| **WORKFLOW** | 循环式执行协议：Understand → Plan → Load Resources → Implement → Polish → Finish | 工具组之间要穿插简短的 assistant 文本（**< 18 词**）（`sections/workflow.md` L1-17） |
| **PRE-FLIGHT** | 写代码前的静默决策清单 | 识别 content beats、指标、以及要加载的 manifest 资源（`sections/pre-flight.md` L1-11） |
| **EDITMODE** | 声明可调 JSON 参数的协议 | 用 `/*EDITMODE-BEGIN*/` 标记；**必须是合法 JSON**，以实现不调用 LLM 的 UI 更新 |
| **TWEAKS** | 更新既有 `TWEAK_DEFAULTS` 的协议 | key 必须与既有 key 匹配；**只在 `tweak` 模式**下包含（`generate.test.ts` L153-159） |
| **ANTI-SLOP** | 防「通用 LLM 设计味」的护栏 | 禁止默认 Tailwind 灰、禁止 "Lorem ipsum"、禁止热链 stock 图片（`generate.test.ts` L182-194） |

数据流：`prompts/index.ts` L41-49 → `prompts/compose-full.ts` L1-20 → Provider 层。

## Skill System & Design Modules

原文：

> Open CoDesign uses a "progressive disclosure" model for specialized knowledge. Instead of bloating the system prompt, the agent uses the `skill(name)` tool to load specific instructions or `scaffold()` to load starter code.

即：**skill 不烤进系统提示**，而是通过两个工具按需加载——`skill(name)` 取指令，`scaffold()` 取起始代码（`sections/workflow.md` L7-8）。

### 两类内置模块

**1. Markdown Skills** —— 从 `packages/core/src/skills/` 加载（并 bundle 到 `apps/desktop/resources/templates/skills/`），含 YAML frontmatter + 指令正文（`skills/loader.ts` L192-201）：

| name | 用途（DeepWiki 原文，非推测） |
| --- | --- |
| `data-viz-recharts` | Guidance for React-based charting |
| `mobile-mock` | Constraints for mobile-first viewport design |
| `pitch-deck` | Layout rules for slide-based presentations |
| `frontend-design-anti-slop` | Specific visual quality guardrails |

**2. Design Skills（JSX）** —— 从 `userData/templates/design-skills/` 加载的高质量组件模式，是 agent 可以查看并改造的「虚拟化片段」：

`dashboard` / `landing-page` / `chart-svg` / `glassmorphism` / `editorial-typography` / `heroes` / `pricing` / `footers` / `chat-ui` / `data-table` / `calendar` / `slide-deck`（共 12 个）

### Skill 加载机制

`loadSkillsFromDir` 解析 `.md` 文件，**校验 `schemaVersion: 1`** 并**强制 description 上限 1536 字符**以保护上下文窗口（`skills/loader.ts` L213-230、`skills/loader.test.ts` L135-148）。

Markdown skill 文件格式：

```yaml
---
schemaVersion: 1
name: data-viz-recharts
description: ...   # ≤1536 字符
---
[markdown body with instructional content]
```

### scaffold 资源（`apps/desktop/resources/templates/`）

DeepWiki 列出的相关源文件显示 `scaffold()` 的素材不止 design-skills：

- `frames/macos-safari.jsx`
- `scaffolds/browser/{arc,chrome,safari}.jsx`
- `scaffolds/decks/slide-16-9.html`
- `scaffolds/device-frames/{iphone-16-pro,macbook-pro-16-2024}.jsx`
- `scaffolds/ui-primitives/drawer.jsx`
- `scaffolds/manifest.json`
- `skills/design-reference-to-html.md`（bundle 目录下的一个 markdown skill）

## Agentic Tools & 虚拟文件系统

提示系统依赖一组通过依赖注入让 LLM 操作**虚拟化工作区**的工具（`tools/text-editor.ts` L8-11）。

### Text Editor Tool

`str_replace_based_edit_tool` **镜像 Anthropic 的原生 schema**，让模型读写文件（`text-editor.ts` L160-170）。三条关键约束：

- **Safety** —— 强制 `mutationRequiresView` 检查：若 agent 试图编辑本轮运行中**还没读过**的文件，返回一个可恢复的错误（`text-editor.ts` L154-157、`text-editor.test.ts` L128-143）
- **Context Protection** —— 防 token 膨胀：某个 path 的**首次 `view` 返回完整内容**，后续 view 折叠成简短摘要（`text-editor.ts` L142-148）
- **Path Normalization** —— 所有路径归一化为 workspace-relative 的正斜杠格式；**绝对路径与穿越路径（如 `../`）被严格拒绝**（`text-editor.ts` L122-137）

## Context Compaction（安全阀）

`context-prune.ts` 为 `pi-agent-core` 实现 `transformContext` hook，充当防止大型工具输出或 assistant 文本倾倒导致 token 失控的**安全阀**（`context-prune.ts` L1-9）。

压缩规则基于 block 类型与 **RECENT_WINDOW = 3 轮**（L84-91）：

1. **Assistant Text** —— 恒定封顶 **8 KB**；超出则替换为 `stubText` 标记（L48、L128-134）
2. **Tool Inputs/Results** —— 在 RECENT_WINDOW **之内**逐字保留（让模型能读到自己最近的编辑）；**之外**折叠成 stub（L18-29）
3. **Hard Cap** —— 若消息数组总量超过 `HARD_CAP_BYTES`（**200,000 字节**），对所有轮次施加激进的 **2 KB** 上限（L51-52、L39-42）

## Artifact Parsing

`createArtifactParser` 是一个流式解析器，识别 LLM 响应里的 `<artifact>` 标签（`artifacts/parser.ts` L52-60）：

- **Streaming Deltas** —— 喂入文本 delta，产出 `artifact:start` / `artifact:chunk` / `artifact:end` 事件（L77-80）
- **Attribute Awareness** —— 用 quote-aware 扫描器，确保 title 属性里的 `>`（如 `title="a > b"`）不会提前终止标签（L178-210）
- **Truncation Recovery** —— 若流在标签未闭合时结束，`flush()` 把剩余 buffer 当作 artifact 的最终内容（L146-161）

## 与 vault 已有概念的关系

- [[concepts/skill-progressive-disclosure]] —— 完整 vault-side 抽象
- [[concepts/design-md-shared-memory]] —— DESIGN.md 与 skill 互补：skill 是 "怎么做" 的指令，DESIGN.md 是 "做这样" 的 token
- [[skills/chezmoi-keyring-template]] —— 类似 progressive disclosure 模式 chezmoi 也有（`{{ keyring ... }}` 模板按需展开）

## 限制

- DeepWiki 4.2 章**未给出 `skill(name)` / `scaffold()` 工具的 input/output schema**，也未说明 `skill(name)` 返回的是 markdown body 字符串还是完整 AgentMessage
- 章节只点名了 `str_replace_based_edit_tool` 一个工具的细节，未枚举工具全集
- markdown skill 的正文长度上限（除 description 1536 字符外）未说明
- DeepWiki 页面本身是 AI 生成的仓库解读，锚定 commit `b94d7156`；仓库后续变更可能使路径/行号失效

## 源未覆盖（勿当结论用）

以下断言在本次核实的上游源（DeepWiki 4.2 章，2026-12-23 抓取）中找不到依据，已从正文移出：

- **「12 个 markdown skill」与「12 个 JSX design skill」数量相同** —— DeepWiki 只列出 **4 个** markdown skill（`data-viz-recharts` / `mobile-mock` / `pitch-deck` / `frontend-design-anti-slop`）与 12 个 JSX design skill；「12 个 markdown skill」无源。
- **「节省 context window：12 个 skill 同时加载 = 数千 token；按需加载 = 0」** —— 源未给出任何 token 数量估算；「按需加载 = 0」也不成立（skill 仍要占系统提示里的工具描述）。
- **「注册到 in-memory skill registry」「Agent 在 prompt 里看到可用的 skill(name) 工具」「Agent 通过调用该工具按需把 skill body 注入上下文」** —— 源只说 `loadSkillsFromDir` 解析 `.md`、校验 `schemaVersion: 1`、强制 1536 字符上限，以及 agent 用 `skill(name)` 加载指令；registry 与注入细节是推断（`packages/providers/src/skill-injector.ts` 出现在相关源文件列表里，但正文未展开）。
- **「可扩展：用户加 SKILL.md 到项目目录即可教模型新 taste」「可分版本：skill 是文件，可 git 版本管理」** —— 源未讨论用户自定义 skill 的加载路径（只提到 `userData/templates/design-skills/` 与 bundle 目录），也未讨论 git 版本管理。
- **「Every skill is available in every generation」/「模型在写 CSS 前会先 reasoning layout intent，选择适用的 skill(s)」** —— 4.2 章没有这段；README 侧的表述本次未核实。
- **「DeepWiki 4.2 章未详列 8 个工具的 input/output schema」** —— 源未提到「8 个工具」这个数字。
- **「内置 skill 名（截至 v0.2.0）」** —— 源未标注 v0.2.0 版本号；锚点是 commit `b94d7156`。
- **「12 个 JSX design skill 列表」以外的 design skill** —— 源只列这 12 个，未说明是否还有更多。

## 相关

- [[references/open-codesign-readme]]
- [[synthesis/Research: open-codesign]]
- [[concepts/skill-progressive-disclosure]]
