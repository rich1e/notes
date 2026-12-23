---
title: "omo Editions 对比（Ultimate / Light / Native）"
category: concepts
tags:
  - omo
  - editions
  - opencode
  - codex-cli
  - concept
sources:
  - "https://github.com/code-yeongyu/oh-my-openagent"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/guide/installation.md"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/reference/lazycodex-npm-reservation.md"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/guide/telemetry.md"
created: "2026-08-05T07:30:00Z"
updated: 2026-12-23T06:43:40Z
provenance:
  extracted: 0.94
  inferred: 0.04
  ambiguous: 0.02
base_confidence: 0.82
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "refreshed against upstream dev docs/guide/installation.md + lazycodex-npm-reservation.md + telemetry.md on 2026-12-23"
tier: supporting
relationships:
  - target: "[[entities/oh-my-openagent]]"
    type: related_to
  - target: "[[skills/omo-install-and-setup]]"
    type: related_to
summary: "omo 同一产品三个 edition：Ultimate（OpenCode 插件，10 builtin agents 与 58 hook slots）、Light（Codex CLI 插件，11 个 portable 组件加 4 个 plugin-scoped MCP）、OmO Native（独立 omo 命令，内置 senpi 引擎）。同为 SUL-1.0 许可。"
snapshots:
  - "[[_raw/_archived/github-code-yeongyu-oh-my-openagent.md|github-code-yeongyu-oh-my-openagent]]"
---

# omo Editions 对比（Ultimate / Light / Native）

> omo **同一产品三个 edition**——两个插件版加载进你已经在跑的 host，一个独立版。**同源三用**，同为 SUL-1.0 许可。

## 三版对比

| 维度 | Ultimate | Light | OmO Native |
|---|---|---|---|
| **目标 harness** | OpenCode | OpenAI Codex CLI | 无（自带 pinned senpi 引擎） |
| **安装命令** | `bunx oh-my-openagent install` | `npx lazycodex-ai install` | `curl -fsSL https://get.omo.dev/install.sh \| bash` |
| **形态** | 插件 | 插件 | 独立 `omo` 命令 |
| **agents** | 10 个 builtin agent（4 primary + 6 subagent） | 无 OpenCode agent registry，但有 Codex-native agent roles | main agent + 3 curated read-only agents + 3 ulw-loop reviewers |
| **lifecycle hooks** | 58 slots（默认约 50–51，最大 62）；`installation.md` 仍写「54+」 | 11 个 portable 组件 | senpi 组件 + omo 扩展 |
| **内置 MCP** | 4 个（`websearch`、`context7`、`grep_app`、`lsp`） | 4 个 plugin-scoped（`grep_app`、`context7`、`git_bash`、`lsp`） | 随引擎 |
| **Team Mode** | ✓（`team_*` 12 工具） | ✗ 无 `team_*` 工具族，但有 script-and-skill 驱动的 `teammode` 组件 | ✓（`team_create` 列为 main agent 选项） |
| **`ultrawork` 与 `ulw`** | ✓ | ✓ | ✓（5 个 keyword） |
| **`ulw-loop`** | ✓（`/ulw-loop` slash command 已移除，改 `/goal`） | ✓（`ulw-loop` 组件 + CLI passthrough） | ✓（`ulw loop` keyword） |
| **hashline 编辑** | ✓（`hashline_edit: true` 才注册，默认 false） | ✗（Codex 用自己的 edit tool） | 随引擎 |
| **AST-Grep** | ✓（`ast-grep` skill） | ✓（共享 `ast-grep` skill） | ✓ |
| **Tmux 集成** | ✓ | ✗（Codex 自带） | ✓ |
| **background agents** | ✓ | ✗ | ✓ |
| **computer use** | ✗ | ✗ | ✓（实验性） |

## 安装与落盘

