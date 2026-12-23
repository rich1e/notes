---
title: "Agentic Design — open-codesign v0.2.0 的 workspace-backed agent 抽象"
category: concepts
tags: [open-codesign, agentic-design, agent-loop, workspace, concept]
sources:
  - "[[references/open-codesign-readme]]"
  - "[[references/open-codesign-changelog]]"
  - "[[references/open-codesign-prompt-system-deepwiki]]"
created: 2026-08-24
updated: 2026-12-23T03:06:00Z
summary: v0.2.0 Agentic Design 把 open-codesign 从一次性生成器转向 workspace-backed 设计 agent:每个 design 拥有真实 workspace + JSONL 历史 + permissioned tool use + DESIGN.md shared memory + 8 专用工具。核心抽象:设计工作是有状态的、可恢复的 agent 任务而非无状态请求-响应。
base_confidence: 0.85
provenance:
  extracted: 0.75
  inferred: 0.20
  ambiguous: 0.05
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
relationships:
  - target: "[[entities/open-codesign]]"
    type: related_to
  - target: "[[entities/pi-coding-agent]]"
    type: derived_from
  - target: "[[concepts/jsonl-session-tree]]"
    type: uses
  - target: "[[concepts/design-md-shared-memory]]"
    type: uses
  - target: "[[concepts/skill-progressive-disclosure]]"
    type: uses
---

# Agentic Design — open-codesign v0.2.0

## 核心转变(v0.1 → v0.2)

| 维度 | v0.1.x 一次性生成 | v0.2.0 Agentic Design |
|---|---|---|
| **状态** | SQLite + 加密 TOML 密封 app state | 真实 workspace 文件夹 + JSONL 历史 |
| **生成模型** | 请求-响应 | Agent loop + tool use |
| **可恢复** | 单次失败需重做 | JSONL tree 可重放 / 分叉 / 压缩 |
| **token 缓存** | 弱 | 内置 JSON stream delta + compaction |
| **工具** | 内置 RPC | 8 专用工具 + pi 内置工具集 |
| **样式记忆** | 每次重提 | DESIGN.md 文件持久化 |

## 三大支柱(README 的 v0.2.0 主线其实是五条)

README Roadmap「Now — v0.2.0 shipped」列的是**五条**:Design as session、Permissioned agent loop、Design tools on demand、`DESIGN.md` 作为共享记忆、**v0.1 迁移路径**。本页按"支柱"归并成三条(workspace / permission / DESIGN.md),第 3 条"design tools on demand"与第 5 条"v0.1 迁移"是本页未展开的两条。

### 1. Workspace-backed sessions

每个 design 拥有真实文件系统文件夹:

```
<workspace>/
├── AGENTS.md              # 行为约定
├── DESIGN.md              # 品牌 token + 设计系统决策
├── sources/               # 生成的源代码(JSX / TS)
├── assets/                # 图片、字体
└── exports/               # 导出产物(HTML / PDF / PNG)
```

**关键**: 状态在磁盘,不在 app state。崩溃 = 文件恢复,无数据丢失。

**修正(2026-12-23)**:旧版本把 `session.jsonl` 画进了 workspace 目录里。源里没有这个说法 —— changelog 只说 workspace 含 generated sources / assets / exports / `AGENTS.md` / `DESIGN.md`,README 说 "Each design is a pi session with JSONL history **and** a workspace folder on disk"(两者并列),pi 参考页说 open-codesign 在 `userData/sessions/<designId>/…` 下复用 session 结构。**JSONL 历史与 workspace 目录是两处**,不是一处。

### 2. Permissioned agent loop

工具集分两层,均经过 permission UI:

**pi 内置 7 个**(只读 + 基础编辑):
- `read` / `write` / `edit` / `bash` / `grep` / `find` / `ls`

**open-codesign 专用 8 个**(设计领域):
| 工具 | 用途 |
|---|---|
| `ask` | 向用户提问澄清 |
| `scaffold` | 加载 starter code 模板 |
| `skill` | 按需加载 skill body(YAML+markdown) |
| `preview` | 渲染预览 + 有界交互自检(最多 **16 个声明式步骤**,动作与断言都计数;超限在渲染或执行前整调用拒绝;2 秒单步预算 / 20 秒交互预算 / 值上限 2000 字符) |
| `gen_image` | AI 图像生成(OpenAI / OpenRouter / ChatGPT) |
| `tweaks` | 调整可调滑块 —— 读**当前预览文件**里 `/*EDITMODE-BEGIN*/`…`/*EDITMODE-END*/` 之间的扁平 JSON;发现声明**不会自动创建绑定** |
| `todos` | 任务列表 |
| `done` | 标记任务完成 |

