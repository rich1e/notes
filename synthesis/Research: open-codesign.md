---
title: "Research: OpenCoworkAI/open-codesign — AI 工作机制、Skill 系统、Session 设计"
category: synthesis
tags: [open-codesign, agentic-design, skill-system, design-md, research]
sources:
  - "[[references/open-codesign-readme]]"
  - "[[references/open-codesign-changelog]]"
  - "[[references/open-codesign-prompt-system-deepwiki]]"
  - "[[references/pi-coding-agent-session-format]]"
created: 2026-08-24
updated: 2026-12-23T03:06:00Z
summary: open-codesign v0.2.0 (Agentic Design) 是 workspace-backed 设计 agent:基于 pi-coding-agent JSONL tree + 8 领域工具(ask/scaffold/skill/preview/gen_image/tweaks/todos/done) + progressive skill disclosure + DESIGN.md shared memory。核心哲学:设计工作是有状态的、可恢复的 agent 任务,而非无状态请求-响应。
base_confidence: 0.85
provenance:
  extracted: 0.70
  inferred: 0.25
  ambiguous: 0.05
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
relationships:
  - target: "[[entities/opencoworkai]]"
    type: related_to
  - target: "[[entities/open-codesign]]"
    type: extends
---

# Research: OpenCoworkAI/open-codesign

## Overview

Open CoDesign(`[[entities/opencoworkai|OpenCoworkAI]]/open-codesign`)是 MIT 开源桌面应用(Electron + React 19 + Vite 6 + Tailwind v4),作为 Claude Design / v0 / Lovable / Bolt.new / **Figma AI** 的开源替代品。BYOK,**20+ 模型**(Anthropic / OpenAI / Atlas Cloud / LLMTR / Gemini / DeepSeek / OpenRouter / SiliconFlow / 本地 Ollama / 任意 OpenAI 兼容 relay,支持 keyless IP 白名单代理),或用 **ChatGPT 订阅(Plus / Pro / Team)登录**用 Codex 模型,local-first。

**v0.2.0 "Agentic Design" (2026-05-09)** 是项目里程碑:从"一次性生成器"转向"workspace-backed 设计 agent",以 **pi-coding-agent** 的 JSONL session 树为核心,叠加 8 个领域专用工具 + progressive skill disclosure + DESIGN.md shared memory。

README 的 v0.2.0 主线是**五条**:Design as session / Permissioned agent loop / Design tools on demand / `DESIGN.md` 共享记忆 / v0.1 迁移路径。

## 研究三大问题

### Q1: AI 是如何工作?

open-codesign 的 AI 是 **workspace-backed design agent**:

| 层 | 实现 |
|---|---|
| **运行时** | pi-coding-agent + **`@earendil-works/pi-ai`**(root `package.json` 的 `patchedDependencies` 钉 `@earendil-works/pi-ai@0.79.10`;旧记录的 `@mariozechner/pi-ai` 已换名,`@mariozechner/pi-coding-agent` 全名无法从源核实) |
| **会话存储** | JSONL tree,存于 app userData 下的 `sessions/<designId>/…`(pi 参考页口径;**不是** workspace 里的 `session.jsonl`) |
| **Tool harness** | 8 专用工具 + pi 内置 7 工具,均经 permission UI |
| **状态持久化** | workspace 文件夹(`AGENTS.md` / `DESIGN.md` / sources / assets / exports) |
| **共享记忆** | DESIGN.md 文件 —— 品牌 token + 设计系统决策 |

**关键**: 设计工作 = agent 任务,有状态、可恢复、可压缩、可分叉。**非**简单的请求-响应。

### Q2: 用了哪些 skill?

**内置 markdown skill**(in `packages/core/src/skills/`,源只列出 **4 个**名字):
- `data-viz-recharts` / `mobile-mock` / `pitch-deck` / `frontend-design-anti-slop`

**12 个内置 JSX design skill**(in `userData/templates/design-skills/`,与 README 的 "twelve design skill modules" 对齐):
- `dashboard` / `landing-page` / `chart-svg` / `glassmorphism` / `editorial-typography` / `heroes` / `pricing` / `footers` / `chat-ui` / `data-table` / `calendar` / `slide-deck`

**加载机制**: **Progressive Disclosure** —— skill 不烤进 system prompt(只描述 ≤1536 字符),agent 通过 `skill(name)` 工具按需加载完整 body。

