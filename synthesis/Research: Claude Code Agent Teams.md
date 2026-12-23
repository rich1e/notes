---
title: "Research: Claude Code Agent Teams"
category: synthesis
tags:
  - claude-code
  - ai-agents
  - opus-4
  - multi-agent
  - research
sources:
  - "https://docs.claude.com/en/docs/claude-code/agent-teams"
  - "https://www.youtube.com/watch?v=cSkoaCCmq0w"
  - "https://www.cnblogs.com/dhcn/p/19694044"
  - "https://blog.csdn.net/2501_92593481/article/details/161169482"
created: "2026-08-05T04:30:00Z"
updated: "2026-12-23T10:00:35Z"
summary: "Claude Code Agent Teams 调研综合（2026-12-23 对照官方文档刷新）：experimental 多 agent 协作功能，与 subagent 的核心差异是队友直连通信 + 各自独立 context window；4 组件架构、2 种显示模式、3 个 hooks 事件、9 项官方限制、token 成本随队友数线性增长。"
provenance:
  extracted: 0.88
  inferred: 0.09
  ambiguous: 0.03
base_confidence: 0.78
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照官方 agent-teams 文档全文、cnblogs 与 CSDN 两篇中文文章刷新；修正 5 种显示模式、15+ 队友不推荐、文件锁引语归属、Opus 4.6 与 1M context 触发条件、cnblogs 三层模型等错误，YouTube 字幕不可达故其主张无法复核"
tier: core
---

# Research: Claude Code Agent Teams

> 2026-12-23 对照四个上游源重新核实。**首要来源**：Anthropic 官方文档《Orchestrate teams of Claude Code sessions》（sidebar 标题 "Run agent teams"，关键词 teammate / team / multi-agent / swarm）。**二手来源**：cnblogs 完整上手攻略（原文为知乎专栏）、CSDN 源码 Deep Dive（2026-05-17）、YouTube 教程《Learn 90% Of Claude Code Agent Teams in 22 Minutes (Opus 4.6)》（2026-02-13 发布）。

## Overview

Agent Teams 是 Claude Code 里协调**多个 Claude Code 实例**协同工作的**实验性功能，默认关闭**。一个会话充当 **team lead**，负责协调、分配任务、汇总结果；**teammates 各自独立工作，各有各的 context window，并且彼此直接通信**；用户也可以不经过 lead 直接跟任何 teammate 对话。

官方开篇就提醒先看更轻的方案：**subagents** 在单个会话内工作；**cross-session messaging** 让 Claude 在你自己开的多个会话之间传递发现。

它与 subagent 的根本差异不是「能不能多 agent」，而是 **teammates 能否直接互相通信 + 各自是否完全独立的 context window**。token 成本随活跃 teammate 数**线性增长**，官方建议从 **3-5 个**起步。功能仍标 experimental，有 **9 项已知限制**。

## Key Findings

### (K1) 启用方式：环境变量，可写在 shell 或 settings.json 的 `env` 里

官方原话：「Agent teams are experimental and disabled by default. Enable them by setting `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` in your settings.json or environment.」

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

> **修正原页表述**：原页写「环境变量，非 settings 字段」——官方明确说**两种都行**（shell 环境变量，或 `settings.json` 的 `env` 块）。要关掉则把变量设为 `"0"`。

**两个容易踩的副作用**（官方明写）：

1. **启用后会改变普通委派行为**——Claude 可能自己给 subagent 起名字，而**启用期间被 Claude 命名的 subagent 会以 teammate 身份启动**，于是「即使你没要求，团队也可能自己形成」。想要回 subagent 行为，把变量设为 `0`。
2. **spawn teammate 需要交互式会话**——在 `-p` 非交互模式（含 Agent SDK 会话）下 Claude **不会** spawn teammate，被命名的 subagent 仍按普通 subagent 运行。

### (K2) 4 组件架构 vs subagent 的汇报式协作

官方架构表（4 个组件）：

