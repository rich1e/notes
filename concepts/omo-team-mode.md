---
title: "omo Team Mode（lead = 当前 session，12 个 team_* 工具）"
category: concepts
tags:
  - omo
  - team-mode
  - claude-code-agent-teams
  - tmux
  - concept
sources:
  - "https://github.com/code-yeongyu/oh-my-openagent"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/docs/guide/team-mode.md"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/packages/skills-loader-core/src/features/builtin-skills/hyperplan/SKILL.md"
  - "https://github.com/code-yeongyu/oh-my-openagent/blob/dev/packages/skills-loader-core/src/features/builtin-skills/security-research/SKILL.md"
created: "2026-08-05T07:30:00Z"
updated: 2026-12-23T06:43:40Z
provenance:
  extracted: 0.95
  inferred: 0.03
  ambiguous: 0.02
base_confidence: 0.84
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "refreshed against upstream dev docs/guide/team-mode.md + hyperplan / security-research SKILL.md on 2026-12-23"
tier: supporting
relationships:
  - target: "[[concepts/agent-team-display-modes]]"
    type: extends
  - target: "[[concepts/agent-team-mailbox-protocol]]"
    type: extends
  - target: "[[concepts/claude-code-agent-teams]]"
    type: derived_from
  - target: "[[references/omo-team-mode-config-schema]]"
    type: related_to
summary: "omo Team Mode（experimental, OFF by default）：当前 session 即 lead，最多 8 members（同时在飞 4）+ 12 个 team_* 工具 + 共享 mailbox / task list + 可选 per-member worktree 与 tmux pane；11 字段 config schema 做严格 resource cap。"
snapshots:
  - "[[_raw/_archived/github-code-yeongyu-oh-my-openagent.md|github-code-yeongyu-oh-my-openagent]]"
---

# omo Team Mode（lead = 当前 session，12 个 team_* 工具）

> omo **Team Mode** = 当前 session 当 lead + 最多 8 个 members（同时在飞 4）+ **12 个 `team_*` 工具** + 共享 mailbox / task list + 可选 per-member git worktree 与 tmux pane。**off by default**。借鉴 Claude Code Agent Teams，但加了 omo 的 skill 生态（`hyperplan` / `security-research`）。

## 启用

JSONC 配置（`~/.omo/omo.jsonc` user 或 `.omo/omo.jsonc` project 的 `[opencode]` 块）：

```jsonc
{
  "team_mode": {
    "enabled": true,
    "max_parallel_members": 4,
    "max_members": 8,
    "tmux_visualization": false
  }
}
```

重启 opencode 后，**12 个 `team_*` 工具**解锁。

> 排查：fresh-install 回归测试覆盖这份最小配置，启动时会打印解析后的 `team_mode` 状态与 team tool count。工具没出现就看 `oh-my-opencode.log` 里的 config 加载路径与 `[tool-registry] Built tool registry` 条目。（2026-08 页面把它记成「v4.2.1 修复」，2026-12 上游已不再带版本号。）

## 11 字段 Config Schema

详见 [[references/omo-team-mode-config-schema]]：

| 字段 | 类型 | 默认 |
|---|---|---|
| `enabled` | boolean | `false` |
| `tmux_visualization` | boolean | `false` |
| `max_parallel_members` | int 1..8 | 4 |
| `max_members` | int 1..8 | 8 |
| `max_messages_per_run` | int ≥1 | 10000 |
| `max_wall_clock_minutes` | int ≥1 | 120 |
| `max_member_turns` | int ≥1 | 500 |
| `base_dir` | optional string | `~/.omo` |
| `message_payload_max_bytes` | int ≥1024 | 32768 |
| `recipient_unread_max_bytes` | int ≥1024 | 262144 |
| `mailbox_poll_interval_ms` | int ≥500 | 3000 |

**特点**：`max_parallel_members`(4) 小于 `max_members`(8)——同时最多跑 4，team 总规模 ≤8；`base_dir` 决定 mailbox / task list 落点；`mailbox_poll_interval_ms` = 3000 是 fallback 轮询间隔。

## 何时用

> "Parallel exploration with bounded coordination. Long-running multi-step refactors split across specialised agents. Research + implementation pipelines that need shared task lists."

| 场景 | 适用 |
|---|---|
| **并行探索 + 有界协调** | ✓ |
| **长时间多步重构** 跨 specialists | ✓ |
| **研究 + 实施 pipeline** 需共享 task list | ✓ |
| **单文件 typo** | ✗ 用 `quick` category |
| **深度单 agent 研究** | ✗ 用 `deep` category / Hephaestus |

## Team Spec

