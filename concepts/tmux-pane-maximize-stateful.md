---
title: "Tmux pane maximize 跨 window 保留状态的设计"
category: concepts
tags:
  - tmux
  - pane
  - window-management
  - state
  - gpakosz
sources:
  - https://github.com/gpakosz/.tmux
  - _raw/_archived/github-gpakosz-tmux.txt (gitingest export, gpakosz/.tmux master, 2026-08-03)
created: 2026-08-03T16:05:00Z
updated: 2026-12-23T10:00:35Z
summary: gpakosz `<prefix> +` 比内置 `resize-pane -Z` 强:把 pane 升格到新 window 仍可继续 split;跨 window 切换后,被 maximize 的 pane 在新 window 里仍处 maximized 状态 —— 用 `maximized` window 名字 + `remain-on-exit` + `swap-pane` 还原实现。
tier: peripheral
lifecycle: reviewed
lifecycle_reason: "2026-12-23 对照 gpakosz/.tmux master 的 README 与 .tmux.conf 原文逐行核实；修正状态标记机制（是 pane_start_command 不是 window 名）、list-panes -s 语义、.tmux.conf 行号等硬错误，删掉无源反模式并移入源未覆盖小节"
lifecycle_changed: "2026-12-23"
base_confidence: 0.85
provenance:
  extracted: 0.88
  inferred: 0.09
  ambiguous: 0.03
relationships:
  - target: "[[entities/gpakosz-tmux]]"
    type: derived_from
  - target: "[[skills/tmux]]"
    type: related_to
  - target: "[[skills/tmux-join-pane-swap-pane]]"
    type: related_to
---

# Tmux pane maximize 跨 window 保留状态

> gpakosz 的 `<prefix> +` 设计:把当前 pane maximize 到一个**新 window**,原 pane 实际被 `swap-pane` 换过去;再次按 `<prefix> +` 在源 window 或 maximized window 触发都能还原。

## 仓库元数据（GitHub API，2026-12-23 读取）

| 字段 | 值 |
|---|---|
| 默认分支 | `master` |
| stars / forks | 25,502 / 3,579（2026-12-23） |
| pushed_at | 2026-10-21T15:47:21Z |
| created_at | 2012-08-23T13:26:29Z |
| license | MIT |
| language | Shell |

## 与内置 `resize-pane -Z` 的差异

README（`master`，2026-12-23 raw 拉取）第 184-189 行原文:

> "The 'Maximize any pane to a new window with `<prefix> +`' feature is different from the builtin `resize-pane -Z` command, as it allows you to further split a maximized pane. It's also more flexible by allowing you to maximize a pane to a new window, then change window, then go back and the pane is still in maximized state in its own window. You can then minimize a pane by using `<prefix> +` either from the source window or the maximized window."

| 行为 | `resize-pane -Z`(内置) | gpakosz `<prefix> +` |
|---|---|---|
| 占用模式 | 当前 window 内"伪"放大 | **新开 window** 把 pane 整个移过去 |
| 放大后能否再 split | ❌ README 明说不行（这正是差异点） | ✅ 新 window 可继续 split |
| 切到其它 window 再回来 | —（README 未讨论） | ✅ **仍处于放大态**(在新 window 那边) |
| 触发按键后窗口切换 | —（README 未讨论） | 是(`new-window`) |
| 还原 | 同一 `<prefix> z` | 同一 `<prefix> +`(在源或目标 window 都生效) |

README 第 179 行给出该功能的出处链接：`[maximize-pane]: http://pempek.net/articles/2013/04/14/maximizing-tmux-pane-new-window/`。

`<prefix> z` 对应 `resize-pane -Z` 这点可由 `.tmux.conf` 第 1072 行的 stock-binding 修补逻辑反证：它把 `list-keys` 输出里的 `'#{?window_zoomed_flag,Unzoom,Zoom}' 'z' {resize-pane -Z}` 修正回同一写法，说明 tmux 自带绑定就是 `<prefix> z` → `resize-pane -Z`。

## 绑定与调用链

`.tmux.conf` 第 92-93 行:

```tmux
# maximize current pane
bind + run "cut -c3- '#{TMUX_CONF}' | sh -s _maximize_pane '#{session_name}' '#D'"
```

