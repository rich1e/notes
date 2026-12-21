---
title: "Claude Code Agent Teams 工程机制"
category: concepts
tags:
  - claude-code
  - ai-agents
  - opus-4
  - multi-agent
  - concept
summary: "Claude Code Agent Teams（实验特性，默认关闭，CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1 开启）的工程机制：team lead 委派、teammate 独立 context、File lock 防 race、Mailbox JSON 通信、2 种显示模式 / 4 个 teammateMode 值、9 项已知限制、teammate 模型 4 级解析顺序、plan mode 与权限模型。"
sources:
  - "https://www.youtube.com/watch?v=cSkoaCCmq0w"
  - "https://docs.claude.com/en/docs/claude-code/agent-teams"
  - "https://code.claude.com/docs/en/settings-reference.md"
  - "https://code.claude.com/docs/en/env-vars.md"
created: "2026-08-05T03:30:00Z"
updated: "2026-12-21T09:19:17Z"
provenance:
  extracted: 0.88
  inferred: 0.08
  ambiguous: 0.04
base_confidence: 0.80
lifecycle: reviewed
lifecycle_changed: "2026-12-21"
lifecycle_reason: "refreshed against upstream agent-teams + settings-reference + env-vars on 2026-12-21"
tier: core
relationships:
  - target: "[[concepts/agent-team-race-condition-task-claim]]"
    type: related_to
  - target: "[[concepts/agent-team-mailbox-protocol]]"
    type: related_to
  - target: "[[concepts/agent-team-display-modes]]"
    type: related_to
  - target: "[[concepts/agent-team-cost-overhead]]"
    type: related_to
  - target: "[[entities/claude-code-agent-teams-feature]]"
    type: related_to
  - target: "anthropic-claude-code-agent-teams-docs"
    type: derived_from
  - target: [[concepts-agent-operating-system × concepts-deterministic-agent-memory]]
    type: related_to
  - target: "[[misc/claude-code-agent-teams-ppt-content]]"
    type: related_to

---

# Claude Code Agent Teams 工程机制

> Agent Teams 是 Claude Code 的多会话团队模式，**实验特性、默认关闭**（`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`，写在 `settings.json` 的 `env` 或 shell 环境里）。与 Subagents 的"主会话 + 短命子"不同，**每个 teammate 拥有独立 Claude Code session（独立 context window）**——可被独立 inspect、interact、shutdown。
>
> **2026-12-21 复核**：本页原写「Opus 4.6 / Claude Code v2.1.178+ 引入」。官方文档现在**不再把 agent teams 绑定到某个模型版本**，只说它是实验特性 + 默认关闭。模型侧现状是 Anthropic API 上 `opus` 解析到 **Opus 5.5**，`sonnet` 解析到 **Sonnet 5.5**。

> **调研依据**：本概念页综合 [[misc/web-youtube-com-watch-v-cskoa-ccmq0w]]（22 分钟视频教程）与 anthropic-claude-code-agent-teams-docs（Anthropic 官方文档）。**多处与 YouTube 矛盾的细节已按官方文档修正**（详见 [[synthesis/Research: Claude Code Agent Teams]] 的 Contradictions 段）。

## 机制 1：触发 —— 不再需要显式要求

> **2026-12-21 官方修正**：视频说「必须显式说 create an agent team」，官方现在明确说**不必须**。

**实际触发条件**（How Claude starts agent teams）：Claude 在 agent teams 开启时调用 **Agent tool 且带 `name`** 就会起一个 teammate —— 除非这次调用是 **fork**，或调用本身传了 `isolation`。**Claude Code 不会要你确认这次启动。**

**由此产生的副作用**（这是最反直觉的一条）：

> "Enabling agent teams also changes ordinary delegation. Claude may name a subagent on its own, and while agent teams are enabled, a subagent that Claude names launches as a teammate, so teams can form even when you didn't ask for one."

也就是说：**开了 agent teams 之后，Claude 自己给 subagent 起名字（为了之后能给它发消息）就会把它变成 teammate**，团队可能在你没要求的情况下形成。

