---
title: "安装 gemini-notebook-mcp-cli — install + nlm setup add + nlm login"
category: skills
tags:
  - mcp
  - claude-code
  - notebooklm
  - install
  - google
summary: 安装 gemini-notebook-mcp-cli(v0.21.0),用 `nlm setup` 向导或 `nlm setup add <client>` 为 11 个 MCP 客户端配置 55 工具的 server,再通过浏览器驱动的登录完成认证。
sources:
  - https://github.com/jacob-bd/gemini-notebook-mcp-cli
  - https://github.com/jacob-bd/gemini-notebook-mcp-cli/blob/main/docs/GETTING_STARTED.md
  - https://github.com/jacob-bd/gemini-notebook-mcp-cli/blob/main/docs/AUTHENTICATION.md
  - https://github.com/jacob-bd/gemini-notebook-mcp-cli/blob/main/docs/CLI_GUIDE.md
  - https://github.com/jacob-bd/gemini-notebook-mcp-cli/blob/main/docs/MCP_GUIDE.md
created: 2026-08-06
updated: 2026-12-21T09:40:40Z
tier: core
lifecycle: reviewed
lifecycle_changed: "2026-08-06"
base_confidence: 0.85
provenance:
  extracted: 0.80
  inferred: 0.15
  ambiguous: 0.05
relationships:
  - target: "[[entities/gemini-notebook-mcp-cli]]"
    type: related_to
  - target: "[[concepts/cdp-cookie-extraction]]"
    type: uses
  - target: "[[concepts/mcp-multi-tool-installer]]"
    type: uses
  - target: "[[concepts/multi-profile-google-auth]]"
    type: uses
  - target: "[[concepts/auth-status-semantics]]"
    type: related_to
  - target: "[[concepts/mcp-server-protocol-quirks]]"
    type: related_to
  - target: "[[references/gemini-notebook-mcp-cli-known-issues]]"
    type: related_to
  - target: "[[references/gemini-notebook-mcp-cli-tools]]"
    type: related_to
  - target: "[[skills/notebooklm-mcp-setup]]"
    type: replaces
---

# 安装 gemini-notebook-mcp-cli

> **取代**旧版 [[skills/notebooklm-mcp-setup]] 方案。如果你之前安装的是老版本的 `notebooklm-mcp-server`,请按本页底部的迁移说明操作。

## 5 分钟安装

```bash
# 1. 安装(推荐用 uv;pip 和 pipx 也可以)
uv tool install notebooklm-mcp-cli

# 2. 验证
nlm --version                  # → notebooklm-mcp-cli 0.21.x(v0.21.0,2026-12-20)
which notebooklm-mcp            # → ~/.local/bin/notebooklm-mcp

# 3. 为你的 AI 工具自动配置 MCP(不需要手动编辑 JSON)
nlm setup                       # 推荐:交互式向导(状态 / 添加 / 移除 / 凭据保护)
nlm setup add claude-code      # 或者直接连一个: claude-desktop, codex, gemini,
                                # cursor, windsurf, github-copilot, cline,
                                # antigravity, opencode
nlm setup list                  # 验证

# 4. 认证(会启动一个受管理的浏览器会话)
nlm login                      # 新 profile 会先问 Protected(加密)还是 plain

# 5. 重启你的 AI 工具,然后问它:
#    "列出我所有的 Gemini Notebook 笔记本"
```

就这样——不需要手动编辑 JSON,也不需要粘贴 cookie(浏览器驱动的流程会处理认证)。

Claude Desktop 用户可以跳过第 3 步:从 release 页下载 `.mcpb` 扩展文件,双击即完成安装。
不想装 uv 也可以用 `uvx --from notebooklm-mcp-cli nlm setup add cursor` 这类一次性调用。

## 认证实际是怎么工作的

`nlm login` **不**使用 OAuth(Google 没有为 NotebookLM 提供 OAuth)。它会启动一个专用的受管理浏览器 profile(`~/.notebooklm-mcp-cli/chrome-profiles/<name>/`),你在里面登录一次 Google 账号,随后 cookie + CSRF token + session ID 会被提取出来并缓存到 `~/.notebooklm-mcp-cli/profiles/<name>/`。后续登录会复用已保存的浏览器 profile——只是重新提取新鲜的 cookie,不需要人工介入。

**浏览器分两条路径**:

- **Chromium 系走 CDP**(Chrome DevTools Protocol)。
- **Firefox 不走 CDP / WebDriver**:用独立 profile + 直接读它的 cookie store。因为无法证明当前是哪个 Google 账号,对已保存 profile 重新登录时必须显式加 `nlm login --force`。

