---
title: >-
  被符号链接调用的 shell CLI 如何定位自己的 lib/
category: skills
tags:
  - shell
  - cli
  - macos
sources:
  - "_raw/_archived/2026-10-22-symlinked-shell-cli-lib-resolution.md"
created: 2026-10-27T00:00:00Z
updated: 2026-10-27T00:00:00Z
summary: >-
  CLI 被 symlink 进 PATH 后 $0 是链接路径，dirname/../lib 会解析到错误目录；macOS 的 readlink 没有 -f，必须自己循环解开符号链接并处理相对链接。
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-27"
base_confidence: 0.75
provenance:
  extracted: 0.8
  inferred: 0.2
relationships:
  - target: "[[skills/posix-sh-bats-pitfalls]]"
    type: related_to
  - target: "[[skills/shell-tooling-shellcheck-shfmt-bats]]"
    type: related_to
  - target: "[[skills/tmux]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/2026-10-22-symlinked-shell-cli-lib-resolution|2026-10-22-symlinked-shell-cli-lib-resolution]]"
---

# 被符号链接调用的 shell CLI 如何定位自己的 lib/

> 把 shell CLI 做成「仓库本体 + 符号链接进 PATH」的常见装法时，模块定位会静默跑偏。

## `$0` 是链接路径，不是真实路径

**症状：** 仓库里 `bin/mytool`，安装时软链到 `~/.local/bin/mytool`。直接 `mytool` 运行 → 报「缺少 lib/core.sh（安装不完整？）」。

**根因：** POSIX sh 里 `$0` 是**被调用的那个路径**，不是脚本的真实位置。于是

```sh
dirname "$0"/../lib     # → ~/.local/lib，而不是 仓库/lib
```

模块目录被解析到了链接所在的目录，源目录与运行目录分离的装法必然失败。

更麻烦的是它**只在通过链接调用时出现** —— 直接 `cd 仓库 && ./bin/mytool` 完全正常，于是本地自测永远发现不了。

**做法：** 启动时自己把 `$0` 的符号链接逐层解开：

```sh
_self="$0"
while [ -L "$_self" ]; do
  _link=$(readlink "$_self") || break
  case "$_link" in
  /*) _self="$_link" ;;
  *) _self="$(dirname -- "$_self")/$_link" ;;
  esac
done
BIN_DIR=$(CDPATH='' cd -- "$(dirname -- "$_self")" && pwd)
LIB_DIR=$(CDPATH='' cd -- "$BIN_DIR/../lib" && pwd)
```

两个细节：

- **macOS 的 `readlink` 是 BSD 版，没有 `-f`**（GNU coreutils 才有），所以不能一行 `readlink -f` 搞定 —— 必须自己循环，且要处理相对链接（`case` 的第二分支）。
- `CDPATH='' cd -- ... && pwd`：`cd` 在某些情况下会打印路径，用 `&& pwd` 拿干净绝对路径、`CDPATH=''` 抑制 CDPATH 命中带来的额外输出。^[inferred]

**已验证：** 通过 `~/.local/bin` 的符号链接调用 CLI，模块加载正常、路径正确。

## Notes

另一种思路是**不解析路径** —— 让安装脚本把模块目录写进环境变量或配置文件。符号链接解析是「零配置」装法下的最小代价方案；若将来允许安装时写配置，这条就不必再维护。

## Open Questions

- 多层链接（A → B → C）时循环能正确处理，但循环链接（A → B → A）会死循环吗？`readlink` 每次都能成功，`while [ -L ]` 永不退出。当前实现未设最大跳数。^[inferred]

## Related

- [[skills/posix-sh-bats-pitfalls]] — 同项目的 POSIX sh 陷阱（无局部变量 → 临时变量必须加命名空间前缀）
- [[skills/shell-tooling-shellcheck-shfmt-bats]] — 同一项目的 shell 工具链配置边界
- [[skills/tmux]] — tmux 速查

## Sources

- [[_raw/_archived/2026-10-22-symlinked-shell-cli-lib-resolution|symlinked-shell-cli-lib-resolution]]（tmux-whistle session，2026-10-22）
