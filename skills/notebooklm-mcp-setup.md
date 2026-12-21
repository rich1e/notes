---
title: NotebookLM MCP Server — 让 Claude 直接查 Google NotebookLM
category: skills
tags:
  - mcp
  - claude-code
  - notebooklm
  - llm
  - deprecated
summary: ⚠ DEPRECATED — superseded by [[entities/gemini-notebook-mcp-cli]] (unified CLI + 43-tool MCP). Use [[skills/gemini-notebook-mcp-cli-setup]] instead. This page kept only for users still on the legacy `notebooklm-mcp-server`.
sources:
  - https://joydig.com/notebooklm-mcp-server-claude-code/
  - https://pypi.org/pypi/notebooklm-mcp-server/json
created: 2026-07-26
updated: 2026-12-21T09:19:17Z
tier: peripheral
lifecycle: archived
lifecycle_changed: "2026-12-21"
lifecycle_reason: "Superseded by [[skills/gemini-notebook-mcp-cli-setup]] — the unified package ships both nlm CLI and notebooklm-mcp and replaces the 4-step legacy install. 2026-12-21 复核：PyPI 包冻结在 0.1.15（2026-01-21），同一作者（Jacob Ben-David）已转向统一包；本页原先的『只有 2 个工具』说法经核实为错，已修正。"
base_confidence: 0.55
provenance:
  extracted: 0.75
  inferred: 0.15
  ambiguous: 0.10
relationships:
  - target: "[[skills/claude-code-settings]]"
    type: related_to
  - target: "[[concepts/mcp-server-protocol-quirks]]"
    type: related_to
  - target: "[[skills/gemini-notebook-mcp-cli-setup]]"
    type: related_to
  - target: "[[entities/gemini-notebook-mcp-cli]]"
    type: related_to
---

# NotebookLM MCP Server — DEPRECATED ⚠

> **This skill describes the legacy `notebooklm-mcp-server` package. It has been superseded by the unified [[entities/gemini-notebook-mcp-cli]] package (single wheel ships both `nlm` CLI and `notebooklm-mcp` MCP server).**
>
> **Use [[skills/gemini-notebook-mcp-cli-setup]] instead.** That page covers `nlm login` (CDP-driven browser auth), `nlm setup add <client>` (auto-configures 9+ AI tools), named profiles, the 43-tool surface, and the multi-probe `auth_status` health checks.
>
> The 4-step recipe below is kept for users who have not yet migrated. If you're new to this, go to the new page; if you're troubleshooting an old install, the steps below still work but expect to upgrade soon.

## Why deprecate

> **2026-12-21 复核修正**：本页原先写的「只暴露 2 个工具（`notebook_list`、`notebook_query`）—— 没有资料源管理、没有 Studio 产物、没有分享、没有研究、没有批处理」**经核实为错**。PyPI `notebooklm-mcp-server` 0.1.15 的 README 列出 **27 个工具**。

### 事实（PyPI 0.1.15，2026-12-21 核实）

| 项 | 核实结果 |
|---|---|
| PyPI 最新版本 | **0.1.15**，上传时间 **2026-01-21**（此后无新版本，**冻结 11 个月**） |
| 作者 | **Jacob Ben-David** —— 与 [[entities/gemini-notebook-mcp-cli]]（`github.com/jacob-bd`）**同一作者** |
| 工具数 | **27 个**：`notebook_list` / `notebook_create` / `notebook_get` / `notebook_describe` / `notebook_rename` / `notebook_delete` / `notebook_query` / `notebook_add_url` / `notebook_add_text` / `notebook_add_drive` / `source_describe` / `source_get_content` / `source_list_drive` / `source_sync_drive` / `source_delete` / `chat_configure` / `research_start` / `research_status` / `research_import` / `audio_overview_create` / `video_overview_create` / `infographic_create` / `slide_deck_create` / `studio_status` / `studio_delete` / `refresh_auth` / `save_auth_tokens` |
| 资料源管理 | ✅ 有（URL / YouTube / Google Drive / 粘贴文本，Drive 同步与新鲜度） |
| Studio 产物 | ✅ 有（音频播客、视频概览、信息图、幻灯片） |
| 深度研究 | ✅ 有（`research_start` / `research_status` / `research_import`） |
| 分享 / 批处理 | ❌ 确实没有 |
| 认证 | Cookie 抓取（`notebooklm-mcp-auth`，凭据落 `~/.notebooklm-mcp/auth.json`）；README 自述 **cookie 每几周要重新提取** |
| 官方弃用声明 | ❌ **没有** —— PyPI 页面既未标 deprecated，README 也没提继任包 |
| 依赖 | `fastmcp>=0.1.0`、`httpx>=0.27.0`、`websocket-client>=1.6.0` |

### 那为什么仍然 archived

不是因为「功能少」，而是因为**它停更了**：PyPI 冻结在 2026-01-21 的 0.1.15，而**同一作者**已经把能力面搬进统一的 `gemini-notebook-mcp-cli`（一个 wheel 同时出 `nlm` CLI 和 `notebooklm-mcp` MCP server）。这是**事实层面的停更**，不是包自己声明的弃用 —— 迁移理由请按「作者已转向」而不是「官方弃用」来理解。