| 组件 | 角色 |
|---|---|
| **Team lead** | 派生 teammates 并协调工作的主 Claude Code 会话 |
| **Teammates** | 各自处理分配任务的独立 Claude Code 实例 |
| **Task list** | 给「有 Task 工具的 agent」用的共享工作项列表 |
| **Mailbox** | agent 之间的通信系统 |

官方对照表（subagents vs agent teams）：

| 维度 | Subagent | Agent Team teammate |
|---|---|---|
| Context | 独立窗口，结果回到调用方 | 独立窗口，**完全独立** |
| 通信 | 把结果返回调用方；**Claude 派生时命名的 subagent 之间也能互相发消息** | teammates 直接互相发消息 |
| 协调 | 主 agent 全管 | 通过消息自协调，**外加**给有 Task 工具的 agent 用的共享任务列表 |
| 适用 | 只关心结果的专注任务 | 需要讨论与协作的复杂工作 |
| Token | 较低：结果被摘要回主 context | 较高：每个 teammate 都是独立 Claude 实例 |

> **修正原页**：原页写 subagent 通信是「单向（向主汇报）」——官方当前版本明确说 **Claude 命名过的 subagent 之间也能互相发消息**。

### (K3) 2 种显示模式，`teammateMode` 三种取值

官方原话：**「Agent teams support two display modes.」**

- **In-process**：所有 teammates 跑在主终端里；用上下方向键在 agent panel 里选 teammate，Enter 查看并直接发消息。**任何终端都能用**。
- **Split panes**：每个 teammate 一个窗格，可同时看到所有人的输出，切到某个窗格直接交互。**需要 tmux 或 iTerm2**；Windows 上要在 WSL 里跑 Claude Code 和 tmux。

teammates **默认以 in-process 运行，直到你改 `teammateMode`**。`~/.claude/settings.json` 里的取值：

```json
{
  "teammateMode": "auto"
}
```

- `"auto"`：在 tmux 或 iTerm2 里跑 Claude Code 时开 split panes，其他终端走 in-process。
- `"tmux"`：在 tmux/iTerm2 之外、但装了 tmux 时用；窗格开在**独立的 tmux session** 里，需要从 Claude Code 提示行的 "View teammates" 复制命令到第二个终端观看。
- `"iterm2"`：窗格没开在 iTerm2 窗口里时用；此时 teammates **只在你于配好 it2 的 iTerm2 里运行 Claude Code 时**启动。

单次会话可用 flag 覆盖：`claude --teammate-mode auto`。官方注明该 flag 是 experimental，**不出现在 `claude --help` 里**。

补充要点：tmux 在某些操作系统上有已知限制，**传统上在 macOS 上表现最好**；在 iTerm2 里建议用 `tmux -CC` 作为入口。如果用 split panes 并用 `/tags` 打用量标签，必须走 tmux（含 `tmux -CC`）——**iTerm2 窗格里不经 tmux 的 teammate 用量不会被打标签**。

> **修正原页**：原页写「5 种显示模式：`in-process`（默认）/ `split-panes` / `auto` / `tmux` / `iterm2`」——官方只承认 **2 种显示模式**，`teammateMode` 文档里出现的字符串值是 `auto` / `tmux` / `iterm2`，没有 `split-panes`，也没有把 `in-process` 列为字符串取值。详见 [[concepts/agent-team-display-modes]]。

### (K4) Token 成本：随活跃 teammate 数线性增长

官方原话：「Agent teams use significantly more tokens than a single session. Each teammate has its own context window, and token usage scales with the number of active teammates.」选型建议里写「Token costs scale linearly: each teammate has its own context window and consumes tokens independently.」研究 / 评审 / 新功能这类工作多花的 token 通常值得；例行任务单会话更划算。

**团队规模（官方 best practice 原文）**：

- **没有硬性上限**，但有实际约束：token 成本线性增长、协调开销随人数上升、超过某个点后收益递减。
- **「Start with 3-5 teammates for most workflows.」**
- **「If you have 15 independent tasks, 3 teammates is a good starting point.」**
- 「三个专注的 teammate 常常胜过五个分散的。」