**两条边界**：

- **非交互模式（`-p`，含 Agent SDK session）不 spawn teammate** —— 即使 agent teams 开着，Claude 命名的 subagent 仍按普通 subagent 跑
- **想要 subagent 而不是 teammate** → 把 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` 设成 `0`。**不用重启会话**：Claude Code 在你保存 settings 文件后会把 `env` 值重新应用到运行中的会话，并且每次 spawn subagent 时重读这个变量
  - 用户 settings 里的 `0` 会覆盖 shell export
  - 但**更高优先级的 settings 文件**（project / local / `--settings` payload）里的 `env: 1` 会赢；**managed settings** 在所有来源之后生效，组织级开启时得找管理员改

**显式措辞仍然有用**（决定谁被派、叫什么名字、用什么模型）：

- `Create an agent team` —— 让 leader 自决 agent 数与分工
- `Spawn three teammates to explore this from different angles: one on UX, one on technical architecture, one playing devil's advocate.`
- `Use Sonnet for each teammate.`

**注意**：Claude 有时仍然会用 subagent 而不是建团队；subagent 和 teammate 出现在**同一个 agent panel** 里，所以**光看 panel 不能确认团队形成了**。要团队就再问一次并显式要求 agent team。

## 机制 2：Team Leader 委派模型

Team leader 收到你的请求后：

1. **理解问题** —— "what's the job to be done here?"
2. **拆任务列表** —— "what are the different tasks that we need to complete?"
3. **为每个 agent 写专属 prompt** —— "what are the different prompts that we need for each of these agents"
4. **逐个 spool up agent** —— 直到所有 agent 都进入"房间"（tmux pane）
5. **监控进度** —— agent 完成后回收资源

> **2026-12-21 官方修正**：「leader 自己不干活 —— 纯调度者」**不是保证**。官方 Troubleshooting 明确列出 lead 会抢活：

> "Sometimes the lead starts implementing tasks itself instead of waiting for teammates. If you notice this: **Wait for your teammates to complete their tasks before proceeding**"
>
> lead 也可能**提前判定团队完工**（"The lead can stop early too, deciding the team is finished before all tasks are actually complete"）—— 这时告诉它继续。

**lead 的身份是固定的**：主会话终身是 lead，**不能把 teammate 提升为 lead，也不能转移领导权**。

## 机制 3：Agent 上下文隔离

> **2026-12-21 官方修正**：视频说「agent 拿不到整个对话线程」——这半句对，但**不等于「agent 只看到自己的 prompt」**。

**teammate spawn 时会加载与普通会话相同的项目上下文**：

- `CLAUDE.md`
- MCP servers
- skills
- lead 用 `--setting-sources` 限制来源时，teammate 用**同一份受限列表**（**v2.1.281 之前** split-pane teammate 会加载**所有** settings 来源）

**不继承的只有 lead 的对话历史**（"The lead's conversation history does not carry over"）。

teammate 额外拿到的是 **lead 的 spawn prompt**。

**teammate 之间怎么共享信息**（官方四条）：

| 通道 | 行为 |
|---|---|
| 自动投递 | teammate 发出的消息自动投递给收件人 |
| Idle 通知 | teammate 结束并停下时**自动通知 lead**，通知里带它的最终答案；因 API error 结束的 teammate 通知 lead「失败」并附错误文本 |
| 共享 task list | **有 Task 工具的** agent 能看任务状态并认领 |
| 按名点对点消息 | 发给某个特定 teammate；要广播得**每个收件人发一条** |

**名字是 lead 在 spawn 时分配的**，任何 teammate 都能按这个名字找到别人。要让名字可预测（方便后续 prompt 引用），在 spawn 指令里直接告诉 lead 每个 teammate 该叫什么。

**原视频的工程含义仍然成立**（只是措辞要收窄）：

- 如果你已经跟 Default 会话聊了 30 分钟做 web search + 读代码，**这些对话上下文 teammate 看不到**。

**工程含义**：

