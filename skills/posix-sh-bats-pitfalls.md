---
title: "POSIX sh 与 Bats 的静默陷阱 — 无局部变量、非 ASCII 紧邻、裸关键字"
category: skills
tags:
  - shell
  - cli
  - debugging
sources:
  - "_raw/_archived/2026-10-21-posix-sh-bats-silent-traps.md"
created: 2026-10-21T00:00:00Z
updated: 2026-10-21T00:00:00Z
summary: "POSIX sh 函数没有作用域,被调函数会静默覆盖调用方变量(需命名空间前缀);$var 紧邻中文必须写 ${var};Bats 里 done/wait 作裸词被当关键字;测试 socket 需显式清理。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-21"
base_confidence: 0.85
provenance:
  extracted: 0.82
  inferred: 0.15
  ambiguous: 0.03
relationships:
  - target: "[[concepts/tmux-user-option-pitfalls]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/2026-10-21-posix-sh-bats-silent-traps|2026-10-21-posix-sh-bats-silent-traps]]"
---

# POSIX sh 与 Bats 的静默陷阱

> 写 POSIX sh 库并用 Bats 测试时，四个只在运行时才暴露的坑。

## 1 · POSIX sh 没有局部变量，被调函数会静默覆盖调用方

**症状**：一个读 session 名的循环，输出里的 session 名变成了状态名 `done`。函数本身完全正确。

**根因**：POSIX sh 的函数**没有作用域**，所有变量都是全局的。

```sh
whistle_list_lines() {
  ... | while read -r _s _wn _pid _state ...; do
    whistle_is_notified "$_state" || continue   # ← 这个函数内部用 _s 做循环变量
    printf '%s|...' "$_s" ...                   # ← 此时 _s 已被覆盖
  done
}

whistle_is_notified() {
  for _s in $WHISTLE_NOTIFIED_STATES; do        # ← 覆盖了调用方的 _s
    [ "$_s" = "${1:-}" ] && return 0
  done
}
```

`return 0` 提前返回时连 `unset _s` 都不执行，`_s` 就停在匹配到的那个状态值上。

**做法**：给每个函数的临时变量加**命名空间前缀**，而不是到处用 `_s` / `_x`：

```sh
whistle_is_notified() {
  for _ws in $WHISTLE_NOTIFIED_STATES; do ... done    # _ws = whistle-state
}
whistle_list_lines() {
  ... | while IFS='|' read -r _ls _lwn _lpid _lst ...  # _l* = list
}
```

**关于 `local`**：bash 的 `local` 能缓解，但它不是 POSIX，且 dash 之外的可移植性仍要自己保证。更重要的是 —— **`local` 只保护当前函数，不阻止你把变量名传给另一个函数再被它覆盖**。跨函数调用时仍建议用前缀命名。

## 2 · `$var` 紧跟中文/全角字符必须写成 `${var}`

**症状**：`set -u` 下报 `_file<乱码>: unbound variable`，变量名后面多了一个字节。

**根因**：变量名后直接跟非 ASCII 字符时，某些 shell 会把该字符的**第一个字节**当成标识符的一部分。全角括号 `（` 尤其容易中招：

```sh
say "已更新 $_file（备份在 ..."   # ❌ 变量名被解析成 _file<0xef>
say "已更新 ${_file}（备份在 ..." # ✅
```

**做法**：变量紧邻非 ASCII 时一律加花括号。可以扫一遍仓库确认没有遗漏：

```python
re.compile(r'\$([A-Za-z_][A-Za-z0-9_]*)([^\x00-\x7F])')
```

## 3 · Bats 文件里 `done` / `wait` 作裸词会被当成 shell 关键字

**症状**：ShellCheck 报 SC1010 `Use semicolon or linefeed before 'done'`，即使在 `.bats` 里 `done` 只是一个普通参数。

**根因**：`done` 与 `wait` 是 shell 关键字 / 内建命令。写成 `whistle_state_set done 'msg'` 在语法上模棱两可，ShellCheck 按关键字理解。

**做法**：参数位置上的状态名一律加引号。

```bash
"$CLI" "done" '重构完成'
assert_eq "$(whistle_rank "done")" 2
for c in "done" "wait" "error"; do ... done
```

## 4 · Bats 的三个工程细节

**每个测试用独立 socket，且 teardown 要删 socket 文件。**

`tmux -L whistle-test-$$ kill-server` 不一定 unlink socket 文件；反复跑测试会在 `/private/tmp/tmux-<uid>/` 攒出残留（一次清理扫出 **272 个**）。在 `wt_stop` 里显式 `rm -f`，由 `teardown()` 调用（bats 在失败与中断时都会调）。

**⚠️ 千万不要在测试 helper 里装 `trap ... EXIT`。**

这是本节最重要的一条，因为它**会吞掉测试失败**。bats 靠自己的 EXIT trap 汇报每个测试的结果；helper 在 `setup()` 里装一个 `trap 'cleanup' EXIT` 会把 bats 的覆盖掉，于是失败的测试不是报 `not ok`，而是**彻底消失**，只留下一句容易忽略的：

```
# bats warning: Executed 16 instead of expected 17 tests
```

实测代价：三个真实失败被藏了整整一轮，其中一个还是"畸形 format 静默渲染成空"的 bug —— 表现只是"某个测试数不出来"，很容易被当成 bats 的怪癖而放过。

**排查口诀**：看到 `Executed N instead of expected M`，先怀疑自己的 trap，再怀疑框架。

**测试 server 要用 `-f /dev/null` 起。**

否则会读到用户真实配置，加载主题与插件 —— 既慢又可能改到真实环境。

```bash
tmux -L "$WHISTLE_TEST_SOCK" -f /dev/null new-session -d -s main
```

## 共同点

四条都属于「**代码看着对、跑起来错**」。第 1、2 条尤其是：静态阅读完全发现不了，只有运行时才暴露。

可操作的防御顺序 ^[inferred]：

1. **ShellCheck**（能抓第 2、3 条的部分情况）
2. **`set -u`**（能抓第 2 条的 unbound variable）
3. **集成测试断言最终输出**（唯一能抓第 1 条的）

## Related

- [[skills/shell-tooling-shellcheck-shfmt-bats]] — 同一项目的工具链侧：shfmt 方言分流、`.bats` 不能格式化、`.shellcheckrc` 语法
- [[skills/shell-cli-symlink-lib-resolution]] — 同一项目的打包侧：symlink 安装后 `$0` 定位 lib/ 失败
- [[concepts/tmux-user-option-pitfalls]] — 同一项目的 tmux 侧静默陷阱
- [[concepts/tmux-hook-semantics]] — 同类静默失败
- [[skills/tpm-plugin-loading]] — 同项目的插件加载机制
- [[skills/tmux]] — tmux 速查

## Sources

- [[_raw/_archived/2026-10-21-posix-sh-bats-silent-traps|posix-sh-bats-silent-traps]]（tmux-whistle session）