**任务粒度**：太小则协调开销超过收益；太大则 teammate 长时间不汇报、浪费风险上升；刚好是「能产出明确交付物的自包含单元」，例如一个函数、一个测试文件、一份评审。**「Having 5-6 tasks per teammate keeps everyone productive」**，也方便 lead 在有人卡住时重新分配。

**缓存细节（官方新披露）**：in-process teammate 的请求**落在主对话 cache TTL 桶之外**，因此它的缓存**默认只保留 5 分钟**（Claude 订阅也如此）；要保留 1 小时可设 `subagentPromptCacheTtl` 为 `1h`，但 API 对 1 小时缓存写入按更高费率计费。

> **修正原页**：原页写「15+ 不推荐（协调爆炸）」——这是**误读**。官方的 15 指的是「**15 个独立任务**」，建议此时用 3 个 teammate 起步，不是「15 个 teammate 不推荐」。

### (K5) 3 个 hooks 事件

`TeammateIdle`（teammate 即将进入空闲时；exit 2 = 反馈并让它继续干活）/ `TaskCreated`（任务创建时；exit 2 = 阻止创建并反馈）/ `TaskCompleted`（任务标记完成时；exit 2 = 阻止完成并反馈）。这把 [[concepts/claude-code-hooks-lifecycle]] 体系延伸到 agent teams 场景。

### (K6) 9 项官方限制（experimental 性质）

官方 Limitations 一节逐条列出：

1. **退出再恢复会让 in-process teammates 停在原地**——lead 之后联系不上它，就让 lead 再 spawn 一个新的。
2. **任务状态可能滞后**——teammates 有时没把任务标成完成，阻塞了依赖任务；任务看着卡住时先确认活是否真做完了，手动改状态或让 lead 去催。
3. **关闭可能很慢**——teammates 会先跑完当前请求或工具调用再关。
4. **一个 session 只有一个 team**——不能创建额外的具名 team，也不能跨 session 共享 team。
5. **No nested teams**——teammates 不能派生自己的 teammates，只有 lead 能管理团队。
6. **in-process teammates 不能开后台 subagent**——因为 teammate 的后台工作不能比 lead 进程活得久；teammate spawn 定义里 `background: true` 的 subagent 会报错，`run_in_background: true` 的请求也会失败或静默退回前台。主对话派生的 subagent 仍按后台默认值。
7. **Lead 是固定的**——主 session 终身是 lead，不能把 teammate 提升为 lead 或转移领导权。
8. **spawn 时不能设 per-teammate permission mode**——新 teammate 以 lead 的模式启动。
9. **Split panes 需要 tmux 或 iTerm2**——默认的 in-process 模式任何终端都能用。

官方开篇把这三类限制概括为「around session resumption, task coordination, and shutdown behavior」。详见 [[entities/claude-code-agent-teams-feature]]。

### (K7) 任务认领与依赖：官方未提「文件锁」

官方描述：共享任务列表协调「有 Task 工具的 agent」；任务有 **pending / in progress / completed** 三态，可以依赖其他任务，依赖未完成时显示为 **blocked**；你或 lead 可以分配被阻塞的任务；lead 可以显式分配，**teammates 也可以在完成一个任务后自行认领下一个「未分配且未阻塞」的任务**；没有 Task 工具的 agent 靠消息协调。**依赖是自动管理的**——teammate 完成被依赖的任务后，依赖它的任务自动解锁，不需要用户干预。

> **修正原页引语归属**：原页把「Task claiming uses file locking to prevent race conditions when multiple teammates try to claim the same task simultaneously.」标为官方文档原话——**当前官方文档全文检索不到 file lock / race condition**。文件锁的说法只出现在 cnblogs 那篇中文攻略里（「为了避免多个队友同时领取同一个任务，任务领取过程使用了文件锁机制来防止竞争条件」）；CSDN 的源码视角则描述为「先把这个任务抢占给当前队友，提交失败就释放抢占」的原子抢占。两者都是二手，官方未确认。详见 [[concepts/agent-team-race-condition-task-claim]]。