支持的浏览器:Google Chrome、Arc(macOS)、Dia(macOS)、Brave、Microsoft Edge、Edge Beta、Chromium、Firefox、Vivaldi、Opera。默认 `auto` 自动探测,可用 `nlm config set auth.browser <b>` 或环境变量 `NLM_BROWSER` 指定(合法值:`auto, chrome, arc, brave, edge, edge-beta, chromium, firefox, vivaldi, opera`)。也可以复用外部托管的 CDP 实例:`nlm login --provider openclaw --cdp-url http://127.0.0.1:18800`。

**凭据存储有两种模式**(新 profile 在打开浏览器之前就会问):

| 模式 | 落盘形态 | 说明 |
|------|----------|------|
| **File mode**(`--file`) | 明文 JSON(`0600`) | **默认**,升级不会自动迁移 |
| **Protected mode** | `credentials.enc`,AES-256-GCM | 密钥按机器唯一生成,存进系统原生 keystore(macOS Keychain / Linux SecretService / Windows 凭据管理器);官方推荐 |

切换:`nlm auth storage status` / `nlm auth storage set protected`(可加 `--profile <name>`)/ `nlm auth storage set file`;脚本里登录时用 `nlm login --storage protected|file` 跳过提问;交互式入口是 `nlm setup` → **Credential protection**。Protected mode **只**保护本 CLI 存下的凭据,不动浏览器 profile 目录、磁盘上手动导出的 `cookies.txt`、shell 里的 `NOTEBOOKLM_COOKIES`、旧的 `~/.notebooklm-mcp/auth.json`,以及带认证信息的 debug 产物。

```
┌────────────────────┐   CDP launch    ┌──────────────────────────┐
│  nlm login         │ ──────────────→ │  Managed Chrome profile   │
│  (CLI / standalone)│                 │  (~/.notebooklm-mcp-cli/ │
└────────────────────┘                 │   chrome-profiles/default)│
                                       └──────────┬───────────────┘
                                                  │ user logs in to Google
                                                  ↓
                                       ┌──────────────────────────┐
                                       │  profiles/default/       │
                                       │   auth.json (cookies +   │
                                       │   CSRF + session + email)│
                                       └──────────────────────────┘
```

认证生命周期已完全自动化:
- cookie 每次请求都会轮换 → 针对已保存的 profile 通过 CDP 自动刷新
- CSRF token 数分钟后过期 → 在 MCP 启动时自动提取
- session ID 每个会话都会轮换 → 在 MCP 启动时自动提取
- Build label(`bl` 参数) → 在登录/CSRF 刷新期间自动提取

如果你想查看认证状态:

```bash
nlm login --check                 # 实时状态(绕过缓存)
nlm auth refresh                  # 无交互刷新;失败时退出码非零(v0.15.4+ 给出可操作诊断)
nlm auth refresh --profile work   # 刷新指定 profile
nlm auth refresh --http-only      # 只做校验,不打开浏览器
nlm doctor                        # 一站式诊断
nlm doctor auth-replay            # 排查浏览器绑定的 auth replay 失败
```

MCP server 还暴露了 `server_info`,会报告 5 种认证状态中的一种——参见 [[concepts/auth-status-semantics]]。

## `nlm setup add <client>` — 多工具安装器

这是杀手级功能。不需要为 11 个不同的 MCP 客户端手动编辑 11 份不同的 JSON 配置文件,每个工具只需一条命令(推荐先跑交互式向导 `nlm setup`):

```bash
nlm setup add claude-code         # 走 `claude mcp add --scope user`,写进 ~/.claude.json
nlm setup add claude-desktop      # 自动检测 regular + Relay AI/3P 两套 profile
nlm setup add codex               # Codex CLI 与 ChatGPT 桌面版共用同一份 MCP 配置
nlm setup add gemini              # 写入 ~/.gemini/settings.json
nlm setup add cursor              # 写入 ~/.cursor/mcp.json
nlm setup add windsurf            # 写入 ~/.codeium/windsurf/mcp_config.json
nlm setup add github-copilot      # 当前工作区 → .vscode/mcp.json
nlm setup add github-copilot --scope user   # VS Code 用户 profile
nlm setup add cline
nlm setup add antigravity
nlm setup add opencode
nlm setup add json                # 面向其他任意工具的交互式向导
```

配置一律写到各 app 的 **user-level** 设置。**注意这与 `claude mcp add` 自身的默认值不同**:Claude Code 的 `claude mcp add` 默认是 **local scope**,而 `nlm` 显式传 `--scope user`;手动配置时照抄 `claude mcp add --scope user gemini-notebook-mcp notebooklm-mcp`(Gemini CLI 同理用 `gemini mcp add --scope user`)。scope 语义见 [[concepts/mcp-server-protocol-quirks]]。