- `#{TMUX_CONF}` 由配置自身在第 157-158 行用 `set-environment -g TMUX_CONF` 写入（依次探测 `$HOME/.tmux.conf`、`$XDG_CONFIG_HOME/tmux/tmux.conf`、`$HOME/.config/tmux/tmux.conf`）
- `#D` 是 tmux format 的 pane 唯一 id
- `cut -c3-` 是关键：`.tmux.conf` 第 1 行是 `# : << 'EOF'`，第 167 行是 `# EOF`——整份文件同时是**合法 tmux 配置**与**合法 POSIX shell 脚本**。`cut -c3-` 去掉每行前 2 个字符（`# `），把第 167 行之后的 shell 库（全是 `# _foo() {` 形式）"反注释"成可执行代码，而第 2-166 行的 tmux 配置被 `: << 'EOF'` 这个 heredoc 吞掉

## 实现（`.tmux.conf` 第 503-531 行，`_maximize_pane()`）

```sh
_maximize_pane() {
  current_session=${1:-$(tmux display -p '#{session_name}')}
  current_pane=${2:-$(tmux display -p '#{pane_id}')}

  dead_panes=$(tmux list-panes -s -t "$current_session" -F '#{pane_dead} #{pane_id} #{pane_start_command}' | grep -E -o '^1 %.+maximized.+$' || true)
  restore=$(printf "%s" "$dead_panes" | sed -n -E -e "s/^1 $current_pane .+maximized.+'(%[0-9]+)'\"?$/tmux swap-pane -s \1 -t $current_pane \; kill-pane -t $current_pane/p"\
                                           -e "s/^1 (%[0-9]+) .+maximized.+'$current_pane'\"?$/tmux swap-pane -s \1 -t $current_pane \; kill-pane -t \1/p")

  if [ -z "$restore" ]; then
    [ "$(tmux list-panes -t "$current_session:" | wc -l)" -eq 1 ] && tmux display "Can't maximize with only one pane" && return
    info=$(tmux new-window -t "$current_session:" -F "#{session_name}:#{window_index}.#{pane_id}" -P "maximized... 2>/dev/null & \"$TMUX_PROGRAM\" ${TMUX_SOCKET:+-S \"$TMUX_SOCKET\"} setw -t \"$current_session:\" remain-on-exit on; printf \"\\033[\$(tput lines);0fPane has been maximized, press <prefix>+ to restore\n\" '$current_pane'")
    session_window=${info%.*}
    new_pane=${info#*.}

    retry=20
    while [ "$("$TMUX_PROGRAM" ${TMUX_SOCKET:+-S "$TMUX_SOCKET"} list-panes -t "$session_window" -F '#{session_name}:#{window_index}.#{pane_id} #{pane_dead}' 2>/dev/null)" != "$info 1" ] && [ "$retry" -ne 0 ]; do
      sleep 0.1
      retry=$((retry - 1))
    done
    if [ "$retry" -eq 0 ]; then
      tmux kill-window -t "$session_window" \; display 'Unable to maximize pane'
      return
    fi

    tmux setw -t "$session_window" remain-on-exit off \; swap-pane -s "$current_pane" -t "$new_pane"
  else
    $restore || tmux kill-pane
  fi
}
```

### 核心五招

1. **状态标记是「死 pane 的 `pane_start_command`」，不是 window 名**。探针是 `list-panes -s -t "$current_session" -F '#{pane_dead} #{pane_id} #{pane_start_command}'` 再 `grep -E -o '^1 %.+maximized.+$'`——只留 `pane_dead == 1` 且 start command 含 `maximized` 的行。`list-panes -s` 的 `-s` 是「session 范围」的意思（列出该 session 下所有 pane），**不是**「无 window 的 pane」。
2. **`restore` 由 sed 从 `dead_panes` 生成**，两条候选：
   - 死 pane id 就是 `$current_pane`（你正站在 maximized 占位 pane 上）→ `tmux swap-pane -s \1 -t $current_pane \; kill-pane -t $current_pane`
   - 死 pane 是别的 id，且其 start command 里记着 `$current_pane`（你站在源 window 上）→ `tmux swap-pane -s \1 -t $current_pane \; kill-pane -t \1`
   - 两条都不匹配 → `restore` 为空 → 走 maximize 分支
