---
title: "gemini-notebook-mcp-cli — 55-tool reference card"
category: references
tags:
  - mcp
  - notebooklm
  - reference
  - cli
summary: Complete inventory of the 55 tools exposed by gemini-notebook-mcp-cli v0.21.2, grouped by domain and by the 16 selective-exposure groups, with CLI equivalents and the confirm=True gates added by the v0.21.x security advisories.
sources:
  - https://github.com/jacob-bd/gemini-notebook-mcp-cli/blob/main/docs/MCP_GUIDE.md
  - https://github.com/jacob-bd/gemini-notebook-mcp-cli/blob/main/docs/CLI_GUIDE.md
  - https://github.com/jacob-bd/gemini-notebook-mcp-cli/blob/main/src/notebooklm_tools/mcp/tool_groups.py
created: 2026-08-06
updated: 2026-12-23T08:40:11Z
tier: supporting
lifecycle: reviewed
lifecycle_reason: "refreshed against jacob-bd/gemini-notebook-mcp-cli upstream HEAD 6d3a702 (v0.21.2, 2026-12-21)"
lifecycle_changed: "2026-12-23"
base_confidence: 0.92
provenance:
  extracted: 0.90
  inferred: 0.05
  ambiguous: 0.05
relationships:
  - target: "[[entities/gemini-notebook-mcp-cli]]"
    type: related_to
  - target: "[[skills/gemini-notebook-mcp-cli-setup]]"
    type: related_to
---

# gemini-notebook-mcp-cli — 55-tool reference card

> Complete inventory of the **55 tools** exposed by gemini-notebook-mcp-cli **v0.21.2**, grouped by domain. Each row maps to a CLI command via `nlm <verb> ...` (noun-first or verb-first style both work). 工具数与分组以 `src/notebooklm_tools/mcp/tool_groups.py` 的 `TOOL_GROUPS` 为准：16 组、55 个名字，每个工具恰好出现在一组里，合起来覆盖全部注册工具。

## Notebooks (6 tools, groups `notebooks_read` + `notebooks_manage`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `notebook_list` | List all notebooks | `nlm notebook list` |
| `notebook_create` | Create new notebook | `nlm notebook create "Title"` |
| `notebook_get` | Get notebook details + sources，含原始 source URL（拿不到时为 null） | `nlm notebook get <id>` |
| `notebook_describe` | AI summary + suggested topics | `nlm notebook describe <id>` |
| `notebook_rename` | Rename a notebook | `nlm notebook rename <id> "New"` |
| `notebook_delete` | Delete notebook ⚠ requires `confirm=True` | `nlm notebook delete <id> --confirm` |

## Sources (8 tools, groups `sources_read` + `sources_manage`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `source_add` | **Unified** — add URL, text, file, or Drive source；`source_type="file"` 自 v0.21.2 起 ⚠ requires `confirm=True` | `nlm source add <notebook> --url/--text/--file/--drive` |
| `source_search` | **实验性、默认关闭** — 在一个 notebook 内检索已索引段落（只读，最多 20 段）；未设 `NOTEBOOKLM_ENABLE_NATIVE_SOURCE_SEARCH=1` 时直接返回错误 | 无 CLI |
| `source_list_drive` | List sources with Drive freshness status; `skip_freshness=True` for speed；**响应里没有 `url` 字段** | `nlm source list <notebook>` |
| `source_sync_drive` | Sync stale Drive sources ⚠ requires `confirm=True` | `nlm source sync <notebook> --confirm` |
| `source_delete` | Delete source ⚠ requires `confirm=True` | `nlm source delete <source-id> --confirm` |
| `source_describe` | AI summary + keyword chips | `nlm source describe <source-id>` |
| `source_get_content` | Raw text content (no AI processing); supports `wait` / `wait_timeout` / `poll_interval`；**响应里没有 `url` 字段** | `nlm source get <source-id>` |
| `source_rename` | Rename a source in a notebook | `nlm source rename <source-id> "New"` |

需要原始 source URL 时走 CLI：`nlm source list --json` / `nlm source get --json` 会带 URL，`nlm source list --url` 直接给 ID→URL 列表。

## Querying (4 tools, group `chat`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `notebook_query` | Ask AI about sources in notebook；默认 120 秒 wall-clock 预算，source 多的 notebook 用 `timeout=180` 或改走 async | `nlm notebook query <id> "question"` |
| `notebook_query_start` | Start a query asynchronously（source 多 / 问题长时避免超时） | 无 CLI |
| `notebook_query_status` | Poll an async query until `completed` / `error` | 无 CLI |
| `chat_configure` | Set chat goal + response length | `nlm chat configure <id> --goal ...` |