### (K8) Mailbox 协议：每个 agent 一个 JSON 文件

`~/.claude/teams/{team-name}/inboxes/{agent-name}.json`。官方机制：

- Claude Code **每次读 mailbox 文件时逐条校验**；格式不匹配的条目会被**报错并从文件里移除**，**其余合法消息照常投递**。
- 消息（无论是纯文本还是 plan approval / shutdown request 这类结构化协议消息）**只有在写入收件人 mailbox 文件成功后**才报告为已发送；写入失败（例如磁盘满、目录不可写）时发送方收到错误，什么都没发出去。
- 每个 teammate 一个 inbox；**要给所有人发消息就逐个收件人发一条**（官方原话 "send one message per recipient"）。
- lead 在 spawn 时给每个 teammate 起名字，任何 teammate 都能按名字找到其他成员；想要可预测的名字，就在 spawn 指令里告诉 lead 该怎么称呼每个 teammate。

**团队与任务的落盘位置**（session 派生名 = `session-` + session ID 前 8 位）：

- 团队配置：`~/.claude/teams/{team-name}/config.json` —— **lead 会话正常退出时被移除**。里面存运行时状态（session ID、tmux pane ID），**不要自己创建或编辑**；`members` 数组记录每个成员的 name 与 agent ID，lead 的条目 agent type 恒为 `team-lead`，teammate 的条目带 lead spawn 时指定的 agent type（未指定则省略该字段）；teammates 可以读这个文件发现其他成员。
- 任务列表：`~/.claude/tasks/{team-name}/` —— **会话结束后仍留在磁盘上**；保留时长用 `cleanupPeriodDays` 调整。
- **没有项目级的团队配置**：项目目录里的 `.claude/teams/teams.json` **不会被当作配置识别**，Claude 把它当普通文件。

> **修正原页**：原页写「v2.1.207 前单条 malformed 会让整个 mailbox 每秒报错」——当前官方文档无此描述。详见 [[concepts/agent-team-mailbox-protocol]]。

### (K9) 权限与模型：spawn 时不可指定，运行时可切

**权限**：不能按 teammate 在 spawn 时设权限模式；新 teammate 以 **lead 的模式**启动（含 `--dangerously-skip-permissions` 打开的 bypassPermissions）；若 lead 处于 `dontAsk` 模式，teammate 改以 **Manual** 启动（split-pane 场景需 Claude Code **v2.1.317+**）。运行中按 **Shift+Tab** 切换 teammate 的权限模式；**非 plan 模式的 in-process teammate 在 lead 处于 acceptEdits / auto / bypassPermissions 时会跑在 lead 的模式下**，把 teammate 切到 Manual 也不改变这一点——要让它编辑前先问，得在 agent panel 主行按 Enter 把 lead 也切到 Manual。

- in-process teammate 跑在 lead 的**实时 allow / deny 规则**下，`--disallowedTools` / `--tools` / `--allowedTools` 都对它生效。
- split-pane teammate：`--disallowedTools` / `--tools` 会带上 lead 的命令行拒绝规则与工具列表（需 **v2.1.309+**）；**`--allowedTools` 不会传给 split-pane teammate**，要预先批准得把规则写进 `--settings` 的 `permissions.allow`。
- teammate 的权限请求**冒泡到 lead 会话**，由你在那里批准；**你不需要批准 teammate 的 plan**。

**模型选择顺序**（Claude Code 取第一个命中的）：① spawn prompt 里为该 teammate 点名的模型；② 若来自 subagent 定义，取定义的 model（`inherit` = lead 的模型）；③ `CLAUDE_CODE_SUBAGENT_MODEL`（当它不是 `inherit` 时）；④ lead 当前的模型。已安装的 mod 若在 `agent.spawn` hook 里设了模型，会**替换掉第一个来源**。设 `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` 后前两个来源失效（需 **v2.1.257+**）。**`teammateDefaultModel` 已在 v2.1.234 移除**，残留值会被忽略——直接在 prompt 里点名模型。