每个文件在被改动前都会备份到 `~/.notebooklm-mcp-cli/backups/`。`nlm setup` 向导里,仍用旧名 `notebooklm-mcp` 的条目会出现在 **Needs a fix** 下,并被重命名为 `gemini-notebook-mcp`。

对于 Claude Desktop,该 CLI 具有 profile 感知能力:
- 自动检测 `regular` 和 `Relay AI / 3P` 两套 profile
- Claude 正在运行时拒绝写入(Claude 会在退出时重写配置,从而覆盖掉这次改动)
- 从不为不存在的 profile 创建新配置;只修改已检测到的 profile
- 移除操作只会列出包含 `gemini-notebook-mcp` 或某个已识别旧条目的 profile——不相关的 MCP 不会被触碰
- 两套 profile 都在时,向导会问配置 `regular`、`3p` 还是两者;脚本用 `--profile regular|3p|both`,移除同理(`nlm setup remove claude-desktop --profile regular`)
- 写入前必须**完全退出**对应的 Claude Desktop profile

`nlm setup add json` 模式是一个向导:它会依次询问 uvx 还是 binary、完整路径还是名称、是否带 `mcpServers` 外层包装,然后打印出 JSON 片段供你复制粘贴。

这个模式是可以泛化的——参见 [[concepts/mcp-multi-tool-installer]]。

## 多账号支持

同时使用工作和个人 Google 账号:

```bash
nlm login --profile work         # 打开浏览器 —— 用工作账号登录
nlm login --profile personal     # 打开浏览器 —— 用个人账号登录
nlm login profile list           # → work: jane@corp.com, personal: jane@gmail.com

nlm login switch personal        # 切换 MCP server 的默认账号
nlm notebook list --profile work # 一次性覆盖

# 重命名 / 删除
nlm login profile rename work company
nlm login profile delete old
```

每个 profile 都是完全隔离的:各自独立的 `profiles/<name>/` 凭据(File mode 的 `cookies.json` 或 Protected mode 的 `credentials.enc`)+ `metadata.json`(邮箱、base host、build label、storage mode)、各自独立的浏览器 profile 目录。你可以同时登录多个 Google 账号,不需要在浏览器层面做任何会话倒腾。Protected mode 的 profile 名只接受字母、数字、`-`、`_`、`.`。

MCP server 始终使用当前的默认 profile,因此 `nlm login switch <name>` 能让运行中的 MCP 立刻改指向另一个 Google 账号——参见 [[concepts/multi-profile-google-auth]]。

## 为非 MCP 工具安装 skill

某些 AI 工具可以从一份随包分发的 SKILL.md 中受益,它能教会 agent 如何使用这个 MCP。当前 README 列出的本地 skill 目标:**Cline、Antigravity、OpenClaw、Hermes、Codex、OpenCode、Claude Code、Gemini CLI**。为你的工具安装它:

```bash
nlm skill install claude-code    # 用户级(需要先检测到该工具)
nlm skill install claude-code --level project   # 项目本地级
nlm skill install codex
nlm skill install gemini-cli
nlm skill list                   # 显示所有目标的状态
nlm skill update                 # 刷新已安装的 skill
```

用户级安装要求先检测到目标工具——CLI 不会替你创建缺失的工具目录。要故意装到当前项目就用 `--level project`。向导默认装到「所有项目(用户级)」,遇到已安装的当前版或更新版会保留,更旧或无版本号的会先备份再确认替换。

> `nlm skill install agents`(装到 `~/.agents/skills/nlm-skill/`)与 `alef-agent` 出现在 0.4.x–0.5.x 的变更日志里,当前 README 的目标列表已不再列出;以 `nlm skill list` 的实际输出为准。

**Claude Desktop 的 Chat / Cowork 标签页与 claude.ai 不读本地 skill**——它们只用上传到 Claude 账号的 skill。先打包再上传(Gemini app 也用同一个 zip):

```bash
nlm skill package                 # → ~/Downloads/nlm-skill-v<version>.zip
```

Claude Desktop 的 **Code** 标签页就是 Claude Code,直接用 `~/.claude/skills/` 下那份。

## 按需暴露工具(上下文窗口控制)

该 MCP 默认暴露 **55 个工具**——这会占用相当多的上下文。Claude Code 里不用时用 `@gemini-notebook-mcp` 直接关掉;想保留但只暴露子集,用分组或按名称的过滤器:

```bash
# 只读设置:隐藏会修改数据的分组
export NOTEBOOKLM_DISABLED_GROUPS="notebooks_manage,sources_manage,studio,research,sharing,notes"

# 隐藏某一个额外工具,但保留 studio_status 可见
export NOTEBOOKLM_DISABLED_TOOLS="tag"
export NOTEBOOKLM_ENABLED_TOOLS="studio_status"

# 解析顺序: DISABLED_GROUPS → DISABLED_TOOLS → ENABLED_TOOLS
```