CLI 侧没有 async 查询；要多轮对话用 `nlm chat start <notebook>` 进 REPL。

## Chat sessions (5 tools, groups `chat` + `notes`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `chat_list` | List chat sessions for a notebook | `nlm chats list <id>` |
| `chat_get` | Full transcript (defaults to latest session) | `nlm chats get <id> [session-id]` |
| `chat_export` | Export chat transcript to Markdown or JSON | `nlm chats export <id> [session-id]` |
| `chat_save_to_note` | Save a chat (or one turn) as a Note | `nlm chats to-note <id> [session-id]` |
| `chat_delete` | Permanently delete all chat history for a notebook ⚠ requires `confirm=True` | `nlm chats delete <id> --confirm` |

## Studio content creation (5 tools, group `studio`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `studio_create` | **Unified** — create any artifact type ⚠ requires `confirm=True` | `nlm studio create` / `nlm audio create` / `nlm video create` / … |
| `studio_status` | Check generation progress (paginated, default 20); `include_details=True` 取详情; `action="rename"` 改名 | `nlm studio status <id>` / `nlm studio rename <artifact-id> "New"` |
| `studio_delete` | Delete artifact ⚠ requires `confirm=True` | `nlm studio delete <id> <artifact> --confirm` |
| `studio_revise` | Revise individual slides，或增删改序 comic 页；**产出新 artifact** ⚠ requires `confirm=True` | `nlm slides revise <artifact> --slide 'N instruction'` / `nlm comic revise <notebook> <comic> --page '…'` |
| `report` | **Unified** — interactive report 的元素：`action=get`（markdown + 元素表）/ `elements`（可带 `wait_for`、`include_content`）/ `generate`（先校验 plan，⚠ requires `confirm=True`） | `nlm report get` / `nlm report elements` / `nlm report element create` |

**`studio_create` artifact types:** `audio` (deep_dive / brief / critique / debate), `video` (explainer / brief / cinematic / short), `report` (Briefing Doc / Study Guide / Blog Post / interactive), `quiz`, `flashcards`, `mind_map`, `slide_deck`, `infographic`, `data_table`, `comic` (PDF 或逐页 PNG/JPG，生成 2–15 分钟), `site` (自包含 HTML web app，生成 2–5 分钟)。

Comic 生成慢到 2–15 分钟，`download_artifact` 紧跟其后时用 `wait=True` + `wait_timeout>=1200`；默认的 180 秒预算不够。

## Downloads (2 tools, group `studio`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `download_artifact` | **Unified** — download any artifact type | `nlm download audio/video/report/mind-map/… <id>` |
| `download_all_artifacts` | Download every completed artifact of one notebook — or every notebook with `all_notebooks=True` | `nlm download all <id>` / `nlm download all --all-notebooks` |

**`download_artifact` types:** `audio`, `video`, `report`, `mind_map`, `slide_deck` (PDF/PPTX/PNG/JPG), `infographic`, `comic` (PDF/PNG/JPG), `site` (HTML), `data_table`, `data_table_xlsx`, `file`, `quiz`, `flashcards`。

## Exports (1 tool, group `studio`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `export_artifact` | Export Data Tables → Google Sheets, Reports → Google Docs | `nlm export to-docs` / `nlm export to-sheets` |

## Research (3 tools, group `research`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `research_start` | Start web or Drive research (fast / deep) | `nlm research start "query"` |
| `research_status` | Poll research progress; `auto_import=True` does start→poll→import in one call；`import_state` 取 `not_requested` / `not_attempted` / `confirmed` / `unconfirmed` / `guard_unavailable` | `nlm research status <id>` |
| `research_import` | Import discovered sources; supports `cited_only` for deep research and configurable `timeout` | `nlm research import <id> <task-id>` |

`auto_import=True` 需要**原始** research task ID，并用 profile + notebook + 原始 task 三元组做本地排他 claim：同一 storage 上的多个 client 反复轮询不会重复提交同一 task；provider task ID 对不上时直接拒绝而不是猜。**不要**对 `import_unconfirmed` 盲目重试。

## Notes (1 unified tool, group `notes`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `note` | **Unified** — manage notes (action: `list`, `create`, `update`, `delete`) | `nlm note list/create/update/delete` |

Actions: `note(notebook_id, action="list"|"create"|"update"|"delete", ...)`. The `delete` action requires `confirm=True`.

## Labels (1 tool, group `organization`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `label` | **Unified** — manage source labels (action: `auto`, `list`, `reorganize`, `create`, `rename`, `set_emoji`, `move_source`, `delete`) | `nlm label auto/list/reorganize/create/rename/emoji/move/delete` |

