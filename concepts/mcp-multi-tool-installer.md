---
title: "MCP Multi-Tool Installer — `nlm setup add <client>` 模式"
category: concepts
tags:
  - mcp
  - cli
  - dx
  - pattern
summary: 通过每个工具一条 CLI 命令,把 MCP server 配置分发到 10 个 AI 工具(16 条以上路径、4 种顶层 schema),而不必让用户手动编辑每个工具各自的配置文件。
sources:
  - https://github.com/jacob-bd/gemini-notebook-mcp-cli/blob/main/docs/CLI_GUIDE.md
created: 2026-08-06
updated: 2026-12-23T08:40:11Z
tier: supporting
lifecycle: reviewed
lifecycle_reason: "refreshed against jacob-bd/gemini-notebook-mcp-cli upstream HEAD 6d3a702 (v0.21.2, 2026-12-21)"
lifecycle_changed: "2026-12-23"
base_confidence: 0.88
provenance:
  extracted: 0.80
  inferred: 0.15
  ambiguous: 0.05
relationships:
  - target: "[[entities/gemini-notebook-mcp-cli]]"
    type: uses
  - target: "[[concepts/mcp-server-protocol-quirks]]"
    type: related_to
  - target: "[[concepts/auth-status-semantics]]"
    type: related_to
  - target: "[[references/gemini-notebook-mcp-cli-tools]]"
    type: related_to
---

# MCP Multi-Tool Installer — `nlm setup add <client>` 模式

> 当你的 MCP server 需要同时被 Claude Code、Claude Desktop、Gemini CLI、Cursor、Windsurf、GitHub Copilot、Cline、Antigravity、Codex CLI / ChatGPT desktop、OpenCode 等等工具访问时,不应该让用户去手动编辑十几条不同路径下的配置文件。每个工具一条 CLI 命令即可:`nlm setup add <client>`。

## 为什么这件事并不简单

每个 AI 工具都把 MCP server 配置存在不同的位置,格式和结构也各不相同:

| 工具 | 路径 | 顶层 key | 备注 |
|------|------|----------|------|
| Claude Code | `~/.claude.json` | `mcpServers` | 优先走 `claude mcp add`;PATH 里没有 `claude` 时只打印手动片段并失败 |
| Claude Desktop `regular`(macOS) | `~/Library/Application Support/Claude/claude_desktop_config.json` | `mcpServers` | |
| Claude Desktop `3p`(macOS) | `~/Library/Application Support/Claude-3p/claude_desktop_config.json` | `mcpServers` | Relay AI / 3P profile |
| Claude Desktop `regular`(Windows) | `%APPDATA%\Claude\claude_desktop_config.json` | `mcpServers` | MSIX 安装时在 `%LOCALAPPDATA%\Packages\<family>\LocalCache\Roaming\Claude\`,迁移后在 `…\Claude-Data\<family>\` |
| Claude Desktop `3p`(Windows) | `%LOCALAPPDATA%\Claude-3p\claude_desktop_config.json` | `mcpServers` | |
| Claude Desktop `regular` / `3p`(Linux) | `$XDG_CONFIG_HOME`(默认 `~/.config`)下的 `Claude/` 与 `Claude-3p/` | `mcpServers` | |
| Gemini CLI | `~/.gemini/settings.json` | `mcpServers` | 额外要求 `trust: true`,setup 会先问一次 |
| Cursor | macOS `~/.cursor/mcp.json`;Windows `%APPDATA%\Cursor\User\mcp.json`;Linux `~/.config/cursor/mcp.json` | `mcpServers` | |
| Windsurf | macOS `~/.codeium/windsurf/mcp_config.json`;Windows `%APPDATA%\Codeium\windsurf\mcp_config.json`;Linux `~/.config/codeium/windsurf/mcp_config.json` | `mcpServers` | |
| GitHub Copilot(workspace) | `.vscode/mcp.json` | **`servers`** ⚠️ | `nlm setup add github-copilot` |
| GitHub Copilot(user) | macOS `~/Library/Application Support/Code/User/mcp.json`;Windows `%APPDATA%\Code\User\mcp.json`;Linux `$XDG_CONFIG_HOME/Code/User/mcp.json` | **`servers`** ⚠️ | `nlm setup add github-copilot --scope user` |
| Cline CLI | `~/.cline/data/settings/cline_mcp_settings.json` | `mcpServers` | 独立 CLI 路径,**不是** VS Code 扩展路径 |
| Antigravity | `~/.gemini/antigravity/mcp_config.json` | `mcpServers` | |
| Codex CLI / ChatGPT desktop | `$CODEX_HOME/config.toml`,默认 `~/.codex/config.toml` | **`mcp_servers`**(TOML) | 优先走 `codex mcp add`,否则用 tomlkit 改文件;两个 app 共享同一份配置 |
| OpenCode | `~/.config/opencode/opencode.json` | **`mcp`** ⚠️ | 条目是 `type: local` + `command: [binary]` + `enabled` + `timeout`,并额外写全局 `experimental.mcp_timeout` |

**10 个 client、16 条以上路径、4 种顶层 schema**(`mcpServers` / `servers` / `mcp` / TOML 的 `mcp_servers`),再乘上 Claude Desktop 的双 profile。**在这种规模下手动编辑非常容易出错**——路径写错、key 写错、漏掉外层包装、忘记重启工具。

## `nlm setup add <client>` 接口

```bash
nlm setup add claude-code
nlm setup add claude-desktop
nlm setup add claude-desktop --profile 3p     # regular | 3p | both
nlm setup add gemini
nlm setup add cursor
nlm setup add windsurf
nlm setup add github-copilot                  # 当前 workspace
nlm setup add github-copilot --scope user     # VS Code user profile
nlm setup add cline
nlm setup add antigravity
nlm setup add codex                           # Codex CLI + ChatGPT desktop
nlm setup add opencode
nlm setup add json                            # 面向其他工具的片段向导
nlm setup add all                             # 扫描并交互式配置全部