若 `availableModels` 白名单挡住选中的模型，Claude Code 会替换：家族别名（如 `opus`）在 Anthropic API 与 Claude Platform on AWS 上会跑该家族白名单允许的最新版本；其他被挡的值（含家族别名在不支持替换的 provider 上）回退到 **lead 的模型**（若设了 `CLAUDE_CODE_SUBAGENT_MODEL` 会先试它）。

**effort 继承**：跑在 lead 模型上的 teammate 继承 lead 的 effort level；**split-pane 模式从 v2.1.186 起才生效**。官方另提示：`autoCompactWindow` 只对 in-process teammate 生效（split-pane 忽略该字段），需 **v2.1.296+**；`skills` **两种模式都不从 subagent 定义继承**，teammate 从你的项目与用户设置里加载 skills；`mcpServers` **只对 split-pane teammate 生效**，in-process 忽略该字段。

### (K10) 官方 4 类典型用例 + 明确反例

**最有效的场景**（官方 "The strongest use cases are"）：**Research and review**（多个 teammate 同时调查问题的不同侧面，再互相分享并质疑彼此的发现）、**New modules or features**（各自认领一块、互不踩脚）、**Debugging with competing hypotheses**（并行验证不同理论、更快收敛）、**Cross-layer coordination**（跨前端 / 后端 / 测试的改动各归一个 teammate）。

**官方给的完整示例**：并行代码评审（一个查安全、一个查性能、一个验证测试覆盖，lead 最后综合）；竞争性假设调查（spawn 5 个 teammate 像科学辩论一样互相证伪，把共识写进 findings 文档——关键机制是「辩论结构」，顺序调查会受锚定效应影响）。

**不适用**：sequential tasks、same-file edits、依赖密集的工作——单会话或 subagents 更有效。另外「两个 teammate 改同一个文件会导致互相覆盖」，要拆到各拥一组文件。

### (K11) 上下文与信息共享

每个 teammate 有自己的 context window；spawn 时会加载与普通会话相同的项目上下文（**CLAUDE.md、MCP servers、skills**）；若用 `--setting-sources` 启动 lead，teammates 也从同一受限列表加载（**v2.1.281 之前 split-pane teammates 会加载所有设置来源**）。teammate 还会收到 lead 的 spawn prompt；**lead 的对话历史不会传过去**。

共享信息的四条路径：自动消息投递；空闲通知（teammate 完成并停下时自动通知 lead 并附上最终答案；**若这一轮因 API 错误结束，则通知 lead 失败并附错误文本**）；共享任务列表；有 Task 工具的 agent 可见任务状态并认领可用工作。

安全约束：teammate 或你其他 Claude Code 会话用 `SendMessage` 发的消息**不能替你回答权限提示**；auto 模式下分类器做两件事——把「另一个 agent 转述的批准声明」当作**不可信输入**而不是你的确认；在投递前审查 `SendMessage` 消息（含 shutdown request 这类结构化协议消息），被拦下的消息不投递。

### (K12) 其他运维细节（官方 Troubleshooting）