```
~/.omo/teams/{name}/config.json          # user scope
<project>/.omo/teams/{name}/config.json  # project scope（同名时 project 赢）
```

```json
{
  "name": "ccapi-explorers",
  "description": "Explore the ccapi project structure.",
  "members": [
    { "kind": "category", "name": "scout-1", "category": "deep", "prompt": "Scout the source directory for auth patterns." },
    { "kind": "category", "name": "scout-2", "category": "quick", "prompt": "Scout tests for auth coverage." },
    { "kind": "subagent_type", "name": "auditor", "subagent_type": "my-security-auditor", "prompt": "Audit the auth findings the scouts report." }
  ]
}
```

**lead 不再是 spec 里的成员**——lead 永远是当前 session，所以没有 lead 条目可声明（2026-08 页面里的 `"lead": { "kind": "subagent_type", "subagent_type": "sisyphus" }` 已作废）。`version` / `createdAt` 可省，loader 自动补。`team_create` 也接受同样形状的内联参数。

### Member kinds

- **`kind: "category"`** → 路由到 category worker（fresh worker session，用该 category 的模型与 skills）。`prompt` **必填**。未知 category 报 `UNRESOLVABLE_CATEGORY` 并列出可用 category。
- **`kind: "subagent_type"`**（别名 `"agent"`）→ 直接调 `omo.json` `agents` 里的用户自定义 agent。`prompt` 可选。kind 由你设的字段推断，可省略。

### 谁能当 member

- **可以**：任何可解析的 category，任何用户自定义 agent。
- **parse 阶段拒绝**：curated read-only agents（`explore` / `plan-consultant` / `plan-reviewer`）与 ulw-loop reviewer trio（`omo-native-code-reviewer` / `omo-native-qa-executor` / `omo-native-gate-reviewer`）。前者只读且 in-process，写不了 mailbox state；后者在 process-mode 下会丢 reviewer 指令与 tool allowlist。两组都改走 `task` 工具（`packages/senpi-task/src/team/member-validator.ts`）。

## 生命周期

1. `team_create` —— 起 team 与 member session
2. lead 用 `team_send_message` / `team_task_create` 派活
3. member 用 `team_task_update`（`status: "claimed"`）领任务，用 `team_send_message` 回报
4. `team_shutdown_request` → member 或 lead 用 `team_approve_shutdown` / `team_reject_shutdown` 应答
5. `team_delete` —— 清运行时状态、worktree、可选 tmux layout

## 12 个 `team_*` 工具（完整清单）

| 工具 | 用途 |
|---|---|
| `team_create` | 起一个 team |
| `team_delete` | 拆掉（仅 lead；有活跃 member 时除非 `force: true` 否则拒绝） |
| `team_shutdown_request` | lead 请某个 member 收尾 |
| `team_approve_shutdown` / `team_reject_shutdown` | member 或 lead 应答 |
| `team_send_message` | 点对点 mailbox；广播仅 lead |
| `team_task_create` / `team_task_list` / `team_task_update` / `team_task_get` | 共享 task list |
| `team_status` | 运行时聚合视图 |
| `team_list` | 已声明 + 活跃 team |

## Bounds（2026-12 上游默认值）

8 members 上限、4 在飞；每条消息体 32 KB、每个收件人未读 256 KB；每 run 10 000 条消息、120 分钟墙钟、每 member 500 turns。

## Worktree（每 member 可选）

member 条目加 `"worktreePath": "../wt-scout"`。路径可以是相对文件系统路径或绝对路径，**裸分支名会被拒**。需要 `git`。

## tmux 可视化（可选）

`tmux_visualization: true`。要求跑在 tmux session 里且 PATH 上有 tmux；**失败被隔离**——缺 tmux 不会挡住 team 创建。开启后每个 member 拿一个专属 pane，通过 `opencode attach` 挂到该 member 的 session，跑完整交互式 opencode TUI，可实时看流式输出。pane 起点是 member worktree（配了的话），否则 `process.cwd()`。`team_delete` 关 pane 并拆 layout；单 member shutdown 只关它自己的 pane 并重排剩余 layout。

## Team Mode 不做的事

- 不支持嵌套 team（member 不能调 `team_create`）
- 不支持同步等回复（`team_send_message` 是 fire-and-forget）
- member 被要求不要再派子 agent（member guidance prompt），但 `task` 工具**没有**被 budget-gate 到 0；嵌套 `team_create` 才是硬拒
- `team_delete` 遇到活跃 member 会拒，除非 `force: true`

## 诊断

`bunx oh-my-openagent doctor` 含 `team-mode` 检查：tmux / git 可用性、已声明 team 数、活跃 runtime 目录。

## 存储布局