- 用户必须在 Default 会话里把核心结论落 MD 文件
- 然后用 "create an agent team to investigate X, please read the MD file <path> first" 这样的措辞
- agent 才能"用相同的上下文"开工

这与 [[concepts/agent-operating-system]] 的 Handoff 层同构——但从"单 session 交接"扩展到"多 agent 团队交接"。

**官方 Best practice — 给足上下文**（spawn prompt 里写具体）：

```
Spawn a security reviewer teammate with the prompt: "Review the authentication module
at src/auth/ for security vulnerabilities. Focus on token handling, session
management, and input validation. The app uses JWT tokens stored in
httpOnly cookies. Report any issues with severity ratings."
```

## 机制 4：Race-Condition Task Lock

> "there is a list of tasks that have to be completed... if I finish my task at the same time that you do, we both reach for the next task. How do we know that we're both not wasting tokens working on the same task?"

Anthropic 内置**任务级悲观锁**："whenever I take the task if I'm just incrementally faster than you, it's already blocked off."

这把 [[concepts/deterministic-agent-memory]] 的"同 query 同答案 / 失败显式分桶"哲学从"静态查询"扩展到"动态调度"——多 agent 抢任务时绝不会"两个 agent 同时改一个文件"。

## 机制 5：按 Agent 模型分级调度

> "you can also define which model you want to use for those team members"

**不是每个 agent 都需要 Opus**——简单任务用 Sonnet/Haiku 显著省钱且通常更快。

策略：
- **Opus 给 team lead** —— 它要做正确的 plan + 拆任务 + 写 prompt
- **Sonnet/Haiku 给具体干活 agent** —— 任务清单清楚后，执行不需要顶级模型
- **可混合** —— 关键模块 backend agent 用 Sonnet，QA agent 用 Haiku 即够

### 官方模型解析顺序（2026-12-21）

Claude Code 按**第一个适用**的来源决定 teammate 模型：

1. **spawn prompt 里为该 teammate 点名的模型**
2. **subagent definition 的 `model`**（`inherit` = 跟 lead）
3. **`CLAUDE_CODE_SUBAGENT_MODEL`**（非 `inherit` 时）
4. **lead 当前模型**

叠加：`agent.spawn` hook 里 mod 设的模型顶替第 1 条；`CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`（v2.1.257+）让第 1、2 条失效；`availableModels` 允许名单拦截时自动替换（家族别名换成该家族允许的最新版本，其余回落到 lead 模型）。

> **2026-12-21 官方修正**：旧版本页写的「可改 `/config` → Default teammate model」**已失效**。`teammateDefaultModel` 与它的 `/config` 行在 **v2.1.234** 一起被移除，残留值被忽略。

**teammate 跑在 lead 模型上时默认继承 lead 的 effort level**（split-pane 模式从 v2.1.186 起）。

价格与 tokenizer 变化见 [[concepts/agent-team-cost-overhead]]。

详见 [[concepts/agent-team-cost-overhead]]。

## 机制 6：Graceful Shutdown

视频展示的 shutdown 有三种：

1. **手动停单个 agent** —— "Ask the [agent name] teammate to shut down"，agent 可拒绝（"我还在做关键工作"）并说明理由
2. **自动全关（research 场景）** —— leader 默认行为
3. **保留 idle 等 review（coding 场景）** —— leader 关团队但保留关键 agent 等用户测试，发现 bug 让对应 agent 继续修

> "you maintain like that backend agent maintains the context of what they were working on... they should be able to just jump back into the project and fix whatever you're telling them"

这把 [[concepts/agent-operating-system]] 的 Handoff 层做成"实时"——不需要"收工"动作，agent 保持会话上下文等你下次下指令。

**官方限制**：shutdown may be slow——teammates 等当前请求/tool 完成才退。

**官方行为**（Shut down teammates）：按名字指代，如 `Ask the researcher teammate to shut down`。lead 发 shutdown request，teammate 可以**批准**（优雅退出）或**带理由拒绝**。