- **teammates 没出现**：in-process 模式下它们出现在提示输入下方的 agent panel；**空闲行在整块 panel 都空闲 30 秒后隐藏而不是被停止**，teammate 的下一轮会重新出现；超过 3 个 teammate 空闲时，多出来的行会折叠成一个 "N idle agents" 行，Enter 展开——按名字给 teammate 发消息可以把隐藏的行唤回。另外要确认任务复杂度是否足以让 Claude 决定开团队。
- **想让被命名的 subagent 回到 subagent**：把变量设 `0`，**不需要重启会话**——Claude Code 在你保存设置文件时会重新应用 env 值，并且每次 spawn subagent 时重读该变量。user settings 里的 `0` 会覆盖 shell export，但**更高优先级的设置文件**（project、local、`--settings`）里的 `1` 仍然胜出；managed settings 最后应用。
- **agent 提前停下**：直接给它补充指令，或 spawn 一个替代 teammate 接着做。**lead 或其他 teammate 的一条消息能唤醒正在等失败 API 请求重试的 in-process teammate，让它立刻重试而不是等完整重试延迟**。lead 也可能提前判定「团队做完了」——那就告诉它继续。
- **孤儿 tmux session**：在 tmux 里启动的 lead → 直接关掉自己窗口里的 teammate 窗格；在 tmux 外启动的 lead → 窗格在**独立 tmux server 上名为 `claude-swarm` 的 session 里**，用 `tmux -L` 访问。socket 名形如 `claude-swarm-<lead-pid>`；确认 lead 已退出（`ps -p <lead-pid>` 只剩表头）后，用 `tmux -L claude-swarm-<lead-pid> kill-session -t claude-swarm` 结束。
- **agent panel 操作**：上下键选 teammate，Enter 打开其 transcript 并直接发消息，Escape 清除选择（查看 teammate transcript 时按 Escape 会打断该 teammate 的当前轮次），按 `x` 停掉选中的 teammate，**Ctrl+T 切换任务列表**。查看 in-process teammate 时，纯文本与 skills 发给该 teammate，内建命令发给 lead 会话，并有两道保险：`/compact`、`/clear`、`/rewind` 作用于 lead 的对话（会先要你确认），`/model` 与 `/fast` 设的是 lead 的模型与 fast mode（不从这个视图执行，会给出说明）。

## Core Concepts

| 概念 | 一句话 |
|---|---|
| [[concepts/claude-code-three-modes]] | Default / Subagents / Agent Teams 三模式分工 |
| [[concepts/claude-code-agent-teams]] | Agent Teams 总体机制 |
| [[concepts/agent-team-display-modes]] | teammate 显示模式（官方 2 种：in-process / split panes；`teammateMode` 取 `auto` / `tmux` / `iterm2`） |
| [[concepts/agent-team-race-condition-task-claim]] | 任务认领的并发控制（官方未提文件锁，见 K7） |
| [[concepts/agent-team-mailbox-protocol]] | Mailbox JSON 文件 IPC 协议 |
| [[concepts/agent-team-cost-overhead]] | 线性扩展的 token 成本 + 缓存 TTL 细节 |
| [[concepts/tmux-pane-split-for-agents]] | tmux 配置（官方要求 split panes 走 tmux / iTerm2） |
| [[concepts/ai-agent]] | 通用 AI agent 框架，本文是 Claude Code 内具体落地 |
| [[concepts/agent-operating-system]] | AOS Handoff 层（CLAUDE.md）在 teammates 间天然工作（官方确认 teammate 会加载 CLAUDE.md） |
| [[concepts/deterministic-agent-memory]] | 任务依赖自动解锁是「状态外部化」的延伸 |

## Entities & Tools

| 实体 | 一句话 |
|---|---|
| [[entities/claude-code-agent-teams-feature]] | Agent Teams 功能实体 |
| [[entities/claude-code]] | 主体工具（Anthropic 终端编码 agent） |
| [[entities/gpakosz-tmux]] | tmux 配置哲学（官方要求 split panes 依赖 tmux / iTerm2） |
| [[entities/openlore]] | 「确定性 + 失败显式分桶」哲学与任务状态机同源 |
| [[entities/claude-mem]] | 跨会话记忆——官方明确「一个 session 只有一个 team、不能跨 session 共享」 |

## Contradictions & Open Questions

### 与二手来源的三处不一致（已按官方修正）

| 二手来源主张 | 官方实际 |
|---|---|
| cnblogs：`teammateMode` 默认是 `auto`，取值含 `"in-process"` | 官方：teammates **默认以 in-process 运行，直到你改 `teammateMode`**；文档里出现的字符串值是 `auto` / `tmux` / `iterm2` |
| cnblogs：Mailbox 支持 `broadcast` 广播全员 | 官方：「To reach everyone, send one message per recipient.」（逐个收件人发） |
| cnblogs：任务领取用文件锁防竞争条件 | 官方文档**全文无 file lock / race condition**；CSDN 描述为「先抢占、失败则释放」的原子认领 |

### cnblogs 与官方在 hooks 数量上的差异