可用分组:`notebooks_read`、`notebooks_manage`、`sources_read`、`sources_manage`、`chat`、`query_multi`、`organization`、`automation`、`notes`、`auth`、`server`、`sharing`、`research`、`studio`。未知分组会被忽略;改动在 server 重启后生效。更广泛的上下文窗口控制模式参见 [[concepts/mcp-server-protocol-quirks]]。

其他值得知道的环境变量:

| 变量 | 作用 |
|------|------|
| `NOTEBOOKLM_BASE_URL` | 覆盖 base URL(Enterprise / Workspace;默认 `https://notebooklm.google.com`) |
| `NOTEBOOKLM_PROJECT_ID` | Gemini Notebook Enterprise **必需**的 GCP project ID 或编号 |
| `NOTEBOOKLM_LOCATION` | Enterprise location / multi-region:`global`(默认)、`us`、`eu` |
| `NOTEBOOKLM_DOWNLOAD_DIR` | MCP 产物下载的限定目录;未设时默认 `~/Downloads/gemini-notebook`(无 `~/Downloads` 则落到 `~/.notebooklm-mcp-cli/downloads/`) |
| `NOTEBOOKLM_ALLOWED_FILE_DIRS` | 允许作为本地文件源的目录列表(OS 分隔符);未设=不限制 |
| `NOTEBOOKLM_ASYNC_QUERY_MAX_INFLIGHT` | `notebook_query_start` 并发 worker 上限(默认 8,最小 1) |
| `NOTEBOOKLM_HL` | 界面语言与默认产物 locale,支持 `es-419` 这类区域 BCP-47 值(默认 `en`) |
| `NOTEBOOKLM_QUERY_TIMEOUT` | 查询超时(秒) |
| `NOTEBOOKLM_MCP_TRANSPORT` / `_PORT` / `_DEBUG` | 传输方式、HTTP/SSE 端口、debug 日志 |

注意 `NOTEBOOKLM_RPC_OVERRIDES` **在 client 初始化时只读一次**:MCP server 必须重启才生效,`nlm` 下次调用自动生效。

## 验证

安装 + 认证完成后,标准的冒烟测试是:

```bash
nlm notebook list --json         # CLI:返回笔记本的 JSON 数组
nlm usage                        # 剩余额度与重置时间(chat / Studio 按 compute 计费)
nlm doctor                       # 一站式诊断
```

在你的 AI 助手中,等价的自然语言测试是:

> "列出我所有的 Gemini Notebook 笔记本"

如果 `notebook_list` 返回了你真实的笔记本,说明配置已经打通。如果遇到认证错误,参见 [[references/gemini-notebook-mcp-cli-known-issues]]。

chat 与 Studio 用量自 2026-09-02 起按 compute 计费,同时受约 5 小时滚动窗口与周上限两个约束,额度随套餐档位缩放。短暂节流会自动 backoff 重试;窗口耗尽只能等 `nlm usage` 报出的重置时间,不要猜。

## 从旧版 `notebooklm-mcp-server` 迁移

如果你之前安装的是**独立**的 `notebooklm-cli` + `notebooklm-mcp-server` 两个包(joydig 时代的方案,记录在 [[skills/notebooklm-mcp-setup]] 中):

```bash
# 1. 检查已安装的内容
uv tool list | grep notebooklm
# 留意: notebooklm-cli(旧)和/或 notebooklm-mcp-server(旧)

# 2. 移除旧包
uv tool uninstall notebooklm-cli
uv tool uninstall notebooklm-mcp-server

# 3. 重新安装统一包(--force 可修复 uv 的符号链接竞争问题)
uv tool install --force notebooklm-mcp-cli

# 4. 重新认证(cookie 通常还能用,但要验证一下)
nlm login --check
nlm login     # 只有在 --check 报告已失效时才需要

# 5. 如果你之前用另一个名字(例如 "notebooklm")注册过其他基于浏览器自动化的
#    NotebookLM MCP,请在添加新的之前先把它移除。
#    像 Hermes 这样的 agent 在两个 server 暴露了重叠的工具名
#    (notebook_create、source_add、notebook_query)时会感到困惑。
nlm setup add claude-code   # 注册为 "gemini-notebook-mcp"
```

迁移完成后,重启你的 AI 工具,让它加载新的 MCP 注册信息。

## 卸载

```bash
uv tool uninstall notebooklm-mcp-cli    # 移除二进制文件
rm -rf ~/.notebooklm-mcp-cli            # 移除缓存的状态(可选)

# 从每个 AI 工具中移除:
nlm setup remove claude-code
nlm setup remove cursor
nlm setup remove claude-desktop --profile regular   # Claude Desktop 需指定 profile
# ...
```
