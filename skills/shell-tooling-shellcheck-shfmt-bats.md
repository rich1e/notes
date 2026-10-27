---
title: >-
  ShellCheck / shfmt / Bats 三件套的方言与文件类型边界
category: skills
tags:
  - shell
  - cli
  - debugging
  - tools
sources:
  - "_raw/_archived/2026-10-22-shell-tooling-shellcheck-shfmt-bats.md"
created: 2026-10-27T00:00:00Z
updated: 2026-10-27T00:00:00Z
summary: >-
  shfmt 解析不了 .bats（不是合法 bash），格式化必须排除；shfmt 的方言一次调用只能一个，需按路径分两次跑；.shellcheckrc 的 directive 不接受 = 两侧空格，写了整份 rc 会被静默忽略；shell=sh 让 ShellCheck 成为 POSIX 合规兜底。
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-27"
base_confidence: 0.85
provenance:
  extracted: 0.85
  inferred: 0.15
relationships:
  - target: "[[skills/posix-sh-bats-pitfalls]]"
    type: related_to
  - target: "[[concepts/tmux-user-option-pitfalls]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/2026-10-22-shell-tooling-shellcheck-shfmt-bats|2026-10-22-shell-tooling-shellcheck-shfmt-bats]]"
---

# ShellCheck / shfmt / Bats 三件套的方言与文件类型边界

> 给一个 POSIX sh 项目配上 Bats + ShellCheck + shfmt 时，四条只有真跑起来才会暴露的边界。
> 环境：shfmt v3.10.0 / ShellCheck / Bats 1.14.0，macOS，GNU Make 3.81。

## 1 · `.bats` 不是合法 bash，shfmt 解析不了

**症状：** 把 `test/**/*.bats` 一起丢给 `shfmt -l` → 解析报错退出，格式检查直接失败。

**根因：** `@test "name" { ... }` 是 bats **自有语法**。shfmt 只认 POSIX / bash 语法，遇到 `@` 开头的命令词就当解析错误。

**做法：** 格式化与格式检查都**排除 `.bats`**，这些文件靠 review 保证风格。Makefile 里用 `find` 把 `.bash` 与 `.bats` 分成两个变量：

```make
BASH_SH := $(shell find test -name '*.bash' 2>/dev/null)
BATS_SH := $(shell find test -name '*.bats' 2>/dev/null)   # 只给 shellcheck，不给 shfmt
```

**已验证：** 把 `.bats` 加进 `shfmt -l` 的文件列表后 `make fmt-check` 失败；排除后通过。

## 2 · shfmt 的方言要按路径分两次调用

**症状：** 一条 `shfmt -w -ln=posix $(ALL_SH)` 会把测试辅助脚本里的 bash 写法报成错；反过来统一 `-ln=bash` 则会放过 POSIX 不兼容的写法。

**根因：** `-ln` 是**全局开关**，一次调用只能一个方言。而一个仓库通常同时有 POSIX sh 的运行时代码（`bin/ lib/ hooks/`）和 bash 的测试辅助脚本（`test/**/*.bash`）—— 两者的合法语法集不同。

**做法：** 按路径分两次调用：

```make
$(SHFMT) -w $(SHFMT_FLAGS) -ln=posix $(POSIX_SH)
$(SHFMT) -w $(SHFMT_FLAGS) -ln=bash  $(BASH_SH)
```

方言**不能写进 `.editorconfig`**（那里没有方言概念，只有缩进/续行风格），只能在构建文件里按路径分流。`.editorconfig` 与 shfmt 的 `-i/-bn/-sr` 开关保持同一份风格即可。

**已验证：** `make fmt-check` 对 POSIX 运行时文件与 bash 测试文件分别用对应方言检查，均无输出。

## 3 · `.shellcheckrc` 的 directive 不接受 `=` 两侧空格

**症状：** 照着 shell 赋值习惯写 `shell = sh` → ShellCheck 报 `Expected '=' after directive key`，且**整个 rc 文件被忽略**（所有告警级别都退回默认）。

**根因：** rc 文件的 directive 是紧凑的 `key=value` 语法，不是 shell 赋值语句。带空格直接导致解析失败。

**做法：** 全部写成紧凑形式：

```ini
shell=sh
disable=SC3043
external-sources=true
source-path=SCRIPTDIR
```

`disable=SC3043`（`local` 不是 POSIX）这类「为了用 local 而关警告」的项，**要在旁边写清理由**，否则后来者会当成随手关掉的噪音。

**已验证：** 改成紧凑形式后 rc 生效（`shell=sh` 开始报 `[[ ]]` 之类 POSIX 违规）。

## 4 · `shell=sh` 让 ShellCheck 成为 POSIX 合规的兜底

**症状：** 设了 `shell=sh` 之后，`[[ ]]`、数组、`$'...'`、`local -n`、`mapfile` 会被直接报出来 —— 这些在 bash 里完全合法。

**根因：** 这些语法不在 POSIX sh 里。ShellCheck 按 `shell=sh` 解析时会做 POSIX 目标检查，比人工「记得别写」可靠得多。

**做法：** 运行时代码统一 `shell=sh`；确实需要 bash 的测试脚本与 `.bats` 在**文件头**单独覆盖：

```bash
# shellcheck shell=bash
```

**已验证：** `make lint`（`shellcheck -x` 全量）零告警。

## 共同点

四条都是「配置文件看起来对、工具行为不对」，而且失败信息通常指向**工具本身**而不是配置，容易被误判成工具的 bug。

可操作的推论：Shell 项目的工程化配置里，**方言**是一个必须显式建模的维度 —— 文件路径、方言、shell 三者要一起考虑，单靠扩展名（`.sh` / `.bash` / `.bats`）不足以决定工具该怎么解析它。^[inferred]

## Open Questions

- 仓库同时需要 POSIX 与 bash 时，有没有比「按路径分两次调用」更省事的方案（例如 shfmt 未来的 per-file 方言配置）？目前没有。

## Related

- [[skills/posix-sh-bats-pitfalls]] — 同项目的 POSIX sh / Bats 运行时陷阱（无局部变量、非 ASCII 紧邻、helper 里不能装 trap EXIT）
- [[concepts/tmux-user-option-pitfalls]] — 同一项目的 tmux 侧静默陷阱

## Sources

- [[_raw/_archived/2026-10-22-shell-tooling-shellcheck-shfmt-bats|shell-tooling-shellcheck-shfmt-bats]]（tmux-whistle session，2026-10-22）