Auto-labeling requires 5+ sources. `reorganize` can target unlabeled-only (`unlabeled_only=True`) or replace all (`confirm=True`). The `delete` action requires `confirm=True`.

## Collections (5 tools, group `organization`) — 仅 MCP，无 CLI

Native collections 在 NotebookLM 首页把**整个 notebook** 编组（与 notebook 内的 source label 是两回事）。

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `collection_list` | List all collections with their notebook IDs and emoji | 无 |
| `collection_create` | Create a collection, optionally with an initial notebook list | 无 |
| `collection_edit` | Rename a collection and/or replace its notebook list（传完整列表，只发差异；未知 `collection_id` 在写入前就抛错） | 无 |
| `collection_set_emoji` | Set or clear the collection emoji (pass `""` to clear) | 无 |
| `collection_delete` | Delete a collection ⚠ requires `confirm=True`; notebooks are not deleted | 无 |

## Sharing (4 tools, group `sharing`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `notebook_share_status` | Get sharing settings + collaborators; `artifact_id` 返回直接 `artifact_url` | `nlm share status <notebook>` |
| `notebook_share_public` | Enable / disable public link; `is_public=True` ⚠ requires `confirm=True`（v0.21.2 新增），`is_public=False` 仍无摩擦 | `nlm share public` / `nlm share private` |
| `notebook_share_invite` | Invite one collaborator by email (role defaults to `viewer`) ⚠ requires `confirm=True`（v0.21.2 新增） | `nlm share invite <notebook> <email>` |
| `notebook_share_batch` | Invite multiple collaborators in one call ⚠ requires `confirm=True` | 无 |

## Auth (2 tools, group `auth`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `refresh_auth` | Validate/reload tokens or recover a saved session; optional `profile` targets a named account without switching the active account | `nlm login` / `nlm auth refresh [--profile <name>]` |
| `save_auth_tokens` | Save cookies via Chrome DevTools MCP — FALLBACK only (prefer `nlm login`) | 无 |

## Profiles & aliases (2 tools, groups `auth` + `aliases`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `profile` | **Unified** — list saved accounts / storage status / switch (action: `list`, `status`, `switch`; `make_default=True` 同时改保存的默认） | `nlm login profile list` / `nlm login switch <name>` |
| `alias` | **Unified** — short names for notebook IDs (action: `list`, `get`, `set`, `delete`); 任何 `notebook_id` 都接受 alias | `nlm alias set/list/get/delete` |

一次 switch 作用于整个 MCP server 进程。共享同一个 server 的 app（Claude Desktop、CoWork）会让所有打开的 chat 一起切，所以切换期间每个 tool 结果都带 `active_profile_note`。server 若以 `NOTEBOOKLM_COOKIES` 启动则拒绝切换——那些 cookie 覆盖已存 profile。Alias 跨 profile 共享。

## Server (1 tool, group `server`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `server_info` | Get version, check PyPI for updates, report `auth_status` + `storage_warning` + saved profiles with storage mode | `nlm doctor` |

## Usage (1 tool, group `usage`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `usage_get` | 剩余额度：Gemini Notebook 按 compute 同时计量**短滚动窗口 + 周窗口**，各给已用/剩余百分比与 UTC 重置时间；`profile` 只影响本次调用，不改默认账号 | `nlm usage [--profile <name>]` |

## Batch & cross-notebook (2 tools, groups `automation` + `query_multi`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `batch` | **Unified** — batch ops across multiple notebooks (action: `query`, `add_source`, `create`, `delete`, `studio`)；`delete` 与 `studio` ⚠ requires `confirm=True` | `nlm batch query/add-source/create/delete/studio` |
| `cross_notebook_query` | Query multiple notebooks, get aggregated answers with per-notebook citations | `nlm cross query "…"` |

**`batch` actions:** `query`, `add_source`, `create`, `delete`, `studio`. Can target by notebook names, tags, or `all=True`.

## Pipelines (1 tool, group `automation`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `pipeline` | **Unified** — list, run or create multi-step workflows (action: `list`, `run`, `create`) | `nlm pipeline list` / `nlm pipeline run <name> --notebook <id>` |

**Built-in pipelines:** `ingest-and-podcast`, `research-and-report`, `multi-format`. Custom YAML pipelines go in `~/.notebooklm-mcp-cli/pipelines/`. v0.21.2 起 pipeline 动作里**没有** `notebook_delete`（见下方安全门）；含 Studio 生成步骤的 `pipeline(action="run")` 需要 `confirm=True`；`pipeline(action="create")` 覆盖已有同名 pipeline 需要 `overwrite=True`。