**用户扩展**: 在项目目录加 `SKILL.md` 即可教模型新 taste。

> **数量口径**:deepwiki 4.2 另有一句"12 个 skill 同时加载 = 数千 token",并自注"12 个 markdown skill 与 12 个 JSX design skill 数量相同,可能只是巧合,需要进一步核实"。因此"**12 个 markdown skill**"不成立,可核实的只有 4 个名字 + 12 个 JSX design skill + README 的 "Fifteen built-in demos"。另:deepwiki 那张表的"用途"列整列标了**(推测)**。

### Q3: Session 是如何设计?

open-codesign 直接复用 **pi-coding-agent session 格式**:

```
header (line 1): {"type":"session","version":3,"id":"...","timestamp":"...","cwd":"...","parentSession":"..."}
entries (后续):  {"type":"...","id":"8-char-hex","parentId":"...","timestamp":"...","payload":...}
```

**entry 类型按枚举是 9 种**(源页 summary 自称 8 种,正文枚举 9 个): `message` / `compaction` / `branch_summary` / `custom` / `custom_message` / `label` / `session_info` / `model_change` / `thinking_level_change`

**Compaction 机制**: `firstKeptEntryId` 标记边界 + summary 替代前段 + `tokensBefore` 记录压缩前 token 数。

**JSON stream mode**(`--mode json`): 实时事件流,`message_update` 是 delta-only(线性而非二次方)。

**v0.1 → v0.2 演进**:
- v0.1.x: SQLite + 加密 TOML + `metadata.json` + `design-v{N}.html` 累积
- v0.2.0: 替换为 pi JSONL tree + workspace 文件夹,可重放/分叉/压缩

## Key Findings

1. **[[concepts/agentic-design]]** —— v0.2.0 引入的 workspace-backed agent 抽象,3 大支柱(workspace + permissioned tool + DESIGN.md shared memory)
2. **[[concepts/jsonl-session-tree]]** —— pi-coding-agent 的 append-only JSONL 树形事件流,9 个 entry 类型(源页自称 8)+ 7 个 AgentMessage 子类型 + compaction 边界机制
3. **[[concepts/skill-progressive-disclosure]]** —— skill 文件不烤进 prompt,通过 `skill(name)` 工具按需加载;1536 字符 description 上限是产品设计而非技术限制
4. **[[concepts/design-md-shared-memory]]** —— DESIGN.md 是品牌 token + 设计系统决策的 markdown 文件,跨 session 共享 + 可 git 版本 + 设计师可编辑
5. **[[entities/open-codesign]]** —— 项目本体:MIT,Electron,BYOK 多模型,v0.2.0 关键里程碑
6. **[[entities/pi-coding-agent]]** —— open-codesign 的 AI 运行时,JSONL session tree + tool harness + JSON stream mode
7. **[[entities/mariozechner]]** —— 旧记录认定的 pi-coding-agent / pi-mono 作者;**本轮无法核实**(pi-ai 包名已换成 `@earendil-works/pi-ai`,仓库/文档地址也存在 `badlogic/pi-mono` 与 `hochej.github.io/pi-mono` 两种说法)

## Core Concepts

- [[concepts/agentic-design]] — workspace-backed agent 抽象
- [[concepts/jsonl-session-tree]] — append-only JSONL 树形事件流
- [[concepts/skill-progressive-disclosure]] — skill 不烤进 prompt
- [[concepts/design-md-shared-memory]] — DESIGN.md 文件作为 agent 上下文

## Entities & Tools

- [[entities/open-codesign]] — 项目本体
- [[entities/pi-coding-agent]] — AI 运行时框架
- [[entities/mariozechner]] — pi 项目作者

## 核心架构图(Mermaid)

```mermaid
graph TB
  subgraph "open-codesign (Electron)"
    UI[Desktop UI]
    Perm[Permission UI]
    Skill[Skill registry]
  end

  subgraph "pi-coding-agent (AI runtime)"
    Loop[Agent loop]
    Tools[pi built-in tools<br/>read/write/edit/bash/grep/find/ls]
    Session[Session JSONL tree]
  end

  subgraph "Workspace (filesystem)"
    Workspace[workspace folder]
    Design[DESIGN.md]
    Agents[AGENTS.md]
    Sources[sources/]
    Assets[assets/]
    Exports[exports/]
  end

  UI --> Loop
  Perm -.gates.-> Tools
  Skill --> Loop
  Loop --> Session
  Loop --> Workspace
  Loop --> Design
  Loop --> Sources
  Loop --> Assets
  Loop --> Exports
```