nlm setup list                                # 显示所有 client 的配置状态
nlm setup remove claude-desktop --profile regular
```

别名:`copilot` → `github-copilot`,`chatgpt-desktop` → `codex`。`--profile` 只对 `claude-desktop` 有效、`--scope` 只对 `github-copilot` 有效,传错会直接报错退出。

对于不受支持的工具,`nlm setup add json` 是一个**交互式向导**:它会依次询问 uvx 还是 binary、完整路径还是命令名、是否带 `mcpServers` 外层包装,然后把 JSON 片段打印出来并复制到剪贴板。裸跑 `nlm setup` 的主菜单里也有 **Copy MCP setup for a tool not listed** 走同一条路。

## 一些微妙但重要的行为

1. **只有 Claude Desktop 拒绝创建缺失的 profile。** `nlm setup add claude-desktop` 只写**已检测到**的 profile(`regular` / `3p`),绝不凭空造一个;`nlm setup remove` 同理。`claude-code` 需要 PATH 里有 `claude`,没有就打印手动片段并失败。其余 8 个 client 走的是"读不到就当空 dict,然后 `mkdir -p` + 原子写"——所以 `nlm setup add gemini` 在没装 Gemini CLI 的机器上也会把 `~/.gemini/settings.json` 建出来。
2. **对 Claude Desktop 的多 profile 有感知。** Claude Desktop 同时存在两套并行 profile——`regular` 和 `Relay AI / 3P`(macOS 上就是 `Application Support/Claude/` 与 `Application Support/Claude-3p/`)。两者都检测到时会问要面向哪一个,脚本场景可传 `--profile regular|3p|both`。
3. **"进程正在运行就拒绝写入"只针对 Claude Desktop。** CLI 分别检测 regular 与 3P 实例(以及 Relay AI 启动器持有的 3P 实例),任一在跑就拒绝写,因为 Claude 可能在退出时重写配置把改动冲掉。macOS 窗口关掉后残留的 Crashpad 辅助进程不算活跃实例,当前版本会忽略它。
4. **移除操作是有范围限定的。** 移除只会列出那些包含 `gemini-notebook-mcp` 或可识别旧版条目(`notebooklm-mcp`、`notebooklm`)的 profile/配置;同一配置文件里其他不相关的 MCP 不会被触碰。向导里旧名字标成 **⚠ old name** 并归到 **Needs a fix**,勾上就重命名为 `gemini-notebook-mcp`、保留其余设置。
5. **是 JSON 合并,不是整体覆盖。** CLI 用字典更新(dict-update)语义合并进现有配置文件——已有的 MCP 条目会被保留,只新增/更新这一个。
6. **写之前先备份,写的时候原子替换。** 任何被改动的配置文件或被删的 skill 目录,都会先在 `~/.notebooklm-mcp-cli/backups/` 留一份带时间戳的私有备份(目录 `0700`、文件 `0600`);备份建不出来就整体中止。写文件走"同目录临时文件 + `os.replace`",并且**拒绝符号链接**。配置里带注释或自定义格式(VS Code 的 JSONC `mcp.json`)时,CLI 拒绝改写,只打印路径让你手动处理。
7. **删除要过两道默认否的确认。** 向导的 Remove 把清单分成 **MCP connections** 与 **Skills** 两组且默认全不选;删 MCP 配置和删 skill 目录各有一次独立的、默认 No 的确认。

## 两条命令即完成安装

结合 `nlm login`,整个上手流程就是两条命令:

```bash
uv tool install notebooklm-mcp-cli   # 第 1 步:拿到二进制文件
nlm setup add claude-code            # 第 2a 步:接入 Claude Code
nlm login                           # 第 2b 步:认证
```

新 profile 在打开浏览器之前会先问一句:登录存成 **Protected**(OS keystore 加密,推荐)还是 **Plain file**。脚本里用 `nlm login --storage protected`(或 `file`)跳过这一问。

对比一下旧版 [[skills/notebooklm-mcp-setup]] 方案所需的步骤:

1. `uv tool install` ✓
2. `claude mcp add --global ...`,需要用对名称和 scope ← 容易出错
3. 如果第 2 步出问题,还要手动编辑 `~/.claude.json` ← 容易出错
4. 重启 Claude Code
5. `notebooklm-mcp-auth` 并粘贴 cookie ← 体验很差

`nlm setup add` 去掉了这五步中的三步。

## 这个模式可以泛化成什么

任何需要把自己安装进多个第三方工具的 CLI,都可以采用同样的模式:

- **N 个目标工具** × **M 种 schema 差异** × **K 种 profile 变体** → 每个目标一条 CLI 命令
- **先检测,后创建**——但只对"profile 缺失即意味着工具没装"的目标强制;其余目标允许直接建文件
- **目标进程运行时拒绝写入**(否则改动会被覆盖)
- **改前备份 + 原子写 + 拒绝符号链接与带注释的 JSONC**,让"改坏了"永远可回滚
- **交互式 JSON 向导**作为不受支持工具的应急通道

`nlm setup add json` 这个向导尤其值得直接借鉴——它和 `gh auth login` 是同一种用户体验,能避免"把你工具的配置文件发给我看看"这种支持负担。

## 相关

- [[concepts/mcp-server-protocol-quirks]] — 这个模式所依托的底层 scope/JSON 差异问题
- [[entities/gemini-notebook-mcp-cli]] — 生产环境实现
- [[concepts/auth-status-semantics]] — 与之配套的 `nlm doctor`
- [[references/gemini-notebook-mcp-cli-tools]] — 同一个 CLI 的 55 工具参考卡
