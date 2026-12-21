---
title: "Agent Team 显示模式 4 选"
category: concepts
tags:
  - claude-code
  - ai-agents
  - tmux
  - iterm2
  - concept
summary: "Claude Code Agent Teams 只有 2 种显示模式（in-process / split panes），由 teammateMode 的 4 个合法值选择：in-process / auto / tmux / iterm2。split-panes 不是合法值。CLI flag --teammate-mode 单次覆盖 settings.json。"
sources:
  - "https://docs.claude.com/en/docs/claude-code/agent-teams"
  - "https://code.claude.com/docs/en/settings-reference.md#teammatemode"
  - "https://blog.csdn.net/qq_60735796/article/details/157912075"
created: "2026-08-05T04:30:00Z"
updated: "2026-12-21T09:19:17Z"
provenance:
  extracted: 0.92
  inferred: 0.06
  ambiguous: 0.02
base_confidence: 0.82
lifecycle: reviewed
lifecycle_changed: "2026-12-21"
lifecycle_reason: "refreshed against upstream agent-teams + settings-reference on 2026-12-21"
tier: supporting
---

# Agent Team 显示模式 4 选

> Claude Code Agent Teams 只有 **2 种显示模式**（in-process / split panes），由 `teammateMode` 的 **4 个合法值**选择。settings.json 持久化，或 `--teammate-mode` flag 单次覆盖。

## 先分清两层

| 层 | 取值 | 说明 |
|---|---|---|
| **显示模式**（只有 2 种） | `in-process` | 所有 teammate 跑在主终端 pane 内 |
| | `split panes` | 每个 teammate 一个独立 pane，需 tmux 或 iTerm2 |
| **`teammateMode` 设置值**（4 个） | 见下表 | 决定用哪种显示模式 |

**`"split-panes"` 不是合法设置值**——旧版社区资料里的 5 值说法已过时。官方 `settings-reference` 的类型声明是 `string, one of: "in-process" | "auto" | "tmux" | "iterm2"`。

## 4 个合法值

| 模式 | 行为 | 依赖 |
|---|---|---|
| **`"in-process"`** | 所有 teammate 在主终端 agent panel；方向键 + Enter 进入 | 无 |
| **`"auto"`** | 在 tmux 内、或在 iTerm2 内且 `it2` 在 `PATH` 上或装了 tmux → split panes；否则 in-process | tmux 或 iTerm2 |
| **`"tmux"`** | macOS / Linux / WSL 上按终端自动检测，用 tmux 或 iTerm2 开 split panes | tmux 或 iTerm2 |
| **`"iterm2"`** | iTerm2 native split panes，走 `it2` CLI | iTerm2 + `it2` CLI |

**默认**: `"in-process"`。

**作用域**: `Any file`（任意 settings 文件）。Claude Code 也会读取旧版本留在 `~/.claude.json` 里的值。

## 配置方式

### 持久化（settings.json）

```json
// ~/.claude/settings.json
{
  "teammateMode": "auto"
}
```

### 单次（CLI flag）

```bash
claude --teammate-mode auto
```

**优先级**：`--teammate-mode` 覆盖 settings 里的 `teammateMode`，只对本次会话生效。

**注意**：flag 是实验性，**不显示**在 `claude --help` 输出里。

### 三步开 split panes（官方流程）

1. 装 tmux，或给 iTerm2 装 `it2` CLI（iTerm2 → Settings → General → Magic → Enable Python API）
2. `~/.claude/settings.json` 里设 `"teammateMode": "auto"`（默认 teammates 先跑 in-process，直到你改这个键）
3. 在 tmux 里或 iTerm2 里跑 `claude`，再让 Claude spawn teammates

### 两个常见翻车

| 症状 | 修法 |
|---|---|
| 在 tmux / iTerm2 **之外**跑（macOS / Linux / WSL），pane 不开 | 装了 tmux 就把 `teammateMode` 改成 `"tmux"`；pane 会开在**另一个 tmux session** 里，从 Claude Code 提示行的 `View teammates` 复制命令到第二个终端跑 |
| pane 没开在你的 iTerm2 窗口里 | 把 `teammateMode` 改成 `"iterm2"`，用 iTerm2 自己的 pane；此时只有 `it2` 装好后在 iTerm2 里跑 `claude` 才会起 teammates |

**Windows**：split panes 需要在 WSL 里跑 Claude Code 和 tmux。

## `/tags` 用量打标的坑

用 split panes 且想用 `/tags` 打 usage tag，**必须走 tmux**（iTerm2 里用 `tmux -CC` 也算）。iTerm2 原生 pane 里的 teammate 用量**不会被 tag**。

## 安装依赖

### tmux

```bash
# macOS
brew install tmux

# Linux
sudo apt install tmux
```

