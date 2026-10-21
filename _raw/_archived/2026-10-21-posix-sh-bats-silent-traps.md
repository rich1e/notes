---
title: "POSIX sh 与 Bats 的静默陷阱：函数无局部变量、非 ASCII 紧邻变量、裸关键字"
category: skills
tags:
  - topic/shell
  - posix-sh
  - bats
  - testing
summary: "POSIX sh 函数没有局部变量会静默覆盖调用方；$var 紧跟中文必须写 ${var}；bats 文件里 done/wait 作裸词会被当成 shell 关键字。"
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

写 POSIX sh 库并用 Bats 测试时，三个只在运行时才暴露的坑。

## POSIX sh 没有局部变量，被调函数会静默覆盖调用方

**Behavior:** 一个读 session 名的循环，输出里的 session 名变成了状态名 `done`。
函数本身完全正确。

**Root cause:** POSIX sh 的函数**没有作用域**，所有变量都是全局的。
调用链是：

```sh
whistle_list_lines() {
  ... | while read -r _s _wn _pid _state ...; do
    whistle_is_notified "$_state" || continue   # ← 这个函数内部用 _s 做循环变量
    printf '%s|...' "$_s" ...                   # ← 此时 _s 已经被覆盖
  done
}

whistle_is_notified() {
  for _s in $WHISTLE_NOTIFIED_STATES; do        # ← 覆盖了调用方的 _s
    [ "$_s" = "${1:-}" ] && return 0
  done
  ...
}
```

`return 0` 提前返回时连 `unset _s` 都不会执行，`_s` 就停在匹配到的那个状态值上。

**Workaround / Pattern:** 给每个函数的临时变量加**命名空间前缀**，而不是到处用 `_s` / `_x`：

```sh
whistle_is_notified() {
  for _ws in $WHISTLE_NOTIFIED_STATES; do ... done    # _ws = whistle-state
}
whistle_list_lines() {
  ... | while IFS='|' read -r _ls _lwn _lpid _lst ...  # _l* = list
}
```

**Confirmed by:** 集成测试「list_lines 只列出待处理项」一直失败，打印中间值才看出 `_s` 被改写。

**Notes:** bash 的 `local` 能缓解，但它不是 POSIX，且 dash 之外的可移植性仍要自己保证。
本项目用 `shell=sh` 的 ShellCheck 配置，显式接受 `local`（SC3043 已 disable），
但**跨函数调用时仍建议用前缀命名**，因为 `local` 只保护当前函数，不阻止你把变量名
传给另一个函数再被它覆盖。

## `$var` 紧跟中文/全角字符必须写成 `${var}`

**Behavior:** `set -u` 下报 `_file�: unbound variable`，变量名后面多了一个乱码字节。

**Root cause:** 变量名后直接跟非 ASCII 字符时，某些 shell（bash）会把该字符的
第一个字节当成标识符的一部分。全角括号 `（` 尤其容易中招：

```sh
say "已更新 $_file（备份在 ..."   # ❌ 变量名被解析成 _file<0xef>
say "已更新 ${_file}（备份在 ..." # ✅
```

**Workaround / Pattern:** 变量紧邻非 ASCII 时一律加花括号。可以扫一遍仓库确认没有遗漏：

```python
re.compile(r'\$([A-Za-z_][A-Za-z0-9_]*)([^\x00-\x7F])')
```

**Confirmed by:** `install.sh` 实际运行时报 unbound variable；加上 `${...}` 后正常。

## Bats 文件里 `done` / `wait` 作裸词会被当成 shell 关键字

**Behavior:** ShellCheck 报 SC1010 `Use semicolon or linefeed before 'done'`，
即使在 `.bats` 文件里 `done` 只是一个普通参数。

**Root cause:** `done` 与 `wait` 是 shell 关键字 / 内建命令。写成
`whistle_state_set done 'msg'` 在语法上模棱两可，ShellCheck 会按关键字理解。

**Workaround / Pattern:** 参数位置上的状态名一律加引号：

```bash
"$CLI" "done" '重构完成'
assert_eq "$(whistle_rank "done")" 2
for c in "done" "wait" "error"; do ... done
```

**Confirmed by:** `make lint` 在十几处反复报同一类错误，统一加引号后清零。

## 附：Bats 的两个工程细节

**每个测试用独立 socket，且 teardown 要删 socket 文件。**
`tmux -L whistle-test-$$ kill-server` 不一定 unlink socket 文件；
反复跑测试会在 `/private/tmp/tmux-<uid>/` 攒出几百个残留。
加 `trap 'wt_stop' EXIT INT TERM` 兜底，并在 `wt_stop` 里显式 `rm -f`。

**测试 server 要用 `-f /dev/null` 起。**
否则会读到用户真实配置，加载主题与插件，既慢又可能改到真实环境。

```bash
tmux -L "$WHISTLE_TEST_SOCK" -f /dev/null new-session -d -s main
```

**Confirmed by:** 一次清理扫出 272 个残留 socket 文件；加上 trap + 显式删除后不再增长。
