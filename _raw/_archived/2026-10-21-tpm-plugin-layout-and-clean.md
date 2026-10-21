---
title: "tpm 插件加载机制与 clean_plugins 的删除陷阱"
category: skills
tags:
  - topic/tmux
  - tpm
  - plugin-development
summary: "tpm 把插件目录下的 *.tmux 当可执行文件运行、不提供 plugin_root_path；clean_plugins 会删掉没有 @plugin 声明的目录。"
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

写一个同时支持 tpm / tpack 的 tmux 插件时确认的三个机制。基于本机 tpm（`~/.config/tmux/plugins/tpm`）。

## tpm 把 `*.tmux` 当可执行文件运行，不是 source

**Behavior:** 插件里放一个 `.conf` 文件不会被自动加载；插件目录里必须有 `*.tmux` 文件。

**Explanation:** `tpm/scripts/source_plugins.sh` 的实现是：

```sh
for tmux_file in $plugin_path*.tmux; do
    $tmux_file >/dev/null 2>&1 || { tmux display "Plugin ... failed"; false; }
done
```

即把每个 `*.tmux` **当可执行文件**跑一遍。没有 `source-file`、没有 `$TMUX_PLUGIN_MANAGER_PATH`
环境变量、也**没有** `#{plugin_root_path}` 这种 format 变量。

**Workaround / Pattern:** 入口自己算自己的位置，再把真正的配置交给 tmux：

```bash
#!/usr/bin/env bash
# tmux-whistle.tmux
set -eu
dir="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
tmux set -g @myplugin_root "$dir"      # tmux conf 里没有 __FILE__
tmux source-file "$dir/.myplugin.conf"
```

先 `set -g @myplugin_root` 再 source，是为了让被 source 的 conf 能定位自己 ——
tmux 配置文件里没有任何"当前文件路径"的概念。

**Confirmed by:** 照 `.conf` 命名实现时插件完全不加载；改成 `*.tmux` 入口后立即生效。

## `clean_plugins` 会删掉没有 `@plugin` 声明的目录

**Behavior:** 手动 `ln -s` 到 `$TMUX_PLUGIN_MANAGER_PATH` 的插件，在一次配置重载后
**目录消失了**。

**Explanation:** oh-my-tmux 的 `__apply_plugins` 在 `tmux_conf_uninstall_plugins_on_reload=true`
（默认）时会跑 tpm 的 `clean_plugins`，清理所有没在 `@plugin` 里声明的目录。
本地开发的符号链接（仓库还没有 remote）正好在这一类。

**Workaround / Pattern:**

- 发布后的用户走标准路径：`set -g @plugin 'owner/repo'`，tpm 克隆并保留。
- **本地开发不要放进插件管理目录**，装到独立位置：

```sh
~/.local/share/myplugin   -> 符号链接到仓库
# 配置里：run-shell '~/.local/share/myplugin/myplugin.tmux'
```

**Confirmed by:** 第一次装进 `~/.config/tmux/plugins/` 后被 tpm 静默删除，
`@whistle_root` 还指向已经不存在的路径。

## tpack 1.2.1 没有 pack 文件格式

**Behavior:** "支持 tpack"不等于要实现某种 `.tpack` 包定义。

**Explanation:** tpack 是 TPM 的 drop-in replacement，命令集是
`install / update / clean / source / tui / ...`，没有 `pack` 子命令，
文档里也没有 `.tpack` 文件格式。

**Workaround / Pattern:** 「tpack 兼容」实际等价于「遵循 TPM 插件规范」
（`set -g @plugin` 声明 + `*.tmux` 入口 + 放 `$TMUX_PLUGIN_MANAGER_PATH`）。

**Confirmed by:** `tpack --help` 与 `tpack install --help` 的输出。