| 想要 | 命令 | 落到磁盘 |
|---|---|---|
| **Ultimate** | `bunx oh-my-openagent install`（TUI 引导） | `opencode.json` 里注册插件、agent 与 model 配置、provider 鉴权 |
| **Light** | `npx lazycodex-ai install` | `~/.codex/plugins/cache/sisyphuslabs/omo/`、稳定的 Codex marketplace 快照、`~/.codex/config.toml` 的 marketplace 与 plugin 与 agent 块、可选 autonomous 权限、组件 CLI 落 `~/.local/bin` |
| **两个插件** | `bunx oh-my-openagent install --platform=both` | 以上两套 |
| **Native** | `curl -fsSL https://get.omo.dev/install.sh \| bash`（Windows：`irm https://get.omo.dev/install.ps1 \| iex`） | 原生 `omo` 二进制落 `~/.local/bin`，按 release checksum 校验，镜像不可达时回退 GitHub Releases |
| **Native（包管理器）** | `bun add -g --trust omo-ai` 或 `npm i -g omo-ai` | 同一个 OmO；用 `omo update` 更新 |

`--platform` 在共享的 `omo-agent-toolkit` CLI 上默认 `opencode`（Ultimate）。`lazycodex-ai` 与 `lazycodex` 都是随包发的 bin alias，默认走 Codex Light installer，跑在 Node 与 npm 上。

## Light Edition 的 11 个组件

`bootstrap`、`comment-checker`、`git-bash`、`lazycodex-executor-verify`、`rules`、`lsp`、`telemetry`、`teammode`、`ulw-execute-continuation`、`ulw-loop`、`ultrawork`。

另有 4 个 plugin-scoped MCP（`grep_app`、`context7`、`git_bash`、`lsp`）与共享的 `ast-grep` skill。

> 2026-08 页面写的是「8 个组件 + 5 个 plugin-scoped MCP（含 `codegraph`）」——**`codegraph` 已不在列表**，组件数从 8 变 11。

Light **没有** OpenCode agent registry，也**没有** `team_*` 工具族；但它带 Codex-native agent roles 和 script-and-skill 驱动的 `teammode` 组件。

### Light 的 autonomous 模式

`npx lazycodex-ai install` 会问要不要把 Codex 配成全权限自主模式（agent 式用法推荐）：`approval_policy = "never"`、`sandbox_mode = "danger-full-access"`（已隐含不限网络）、隐藏 notice 警告。旧 installer 留下的顶层 `network_access` key 会被删掉，因为 Codex 在 `--strict-config` 下会拒它。非交互用 `--codex-autonomous` 或 `--no-codex-autonomous`：

```bash
npx lazycodex-ai install
npx lazycodex-ai install --no-tui --codex-autonomous
```

installer **从不启用 MultiAgentV2**；若发现显式的 legacy `multi_agent_v2 = false`，会保留成 table-form 的 `enabled = false`；否则写一份合法的 `[features.multi_agent_v2]` limit table。

**从 Codex 内部装（实验性、附加路径）**：`codex plugin marketplace add https://github.com/code-yeongyu/lazycodex`，之后 `npx lazycodex-ai install` 仍是推荐路径。这条路**从不写 Codex permission 设置**（`approval_policy`、`sandbox_*`），也不会对健康的 marketplace-managed 安装跑 npx self-update。

**Windows**：保持直接的 `npx lazycodex-ai install ...` 形式，不要改写成 `npx --package` 间接启动 `omo-agent-toolkit install`（那种包管理器形状会在 installer 启动前就失败）。原生 Windows 上 installer 会先找 Git Bash（依次查 `OMO_CODEX_GIT_BASH_PATH`、Git for Windows 标准位置、PATH），找不到就打印指引并停下，**不会**跑 `winget` 或改系统依赖。

## OmO Native

- README 定位：「OmO is one `omo` command that turns your tokens into finished work」，跑在 senpi 上（senpi 是 pi 的 fork）。
- 会话内：`/thinking <level>` 设思考强度（单独 `/thinking` 开选择器），`Shift+Tab` 轮换档位，`/efforts <level>` 直接设 reasoning effort；`/resume` 或 `/sessions` 找回旧工作，shell 侧 `omo -c` 续上一次、`omo -r` 开选择器；`/help` 列全部。
- 从 OpenCode edition 或 LazyCodex 迁移：跑一次 `omo setup`，它会搬 provider keys、custom providers、MCP servers、skills 与 model picks；`omo doctor` 显示哪些 task category 你的 provider 能跑、旧的安装留下了什么，`omo doctor --models` 显示每个 category 与 agent 跑哪个模型、顺序如何（用 `exclude_models` 在所有地方排除某个模型）。
- 更新：再跑一次安装命令（包管理器安装用 `omo update`）。`rm ~/.local/bin/omo` 删二进制安装；`bun remove -g omo-ai` 或 `npm uninstall -g omo-ai` 删包安装。
- `curl` 安装脚本支持 `-s -- beta` 或 `-s -- 5.1.1` 选通道。
- **实验性 computer use**：Native agent 能通过 `computer` 工具驱动桌面应用（截图、窗口列表、可访问性树、鼠标键盘输入，支持 macOS、Linux、Windows）。引擎在首次使用时才启动；输入默认走后台；全局停止组合键 macOS 是 Control+Option+Command+Escape，其他平台是 Ctrl+Alt+Shift+Escape；`/computer on|off|status|stop|resume` 从 prompt 控制。检查需要 `computer:read` 权限档，输入需要 `computer:exec`。

