---
title: "tmux user option 的五个静默陷阱"
category: skills
tags:
  - topic/tmux
  - tmux-options
  - shell-tooling
  - debugging
summary: "user option 跨作用域同名会被影子遮蔽、show 不带 -v 读回整行、${v##*?} 返回空、$TMUX_SOCKET 跨 server 继承、display -pF 不解析样式。"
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

做 tmux 插件时把状态存在 user option（`@name`）里，踩到的五个坑。
全部是"代码看着完全正常、跑起来静默错"那一类。环境：tmux 3.8，macOS。

## 同名 option 跨作用域会影子遮蔽

**Behavior:** 在 pane 上 `set -p @whistle done`，同时在 window 上 `setw @whistle done` 做聚合值。
清掉 pane 的 `@whistle` 后，`show -p @whistle` 返回空，但 `list-panes -F '#{@whistle}'` 仍然返回 `done`。

**Root cause:** tmux 的 option 查找是**沿作用域链回退**的（pane → window → session → global）。
pane 上的值删掉后，同一个名字在 window 上还有值，于是查询回退到它。
结果是"这个 pane 明明清干净了，看起来还是 done"。

**Workaround / Pattern:** **不同作用域用不同的名字。**

```sh
tmux set -p -t %0 @whistle done          # 真源
tmux setw -t @0 @whistle_win done        # 派生聚合值
```

**Confirmed by:** 集成测试「pane 关掉后 window 态会降级」原本一直红，改名后立刻绿。

## `show` 不带 `-v` 会把 `名称 "值"` 整行读回来

**Behavior:** `tmux show -gw window-status-format` 返回的是 `window-status-format "..."`，
不是纯值；加了 `-v` 才是 `...`。

**Root cause:** `-v` 是 "only print the value"。忘了它，字符串处理就会作用在带前缀的整行上 ——
最坏的后果不是报错，而是**把整行又写回 option**，直接毁掉用户的状态栏，且当下看不出异常。

**Workaround / Pattern:** 脚本里读 option 一律 `-v`。加 `-q` 让未设置的 option 静默返回空。

```sh
_val=$(tmux show -gqv @my_opt)
```

**Confirmed by:** 集成测试断言哨兵出现次数时读到 `window-status-format "..."`，才发现。

## `${v##*?}` 取末位字符返回空字符串

**Behavior:**

```sh
v="abc▌"
echo "${v%?}"    # abc   —— 正确删掉末位
echo "${v##*?}"  # 空    —— 期望是 ▌
```

**Root cause:** `##` 删除的是**最长匹配前缀**，而 `*?` 能匹配整个字符串，
于是整个字符串都被当作"前缀"删光了。取末位应该用 `#`（最短匹配）—— 但 `#*?` 只匹配 2 个字符。

**Workaround / Pattern:** 不要用参数展开取末位，用 `wc -m` + `cut -c`：

```sh
n=$(printf '%s' "$v" | wc -m)
tail=$(printf '%s' "$v" | cut -c "$n")
head=${v%?}
```

C locale 下 `wc -m == wc -c`、`cut -c` 按字节切，与 `${v%?}` 按字节删保持自洽。

**Confirmed by:** 单元/集成测试；在 UTF-8 locale 与 C locale 下都验证过。

## `$TMUX_SOCKET` 会被子进程跨 server 继承

**Behavior:** 新起一个隔离 tmux server（`tmux -L mytest -f config`），里面的脚本
拿到的 `$TMUX_SOCKET` 仍然指向**用户正在用的那个** server。

**Root cause:** `TMUX_SOCKET` 不是 tmux 自己设的，是 oh-my-tmux 写进 tmux **全局环境变量**的
（`set-environment -g TMUX_SOCKET ...`）。子进程继承的是启动它的那个 shell 的环境，
新 server 又只在变量为空时才覆盖，于是拿到的是外层那份陈旧值。

**Workaround / Pattern:** 优先用 `$TMUX`——它由 tmux 在每个 pane 的进程环境里按 server 写好，
格式是 `<socket-path>,<pid>,<session-index>`：

```sh
tmux -S "${TMUX%%,*}" "$@"
```

**Confirmed by:** 在隔离 server 里误写到了真实 server 上，才发现。

## `display -pF` 不解析 `#[...]` 样式

**Behavior:** `tmux display -pF '#{W:#{E:window-status-format}}'` 会把
`#[fg=#00af00]` 原样当文本输出，而不是转成 SGR 序列。

**Root cause:** 样式指令只有**状态栏渲染器**才处理；`display -p` 走的是 format 展开，
样式序列是展开结果的一部分，不做二次解释。

**Workaround / Pattern:** 在测试里断言渲染结果前先剥掉样式：

```sh
... | sed -e "s/$(printf '\033')\[[0-9;]*m//g" -e 's/#\[[^]]*\]//g'
```

**Confirmed by:** 断言 `w1✔` 一直匹配不上，`xxd` 出来发现中间夹着 `#[fg=...]`。

## 补充：畸形 format 会静默渲染成空

条件式 `#{?a,b,c}` 嵌套时少写一个 `}`，tmux **不报错**，直接渲染成空字符串。
三层嵌套就要三个 `}`。这类错误只能靠"大括号配平"的断言兜住。
