---
title: >-
  OpenCode statusline：内建 footer 与 TUI 插件自定义
category: skills
tags:
  - opencode
  - statusline
  - cli
  - extensibility
  - settings
sources:
  - conversation:2026-11-17
  - https://opencode.ai/docs/cli/config
  - https://opencode.ai/docs/build/plugins/cli
created: 2026-11-17T06:28:54Z
updated: 2026-11-17T06:28:54Z
summary: >-
  OpenCode 没有 Claude Code 那种 statusLine.command 外部脚本配置；内建 footer 固定显示 agent/权限模式、模型+变体、路径+分支、上下文与版本，缺的字段（REASON/COMPACT/CACHE/THINK）只能通过 TUI 插件往 prompt.footer.status 等 slot 追加。
base_confidence: 0.9
provenance:
  extracted: 0.7
  inferred: 0.28
  ambiguous: 0.02
lifecycle: draft
lifecycle_changed: "2026-11-17"
tier: supporting
relationships:
  - target: "[[skills/claude-code-statusline]]"
    type: related_to
  - target: "[[skills/opencode-auto-permissions]]"
    type: related_to
  - target: "[[concepts/opencode-skill-vs-command]]"
    type: related_to
---

# OpenCode statusline：内建 footer 与 TUI 插件自定义

## 结论先行

OpenCode **没有** `statusLine: { type: "command", command: "..." }` 这类配置。想复刻 Claude Code 的自定义状态行，只有两条路：

1. 用内建 footer/状态面板（字段固定，不能写格式化字符串）。
2. 写 TUI 插件，把 JSX 插进 footer 的 slot。

## 内建 footer 实际长什么样（v2.2.7 实测）

输入框上方一行（composer header）：

```text
Build auto · deepseek-v4-1-flash devpilot-gateway · max
│     │      │                        │            └─ model variant
│     │      │                        └────────────── provider ID
│     │      └─────────────────────────────────────── model ID
│     └────────────────────────────────────────────── 权限模式（autoaccept 时才出现）
└──────────────────────────────────────────────────── agent 名
```

底部状态行：

```text
~/workspace/code/tmux-whistle:main   157.0K (20%)   ctrl+p commands ...   2.2.7
└─ 路径:git 分支                     └─ 上下文       └─ 键位提示          └─ 版本
```

- 会话有花费时，composer header 的用量区还会出现 `$x.xx`。
- 侧栏（`opencode.sidebar.context`）显示 `Context` / `N tokens` / `P% used` / `$X spent`。
- `Ctrl+X` 然后 `S`（keybind `opencode.status`）打开状态面板：v2.2.7 里只有 `Context`（tokens + % used）和 MCP 服务器列表。
- 首页 footer 还包含健康指示器、更新提示和版本号；`home.footer.status` 插槽位于健康指示器之后、版本号之前。

可调开关都在 `~/.config/opencode/cli.json`，没有一项能改字段内容：

```json
{
  "session": { "tps": true, "scrollbar": true, "thinking": "show" },
  "tabs": { "indicators": "status" },
  "mini": { "footer": "show", "turn_summary": "show" }
}
```

## 内建字段 vs Claude Code 自定义 statusline

| 字段 | 内建？ | 说明 |
|---|---|---|
| 模型 / provider / variant | ✅ | composer header；`Ctrl+T` 切 variant |
| 权限模式 | ✅ | 仅 `autoaccept` 时显示 `auto`，`prompt` 模式无标签 |
| 路径 + git 分支 | ✅ | 底行左侧 |
| 上下文 tokens + 百分比 | ✅ | 底行与侧栏；**没有窗口分母** |
| 花费 | ✅ | header 用量区 / 侧栏 `spent` |
| 版本号 | ✅ | 底行右侧 |
| 推理强度标签（如 `REASON:MAX`） | ⚠️ | 只有 variant 值，无标签 |
| 自动压缩开关（`COMPACT:AUTO`） | ❌ | 只有 `compaction.auto` 配置 |
| 缓存冷热（`CACHE COLD`） | ❌ | 只有 `/stats` 里的 `Cached` 与每轮 "Likely cache bust" 告警 |
| thinking 徽章（`THINK`） | ⚠️ | 只有 `session.thinking` 开关，无徽章 |

## TUI 插件路线

TUI 插件是 `./tui` 入口的插件包，`setup(context)` 里可以注册 slot、命令、路由。全局发现路径：

```text
~/.config/opencode/plugins/<name>/tui.tsx
```

被发现的插件可直接 `import { Plugin } from "@opencode/plugin/tui"`，不需要在 `opencode.json` 或 `cli.json` 里登记。

可用 footer 相关 slot：

| Slot | 位置 |
|---|---|
| `home.footer.status` | 首页 footer 的健康指示器之后、版本之前 |
| `prompt.footer.status` | 输入框 footer 状态区 |
| `prompt.footer.file` | 文件上下文区 |
| `sidebar.footer` / `sidebar.content` | 侧栏 |
| `app` | 应用级覆盖，可挂命令 |

### 最小实现：REASON / COMPACT / CACHE / CTX / THINK

