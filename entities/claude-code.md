---

title: "Claude Code"
category: entities
tags: [anthropic, ai-coding-agent, mcp, claude-code, entity]
sources:
  - "https://medium.com/devsecops-ai/how-google-stitch-claude-codes-mcp-integration-changed-the-way-i-build-products-63ecb8ed7f5a"
  - "https://baoyu.io/blog/2026-04-06/claude-code-token-optimization"
  - "https://joydig.com/notebooklm-mcp-server-claude-code/"
  - "https://code.claude.com/docs/en/overview.md"
  - "https://code.claude.com/docs/en/mcp.md"
  - "https://code.claude.com/docs/en/agent-teams.md"
source_url: "https://www.claude.com/product/claude-code"
created: "2026-07-28T00:00:00Z"
updated: "2026-12-21T09:19:17Z"
summary: "Anthropic 出品的 agentic 编码工具，跑在终端 / IDE 扩展 / 桌面应用 / 浏览器上。承担项目中逻辑、组件架构、代码生成的职责；通过 MCP 接外部服务（设计工具、文档、CI 等），通过提示缓存与上下文管理控制 token。Agent Teams 是默认关闭的实验特性。"
tier: core
lifecycle: reviewed
lifecycle_changed: "2026-12-21"
lifecycle_reason: "refreshed against upstream code.claude.com overview + mcp + agent-teams on 2026-12-21; MCP scope claims corrected"
base_confidence: 0.80
provenance:
  extracted: 0.90
  inferred: 0.07
  ambiguous: 0.03
relationships:
  - target: "[[entities/google-stitch]]"
    type: related_to
  - target: "[[concepts/mcp-server-protocol-quirks]]"
    type: derived_from
  - target: "[[skills/claude-code-mcp-auth-patterns]]"
    type: derived_from
  - target: "[[skills/claude-code-token-optimization]]"
    type: related_to
  - target: "[[skills/claude-code-settings]]"
    type: related_to
  - target: "[[concepts/claude-code-three-modes]]"
    type: related_to
  - target: "[[concepts/claude-code-agent-teams]]"
    type: related_to

---
# Claude Code

> Anthropic 的 agentic 编码工具。设计感不强，逻辑/接线强。

## 是什么

Claude Code 是 Anthropic 出品的 agentic 编码工具：读代码库、改文件、跑命令、接你的开发工具。

**2026-12-21 修正**：旧版本页写「它不是 IDE 插件，不是聊天机器人 —— 它是命令行里的协作编码伙伴」。官方现在明确它**跑在多个 surface 上**：**终端 CLI、IDE 扩展（VS Code / JetBrains）、桌面应用、浏览器（web）**。终端 CLI、VS Code、JetBrains 还支持第三方 provider。

典型用法仍然是在仓库根目录 `claude` 启动对话式编码会话，agent 通过工具调用读文件、改文件、跑命令。

### 安装（官方三种）

| 方式 | 命令 | 自动更新 |
|---|---|---|
| **Native install（推荐）** | `curl -fsSL https://claude.ai/install.sh \| bash`（macOS / Linux / WSL）；Windows 用 `irm https://claude.ai/install.ps1 \| iex` 或 `install.cmd` | ✅ 后台自动更新 |
| **Homebrew** | `brew install --cask claude-code`（stable，约落后一周、跳过有重大回归的版本）或 `brew install --cask claude-code@latest`（最新通道） | ❌ 要手动 `brew upgrade` |
| **WinGet** | `winget install Anthropic.ClaudeCode` | — |

装完用 `claude --version` 验证；报 `claude: command not found` 通常是安装目录还没进 `PATH`。