迁移路径见 [[skills/gemini-notebook-mcp-cli-setup]]。

### 源教程本身也已过时（2026-12-21）

源文 joydig 教程（发布 2026-04-22，最后修改 2026-06-07）里的这一步**现在不成立**：

```bash
claude mcp add --global notebooklm-mcp -- /home/your-username/.local/bin/notebooklm-mcp
```

官方 `claude mcp add` 的作用域参数是 **`--scope local|project|user`**；当前文档里**已经没有 `--global`，也没有 `-s`**。默认是 **local scope**（写进 `~/.claude.json` 里当前项目路径下），要跨项目生效用 **`--scope user`**。教程里「不加 `--global` 就只对当前项目生效」的**观察**是对的（local scope 确实只在你加它的那个项目里加载），**flag 名**是过时的。

---

# Legacy 4-step install (kept for migration only)

## 什么是 NotebookLM MCP Server

> NotebookLM 擅长"消化文档做问答"，Claude 擅长"推理和代码"。MCP 桥接后两者无缝协作。

## 什么是 NotebookLM MCP Server

[NotebookLM](https://notebooklm.google.com/) 是 Google 推出的 AI 笔记工具，专门针对用户上传的文档做问答和总结。

[notebooklm-mcp-server](https://modelcontextprotocol.io/) 是基于 [MCP（Model Context Protocol）](https://modelcontextprotocol.io/) 的开源桥接服务，让 Claude 通过标准化接口直接操作 NotebookLM 笔记本。

**典型场景**：把团队的技术文档导入 NotebookLM，用 Claude 协助分析、检索、生成；NotebookLM 当作"知识存储库"，Claude Code 当作"分析推理引擎"。

## 安装步骤

### 1. 安装 uv（Python 工具管理器）

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv --version
```

### 2. 安装 notebooklm-mcp-server

```bash
uv tool install notebooklm-mcp-server
```

安装后 `~/.local/bin/` 会出现两个命令：

- `notebooklm-mcp` — MCP 服务器主程序
- `notebooklm-mcp-auth` — Google 账号认证工具

### 3. Google 账号认证

```bash
notebooklm-mcp-auth
```

认证成功后凭据保存在 `~/.notebooklm-mcp/auth.json`（Google 账号 Cookie 信息）。

### 4. 添加到 Claude Code（推荐使用 `--global`）

```bash
claude mcp add --global notebooklm-mcp -- /home/$USER/.local/bin/notebooklm-mcp
```

**两个关键点**：

1. **必须加 `--global`**：否则只对当前目录对应的项目生效
2. **建议使用绝对路径**：避免 `PATH` 环境变量差异导致找不到命令

详见 [[concepts/mcp-server-protocol-quirks]] —— `claude mcp add` 默认是项目作用域，`$HOME` 目录也不会被特殊处理。

## 验证连接

重启 Claude Code 后：

```
列出我 NotebookLM 里的所有笔记本
```

Claude 调用 `notebook_list` 工具返回所有笔记本（典型数量 20+）。

```
查询我的「Chromium Development」笔记本，总结一下里面关于渲染进程的内容
```

Claude 调用 `notebook_query` 工具，基于笔记本实际资料给出回答。

## 支持的功能

| 类别 | 能力 |
|------|------|
| 笔记本管理 | 创建、删除、重命名 |
| 资料源管理 | 添加网页 URL、YouTube 视频、Google Drive 文档、粘贴文本 |
| AI 查询 | 笔记本内容问答、多轮对话 |
| Studio 内容生成 | 音频摘要、视频概览、信息图、幻灯片、报告、闪卡、测验、思维导图 |
| 深度研究 | 联网搜索 / Google Drive 搜索，自动导入相关资料源 |

## 典型工作流

```
┌─────────────────┐   add_source    ┌──────────────┐
│  文档/网页/视频 │ ──────────────→ │  NotebookLM  │
└─────────────────┘                 └──────┬───────┘
                                           │ query
                                           ↓
                                    ┌──────────────┐
                                    │ Claude Code  │
                                    │  (推理+代码) │
                                    └──────────────┘
```

1. **存**：把文档/网页/视频导入 NotebookLM（自带 RAG）
2. **问**：让 Claude 通过 MCP 查询 NotebookLM 笔记本
3. **做**：Claude 基于检索结果做推理、生成代码或分析报告

## 故障排查

| 现象 | 原因 | 解决 |
|------|------|------|
| 工具在某些项目不出现 | MCP 配置是项目级，没 `--global` | 重新 `claude mcp add --global`，或挪到 `~/.claude.json` 顶层 `mcpServers` |
| 找不到 `notebooklm-mcp` 命令 | PATH 没含 `~/.local/bin` | 用绝对路径 |
| 认证失败 | Cookie 过期 | 重新跑 `notebooklm-mcp-auth` |
| 笔记本列表为空 | 账号没笔记本 | 先在 NotebookLM Web 创建至少一个笔记本 |

## 相关页面

- [[concepts/mcp-server-protocol-quirks]] — `claude mcp add --global` 的作用域陷阱详解
- [[skills/claude-code-settings]] — Claude Code 完整配置作用域体系
- [[skills/claude-code-token-optimization]] — 复杂工作流下的会话管理