无需额外 settings，tmux 本身就够了。`which tmux` 能找到即可。

### iTerm2

1. 安装 `it2` CLI: `brew install mkusaka/it2/it2`（或从 GitHub release）
2. iTerm2 → **Settings → General → Magic → Enable Python API**

`"iterm2"` 模式如果 `it2` 缺失会**显式报错**并提示安装命令。

## 关键差异

| 维度 | in-process | split-pane |
|---|---|---|
| **可视化** | 单 terminal，agent panel | 多 pane 同时可见 |
| **交互** | 方向键选 + Enter / `x` / `Ctrl+T` / `Esc` | 点击 pane |
| **状态保留** | teammate 隐藏后保持 running | tmux pane 始终可见 |
| **平台支持** | 任何 terminal | 不支持 VS Code 集成 / Windows Terminal / Ghostty |
| **适用** | 单屏便携 | macOS + 大屏 |

## tmux 模式的 Pane 工作流（实战）

选 `"tmux"` 后 Claude Code 会自动为每个 Teammate 创建一个 pane。**3 个高频操作**：

| 操作 | 快捷键 | 用途 |
|---|---|---|
| **Zoom** | `Ctrl+B z` | 当前 pane 放大到全屏 → 再按一次恢复 |
| **Detach / Reattach** | `Ctrl+B d` / `tmux a -t <name>` | 让 Agent 在后台持续工作（关终端也不停） |
| **Scroll 历史** | `Ctrl+B [` → `PgUp/PgDn` → `q` 退出 | 查看 Teammate 的完整输出历史 |

**Lead 的 Delegate 模式**（防抢活）：在 Lead pane 中按 `Shift+Tab` 进入 Delegate 模式 — Lead 只能用协调工具，**不能自己写代码**，专注分配任务。

> **2026-12-21 官方修正**：`Shift+Tab` 现在的官方语义是**循环切换 teammate 的 permission mode**，不是「Delegate 模式」。官方文档里没有「Lead 只能协调、不能写代码」这种强制开关 —— lead 抢活的真实对策是 Best practices 里那句指令：`Wait for your teammates to complete their tasks before proceeding`。

**CLAUDE.md 是 Teammate 的唯一上下文来源**（Teammate 不继承 Lead 的对话历史），所以项目级信息必须在 `CLAUDE.md` 里写清楚 — 包括文件分工（不同 Teammate 写不同文件，避免 git conflict）。

> **2026-12-21 官方修正**：teammate 不是「只有 CLAUDE.md」。spawn 时 teammate 会加载与普通会话**相同的项目上下文**：**CLAUDE.md + MCP servers + skills**；lead 用 `--setting-sources` 限制来源时 teammate 也用同一份受限列表（v2.1.281 之前 split-pane teammate 会加载**所有** settings 来源）。它**不继承的只有 lead 的对话历史**。

完整实战 skill（含 `.tmux.conf` 推荐配置、5 大故障排查、远程服务器场景）见 [[skills/tmux-agent-teams-pane-workflow]]。

## macOS 特别说明

> "`tmux` has known limitations on certain operating systems and traditionally works best on macOS. Using `tmux -CC` in iTerm2 is the suggested entrypoint into `tmux`."

→ iTerm2 + `tmux -CC` 是 macOS 上跑 tmux 的**官方推荐入口**，比直接 `tmux` 体验更好。

## in-process 模式的快捷键（官方）

| 键 | 行为 |
|---|---|
| `↑` / `↓` | 选择 teammate |
| `Enter` | 打开 teammate transcript，可直接发消息 |
| `x` | 停掉选中的 teammate |
| `Ctrl+T` | 切换 task list |
| `Esc` | 清除选择；**正在查看某个 teammate 的 transcript 时，Esc 中断该 teammate 的当前 turn** |

### 查看 in-process teammate 时的输入归属

- **纯文本和 skills** → 发给那个 teammate
- **内置命令** → 走 lead 的会话；`/compact`、`/clear`、`/rewind` 作用于 lead 的对话，所以 Claude Code 会先要你确认
- **`/model` 和 `/fast`** → 设的是 **lead** 的模型和 fast mode，不是 teammate 的，所以在这个视图里**不执行**，只给出说明提示
- **teammate 的模型和 fast mode 在 spawn 时固定**，之后改不了

## idle 行折叠规则

- 只要 panel 里还有任何 teammate 或 subagent 在工作，idle teammate 的行**留在 panel 里**，可选中查看 transcript 或派活
- **整个 panel 全部 idle 后 30 秒**，idle 行隐藏；teammate 下一次 turn 自动重现
- 隐藏期间 teammate **仍在运行且可寻址** —— 按名字给它发消息就能把行叫回来
- **>3 个 idle** 时，超出部分折叠成一行 `N idle agents`，Enter 展开，Esc 收起
- 工作中 / 失败 / 当前查看的 teammate **始终保留**独立行