## 设计哲学

> "oh-my-openagent ships in three editions of the same product: two plugins that load into a host you already run, plus one standalone edition."（`docs/guide/installation.md`）

**同一产品，三个市场**：

- Ultimate 卖给 **OpenCode 用户**（最成熟的路径）
- Light 卖给 **Codex CLI 用户**（portable 组件，不与 Codex 自带功能重复）
- Native 卖给 **不想先装 host 的人**（一条命令，自带引擎）

**关键判断**：装 Light 不需要 Bun——`npx lazycodex-ai install` 走 Node 与 npm。

## 命名注意

根 package 名仍是 `oh-my-opencode`（改名期间 dual-published `oh-my-openagent`）。`package.json` 的 `bin` 有 5 个 alias：`oh-my-opencode`、`oh-my-openagent`、`omo-agent-toolkit`、`lazycodex`、`lazycodex-ai`。

`omo` 是 bin 层面的另一个名字，但**npm 上的 `omo` 包是另一位作者的无关包**：

> "For OmO Native, install `omo-ai`. Do not install plain `omo` from npm: it is an unrelated package by a different author."

## Codex Marketplace 细节

- **marketplace 仓库**：`code-yeongyu/lazycodex`
- **marketplace 名**：`sisyphuslabs`
- **plugin 名**：`omo`
- **Codex 看到**：`omo@sisyphuslabs`
- **npm 包名**：`lazycodex-ai`。裸 `lazycodex` npm 名已于 **2026-05-30 unpublish**，不再可装
- 发布走 `publish.yml` 的 GitHub Actions trusted publishing（OIDC），**不要**用 `NPM_AUTH_TOKEN` 手动 `npm publish`；trusted publisher 缺失会在 preflight 硬失败

## Telemetry 差异

命令行与 OmO Desktop 各自先问再发；**OpenCode 插件与 Codex adapter 不问**，默认发每日一次 activity event，除非你关掉。全局开关是 `omo telemetry off` 或 `~/.omo/omo.jsonc` 里的 `{"telemetry": {"enabled": false}}`；Codex adapter 专用环境变量是 `OMO_CODEX_DISABLE_POSTHOG=1` 与 `OMO_CODEX_SEND_ANONYMOUS_TELEMETRY=0`。

## 与 vault 已有概念的关系

| vault 已有 | 在三个 Edition 中的体现 |
|---|---|
| [[concepts/ai-tool-specialization]] | 三个 Edition 各自专业化——Ultimate 完整 roster、Light portable 组件、Native 独立引擎 |
| [[skills/claude-code-token-optimization]] | Light 也走 plugin-scoped MCP，token 节流同策略 |
| [[concepts/mcp-server-protocol-quirks]] | 两个插件版都是 plugin-scoped MCP，避开全局注册的坑 |
| [[entities/bmad-method]] | 类似的「core + module」分版本策略 |

## Open Questions

- Team Mode 的 edition 归属：配置写在 `~/.omo/omo.jsonc` 的 `[opencode]` 块、文档说「重启 opencode」、诊断用 `bunx oh-my-openagent doctor`；但 member 校验实现落在 `packages/senpi-task/src/team/member-validator.ts`，orchestration 指南也把 `team_create` 列为 Native main agent 的选项之一 ambiguous
- `installation.md` 仍把 Ultimate 写成「54+ lifecycle hooks」，与 features.md 的 58 slots 不一致 ambiguous

## Related

- [[entities/oh-my-openagent]] — 框架本体
- [[skills/omo-install-and-setup]] — 安装流程
- [[concepts/omo-skill-embedded-mcps]] — MCP 分层
- [[concepts/omo-team-mode]] — Team Mode
