---
title: "tmux hook 用命名 array key 才能与别人共存"
category: skills
tags:
  - topic/tmux
  - tmux-hooks
  - plugin-development
summary: "set-hook 不带 array key 会清空整个 hook 数组；用 [name] 命名 key 可共存、幂等、且能单独摘除。"
tier: supporting
related: []
extends: null
contradicts: null
superseded_by: null
capture_source: claude-session
project: "tmux-whistle"
base_confidence: 0.9
lifecycle: draft
lifecycle_changed: 2026-10-21
provenance:
  extracted: 0.9
  inferred: 0.1
sources:
  - "tmux-whistle session (2026-10-21)"
---

## 不带 array key 的 set-hook 会清空整个数组

**Behavior:** `tmux set-hook -g after-select-window '<cmd>'` 看似"设置我的钩子"，
实际会把该 hook 的数组**整个清空**、只留这一项。别人（或别的插件）注册在同一
hook 上的条目全部消失，且**不报错**。

**Explanation:** hooks 是 array option，`set` 的语义同 `set-option`：
不带 key 等于 `clear + set[0]`。man page 原文：

> Hooks are stored as array options, members of the array are executed in order when
> the hook is triggered. … Setting a hook without specifying an array key clears the
> hook and sets the first member of the array.

**Workaround / Pattern:** 用**命名 key**，而不是 `-a` 追加：

```sh
# ❌ 会顶掉别人的
set-hook -g after-select-window 'run-shell "my-cmd"'

# ❌ -a 不会顶掉别人，但重复 source 时会把自己越加越多
set-hook -ag after-select-window 'run-shell "my-cmd"'

# ✅ 命名 key：共存 + 幂等 + 可单独摘除
set-hook -g  'after-select-window[myplugin]' 'run-shell "my-cmd"'
set-hook -gu 'after-select-window[myplugin]'
```

**Confirmed by:** 探针实验 —— 先放一个第三方钩子，再用命名 key 加自己的；
`show -g after-select-window` 显示两项 `[0]` 与 `[myplugin]`；
重复设置同一 key 不增加项数；`-u 'name[key]'` 只删自己那一项。

## 注意 `-a` 与命名 key 的取舍

- 一个插件在同一 hook 上只需要**一个**条目时，命名 key 是正解（幂等）。
- 需要在同一 hook 上挂**多个**条目时，用 `-a`，但要自己负责去重
  （例如先 `-u` 掉自己的所有条目再加）。
- 插件重载（`prefix r`）会重新执行配置，用 `-a` 的实现必须做到幂等，
  否则每重载一次就多一个重复钩子。

## 附：`run-shell` 会阻塞 tmux 命令队列

**Behavior:** 用 `\;` 串起多条 tmux 命令时，`run-shell` 后面的命令要等 shell 跑完才执行。

**Explanation:** man page 明写 *"run-shell and display-panes stop execution of subsequent
commands on the queue until something happens"*。

**Workaround / Pattern:** 批量写 option 时只用瞬时命令（`set` / `setw` / `show` /
`list-panes`）串联；任何 `run-shell` 独立成一次调用。

**Confirmed by:** man page + 实现里把 4 次 `set` 合并成一次 `\;` 调用后逐一验证。