3. **占位 pane 立刻死掉但留在原地**：`new-window -P "maximized... 2>/dev/null & ... setw -t \"$current_session:\" remain-on-exit on; printf ... '$current_pane'"`——启动命令以 `maximized...` 开头（后台秒退），把 `$current_pane` 作为参数传给 `printf`，于是 `pane_start_command` 同时记下了 `maximized` 字样与被 maximize 的 pane id；`remain-on-exit on` 设在 **session 范围**（`setw -t "$current_session:"`），让这个已死的占位 pane 不消失。
4. **轮询等占位 pane 死透**：最多 `retry=20` 次 × `sleep 0.1`（约 2 秒），条件是 `list-panes -t "$session_window" -F '#{session_name}:#{window_index}.#{pane_id} #{pane_dead}'` 恰好等于 `"$info 1"`。超时则 `tmux kill-window -t "$session_window" \; display 'Unable to maximize pane'` 并 `return`。
5. **先关 `remain-on-exit` 再 swap**：`tmux setw -t "$session_window" remain-on-exit off \; swap-pane -s "$current_pane" -t "$new_pane"`。还原分支是 `$restore || tmux kill-pane`。

另有前置守卫：`[ "$(tmux list-panes -t "$current_session:" | wc -l)" -eq 1 ] && tmux display "Can't maximize with only one pane" && return`——当前 window 只有一个 pane 时直接拒绝。

## 状态机

```
         +-- <prefix> + (restore 为空) --> new-window 起一个 'maximized...' 占位 pane
         |                                  |
源 pane ──┤                                  | 轮询到 pane_dead == 1
         |                                  ↓
         |                    setw remain-on-exit off ; swap-pane -s 源 -t 占位
         |                                  |
         +-- <prefix> + (restore 非空) --> swap-pane 反向 + kill-pane --> 还原
                                            ↑
                                            +-- 触发位置可以是源 window 或 maximized window
```

## 失败的反模式（从实现反推）

- ❌ 用 `resize-pane -Z` 然后想再 split —— README 明说这是它做不到的事。
- ❌ 不轮询占位 pane 死亡直接 swap —— 实现里专门用 `retry=20` + `sleep 0.1` + 超时 `kill-window` 来防这个 race。
- ❌ 状态标记用 `set-option` 或外部文件 —— 实现不需要，`pane_dead` + `pane_start_command` 里的 `maximized` 字样已经可枚举。
- ❌ 忘了在 swap 前把 `remain-on-exit` 关回去 —— 实现里 `setw ... remain-on-exit off` 与 `swap-pane` 是同一条命令串。

## 源未覆盖（勿当结论用）

以下断言在 2026-12-23 抓取的 `gpakosz/.tmux` `master` 分支 README / `.tmux.conf` 与 2026-08-03 的 gitingest 导出中**找不到依据**：

- 「状态标记是 `maximized` **window 名**」——实现里被 grep 的是 `pane_start_command`，window 名从不参与判断。
- 「`list-panes -s` 列出『无 window 的 pane』，被 maximize 的原 pane 没有所属 window 会出现在 `-s` 列表里」——`-s` 是 session 范围；实现判断的是 `pane_dead == 1` + start command 含 `maximized`。
- 「README 第 201-206 行」——那是 2026-08-03 gitingest 导出的行号；`master` raw README 里对应第 184-189 行。
- 「实现思路 `.tmux.conf` line 492-518」——实际 `_maximize_pane()` 在第 503-531 行，绑定在第 92-93 行。
- 「原位置的 window 自动获得焦点，看起来像『展开』」——`swap-pane` 不改变焦点；焦点变化来自前面的 `new-window`。
- 「❌ 用 `link-window` 或 `join-pane` 链接 window —— 失去单 pane 独立性，源/目标 pane 状态相互污染」——仓库里没有相关讨论。
- 「`resize-pane -Z` 切到其它 window 再回来仍处于放大态」——README 只描述了 gpakosz 一侧的行为，没有对 `resize-pane -Z` 的跨 window 行为下结论。

## 与 vault 已有页的关系

- 实现:[[entities/gpakosz-tmux]]
- 通用 tmux 速查:[[skills/tmux]]
- swap-pane / join-pane 完整用法:[[skills/tmux-join-pane-swap-pane]]