**清理**：lead 会话**正常退出**时，Claude Code 会删除 team config 目录（`~/.claude/teams/{team-name}/`）。task list 目录 `~/.claude/tasks/{team-name}/` **留在磁盘上**，保留时长由 `cleanupPeriodDays` 控制。

**在进程内唤醒**：Claude 给一个已不在运行的 in-process teammate 发消息时，Claude Code 会**在同一个 session 里把它拉回来**，带上为它保存的对话，新消息作为它的下一个 prompt。但从 project `.claude/agents/` 或 `--add-dir` 目录来的 definition，只有在**你信任了那个 agent 文件所在的目录**时才会重新应用（信任父目录不算）——否则 teammate 回来时**没有**该 definition 的工具和指令，只保留 Claude Code 给每个 in-process teammate 加的那几个工具。

## 机制 7（官方新增）：File Lock + Mailbox IPC

> 官方 anthropic-claude-code-agent-teams-docs 明确：

- **Task claim** 用 file locking 防多 teammate 抢同一任务（[[concepts/agent-team-race-condition-task-claim]]）
- **Mailbox** JSON 文件作 teammate 间 IPC（[[concepts/agent-team-mailbox-protocol]]）

## 机制 8（官方新增）：显示模式

> **2026-12-21 官方修正**：只有 **2 种显示模式**（in-process / split panes），由 `teammateMode` 的 **4 个合法值**选择。

`teammateMode` setting 4 值：`in-process`（默认）/ `auto` / `tmux` / `iterm2`。**`split-panes` 不是合法值**。详见 [[concepts/agent-team-display-modes]]。

## 机制 9（官方新增）：3 个新 hooks 事件

`TeammateIdle` / `TaskCreated` / `TaskCompleted`——退出码 2 = 给反馈阻止。把 [[concepts/claude-code-hooks-lifecycle]] 延伸到 agent teams。

## 机制 10（官方新增）：teammate 先 plan 再动手

复杂 / 高风险任务可以让 teammate 先出方案：

- lead 用 `--permission-mode plan` 启动，再要 teammate：`Spawn an architect teammate to refactor the authentication module.`
- **lead 在 plan mode 时 spawn 的 teammate 也跑在 plan mode**，直到它的 plan 就绪
- teammate plan 完成后**向 lead 发 plan approval request**。**如果你没改过该 teammate 的 permission mode，Claude Code 会在请求到达时直接批准，不经 lead 审阅**；批准后 teammate 退出 plan mode 开始实施，并拿到 lead 当前的 permission mode（lead 还在 plan mode 时给 Manual）
- 如果你是**按 `Shift+Tab` 把一个正在跑的 in-process teammate 切进 plan mode**，则由 **lead 审阅**那份 plan（不是 Claude Code 自动批准，也不需要你批准）—— lead 可以批准或打回重做

## 机制 11（官方新增）：权限模型

- **不能在 spawn 时设 per-teammate permission mode**。新 teammate 以 **lead 的 mode** 启动，包括 `bypassPermissions`（`--dangerously-skip-permissions` 打开的那个）。lead 在 `dontAsk` mode 时 teammate 改起于 **Manual**（split-pane 需 v2.1.317+）
- **in-process teammate** 跑在 **lead 的实时 allow/deny 规则**下，`--disallowedTools` / `--tools` / `--allowedTools` 全生效
- **split-pane teammate**：`--disallowedTools` / `--tools` 继承 lead 命令行规则（v2.1.309+）；**`--allowedTools` 不传**，要用它预批准的动作得写进 `--settings` 的 `permissions.allow`
- **例外**：in-process teammate 不在 plan mode 时，lead 处于 `acceptEdits` / `auto` / `bypassPermissions` 时它就**跟着跑 lead 的 mode**——把 teammate 切到 Manual 也改不了（即使状态栏显示 Manual）。要它编辑前先问，得在 agent panel 的 `main` 行按 Enter 把 **lead 也切到 Manual**
- teammate 的权限提示**冒泡到 lead 会话**，由你在那里批准；**teammate 的 plan 不需要你批准**
- 按 `Shift+Tab` 循环切换运行中 teammate 的 permission mode（in-process 要在**查看它的 session 时**按，teammate 在**下一 turn 开始时**才检查；split-pane 在它自己的 pane 里按）