**Windows 原生**建议装 [Git for Windows](https://git-scm.com/downloads/win)，否则 Claude Code 用 PowerShell 而不是 Bash 当 shell 工具；WSL 不需要。

## 核心特征

- **CLAUDE.md 项目规则**：仓库根的 markdown 文件承载项目级指令，每次请求都作为缓存前缀的一部分加载。
- **MCP 接入外部服务**：通过 Model Context Protocol 连接外部工具（设计工具、文档、数据库、CI）。MCP 是 Claude Code 区别于普通 chat agent 的关键能力。
- **提示缓存友好**：见 [[skills/claude-code-token-optimization]]——固定基础设施（系统提示、工具定义、CLAUDE.md）以 1/10 价复用。频繁 `/clear` 反而把缓存优势烧光。

## MCP 相关配置要点（2026-12-21 官方核实）

**旧版本页这三条全是错的**，按官方 `mcp.md` 修正：

| 旧说法 | 官方实际 |
|---|---|
| `claude mcp add` 默认**项目级** | 默认是 **local scope** |
| `-s user` / `--global` 写到顶层 `mcpServers` | 官方 flag 是 `--scope user`；**文档里已没有 `--global` 和 `-s`** |
| 不要把 `.claude.json` 提交（含明文凭证） | local / user scope 都写在 **`~/.claude.json`（home 目录）**，根本不在仓库里；**该提交的是 `.mcp.json`** |

### 三种 scope

| scope | 存储位置 | 生效范围 | 要不要进版本控制 |
|---|---|---|---|
| **local（默认）** | `~/.claude.json` 里**当前项目路径**下的 `mcpServers` | 只在你加它的那个项目里、只对你自己 | 不在仓库里 |
| **project**（`--scope project`） | 项目根的 `.mcp.json` | 团队共享 | ✅ **提交进版本控制**，团队拿到同一套 MCP 工具 |
| **user**（`--scope user`） | `~/.claude.json` 顶层 | 本机所有项目、只对你自己 | 不在仓库里 |

**scope 优先级**（同名 server 只连一个，用最高优先级那份的**整个**条目，字段不跨 scope 合并）：local > project > user > plugin 提供的 server > claude.ai connectors（在 `claude -p`、Agent SDK、VS Code session 里 connectors 排在 plugin server 之上）。

**project scope 的安全提示**：交互式会话里，Claude Code 用 `.mcp.json` 里的 project-scoped server **之前会要你批准**；`claude mcp reset-project-choices` 重置这些选择。`claude -p`、Agent SDK session、非项目 thread 的 cloud session **弹不出这个提示，会直接加载**；`bypassPermissions` + `skipDangerousModePermissionPrompt` 也会跳过。要硬挡：`disabledMcpjsonServers`、`--setting-sources`、或 `--strict-mcp-config`。

**注意术语撞车**：MCP 的 "local scope" 存在 `~/.claude.json`（home），而通用 settings 的 "local" 是项目里的 `.claude/settings.local.json` —— 两回事。

## 在多 agent 工作流中的角色

Sachin Sharma 在 Google Stitch + Claude Code 一文中的定位很清晰：

- **Stitch 拥有视觉层**（设计、间距、配色、字体）
- **Claude Code 拥有逻辑层**（数据流、状态管理、组件架构、构建配置）
- **MCP 层做翻译**（无需人工搬运设计决策）

这套分工避免 Claude Code 在不擅长的设计决策上耗 token，也避免 Stitch 越界去生成业务逻辑。

## 主要配置页面

- [[skills/claude-code-settings]] — settings.json 四级作用域、CLAUDE.md 三层、MCP 两层的完整层级
- [[skills/claude-code-token-optimization]] — 提示缓存与会话生命周期策略
- [[skills/claude-code-mcp-auth-patterns]] — 接外部 MCP server 的两种鉴权范式
- [[concepts/mcp-server-protocol-quirks]] — `claude mcp add` 的作用域陷阱
- [[skills/gemini-notebook-mcp-cli-setup]] — 接 NotebookLM 的具体流程（旧的 [[skills/notebooklm-mcp-setup]] 已 archived）

## 三种工作模式

Claude Code 有三种会话结构 —— **Default**（单会话）、**Subagents**（主+短命子）、**Agent Teams**（多独立长会话）。能力上重叠 90%，核心差异在**会话管理 + token 节流**。详见 [[concepts/claude-code-three-modes]] 与 [[concepts/claude-code-agent-teams]]。

**2026-12-21 修正**：Agent Teams **不绑定模型版本**，它是**默认关闭的实验特性**，开关是 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`（写 shell 环境或 `settings.json` 的 `env` 块）。旧版本页写的「Opus 4.6+ 引入」已过时 —— 官方文档不再把 agent teams 绑定到某个模型。

模型侧现状（Anthropic API）：`opus` 解析到 **Opus 5.5**、`sonnet` 解析到 **Sonnet 5.5**、`haiku` 解析到 **Haiku 5.5**。Sonnet 4.6 已于 2026-12-17 从 Pro / Max / Ultra 的模型列表移除。

## Related
- [[synthesis/concepts-agent-operating-system × entities-claude-code]] — synthesis:AOS 五层记忆里宿主原生只兜底两层
- [[synthesis/concepts-claude-mem-memory-architecture × skills-claude-code-settings]] — synthesis:可扩展性两支柱与共享的作用域陷阱
- [[concepts/claude-code-three-modes]] — Default / Subagents / Agent Teams 三模式抽象
- [[concepts/claude-code-agent-teams]] — Agent Teams 工程机制（race lock、leader delegation、shared memory）
- [[concepts/tmux-pane-split-for-agents]] — tmux 配置（Agent Teams 可视化前提）
- [[misc/web-youtube-com-watch-v-cskoa-ccmq0w]] — Agent Teams 视频源
- [[synthesis/concepts-design-system-as-ai-context × entities-claude-code|设计系统作为 AI 上下文 × Claude Code 消费]] — synthesis
