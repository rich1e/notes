---
title: "tmux hooks 的数组语义 — 命名 key、触发条件与排查方法"
category: concepts
tags:
  - tmux
  - shell
  - debugging
sources:
  - "_raw/_archived/2026-10-21-tmux-hook-named-array-keys.md"
  - "_raw/_archived/2026-10-21-tmux-client-attached-hooks.md"
created: 2026-10-21T00:00:00Z
updated: 2026-10-21T00:00:00Z
summary: "hooks 是 array option:不带 key 的 set-hook 会清空整个数组(静默顶掉别人的钩子),命名 key [name] 才能共存且幂等;-a 虽不顶别人但重载会自我累积。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-21"
base_confidence: 0.88
provenance:
  extracted: 0.85
  inferred: 0.12
  ambiguous: 0.03
relationships:
  - target: "[[concepts/config-load-order-and-override]]"
    type: contradicts
snapshots:
  - "[[_raw/_archived/2026-10-21-tmux-hook-named-array-keys|2026-10-21-tmux-hook-named-array-keys]]"
  - "[[_raw/_archived/2026-10-21-tmux-client-attached-hooks|2026-10-21-tmux-client-attached-hooks]]"
---

# tmux hooks 的数组语义

> `set-hook` 看起来像"设置一个钩子"，实际是在操作**数组**。理解这一点之前，写出来的钩子会静默毁掉别人的。

## 核心事实：不带 key 的 `set-hook` 会清空整个数组

```sh
tmux set-hook -g after-select-window '<cmd>'
```

不报错，但会把该 hook 的数组**整个清空**、只留你这一项。别人（或别的插件）注册在同一 hook 上的条目全部消失。

man page 原文：

> Hooks are stored as array options, members of the array are executed in order when the hook is triggered. … Setting a hook without specifying an array key clears the hook and sets the first member of the array.

**真实风险**：gpakosz/.tmux 靠 `set-hook -g client-attached 'source-file .../tmux-sensible.conf'` 加载插件 —— 一旦被覆盖，整套插件不再加载**且不报错**。

## 三种写法与取舍

```sh
# ❌ 会顶掉别人的
set-hook -g after-select-window 'run-shell "my-cmd"'

# ⚠️ 不顶别人，但重复 source 时自我累积
set-hook -ag after-select-window 'run-shell "my-cmd"'

# ✅ 命名 key：共存 + 幂等 + 可单独摘除
set-hook -g  'after-select-window[myplugin]' 'run-shell "my-cmd"'
set-hook -gu 'after-select-window[myplugin]'
```

| 写法 | 顶别人 | 重载幂等 | 可单独摘除 |
|---|---|---|---|
| 无 key | **是** | 是 | — |
| `-a` | 否 | **否**（越加越多） | 困难 |
| `[name]` | 否 | **是** | `-u 'name[key]'` |

**这是两份独立排查记录的唯一分歧点**：一份推荐 `-a`，另一份论证命名 key 更优。分歧的实质是**前提不同** —— 插件重载（`prefix r`）会重新执行配置，用 `-a` 的实现必须自己负责去重，否则每重载一次多一个重复钩子 ^[inferred]。

**结论**：一个插件在同一 hook 上只需要**一个**条目时，命名 key 是正解；确实需要**多个**条目时才用 `-a`，并自己保证幂等（例如先 `-u` 掉自己的全部再加）。

## 作用域：session 级钩子确实会触发

不只有 `-g`。hooks 与 options 一样分 global / session / window / pane 作用域：

```sh
set-hook -t <session> client-attached 'display-message "HOOK-FIRED-OK"'
```

对 attach 到该 session 的客户端**正常触发**，无需改写成全局。

## `client-attached` 只在新客户端 attach 时触发

这是「钩子配好却没反应」的头号真因：

- 新客户端 attach → `client-attached` ✓
- 在 tmux **内部**用 `switch-client` / `C-b s` 切到目标 session → **不触发**，走的是 `client-session-changed`

## `display-time` 决定消息可见时长

钩子确实执行了、消息也发了，但看不到 —— 因为显示时长太短。oh-my-tmux 第 52 行设 `set -g display-time 1000`，**只有 1 秒**，attach 瞬间极易错过。

```sh
tmux show -g display-time     # 先确认
set -g display-time 5000      # 调长，或只对目标 session 局部设置
```

## `run-shell` 会阻塞 tmux 命令队列

man page 明写 *"run-shell and display-panes stop execution of subsequent commands on the queue until something happens"*。

```sh
# ❌ 后面的 set 要等 shell 跑完
tmux run-shell "sleep 2" \; set -g @x 1

# ✅ run-shell 独立成一次调用
tmux set -g @x 1
tmux run-shell "sleep 2"
```

批量写 option 时只用瞬时命令（`set` / `setw` / `show` / `list-panes`）串联。

## 排查方法：先证明钩子在、再证明它跑过

不要一上来怀疑配置冲突。两步：

```sh
tmux show-hooks            # 钩子在不在？
tmux show-messages         # 触发过没有？
```

两步都通过，才去查 `display-time` 与触发条件。

### 无需真实终端即可验证

`tmux -C attach` 走 control mode，会创建一个真实 client 但不需要 tty 交互，钩子照常触发：

```bash
tmux new-session -d -s hooktest
tmux set-hook -t hooktest client-attached 'display-message "HOOK-FIRED-OK"'
sleep 0.3
( sleep 6 | tmux -C attach -t hooktest >/dev/null 2>&1 & )
sleep 2
tmux show-messages -t hooktest      # 应看到 HOOK-FIRED-OK
tmux kill-session -t hooktest
```

## 反模式

- ❌ 用不带 key 的 `set-hook` 写插件 —— 静默毁掉宿主与其他插件
- ❌ 插件里用 `-a` 却不做去重 —— 每次 `prefix r` 多一条
- ❌ 在 tmux 内 `switch-client` 后等 `client-attached` 触发
- ❌ 把 `run-shell` 夹在 `\;` 串联链里

## Related

- [[concepts/config-load-order-and-override]] — 本页是它的反例：hooks 不是"后写覆盖"，而是"无 key 即清空"
- [[misc/web-zhangjoto-github-io-tmuxzhuo-mian-tong-zhi-ji]] — 8 个 hook 事件类型的基础介绍
- [[skills/tpm-plugin-loading]] — 插件如何被加载（决定了重载幂等的重要性）
- [[concepts/tmux-statusline-rendering]] — 状态栏侧的另一组时序陷阱
- [[skills/tmux-display-menu-command-semantics]] — 同一台命令解析器的另一面：`display-menu` 条目与 `switch-client -t` 的参数语义

## Sources

- [[_raw/_archived/2026-10-21-tmux-hook-named-array-keys|tmux-hook-named-array-keys]]（tmux-whistle session）
- [[_raw/_archived/2026-10-21-tmux-client-attached-hooks|tmux-client-attached-hooks]]（tmux-config session）