```
~/.omo/
├── teams/{name}/config.json                      # 已声明 spec
└── runtime/{teamRunId}/
    ├── state.json                                # 持久运行时状态
    ├── inboxes/{member}/{uuid}.json              # mailbox（每消息一个原子文件）
    ├── inboxes/{member}/.delivering-{uuid}.json  # 投递中的临时预留
    ├── inboxes/{member}/processed/               # 已 ack 消息
    ├── tasks/{id}.json                           # 共享 task list
    ├── tasks/claims/                             # task claim 记录
    └── tasks/.highwatermark                      # tasklist id 分配器
```

`.delivering-{uuid}.json` 只在消息经 `promptAsync` 实时投递期间存在：投递成功提交进 `processed/`，失败退回 `{uuid}.json`，崩溃搁浅的由 team resume 回收（10 分钟 TTL）。`listUnreadMessages` 忽略 dotfile 条目，所以 fallback 轮询不会重复注入已预留的消息。

## 上层 Skill

**`hyperplan`**（`/hyperplan` 命令，需 `team_mode.enabled: true`）

- orchestrator 当 Lead，带一个 **5 人对抗 team**：成员互相「maximally hostile」，只把扛住攻击的 defensible insights 合成 work plan。
- 必需 category：`unspecified-low` / `unspecified-high` / `visual-engineering`；`deep` 仅在可用时加入，否则降级阵容并说明。
- 前置：必须以 `sisyphus` 等 lead-eligible agent 在主 session 运行；planner（`prometheus` / `plan`）应改用 `/start-work`。

**`security-research`**（Team Mode 漏洞审计）

- 编制：**3 vulnerability hunters + 2 PoC engineers**。
- 打分框架：CWE / OWASP WSTG / OWASP ASVS / CVSS v4.0。
- 规则：没有 attack path 不给 severity；critical / high 必须给 exploit 前置条件与影响；CWE 类别与 severity 分开；优先小而可复现的 PoC；**绝不对真实服务或第三方系统跑破坏性 exploit**。

## 与 Claude Code Agent Teams 的关系

| 维度 | Claude Code Agent Teams | omo Team Mode |
|---|---|---|
| 启用 | 实验开关（见 [[entities/claude-code-agent-teams-feature]]） | `team_mode.enabled: true` |
| teammates | 每个独立 Claude session | category worker / 用户自定义 agent |
| 通信 | Mailbox JSON | Mailbox（`base_dir` + `mailbox_poll_interval_ms`，每消息一个原子文件） |
| 显示 | `teammateMode`（取值口径见 [[entities/claude-code-agent-teams-feature]]） | `tmux_visualization` boolean |
| Task claim | 见 [[concepts/agent-team-race-condition-task-claim]] | 共享 task list 用 file-locked claims（`tasks/claims/` + `.highwatermark`） |
| 上层 skill | （无官方） | `hyperplan` / `security-research` |

**omo Team Mode = Claude Code Agent Teams 的 omo 封装 + 上层 skill 生态**。

## 与 vault 已有概念的关系

| vault 已有 | 在 omo Team Mode 中的体现 |
|---|---|
| [[entities/claude-code-agent-teams-feature]] | 直接借鉴但加上层 skill 生态 |
| [[concepts/agent-team-display-modes]] | `tmux_visualization` 是 teammateMode 的子集 |
| [[concepts/agent-team-mailbox-protocol]] | `base_dir` + `mailbox_poll_interval_ms` + 原子单消息文件是具体实现 |
| [[concepts/agent-team-race-condition-task-claim]] | `tasks/claims/` 目录 + `.highwatermark` id 分配器 |
| [[concepts/agent-team-cost-overhead]] | 11 字段严格上限是 token 节流的具体措施 |

## Open Questions

- 12 个 `team_*` 工具的完整清单 → 已解决，见上表
- Team Mode 与 Hephaestus / `deep` 单独调用怎么选 → 上游给了判据：team 用于「重叠 lane 需要中途交换发现」；一个目标一个交付物用 `deep`；有真实先后依赖用 `mass ulw` 的 `workflow` DAG
- Team Mode 与 [[entities/claude-code-agent-teams-feature]] 的差异点 → 上游未逐条对比，只说「modeled after Claude Code's experimental Agent Teams」ambiguous

## Related

- [[entities/oh-my-openagent]] — 框架本体
- [[concepts/omo-ultrawork-mode]] — keyword 家族
- [[concepts/omo-discipline-agents]] — 10 个 builtin agent
- [[concepts/claude-code-agent-teams]] — 直接借鉴
- [[references/omo-team-mode-config-schema]] — 11 字段配置参考