cnblogs 的 Hooks 一节只列了 `TeammateIdle` 与 `TaskCompleted`；官方是 **3 个**（多一个 `TaskCreated`，exit 2 可阻止任务创建）。

### cnblogs 的「3 层 teammates 模型」

原页称 cnblogs 提出 lead / 同事 / 观察员 3 层模型且「官方文档未采纳」——**本次抓取的 cnblogs 该 URL 全文里没有任何「观察员」或三层模型的说法**。该断言无源，见下方源未覆盖小节。

### YouTube 教程的具体主张无法复核

原页记录了 YouTube 教程的三处主张（`experimentalAgents: "on"`、`tmux.splitPanes: true`、"$1.15 / 4 分钟 / 5 agent"）并逐条给出官方修正。**本次只拿到视频页面元数据，字幕不可达**，因此这三条主张本身**无法复核**——只能确认官方侧的正确写法。见下方源不可核实小节。

### Opus 4.6 与 1M context

原页称「Agent Teams 在 Opus 4.6（2026-02 发布）引入，1M token context window 让 teammates 能各自持有大 codebase 视图」。**官方 agent-teams 文档全文没有出现 Opus 4.6 或 1M context**；能核实的只有 YouTube 视频标题里带 "(Opus 4.6)"、视频发布于 2026-02-13。

### 文档版本演进快

当前官方文档正文里出现的版本门槛：**v2.1.186**（split-pane 继承 lead 的 effort）、**v2.1.234**（`teammateDefaultModel` 移除）、**v2.1.257**（`CLAUDE_CODE_SUBAGENT_MODEL_FORCE`）、**v2.1.281**（split-pane teammates 改为只加载受限设置来源）、**v2.1.296**（`autoCompactWindow`）、**v2.1.309**（split-pane 的 `--disallowedTools` / `--tools`）、**v2.1.317**（lead 处于 Manual / dontAsk 时的 split-pane teammate 权限）。cnblogs 另建议「版本不低于 2.1.33」。原页列的 v2.1.178 / v2.1.179 / v2.1.181-198 / v2.1.198 / v2.1.199 / v2.1.207 在当前文档中**均未出现**。

## Sources Consulted

| 来源 | 类型 | 关键贡献 |
|---|---|---|
| anthropic-claude-code-agent-teams-docs | 官方一手（paper） | 4 组件 / 2 显示模式 / 9 限制 / 3 hooks / 版本门槛 / 权限与模型选择顺序 |
| [[misc/web-youtube-com-watch-v-cskoa-ccmq0w]] | YouTube 教程（blog） | 22 分钟演示；标题含 Opus 4.6；字幕本轮不可达 |
| cnblogs-agent-teams-complete-guide | 中文教程（blog） | 上手配置、委托模式、计划批准、模型指定、清理团队；与官方有 3 处不一致 |
| csdn-agent-teams-multi-process | CSDN 工程视角（blog） | 平面团队 / TaskList 字段 / 原子抢占 / 三种后端进程模型（源码推测） |

## 调研方法论

**本轮（2026-12-23）核实方式**：

- 官方文档整页抓取后转纯文本逐节比对（正文约 700 行）；同时检索 `file lock` / `race condition` / `Opus 4` / `1M context` 等关键词确认**缺失**。
- cnblogs 原文整页抓取比对；CSDN 走 `r.jina.ai` 代理抓取（直连返回 521）。
- YouTube 走 `r.jina.ai` 代理拿页面元数据（标题、发布时间、播放量、章节、简介），**字幕与逐句主张不可达**。

**关键决策**：

- 官方 doc 是权威；二手来源与官方冲突处一律以官方为准，并显式列出冲突作为可信度信号。
- 官方未提及的内容（如文件锁、Opus 4.6 触发条件）**不因为二手来源提到就升级为事实**，改为标注归属。

## 源未覆盖（勿当结论用）

以下断言在本次核实的四个源里**找不到依据**，已从正文删除，仅在此留档：