## 跨域判断

**(J1)** open-codesign 在设计领域做的是 Claude Code 在代码领域做的事 —— 都用 pi-coding-agent(或类似 agent loop 框架)搭 workspace-backed session + permissioned tool use + DESIGN.md(或 CLAUDE.md / AGENTS.md)shared memory。

**(J2)** Skill 的 progressive disclosure + DESIGN.md 的 shared memory 是 **LLM 应用成熟化的两个标志性模式** —— 从"prompt engineering 黑魔法"变为"可读、可改、可版本的资产文件"。

**(J3)** JSONL tree + compaction 是 **agent session 的事实标准** —— CoDesign / pi / Claude Code(线性)/ dsh(append-only SessionEvent)都在用变体。共识方向:append-only + 树形 + 压缩。

**(J4)** 内置 skill 集 + 1536 字符描述上限反映产品化权衡 —— 不无限扩展 skill 集,鼓励作者精简;用户可加 SKILL.md 自定义。这是低代码扩展点的设计智慧。(数量口径见 Q2:可核实的是 4 个 markdown skill 名 + 12 个 JSX design skill + 15 个 demo。)

**(J5)** Permission UI 是产品差异 —— 技术基建(agent loop + tool harness)开源可复用,UX 层的权限弹窗是各家产品的差异点。(源只说内置工具 "gated by Open CoDesign's permission UI",**没有**给弹窗粒度与选项;旧版本写的 `allow/deny/always-allow-for-session` 三选项未在源中确认。)

## Contradictions & Open Questions

### 已解决矛盾

- **JSONL vs JSON session 格式**: 外部搜索结果中有"v0.1.x 用 `metadata.json` + `chat-history.json` + `design-v{N}.html`"的描述,这是 **v0.1 旧版**,v0.2.0 起已统一到 pi-coding-agent JSONL tree。两条信息**不矛盾**,只是版本演进。v0.2.0 supersedes v0.1 的设计。**注意**:`metadata.json` / `chat-history.json` 这两个文件名**不在本轮 vault 源里**(changelog 只说 v0.1.x 是 SQLite + 加密 TOML + `design-v{N}.html` 累积),属外部搜索结论,本轮不可核。

### 未解决 / 局限

- **8 个工具的具体 input/output schema** 仅有名字,完整参数未在公开材料中找到。需源码或其他源补充。
- **userData 路径在不同 OS 的精确值** 未确认(旧记录给的 macOS 典型值是 `~/Library/Application Support/@open-codesign/desktop/`;产品改名成 Open CoDesign 后 bundle 目录可能已变)。
- **DESIGN.md 完整 schema** 未在公开材料中找到(部分设计 token 的字段名推测,非官方文档)。
- **pi 的包名 / 仓库 / 作者归属** 未确认:`pi-ai` 已换名 `@earendil-works/pi-ai`,`pi-coding-agent` 的 scope、仓库(`badlogic/pi-mono` vs `hochej.github.io/pi-mono`)与作者都存疑。
- **Mario Zechner 公开信息** 较少,本页 bio 基于其项目产出反推,base_confidence 0.70。
- **与 Anthropic Claude Design 真实产品对比** 缺官方对照表,仅 README 自述。

## Sources Consulted

- [[references/open-codesign-readme]] — GitHub README (主要架构 + AI 集成声明)
- [[references/open-codesign-changelog]] — v0.1 → v0.2 演进时间线
- [[references/open-codesign-prompt-system-deepwiki]] — 技能系统 + progressive disclosure 详细
- [[references/pi-coding-agent-session-format]] — JSONL session tree 完整 schema

## 相关

- [[projects/figma/figma]] — 用户本地 figma 项目,运行于 open-codesign 客户端
- [[concepts/atomic-state-recovery]] —— vault 已有同源概念(状态破坏后的恢复)
- [[concepts/durable-session-log]] —— dsh 同源 (append-only SessionEvent)
- [[synthesis/concepts-atomic-state-recovery × projects-figma-skills-codesign-session-jsonl-recovery]] —— CoDesign 用同一 JSONL 模式的 8MB audit log
