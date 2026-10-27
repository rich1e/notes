---
title: "被符号链接调用的 shell CLI 如何定位自己的 lib/"
category: skills
tags:
  - topic/shell
  - cli
  - packaging
summary: "CLI 被 symlink 进 PATH 后 $0 是链接路径,dirname/../lib 解析到错误目录;macOS 的 readlink 没有 -f,需自己循环解开符号链接。"
tier: supporting
related: []
extends: null
contradicts: null
superseded_by: null
capture_source: claude-session
project: "tmux-whistle"
base_confidence: 0.75
lifecycle: draft
lifecycle_changed: 2026-10-22
provenance:
  extracted: 0.8
  inferred: 0.2
sources:
  - "tmux-whistle session (2026-10-22)"
---

把 shell CLI 做成「仓库本体 + 符号链接进 PATH」的常见装法时，模块定位会静默跑偏。

## `$0` 是链接路径，不是真实路径

**Behavior：** 仓库里 `bin/mytool`，安装时软链到 `~/.local/bin/mytool`。直接 `mytool` 运行 → 报「缺少 lib/core.sh（安装不完整？）」。

**Explanation：** POSIX sh 里 `$0` 是**被调用的那个路径**，不是脚本的真实位置。于是

```sh
dirname "$0"/../lib     # → ~/.local/lib，而不是 仓库/lib
```

模块目录被解析到了链接所在的目录，源目录与运行目录分离的装法必然失败。

更麻烦的是它**只在通过链接调用时出现** —— 直接 `cd 仓库 && ./bin/mytool` 完全正常，于是本地自测永远发现不了。

**Workaround / Pattern：** 启动时自己把 `$0` 的符号链接逐层解开：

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
- `CDPATH='' cd -- ... && pwd`：不带 `CDPATH=''` 时 `cd` 到绝对路径不受影响，但 `cd` 在某些情况下会打印路径；用 `&& pwd` 拿干净绝对路径、`CDPATH=''` 抑制 CDPATH 命中带来的额外输出。^[inferred]

**Confirmed by：** 通过 `~/.local/bin` 的符号链接调用 CLI，模块加载正常、路径正确。

**Notes：** 另一种思路是**不解析路径** —— 让安装脚本把模块目录写进环境变量或配置文件。符号链接解析是「零配置」装法下的最小代价方案；若将来允许安装时写配置，这条就不必再维护。

## Related

- [[skills/posix-sh-bats-pitfalls]] — 同项目的 POSIX sh 陷阱（无局部变量 → 临时变量必须加命名空间前缀）
- [[skills/tmux]] — tmux 速查