## 机制 12（官方新增）：用 subagent definition 定义可复用 teammate

spawn teammate 时可以引用 project / user / managed / plugin 任意 scope 的 **subagent type**：

```
Spawn a teammate using the security-reviewer agent type to audit the auth module.
```

字段按显示模式分化（`tools` / `model` / `disallowedTools` / `effort` / `autoCompactWindow` / body / `skills` / `mcpServers`），完整对照表见 [[concepts/agent-team-display-modes]]。两条最反直觉的：

- **`skills` 两种模式都不应用** —— teammate 从你的 project / user settings 加载 skills
- **body 在 in-process 是「追加」到默认 system prompt，在 split panes 是「替换」默认 system prompt**

## 机制 13（官方新增）：auto mode 对 agent 间消息的审查

`SendMessage` 发的消息**不能替你批准权限提示**。在 **auto mode** 下分类器对 agent 间消息做两件事：

1. 把**其他 agent 转述的「已批准」声明当作不可信输入**，而不是你的确认
2. 在 Claude Code 投递前**审查 `SendMessage` 消息**，包括 shutdown request 这类结构化协议消息；被拦的消息不投递

## 架构：4 个组件 + 文件布局

| 组件 | 角色 |
|---|---|
| Team lead | spawn teammate 并协调工作的主 Claude Code session |
| Teammates | 各自处理被分配任务的独立 Claude Code 实例 |
| Task list | teammate 认领并完成的共享工作项列表 |
| Mailbox | agent 间通信的消息系统 |

```
~/.claude/teams/{team-name}/config.json          # team config，lead 正常退出时删除
~/.claude/teams/{team-name}/inboxes/{agent}.json # 每个 agent 的 mailbox
~/.claude/tasks/{team-name}/                     # task list，会话结束后仍留在磁盘
```

**team name** = `session-` + session ID 前 8 字符。

**team config 的 `members` 数组**：每个成员带 name + agent ID。lead 那条永远带 agent type `team-lead`；teammate 那条带 lead spawn 时点名的 agent type（内置类型或 subagent definition），没点名就省略该字段。**teammate 读这个文件来发现其他成员。**

**不要手改或预先写 team config** —— 它存的是运行时状态（session ID、tmux pane ID），下次状态更新会被覆盖。**没有项目级等价物**：项目里的 `.claude/teams/teams.json` 不被识别为配置，Claude 把它当普通文件。要定义可复用角色请用 subagent definitions。

## 官方 Limitations（9 项，2026-12-21）

1. **退出再 resume 会让 in-process teammate 停掉** —— lead 之后够不着它就重新 spawn 一个
2. **Task status 会滞后** —— teammate 有时忘记标 completed，依赖任务就卡住；确认活真做完了就手动改状态，或让 lead 去催
3. **Shutdown 可能很慢** —— teammate 要先跑完当前请求或 tool call
4. **一个 session 只有一个 team** —— 不能建额外命名团队，也不能跨 session 共享团队
5. **不支持嵌套团队** —— teammate 不能 spawn 自己的 teammate，只有 lead 能管团队
6. **in-process teammate 不能开 background subagent** —— 它的 subagent 只能前台跑（teammate 的后台工作不能活得比 lead 进程长）。definition 设 `background: true` 会报错；`run_in_background: true` 请求也会失败（报错或静默前台跑）。主对话发起的 subagent 不受影响
7. **lead 固定** —— 主会话终身是 lead，不能提升 teammate 或转移领导权
8. **spawn 时不能设 per-teammate permission mode**
9. **split panes 需要 tmux 或 iTerm2** —— 默认 in-process 模式在任何终端都能跑

## 与 YouTube 教程的关键差异（已修正）

