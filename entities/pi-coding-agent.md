---
title: "pi-coding-agent — Mario Zechner 的 agent loop 框架"
category: entities
tags: [pi-coding-agent, mariozechner, pi-ai, agent-loop, jsonl]
sources:
  - "[[references/pi-coding-agent-session-format]]"
  - "[[references/open-codesign-readme]]"
created: 2026-08-24
updated: 2026-12-23T03:06:00Z
summary: pi-coding-agent 是极简主义 coding agent 框架,提供 session JSONL tree + tool harness + JSON stream mode events。open-codesign v0.2.0 直接以此为基础搭建设计领域 agent。包名与作者口径本轮无法完全核实:pi-ai 已换成 @earendil-works/pi-ai,pi-coding-agent 的 scope 与仓库归属存疑。
base_confidence: 0.85
provenance:
  extracted: 0.80
  inferred: 0.15
  ambiguous: 0.05
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: supporting
relationships:
  - target: "[[entities/open-codesign]]"
    type: related_to
  - target: "[[entities/mariozechner]]"
    type: derived_from
  - target: "[[concepts/jsonl-session-tree]]"
    type: implements
---

# pi-coding-agent

## 概述

pi-coding-agent 是极简主义 coding agent 框架,open-codesign v0.2.0 直接以其为 AI 运行时。

**包名 / 作者口径(2026-12-23 修正)**:

- 旧版本写 `@mariozechner/pi-coding-agent`,并称"同作者有 `@mariozechner/pi-ai`"。**`pi-ai` 的包名已换成 `@earendil-works/pi-ai`** —— open-codesign 的 root `package.json` 在 `patchedDependencies` 里钉着 `@earendil-works/pi-ai@0.79.10`。
- `pi-coding-agent` 在本轮源里只以**无 scope** 的形式出现(`pi-coding-agent`),`@mariozechner/pi-coding-agent` 这个全名**无法从当前源核实**。
- 因此标题里的"Mario Zechner 的"与 `[[entities/mariozechner]]` 的 `derived_from` 关系**同样待核** —— 包名换 org 之后,作者/归属可能已变。

## 仓库

- **GitHub**: 旧记录写 `badlogic/pi-mono`(monorepo,含 pi-ai + pi-coding-agent)
- **文档**: 旧记录写 `pi.dev`

**冲突未解决**:vault 内唯一可核的源 URL 是 `https://hochej.github.io/pi-mono/coding-agent/session`(GitHub Pages 形态,指向 `hochej/pi-mono` 而非 `badlogic/pi-mono`)。`badlogic/pi-mono` 与 `pi.dev` 在本轮源里**都没有出现**,无法确认哪个是当前仓库/文档地址。

## 关键能力

| 能力 | 解释 |
|---|---|
| **Session JSONL tree** | header + entries (id/parentId 形成树),按源枚举是 **9** 个 entry 类型,compaction with `firstKeptEntryId` |
| **Tool harness** | agent 通过 tool 调用 `read` / `write` / `edit` / `bash` / `grep` / `find` / `ls` 等内置工具(open-codesign README 口径:这些工具经它的权限 UI 把关) |
| **JSON stream mode** | `--mode json` 实时事件流,`message_update` 是 delta-only |
| **BYOK providers** | 多 provider 抽象 —— 本轮源只在 **open-codesign** 侧给了 provider 清单(Anthropic / OpenAI / Atlas Cloud / LLMTR / Gemini / DeepSeek / OpenRouter / SiliconFlow / 本地 Ollama / 任意 OpenAI 兼容 relay),pi 自身的 provider 抽象未在源中描述 |
| **Compaction** | 自动压缩长 session,保留关键 message + summary |

## Session 路径

```
~/.pi/agent/sessions/<encoded-cwd>/<timestamp>_<id>.jsonl
```

## 源码结构

下面这段路径**在本轮源里完全没有出现**(源只文档化 session 格式与 JSON stream 事件,没有给文件树),属未核实内容:

```
packages/coding-agent/src/core/
  ├── session-manager.ts     # SessionManager + entry types
  ├── messages.ts            # Extended message types
packages/ai/src/
  └── types.ts               # Base message types
packages/agent/src/
  └── types.ts               # AgentMessage union
packages/coding-agent/docs/
  ├── session.md             # Session format
  └── json.md                # JSON stream mode
```

可核实的替代信息:session 文件路径 `~/.pi/agent/sessions/<encoded-cwd>/<timestamp>_<id>.jsonl`;header `version: 3`;版本演进 v1 线性 → v2 树形 → v3 把 `hookMessage` 重命名为 `custom`。

## 与 open-codesign 的集成

open-codesign 在 pi-coding-agent 之上叠加 8 个领域专用工具(`ask` / `scaffold` / `skill` / `preview` / `gen_image` / `tweaks` / `todos` / `done`),通过 permission UI gate 所有工具调用。

## 关键哲学

- **JSONL tree 而非线性日志** —— 支持分叉、撤销、压缩
- **delta-only 事件流** —— 流大小线性而非二次方,长 session 实时 UI 可用
- **compaction 而非 RAG** —— 源头压缩信息,查询时无需 embedding search
- **BYOK 而非托管** —— 用户控制 provider 选择

## 相关

- [[entities/mariozechner]] —— 作者
- [[entities/open-codesign]] —— 上层应用
- [[concepts/jsonl-session-tree]] —— session 格式抽象
- [[concepts/agentic-design]] —— open-codesign 上的实现
- [[references/pi-coding-agent-session-format]]