## Tags & smart select (1 tool, group `organization`)

| Tool | Purpose | CLI equivalent |
|------|---------|----------------|
| `tag` | **Unified** — tag notebooks and find relevant ones (action: `add`, `remove`, `list`, `select`) | `nlm tag add/remove/list/select` |

`select` finds notebooks by tag matching — useful for grouping queries across topics.

## Group summary

16 组，合计 55 个工具（以 `TOOL_GROUPS` 为准）：

| Group | Tools | Hide to reduce context |
|-------|-------|------------------------|
| `notebooks_read` | 3 | rarely needed alone |
| `notebooks_manage` | 3 | safe to hide for read-only users |
| `sources_read` | 4 | keep for inspection workflows |
| `sources_manage` | 4 | safe to hide for read-only users |
| `chat` | 8 | keep unless using API instead |
| `query_multi` | 1 | hide for single-notebook use |
| `organization` | 7 | hide if you don't tag or collect |
| `automation` | 2 | hide for interactive use |
| `notes` | 2 | hide for read-only |
| `aliases` | 1 | hide if you don't use aliases |
| `auth` | 3 | keep for self-recovery |
| `server` | 1 | keep — small |
| `usage` | 1 | keep when hitting rate limits |
| `sharing` | 4 | hide for solo use |
| `research` | 3 | hide if you don't research |
| `studio` | 8 | hide for query-only users |

`docs/MCP_GUIDE.md` 的 "Available groups" 只列了 14 组（漏 `aliases` 与 `usage`），以代码为准。

`NOTEBOOKLM_DISABLED_GROUPS`, `NOTEBOOKLM_DISABLED_TOOLS`, and `NOTEBOOKLM_ENABLED_TOOLS` are resolved in that order; later wins. Unknown group names are silently ignored. 隐藏走 FastMCP 的 visibility transform（`mcp.local_provider.disable(names=...)`）——工具只是不可见，并未注销。改动在 **server 重启**后生效。

## `confirm=True` 门（17 个工具签名里带 `confirm`）

`batch`、`chat_delete`、`collection_delete`、`label`、`notebook_delete`、`note`、`pipeline`、`notebook_share_public`、`notebook_share_invite`、`notebook_share_batch`、`source_add`（仅 `source_type="file"`）、`source_sync_drive`、`source_delete`、`studio_create`、`report`（仅 `action="generate"`）、`studio_delete`、`studio_revise`。

## v0.21.x 安全公告（2026-12-21）

| Advisory | CVSS | 变化的工具语义 |
|---|---|---|
| GHSA-ffp8-f3rp-pf5j | 6.4 | pipeline 动作移除 `notebook_delete`（创建 / 检查 / 执行三处都拒绝，含磁盘上已有的 YAML）；`batch(action="studio")` 与含 Studio 步骤的 `pipeline(action="run")` 强制 `confirm=True`；batch/pipeline 屏蔽 guided-only 的 Studio 格式（`interactive_report`、`report_format="interactive"`、`audio_format="immersive"`）；`pipeline(action="create")` 覆盖已有 pipeline 需 `overwrite=True` |
| GHSA-8g5h-fm8g-w8jj | 5.4 | `notebook_share_public(is_public=True)` 与 `notebook_share_invite` 新增 `confirm=True`；未确认的调用只校验参数并返回 `confirmation_required` 预览，**零 RPC 调用**；`is_public=False` 不受影响 |
| GHSA-q745-47p7-xv6p | 5.3 | MCP `source_add(source_type="file")` 新增 `confirm=True`（先返回规范化路径、文件名、扩展名、大小供审批）；常驻敏感路径 denylist（`.ssh`、`.aws`、`.gnupg`、`.config`、`.notebooklm-mcp-cli`、`/etc`、`.env*` 等，按 canonical resolved path 判定）；HTTP/SSE 传输未设 `NOTEBOOKLM_ALLOWED_FILE_DIRS` 时启动告警 |
| GHSA-q56g-hvqw-f948（v0.21.1） | 7.0 | 0.14.0–0.21.0 在 CLI/MCP 启动 credential helper 时可能执行不可信项目里的 Python 代码（可泄露保护已存 Google 登录的密钥）；helper 现已在项目工作目录之外隔离运行 |

## Related

- [[entities/gemini-notebook-mcp-cli]] — the package itself
- [[skills/gemini-notebook-mcp-cli-setup]] — install + setup recipe
- [[references/gemini-notebook-mcp-cli-known-issues]] — failure catalog
- [[concepts/mcp-multi-tool-installer]] — the `nlm setup add <client>` pattern for wiring this CLI's MCP server into 10 AI tools