| 项 | YouTube | 官方实际 |
|---|---|---|
| 启用字段 | `experimentalAgents: "on"` | `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` env var |
| tmux 配置字段 | `tmux.splitPanes: true` | `teammateMode: "tmux"` 字符串 |
| TeamCreate 工具 | 仍可用 | 官方文档**不再提及**；现在是 Agent tool 带 `name` 即起 teammate |
| 触发方式 | 必须显式说 "create an agent team" | **不必须** —— Claude 自己命名的 subagent 也会变 teammate |
| teammate 上下文 | 只看到被分配的 prompt | 加载 CLAUDE.md + MCP servers + skills，**只不继承 lead 对话历史** |
| 显示模式数 | 5 种 | **2 种显示模式 / 4 个 `teammateMode` 值**（`split-panes` 非法） |
| 默认 teammate 模型 | `/config` → Default teammate model | **v2.1.234 已移除**；改用 4 级解析顺序 |
| Dashboard 时长 | 准确反映 5 agent | **只算主 lead**，真实成本更高 |

## 共享记忆 MD：跨 session 桥

视频明确建议的"shared memory MD file"模式：

```
project/
└── .team-shared/
    └── issues-and-fixes.md    ← 所有 agent 实时落盘的 bug / 修复记录
```

下次再开新 session 或新 agent 团队，**直接读这份 MD 就能延续上下文**——这是 [[concepts/agent-operating-system]] Knowledge Base 层在多 agent 团队的具体实现。

## 成本可观测性的坑

视频展示的 4 分钟研究跑完 $1.15，但 API duration 显示只约 5 分钟而非理论 4 agent × 5 分钟 = 20 分钟。**作者承认 dashboard 不准**：

> "Typically when you're running multiple different agents, their API duration will compound. So if you have five agents running for 5 minutes, it'll typically say 25 minute duration."

**结论**：以账单为准，dashboard 时长只算主 leader 不算所有 agent。

**官方补充**：in-process teammate 的请求**落在主对话的 cache TTL bucket 之外**，默认缓存只保 5 分钟；要 1 小时设 `subagentPromptCacheTtl: "1h"`（1h cache write 按 2x 基础输入价计费）。详见 [[concepts/agent-team-cost-overhead]]。

## Related
- [[misc/claude-code-agent-teams-ppt-content|Claude Code Agent Teams 完整指南(PPT 综合)]] — 5 幻灯片版的一手资料综合

- [[sources/cnblogs-agent-teams-complete-guide]] — 中文社区教程（二手，与官方 4 字段对齐）
- [[sources/csdn-agent-teams-multi-process]] — CSDN 多进程通信视角（二手，Opus 4.6 实测）
- [[misc/web-youtube-com-watch-v-cskoa-ccmq0w]] — 视频源（与官方多处矛盾，已修正）
- [[synthesis/Research: Claude Code Agent Teams]] — 三轮调研综合（10 页）
- anthropic-claude-code-agent-teams-docs — 官方一手文档（v2.1.178+）
- [[entities/claude-code-agent-teams-feature]] — Agent Teams 功能实体
- [[concepts/claude-code-three-modes]] — 三模式抽象，Agent Teams 是其中之一
- [[concepts/tmux-pane-split-for-agents]] — tmux 配置（已与官方字段对齐）
- [[concepts/agent-team-display-modes]] — 2 种显示模式 / 4 个 teammateMode 值
- [[concepts/agent-team-race-condition-task-claim]] — File lock 防 race
- [[concepts/agent-team-mailbox-protocol]] — Mailbox JSON IPC
- [[concepts/agent-team-cost-overhead]] — Linear scaling token 成本
- [[concepts/agent-operating-system]] — Handoff / KB 层在多 agent 团队的扩展
- [[concepts/deterministic-agent-memory]] — race lock 是其"动态调度"延伸
- [[concepts/ai-tool-specialization]] — 按模型分级调度是 AI 工具栈专业化的成本工程体现
- [[entities/claude-code]] — 主体工具
- [[synthesis/concepts-claude-code-agent-teams × concepts-deterministic-agent-memory|Agent Teams × 确定性 Agent 记忆]] — synthesis：协调状态与知识状态的缺口
