# Obsidian Wiki — Agent Context

A **skill-based framework** for building and maintaining an Obsidian knowledge base. No scripts or dependencies — everything is markdown instructions that you execute directly.

## Always reply in Chinese

## Configuration

Resolve config using the Config Resolution Protocol in `llm-wiki/SKILL.md`:

0. **Inline vault override (`@name`)** — if the request contains an `@<name>` token, resolve `<global config dir>/config.<name>` directly, overriding the steps below. See "Targeting a specific vault" right after this list.
1. **Walk up from CWD** — look for a `.env` file in the current directory, then each parent, up to `$HOME`. Stop at the first `.env` that contains `OBSIDIAN_VAULT_PATH`. If its value is empty, stop there too: tell the user which `.env` blocked resolution (a blank line copied from `.env.example` does this) instead of falling through to the global config.
2. **Global config** — if no local `.env` is found, read `<global config dir>/config`.
3. **Prompt setup** — if neither exists, tell the user to run `wiki-setup`.

The **global config dir** is XDG-style: `$XDG_CONFIG_HOME/obsidian-wiki` (default `~/.config/obsidian-wiki`). Installs that already have a `~/.obsidian-wiki` directory keep using it — **this vault does**: the active config is the `~/.obsidian-wiki/config` symlink, currently pointing at `config.notes`.

The resolved config sets `OBSIDIAN_VAULT_PATH` (where the wiki lives). It may also set `OBSIDIAN_WIKI_REPO` (where this repo is cloned) and other optional variables.

### Targeting a specific vault

You can maintain multiple vaults (each a `<global config dir>/config.<name>` file managed by `wiki-switch`) and reach any of them from any directory:

- **`@name` (per-invocation override)** — prefix or mention `@<name>` anywhere in a request to route that one command to that vault, e.g. `@work save this` or `wiki-query @personal what do I know about X`. It overrides the CWD `.env` and the active symlink **for that invocation only** — it does **not** flip your default vault. If `config.<name>` doesn't exist, the skill reports it and lists available vaults; do **not** silently fall back to the default. The `@name` is stripped before the rest of the request is used as content.
- **`/wiki-switch <name>` (persistent default)** — re-points the active symlink so all future requests use that vault. This is your default "brain" vault; use `@name` to dip into the other one without switching.

**After reading config, always read `$OBSIDIAN_VAULT_PATH/AGENTS.md` if it exists.** It contains owner-specific conventions (domain vocabulary, ingest preferences, writing style, project scoping) that override framework defaults for all skills. Apply it for the duration of the session.

**Timestamps come from `obsidian-wiki memory now`** (`--date` for a bare date). It honors the vault's `timezone:` key in `index.md` and prints UTC in the `Z` spelling without one. Write what it prints into `created:`, `updated:`, and `lifecycle_changed:`; never derive a stamp from `date -u` or estimate one.

## Vault Structure

```
$OBSIDIAN_VAULT_PATH/
├── index.md                # Master index — every page listed, always kept current
├── log.md                  # Chronological activity log (ingests, updates, lints)
├── hot.md                  # Session hot cache — ~500-word semantic snapshot of recent activity
├── .manifest.json          # Tracks every ingested source: path, timestamps, pages produced
├── _meta/
│   ├── taxonomy.md         # Controlled tag vocabulary
│   ├── profile.md          # Durable facts about the vault owner (memory skill)
│   ├── todos.md            # Open threads carried between sessions (memory skill)
│   └── *.base              # Obsidian Bases dashboard definitions (wiki-dashboard skill)
├── _insights.md            # Graph analysis output (hubs, bridges, dead ends)
├── _raw/                   # Staging area — drop rough notes here, next ingest promotes them
├── _readouts/              # Derived narrative readouts saved by wiki-narrate — not knowledge pages
├── concepts/               # Abstract ideas, patterns, mental models
├── entities/               # Concrete things — people, tools, libraries, companies
├── skills/                 # How-to knowledge, techniques, procedures
├── references/             # Factual lookups — specs, APIs, configs
├── synthesis/              # Cross-cutting analysis connecting multiple concepts
├── journal/                # Time-bound entries — daily logs, session notes
└── projects/
    └── <project-name>.md   # One page per project synced via wiki-update
```

Every wiki page has required frontmatter: `title`, `category`, `tags`, `sources`, `created`, `updated`. Pages connect via internal links — `[[wikilinks]]` by default, or standard Markdown links when `OBSIDIAN_LINK_FORMAT=markdown` is set in config.