- **「5 种显示模式：`in-process`（默认）/ `split-panes` / `auto` / `tmux` / `iterm2`」**：官方只承认 2 种显示模式；`split-panes` 不是文档里的字符串值。
- **「15+ 不推荐（协调爆炸）」**：官方原文的 15 指 15 个独立任务。
- **「Task claiming uses file locking to prevent race conditions...」标为官方原话**：官方文档全文无此句；只有 cnblogs 提到文件锁。
- **「Opus 4.6 + 1M context 是触发条件」「Opus 4.6（2026-02 发布）引入」**：官方文档无 Opus 4.6 / 1M context；只有 YouTube 标题含 "(Opus 4.6)"。
- **「Opus 4.6 价格 $5/M input, $25/M output」与「YouTube 提到 $10/$37.5 的 1M context premium」**：四个源均无价格信息。
- **「16-agent C 编译器演示（Anthropic engineering blog `building-c-compiler`）」**：四个源均无；官方文档也未提及。
- **「cnblogs 提出 lead / 同事 / 观察员 3 层模型」**：cnblogs 该 URL 全文无此内容。
- **「v2.1.178 / v2.1.179 / v2.1.181-198 / v2.1.198 / v2.1.199 / v2.1.207」**：当前官方文档未出现这些版本号。
- **「v2.1.207 前单条 malformed 会让整个 mailbox 每秒报错」**：官方文档无此描述。
- **「Mailbox JSON 文件 IPC 协议」里的「IPC / 多进程视角」**：CSDN 的三种后端进程模型（tmux / iTerm2 独立 CLI 进程 + 文件 Mailbox，In-Process 同进程 + 内存消息队列）是**源码推测**，官方文档只说 mailbox 是 JSON 文件、没区分后端通信机制。
- **「CSDN 工程视角（推测）」里的 broadcast**：CSDN 与 cnblogs 都提到广播，官方明确说「逐个收件人发」。
- **「与 YouTube 教程的 3 处矛盾」里的三条 YouTube 主张本身**（`experimentalAgents: "on"`、`tmux.splitPanes: true`、"$1.15 / 4 分钟 / 5 agent"）：字幕不可达，无法复核。

## 源不可核实（2026-12-23 实测）

- `https://www.youtube.com/watch?v=cSkoaCCmq0w` —— 直连返回 200（1.4MB JS 页面），但视频标题、简介、章节、播放量等只能从 `r.jina.ai` 代理的渲染结果里读到；**字幕（transcript）未随页面下发**（页面提供 "Show transcript" 交互按钮，需要客户端 JS 拉取，本次未取到）。
- 因此**无法核实**的断言：视频里关于 `experimentalAgents` 字段名、`tmux.splitPanes` 字段名、"$1.15 / 4 分钟 / 5 agent" 成本数字的任何原话。
- 已核实可用的元数据：标题「Learn 90% Of Claude Code Agent Teams in 22 Minutes (Opus 4.6)」；发布 **2026-02-13**；播放量 **114,453**、点赞 **2,103**（2026-12-23 抓取时）；频道订阅 95.1K；章节为 Intro 0:00 / Claude Code Mode Overview 0:54 / When to use Sub Agents 2:41 / When to use Agent Teams 4:23 / How to use TMUX 7:10 / How To Manage Sessions 9:58 / How to Use Skills To Manage Agent Teams 19:27；简介声明覆盖 Default / Subagents / Agent Teams 三模式、setup、TMUX 配置、session 管理、shutdown 行为与成本跟踪。
- `https://blog.csdn.net/2501_92593481/article/details/161169482` —— 直连返回 **521**，改用 `https://r.jina.ai/<url>` 成功取到全文（80KB，含正文与导航噪声）。

## Related

- [[synthesis/concepts-agent-operating-system × concepts-deterministic-agent-memory]]
- [[entities/claude-code]] — 主体
- [[concepts/claude-code-three-modes]] — 三模式抽象
- [[concepts/agent-operating-system]] — Handoff 层支持
- [[skills/claude-code-token-optimization]] — token 优化（成本敏感）
- [[concepts/ai-tool-specialization]] — 按模型分级调度（成本控制）