## effort 继承

teammate 跑在 lead 的模型上时，**默认继承 lead 的 effort level**。split-pane 模式下这条从 **v2.1.186** 起生效（更早版本不把 lead 的 session effort 传给 split-pane teammate）。

## 两种模式的能力差（subagent definition 字段）

用 subagent definition 派 teammate 时，字段按显示模式分化 —— 这是选模式时最容易踩的坑：

| 字段 | in-process | split panes |
|---|---|---|
| `tools` | 限定为定义里的 `tools` + Read/Write/Edit（定义开了 persistent memory 时）+ `SendMessage` +（会话有 Task 工具时）`TaskCreate`/`TaskGet`/`TaskList`/`TaskUpdate` | 限定为定义里的 `tools` + Read/Write/Edit（persistent memory 时） |
| `model` | 定义里的 `model`（prompt 没点名时） | 同左 |
| `disallowedTools` | 从 teammate 工具集里移除；`SendMessage` 和 Task 工具即使被列进去也仍可用 | 不生效 |
| `effort` | 按 frontmatter effort 规则应用 | 不生效 |
| `autoCompactWindow` | 应用（v2.1.296+） | **忽略** |
| body | **追加**到默认 system prompt 后 | **替换**默认 system prompt |
| `skills` | **不应用**，teammate 从项目 / user settings 加载 skills | 同左 |
| `mcpServers` | **忽略**，从项目 / user settings 加载 | 按该字段规则应用（`--agent` 启动的会话也适用） |

## 权限在两种模式下的差别

- **in-process teammate** 跑在 **lead 的实时 allow/deny 规则**下，所以 `--disallowedTools`、`--tools`、`--allowedTools` 全都生效
- **split-pane teammate**：
  - `--disallowedTools` / `--tools` —— 继承 lead 命令行的 deny 规则与 tool list（需 **v2.1.309+**）
  - `--allowedTools` —— **不传**给 split-pane teammate，只用它批准的动作不会在那边预批准。要提前批准，把规则写进 `--settings` 的 `permissions.allow`：`claude --settings '{"permissions":{"allow":["Bash(npm *)"]}}'`，对 lead 和每个 split-pane teammate 都生效
- teammate 的权限提示**冒泡到 lead 会话**，由你在那里批准；teammate 的 plan 不需要你批准

## 遗留 tmux session 清理（`claude-swarm`）

lead 会话结束后 tmux 里还留着 teammate 时，看你在哪起的 lead：

- **在 tmux 里起的**：直接在自己窗口关掉 teammate pane
- **在 tmux 外起的**：pane 在**另一个 tmux server** 上名为 `claude-swarm` 的 session 里，用 `tmux -L` 访问

```bash
# 1. 找 socket：看有没有 claude-swarm-<lead-pid>
ls "${TMUX_TMPDIR:-/tmp}/tmux-$(id -u)/"
# 2. 确认 lead 已退出（只输出表头 = 已退出；有进程就跳过这个 socket）
ps -p <lead-pid>
# 3. 结束 session
tmux -L claude-swarm-<lead-pid> kill-session -t claude-swarm
```

报 `no server running` 说明 session 已经没了。

## 已知限制

**split-pane 不支持**的 terminal：
- VS Code 集成终端
- Windows Terminal
- Ghostty

vs vault 已有 [[concepts/tmux-pane-split-for-agents]] 的判断"tmux 不在 VS Code/Cursor 工作"——**官方确认**且更广：split-pane 模式仅 tmux / iTerm2 native 支持。

## 与 vault 已有 tmux 知识的关系

vault 已有 6 个 tmux 概念页（gpakosz cluster）— **本模式系统**把它们统一到 Claude Code agent teams 场景：

| vault 已有 | 在 agent teams 里的角色 |
|---|---|
| [[concepts/tmux-pane-split-for-agents]] | 视频教程视角的 split-pane 配置 |
| [[concepts/tmux-pane-maximize-stateful]] | maximize 当前 working teammate pane |
| [[skills/tmux]] | tmux 通用速查 |
| [[entities/gpakosz-tmux]] | tmux 配置哲学 |

## Related

- [[concepts/claude-code-agent-teams]] — Agent Teams 总体
- [[concepts/tmux-pane-split-for-agents]] — 视频教程视角（与本官方版对比有字段差异）
- anthropic-claude-code-agent-teams-docs — 官方一手
- [[synthesis/concepts-agent-team-display-modes × entities-claude-code-agent-teams-feature|Agent Teams 显示模式 × Agent Teams 特性]] — synthesis(隔离域选择)