## Skill Routing

Skills live in `.skills/<name>/SKILL.md` (this vault's local customizations) or in the installed package's `_data/skills/` (the 40 bundled skills, symlinked into each agent's skills dir). Match the user's intent to the right skill:

| User says something like… | Skill |
|---|---|
| "set up my wiki" / "initialize" | `wiki-setup` |
| "/wiki-history-ingest claude" / "/wiki-history-ingest codex" / "/wiki-history-ingest hermes" / "/wiki-history-ingest pi" | `wiki-history-ingest` |
| "ingest" / "add this to the wiki" / "process these docs" / "process this export" / "ingest this data" / logs, transcripts / "/ingest-url <url>" / "add this URL" / "ingest this link" / "save this page" | `wiki-ingest` |
| "import my Claude history" / "mine my conversations" | `claude-history-ingest` |
| "import my Codex history" / "mine my Codex sessions" | `codex-history-ingest` |
| "import my Hermes history" / "mine my Hermes memories" / "ingest ~/.hermes" | `hermes-history-ingest` |
| "import my OpenClaw history" / "mine my OpenClaw sessions" / "ingest ~/.openclaw" | `openclaw-history-ingest` |
| "import my Copilot history" / "mine my Copilot sessions" / "ingest ~/.copilot" | `copilot-history-ingest` |
| "import my Pi history" / "mine my Pi sessions" / "ingest ~/.pi" | `pi-history-ingest` |
| "what's the status" / "what's been ingested" / "show the delta" | `wiki-status` |
| "wiki insights" / "hubs" / "wiki structure" | `wiki-status` (insights mode) |
| "is my vault at equilibrium" / "wiki equilibrium" / "is maintenance done" / "are my skills fighting" | `wiki-status` (equilibrium mode) |
| "what do I know about X" / "find info on Y" / any question | `wiki-query` |
| "challenge this" / "argue against X" / "what did I decide about X?" | `wiki-query` (challenge query) |
| "/wiki-context-pack" / "use my vault as context" / "context pack for X" / "context slice for X" / "bounded context for Y" | `wiki-context-pack` |
| "/wiki-narrate" / "narrate" / "briefing" / "explain this topic" | `wiki-narrate` |
| "audit" / "lint" / "find broken links" / "wiki health" | `wiki-lint` |
| "/wiki-link-limit" / "check page size" / "页面太大" / "有没有超过 1MB 的页面" / "Obsidian 白屏排查" | `wiki-link-limit` |
| "dedup my wiki" / "find duplicate pages" / "merge duplicates" / "identity resolution" / "consolidate my wiki" | `wiki-dedup` |
| "rebuild" / "start over" / "archive" / "restore" | `wiki-rebuild` |
| "link my pages" / "cross-reference" / "connect my wiki" | `cross-linker` |
| "fix my tags" / "normalize tags" / "tag audit" | `tag-taxonomy` |
| "update wiki" / "sync to wiki" / "save this to my wiki" | `wiki-update` |
| `@work update wiki` / `wiki-query @personal ...` / `@research save this` | Any matching wiki skill + Config Resolution Protocol `@name` override |
| "export wiki" / "export graph" / "graphml" / "neo4j" / "export to OKF" / "OKF bundle" / "open knowledge format" | `wiki-export` |
| "import wiki" / "import from export" / "load graph.json" / "import vault" / "import OKF bundle" / "/wiki-import" | `wiki-import` |
| "color my graph" / "color code obsidian" / "color by tag/category/visibility" | `graph-colorize` |
| "save this" / "/wiki-capture" / "capture this" / "file this conversation" / "/wiki-capture --quick" / "quick capture" / "capture this finding" / "save this gotcha" / "drop to raw" | `wiki-capture` |
| "/wiki-research [topic]" / "research X" / "find everything about Y" | `wiki-research` |
| "create a dashboard" / "vault dashboard" / "show all X as a table" / "dynamic view" | `wiki-dashboard` |
| "synthesize my wiki" / "find connections" / "what concepts keep coming up together" / "/wiki-synthesize" | `wiki-synthesize` |
| "create a new skill" | `skill-creator` |
| "/vault-skill-factory" / "make a skill from my wiki" / "turn these pages into a skill" / "package my notes on X as a skill" / "build a domain-expert skill from my vault" | `vault-skill-factory` |
| "/wiki-claude [topic]" / "/wiki-codex [topic]" / "/wiki-hermes [topic]" / "/wiki-openclaw [topic]" / "/wiki-copilot [topic]" / "/wiki-pi [topic]" | `wiki-agent` |
| "/memory-bridge" / "browse codex memory" / "what did codex know about X" / "compare tool memories" / "cross-tool memory" | `memory-bridge` |
| "/session-brain" / "build my session map" / "cluster my claude sessions" / "rebuild the session graph" / "what topics have gone stale" | `session-brain` |
| "/wiki-sessions [topic]" / "which session did I do X in" / "find the session about X" / "when did I last work on X" / "have I done this before" | `session-search` |
| "/daily-update" / "morning sync" / "refresh the wiki index" / "set up the daily cron" / "install terminal notification" | `daily-update` |
| "/impl-validator" / "check this implementation" / "validate what you did" / "is this correct?" | `impl-validator` |
| "/wiki-switch NAME" / "switch to my work wiki" / "switch vault" / "change wiki" / "list my wikis" / "show my vaults" / "create a new vault config" | `wiki-switch` |
| "/wiki-digest" / "what did I learn this week" / "weekly digest" / "knowledge summary" / "what's new in my wiki" / "summarize my recent learning" / "monthly review" | `wiki-digest` |
| "/wiki-stage-commit" / "review staged pages" / "commit staged writes" / "promote staged pages" / "what's waiting in staging" | `wiki-stage-commit` |
| "restyle Obsidian" / "adjust the vault layout" / "CSS snippet" / "tune tabs/sidebars/graph panes" | `obsidian-layout-adjustment` |

### Session history: ingest vs. retrieve

Three skills read agent session caches, and they are not interchangeable:

- `wiki-history-ingest` (and its per-agent variants) **ingests** — distils sessions into permanent vault pages.
- `wiki-agent` **ingests a slice** — finds sessions about one topic in another agent's history and pulls them into the vault.
- `session-brain` / `session-search` **retrieve** — build a topic graph over the raw sessions and find or load one. They write a sidecar at `~/.claude/session-brain/` and never touch the vault.

If the user wants knowledge preserved, ingest. If they want to find the session where something happened, retrieve.

**Response in Chinese to the results of the execution of the above kills**

## Cross-Project Usage

The main use case: you're working in some other project and want to sync knowledge into your wiki, query it, or compile bounded context. Three portable skills handle this — `wiki-update`, `wiki-query`, and `wiki-context-pack`. They work from any directory.

### wiki-update (write to wiki)

1. Resolve config using the Config Resolution Protocol to get `OBSIDIAN_VAULT_PATH`
2. Scan the current project: README, source structure, git log, package metadata
3. Distill what's worth remembering (architecture decisions, patterns, trade-offs — not code listings)
4. Write to `$VAULT/projects/<project-name>.md`, cross-linking to concept/entity pages as needed
5. Update `.manifest.json`, `index.md`, and `log.md`

On repeat runs, it checks `last_commit_synced` in `.manifest.json` and only processes the delta via `git log <last_commit>..HEAD`.

### wiki-query (read from wiki)

1. Resolve config using the Config Resolution Protocol to get `OBSIDIAN_VAULT_PATH`
2. Scan titles, tags, and `summary:` frontmatter fields first (cheap pass)
3. Only open page bodies when the index pass can't answer
4. Return a synthesized answer with `[[wikilink]]` citations

### wiki-context-pack (read-only context)

1. Resolve the target vault and read its owner `AGENTS.md`
2. Rank existing notes without requiring schema migration
3. Compile summaries and selected excerpts within a hard token budget
4. Return a provenance-rich pack; never write it back to the vault

## Visibility Tags (optional)

Pages can carry a `visibility/` tag to mark their intended reach. **This is entirely optional** — untagged pages behave exactly as they always have (visible everywhere). The system stays single-vault, single source of truth.

| Tag | Meaning |
|---|---|
| *(no tag)* | Same as `visibility/public` — visible in all modes |
| `visibility/public` | Explicitly public — visible in all modes |
| `visibility/internal` | Team-only — excluded when querying in filtered mode |
| `visibility/pii` | Sensitive data — excluded when querying in filtered mode |

**Filtered mode** is opt-in, triggered by phrases like "public only", "user-facing answer", "no internal content", or "as a user would see it" in a query. Default mode shows everything.

`visibility/` tags are **system tags** — they don't count toward the 5-tag limit and are listed separately from domain/type tags in the taxonomy.

See `wiki-query` and `wiki-export` skills for how the filter is applied.

### Hub Tag Cohesion

`_meta/taxonomy.md` defines a set of hub/umbrella tags. Low pairwise cohesion on those tags is expected: they are discovery facets, not topic clusters. Do not add pairwise links solely to raise their cohesion score. Cohesion checks apply to narrow domain tags and project/product anchor tags.

## Core Principles

- **Compile, don't retrieve.** The wiki is pre-compiled knowledge. Update existing pages — don't append or duplicate.
- **Track everything.** Update `.manifest.json` after ingesting, `index.md`, `log.md`, and `hot.md` after any write operation.
- **Connect with `[[wikilinks]]`.** Every page should link to related pages. This is what makes it a knowledge graph, not a folder of files.
- **Frontmatter is required.** Every wiki page needs: `title`, `category`, `tags`, `sources`, `created`, `updated`.
- **Single source of truth.** Visibility tags shape how content is surfaced — they don't duplicate or separate it.
- **Keep context warm.** `hot.md` is a ~500-word semantic snapshot of recent activity. Every write skill updates it so the next session can pick up where the last one left off without crawling the full vault.
- **Write memory through the CLI.** `index.md`, `log.md`, `hot.md`, `_meta/profile.md`, and `_meta/todos.md` are maintained by `obsidian-wiki memory`, which locks and writes atomically. Call `obsidian-wiki memory sync --verb <VERB> --field k=v` after a write operation instead of editing those files by hand — hand edits in a parallel run drop whichever write lands second. The one exception is `## Key Takeaways` in `hot.md`, which is yours: pass it with `memory hot --takeaways`.
- **Refresh the semantic index at the end of every ingest.** Run `qmd update && qmd embed` after the pages are written. `update` alone only stages the files: an indexed-but-unembedded page matches BM25 keywords but is invisible to vector search, so `wiki-query` silently loses it. Two disjoint collections: `notes-wiki` (compiled pages) and `notes-papers` (`_raw/` + `Clippings/` raw sources). Never cite a `notes-papers` hit as compiled knowledge — cite it as a raw source, separately.

## Gotchas（实测记录）

这几条都是踩过坑后从框架源码或实测确认的，不是推测。按「现象 → 根因 → 正确做法」记。

### 1. 大仓库取源码：不要全量 clone

- **现象**：`git clone --depth 1 https://github.com/<大仓>` 在 96MB 处挂住，`.git/objects/pack/tmp_pack_*` 一直不落地，`shallow.lock` 残留，`rev-parse HEAD` 报 `Needed a single revision`。
- **根因**：浅克隆仍然要拉该提交的**完整工作树**（含 `site/` 下 660 个 webp、184 个 png 等二进制资产）；卡住的是 checkout 与 blob 传输，不是历史。
- **正确做法**：只要最新代码 → 稀疏 + blob 过滤，实测 3.2MB、秒级完成。

  ```bash
  git clone --depth 1 --filter=blob:none --sparse <url> src
  git -C src sparse-checkout set internal plugins build   # 只取需要的目录
  ```

- 诊断用 `GIT_HTTP_LOW_SPEED_LIMIT=1000 GIT_HTTP_LOW_SPEED_TIME=30` 让网络停滞尽快失败，而不是无限等。

### 2. `[[_raw/...]]` 只有 `_raw/_archived/` 才是合法链接

- **现象**：页面里写 `[[_raw/github-xxx|github-xxx]]`（快照在 `_raw/` 顶层），`obsidian-wiki lint` 报 `broken_links`；把文件挪进 `_raw/_archived/` 后立刻归零。
- **根因**（源码确认，非经验）：两套解析路径。
  - 通用链接走 `PageIndex`，而页面集合来自 `vault.py:19` 的 `SKIP_DIRS`（含 `_raw`）→ `iter_md` 永不返回 `_raw/` 下任何文件 → 该目标永远解析不到 → 判为断链（`lint.py:348`、`lint.py:430-434`）。
  - 特例只有一条：`provenance.py:180` `archive_wikilink_relpath()` 认 **`_raw/_archived/**`**（要求 `len(parts)>=3 且 parts[0]=="_raw" 且 parts[1]=="_archived"`），改用 `(vault/rel).is_file()` 直查文件系统（`lint.py:341-347`）。
- **推论**：`.md` 后缀可有可无（`archive_wikilink_relpath` 会补），**决定成败的只有 `_raw/_archived/` 这个前缀**。快照放 `_raw/` 顶层 = 必然断链。
- **正确做法**：`snapshots:` 与正文 Sources 段统一写 `[[_raw/_archived/<stem>|<stem>]]`；manifest 的 key 用归档后的路径。

### 3. `obsidian-wiki ast-extract` 拿不到真调用图（2026.11.9）

- **现象**：对 magpie（9,554 个 `.go`）跑 `ast-extract`，`stats.files_processed` 只有 **2000**；`edges` 里只有 `imports` / `defines` / `inherits`，**没有任何 `calls` 边**；`god_nodes` 前十里全是 `import::testing`、`import::strings` 这类标准库节点。
- **根因**（源码确认）：
  - `ast_extractor.py:393` `extract_directory(root, *, max_files: int = 2000)`，`ast_extractor.py:400` 到上限即 `break`，CLI 无参数可调。采样还是遍历序，**恰好漏掉体积最大的 `gateway`/`agent`/`gui`/`library`/`sessions`**。
  - `LangSpec` 只声明 `class_pat` / `func_pat` / `import_pats`（少数语言有 `inherit_pat`），**没有调用关系模式** → 该工具在任何语言上都产不出 `calls`。
  - `god_nodes` 按总度数排，import 节点度数最高 → 架构枢纽被顶掉。
- **替代做法**（确定性、无 LLM）：
  1. 稀疏浅克隆取全量源码（见第 1 条）；
  2. 包级 import 图：正则解析 `import (...)` 块，只留模块前缀 → fan-in / fan-out；
  3. 跨包调用图：先收集每个包导出的 `func`，再在 import 它的包里数 `pkg.Func(` → 得到调用边；
  4. 嵌入图：解析 `type X struct { ... }` 里的裸类型行（Go 的「继承」）。

  局限：`pkg.Func(` 匹配不区分同名方法与接口分派，得到的是**上界近似**。

### 4. 等待型后台任务：不要起独立的 `until` 循环

- **现象**：为等一个慢操作（clone / 编译 / 服务就绪）起了 `until <condition>; do sleep 3; done`，后来主任务被杀、目标目录被换掉或删掉，循环**永不退出**，静默空转（实测跑了 2 小时 48 分才被 `ps` 发现）。
- **根因**：等待条件与产出者的生命周期**脱钩**。`until` 只轮询状态，不感知「生产者已经死了」——生产者被杀后，状态永远达不到，循环就从「等待」变成「永久空转」。换路径重跑时尤其容易中招：等待者盯着旧路径，新任务跑在另一个路径。
- **正确做法**：
  - **把等待和主任务写进同一次调用**：`git clone … && echo ready`，让 shell 自己串行，不产生第二个进程。
  - 必须后台等待时（例如轮询端口、日志行），用结束条件明确的循环，并**在停主任务时一并停掉等待者**——`TaskStop` 返回成功不等于等待者也退了。
  - 终止后**复查**，别只信返回值：

    ```bash
    ps -p <pid>                  # 单个进程是否真的没了
    pgrep -fl "<目标路径>"        # 还有没有盯着这条路径的壳
    ```

  - 排查可疑常驻进程的归属：`ps -o ppid= -p <pid>` 反查父进程。

- **一般规则**：起后台任务后，清场按「**谁在等谁**」来做，而不是按「我停了哪一个」来做。

## Architecture Reference

For the full pattern (three-layer architecture, page templates, project org), read `.skills/llm-wiki/SKILL.md`.

The vault format is structurally conformant with the [Open Knowledge Format (OKF) v0.2](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md) — markdown files with YAML frontmatter, category subfolders, reserved `index.md`/`log.md`. `wiki-export` (OKF mode) and `wiki-import` are the bridge: they translate between our native frontmatter (`title`/`category`/`tags`/`sources`/`created`/`updated` + `summary`) and OKF (`type`/`title`/`description`/`tags`/`generated`/`sources`, plus `status` and `verified` from lifecycle and trust reviews), making vaults exchangeable with any OKF tool. The OKF round-trip is lossless; the `graph.json` round-trip is not.
