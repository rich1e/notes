---
title: "tmux hooks：数组覆盖、display-time 与 client-attached 触发条件"
category: skills
tags:
  - topic/tmux
  - tmux-hooks
  - tmux-conf
  - shell-tooling
summary: "set-hook 不带 key 会清空数组覆盖旧钩子；client-attached 只在新客户端 attach 时触发；display-time 决定消息可见时长。"
tier: supporting
related: []
extends: null
contradicts: null
superseded_by: null
capture_source: claude-session
project: "tmux-config"
base_confidence: 0.85
lifecycle: draft
lifecycle_changed: 2026-10-21
provenance:
  extracted: 0.85
  inferred: 0.15
sources:
  - "tmux-config session (2026-10-21)"
---

排查「`set-hook client-attached` 配了却没反应」时确认的四个 tmux 行为。环境：tmux 3.8，macOS，配置为 oh-my-tmux。

## set-hook 不带 key 会覆盖整个数组

**Behavior:** 重复执行 `tmux set-hook client-attached '<cmd>'` 看似"追加"，实际每次都把该 hook 的数组清空、只留新的一项。

**Explanation:** hooks 是 array option，行为同 `set-option`。不带 array key 的 `set` 等于 `clear + set[0]`。这意味着会静默顶掉别人注册在同一 hook 上的钩子——gpakosz/.tmux 靠 `set-hook -g client-attached 'source-file ~/.tmux/plugins/tmux-sensible.conf'` 加载插件，一旦被覆盖，整套插件不再加载且不报错。

**Workaround / Pattern:** 写钩子一律加 `-a` 追加，多个钩子可共存：

```bash
set-hook -a client-attached 'display-message "welcome"'
set-hook -u client-attached          # 清除
show-hooks                            # 或 show-options -H 查看
```

**Confirmed by:** `show-hooks -g` 输出显示只有 `client-attached[0]` 一项；man tmux "Hooks are stored as array options ... Setting a hook without specifying an array key clears the hook and sets the first member of the array."

## session 级 client-attached 钩子确实会触发

**Behavior:** 不确定 `set-hook -t <session> client-attached ...`（非 `-g`）是否会生效。

**Explanation:** 会。hooks 与 options 一样分 global / session / window / pane 作用域，`client-attached` 挂在 session 上时，对 attach 到该 session 的客户端正常触发。

**Workaround / Pattern:** 无需改写成全局。

**Confirmed by:** 实测——建临时 session，set session 级钩子后 attach，`show-messages` 中出现 `attach-session` 与随后的 `display-message HOOK-FIRED-OK`。

## 无需真实终端即可验证钩子

**Behavior:** 想验证钩子是否触发，不想手动 detach/attach 干扰当前终端。

**Explanation:** `tmux -C attach` 走 control mode，会创建一个真实 client 但不需要 tty 交互，钩子照常触发；`show-messages` 能取到历史消息，不必靠肉眼。

**Workaround / Pattern:**

```bash
tmux new-session -d -s hooktest
tmux set-hook -t hooktest client-attached 'display-message "HOOK-FIRED-OK"'
sleep 0.3
( sleep 6 | tmux -C attach -t hooktest >/dev/null 2>&1 & )
sleep 2
tmux show-messages -t hooktest      # 应看到 HOOK-FIRED-OK
tmux kill-session -t hooktest
```

**Confirmed by:** 上述脚本实测输出 `14:37: command: display-message HOOK-FIRED-OK`。

## 消息"没反应"的两个常见真因

**Behavior:** 钩子配好、也确实触发了，但用户看不到任何提示。

**Explanation:** 两个原因叠加——(1) `display-message` 显示时长由 `display-time` 决定（毫秒），oh-my-tmux 第 52 行设的是 `set -g display-time 1000`，即只有 1 秒，attach 瞬间极易错过；(2) `client-attached` 只在**新客户端 attach** 时触发，在 tmux 内部 `switch-client` / `C-b s` 切到目标 session 不会触发，那条路径走的是 `client-session-changed`。

**Workaround / Pattern:**

```bash
tmux show -g display-time     # 先确认可见时长
set -g display-time 5000      # 调长；或只对目标 session 局部设置
```

**Confirmed by:** `tmux show -g display-time` 返回 `1000`；`show-hooks` 中钩子存在，message log 中钩子已执行——排除"被配置吞掉"。

**Notes:**

- 排查这类问题先跑 `show-hooks`（确认钩子在）和 `show-messages`（确认触发过），再怀疑配置冲突。
- 本机 `~/.config/tmux/tmux.conf` 是软链到 oh-my-tmux 的 `.tmux.conf`，`plugins/` 下只剩 tpm、tmux-resurrect、tmux-copycat、tmux-continuum、tmux-cpu 这几个 gpakosz 残留目录；oh-my-tmux 配置里没有 `set-hook`，所以不存在 gpakosz 那种"插件被覆盖"的风险。^[inferred]