```tsx
import { readFileSync } from "node:fs"
import { homedir } from "node:os"
import { join } from "node:path"
import { createSignal } from "solid-js"
import { Plugin } from "@opencode/plugin/tui"

function readThinking() {
  const base = process.env.XDG_CONFIG_HOME ?? join(homedir(), ".config")
  try {
    const json = JSON.parse(readFileSync(join(base, "opencode", "cli.json"), "utf8"))
    return json?.session?.thinking === "show"
  } catch { return false }
}

function readTokens(context, sessionID) {
  if (!sessionID) return {}
  const messages = context.data.session.message.list(sessionID) ?? []
  const assistants = messages.filter((m) => m?.type === "assistant" && m?.tokens)
  const last = assistants.at(-1)
  if (!last) return {}
  const t = last.tokens
  const total = t.input + t.output + t.reasoning + t.cache.read + t.cache.write
  const prevRead = assistants.at(-2)?.tokens?.cache?.read ?? 0
  let cache = "WARM"
  if ((t.cache?.read ?? 0) === 0) cache = "COLD"
  else if (prevRead > 0 && t.cache.read < prevRead) cache = "BUST"
  const session = context.data.session.get(sessionID)
  const models = context.data.location.model.list(session?.location) ?? []
  const model = models.find((m) => m.providerID === last.model.providerID && m.id === last.model.id)
  return { total, cache, limit: model?.limit?.context }
}

export default Plugin.define({
  id: "me.statusline",
  setup(context) {
    const [compact, setCompact] = createSignal(true)
    const thinking = readThinking()
    const location = () => context.location ?? context.data.location.default()

    const load = async () => {
      const res = await context.client.config.get({ location: location() })
      let auto = true
      for (const entry of res?.data ?? []) {
        if (entry?.info?.compaction?.auto !== undefined) auto = entry.info.compaction.auto
      }
      setCompact(auto)
    }
    void load()
    const stop = context.data.on("config.updated", () => void load())

    const render = (input) => {
      const variant = context.ui.model.current()?.variant ?? "default"
      const d = readTokens(context, input?.sessionID)
      const parts = [`REASON:${String(variant).toUpperCase()}`]
      parts.push(`COMPACT:${compact() ? "AUTO" : "OFF"}`)
      if (d.cache) parts.push(`CACHE:${d.cache}`)
      if (d.total) parts.push(`CTX:${d.total}${d.limit ? "/" + d.limit : ""}`)
      if (thinking) parts.push("THINK")
      return <text fg={context.theme.text.muted}>{parts.join(" · ")}</text>
    }

    const offPrompt = context.ui.slot({ append: "prompt.footer.status", render })
    const offHome = context.ui.slot({ append: "home.footer.status", render })
    return () => { stop(); offPrompt?.(); offHome?.() }
  },
})
```

配套 `package.json`：

```json
{
  "name": "opencode-statusline",
  "private": true,
  "type": "module",
  "exports": { "./tui": "./tui.tsx" }
}
```

实测输出：

```text
REASON:MAX · COMPACT:AUTO · CACHE:WARM · CTX:157.0K/800.0K · THINK
```

## 数据来源与坑

| 字段 | 来源 | 刷新 |
|---|---|---|
| variant | `context.ui.model.current().variant` | 实时（`Ctrl+T`） |
| compaction.auto | `client.config.get({location})` 合并 `Config.Entry[]` | 启动 + `config.updated` |
| 上下文 tokens | 最后一条 assistant 消息的 `input+output+reasoning+cache.read+cache.write` | 实时 |
| 窗口大小 | 模型目录的 `limit.context` | 实时 |
| 缓存冷热 | 最近两条 assistant 的 `tokens.cache.read` 对比 | 实时（启发式） |
| thinking | `cli.json` 的 `session.thinking` | **仅启动时读** |

- 上下文算法照抄内建 `VX()`：不取最后一条消息的 `input` 单独值，而是把 output、reasoning、cache 读写全部计入。
- `session.thinking` / `session.permissions` 是 CLI 设置，不在服务器 config 接口里，所以插件只能直接读 `cli.json`，改完要 `/reload` 或重开 TUI 才更新。
- 缓存只有命中量，没有 TTL，`COLD/BUST` 只能按「本轮 cache.read 归零或低于上轮」推断；首轮必然 COLD。
- 窗口分母来自 provider 目录（网关给多少显示多少），不要假设等于模型宣传的上下文长度。
- slot 内容是追加到内建行上的，终端窄时会挤压；没有内建的宽度协商。
- 插件在 TUI 进程内运行（Bun），可用 `node:fs`、`solid-js`；`@opencode/plugin/tui` 由宿主解析，不要写绝对路径。

## 相关

- [[skills/claude-code-statusline]] — Claude Code 的 statusLine 是外部脚本 + stdin JSON，机制完全不同
- [[skills/opencode-auto-permissions]] — footer 上的 `auto` 就是 autoaccept 权限模式
- [[concepts/opencode-skill-vs-command]] — 同一套「模型侧 / 用户侧」接口分层思路
- [[concepts/tmux-statusline-rendering]] — 把状态推到 tmux 状态栏时的渲染门控问题