README 的原话是这些内置工具 "gated by Open CoDesign's permission UI"。"**每次**工具调用前都弹确认"是推断,源里没有给触发粒度;J2 里提到的 `allow / deny / always-allow-for-session` 三选项同样**未在源中确认**。

### 3. DESIGN.md shared memory

DESIGN.md 是**机器可读**的设计决策文件 —— 不是"模型记忆里的某条 prompt"。

**关键差异**:
- prompt 模型记忆: 隐式、易丢、跨 session 不共享
- DESIGN.md: 显式文件、可 git 版本、跨 session 共享、可人类编辑

模型在每次生成前读 DESIGN.md,提取 token(colors / typography / spacing / component patterns),作为 prompt 的一部分。

README 的原话只有一句:"Brand tokens and design-system decisions become editable files, not model memory." 上面那句"每次生成前读 + 提取 colors / typography / spacing / component patterns"是**推断**,源没有给读取时机与字段清单。

## 排队与转向(v0.2.0 的 agent loop 语义)

- **Queue follow-up**(Enter)—— 在 agent 本该结束时追加一条文本请求
- **Steer next step** —— 在当前 assistant 响应与工具批次结束后送达;**不打断**文件写入、流式 token、权限决定或未回答的 agent 提问
- 排队请求显式标为 pending;Stop、报错或重启 app 后**未送达的请求可恢复,但绝不自动重发**
- 活跃运行的消息**只支持文本**:发送前要移除附件、引用 URL 与排队评论(既不静默包含也不静默丢弃)
- 投递回执写进现有的本地 pi session JSONL,**不另建数据库**

## v0.1 → v0.2 迁移

旧的 SQLite designs 迁移进 workspace 与 session 历史,带**冲突与缺 workspace 状态检测**(changelog 明确写了这两类检测)。迁移不是静默覆盖。

## 与 vault 已有概念的关系

- [[concepts/atomic-state-recovery]] —— workspace 文件 + JSONL tree 是其实践
- [[synthesis/concepts-atomic-state-recovery × projects-figma-skills-codesign-session-jsonl-recovery]] —— 同哲学另一面
- [[concepts/durable-session-log]] —— dsh 同源 (append-only SessionEvent + invariant「Model-visible ⟺ logged」)
- [[concepts/design-md-shared-memory]] —— 完整 vault-side 抽象

## 跨域判断

**(J1) 设计工具正在走 IDE 走过的路** —— 从"打开编辑器写代码" 到 "AI agent 在 workspace 里持续工作"。open-codesign 在设计领域做的是 Claude Code 在代码领域做的同一件事。

**(J2) Permission UI 是产品差异点** —— 技术上 agent loop + tool harness 是基建(pi-coding-agent 给的);产品差异在 UX 层(什么时候弹权限弹窗、怎么呈现 allow/deny/always-allow-for-session 三选项)。

> J2 的三选项写法**未在源中确认**,本轮无法核实;可核实的只有"内置工具经权限 UI 把关"这一句。

**(J3) DESIGN.md 是反 prompt engineering 的胜利** —— 把"对齐品牌指南"从 prompt engineering 升级为 token 文件 + 版本控制。design system 是设计领域的 schema,DESIGN.md 是其 compiled form,LLM 读它就像 IDE 读 tsconfig。

## 与 vault 已有 figma 项目

vault 中 [[projects/figma/figma]] 是用户本地的 figma 项目,运行于 open-codesign 客户端。[[projects/figma/skills/codesign-session-jsonl-recovery]] 是其 session JSONL 恢复技巧 —— 与本概念的 JSONL tree 同源。

## 相关

- [[entities/open-codesign]]
- [[entities/pi-coding-agent]]
- [[references/open-codesign-readme]]
- [[references/open-codesign-changelog]]
- [[concepts/jsonl-session-tree]]
- [[concepts/design-md-shared-memory]]
- [[concepts/skill-progressive-disclosure]]
- [[projects/figma/figma]]
- [[synthesis/concepts-agentic-design × concepts-design-md-shared-memory]] — synthesis: DESIGN.md 是 agentic design 的「已编译状态」
