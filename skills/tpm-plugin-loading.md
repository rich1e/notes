---
title: "tpm 插件加载机制 — *.tmux 当可执行文件，clean 会删未声明目录"
category: skills
tags:
  - tmux
  - shell
  - cli
sources:
  - "_raw/_archived/2026-10-21-tpm-plugin-layout-and-clean.md"
  - "~/.config/tmux/plugins/tpm/scripts/source_plugins.sh"
created: 2026-10-21T00:00:00Z
updated: 2026-10-21T00:00:00Z
summary: "tpm 把插件目录里的 *.tmux 当可执行文件运行(不是 source),且不提供 plugin_root_path;clean_plugins 会静默删除没有 @plugin 声明的目录,本地开发符号链接正好中招。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-10-21"
base_confidence: 0.85
provenance:
  extracted: 0.85
  inferred: 0.13
  ambiguous: 0.02
relationships:
  - target: "[[concepts/config-load-order-and-override]]"
    type: related_to
  - target: "[[entities/gpakosz-tmux]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/2026-10-21-tpm-plugin-layout-and-clean|2026-10-21-tpm-plugin-layout-and-clean]]"
---

# tpm 插件加载机制

> 写 tmux 插件时对 tpm 的三条机制假设，全部是实测结论。环境：tmux 3.8，tpm 位于 `~/.config/tmux/plugins/tpm`。

## 1 · `*.tmux` 是**可执行文件**，不是被 source 的配置

插件目录里放一个 `.conf` 不会被自动加载；必须有 `*.tmux` 文件。

`tpm/scripts/source_plugins.sh` 的实现：

```sh
for tmux_file in $plugin_path*.tmux; do
    $tmux_file >/dev/null 2>&1 || { tmux display "Plugin ... failed"; false; }
done
```

即把每个 `*.tmux` **当可执行文件跑一遍**。没有 `source-file`、没有 `$TMUX_PLUGIN_MANAGER_PATH` 环境变量、也**没有** `#{plugin_root_path}` 这类 format 变量。

**做法**：入口自己算自己的位置，再把真正的配置交给 tmux：

```bash
#!/usr/bin/env bash
# myplugin.tmux
set -eu
dir="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
tmux set -g @myplugin_root "$dir"      # tmux conf 里没有 __FILE__
tmux source-file "$dir/.myplugin.conf"
```

先 `set -g @myplugin_root` 再 source，是为了让被 source 的 conf 能定位自己 —— **tmux 配置文件里没有任何"当前文件路径"的概念**。

## 2 · `clean_plugins` 会删掉没有 `@plugin` 声明的目录

手动 `ln -s` 到插件管理目录的插件，在一次配置重载后**目录消失**。

**原因**：oh-my-tmux 的 `__apply_plugins` 在 `tmux_conf_uninstall_plugins_on_reload=true`（默认）时跑 tpm 的 `clean_plugins`，清理所有没在 `@plugin` 里声明的目录。本地开发的符号链接（仓库还没有 remote）正好属于这一类。

**做法**：

- 发布后的用户走标准路径：`set -g @plugin 'owner/repo'`，tpm 克隆并保留
- **本地开发不要放进插件管理目录**，装到独立位置：

```sh
~/.local/share/myplugin   # 符号链接到仓库
# 配置里：run-shell '~/.local/share/myplugin/myplugin.tmux'
```

这个坑的代价是双重的：目录被删，且 `@myplugin_root` 还指向一个已经不存在的路径 —— 之后所有依赖它的功能静默失效。

## 3 · 「支持 tpack」≠ 要实现 `.tpack` 格式

tpack 是 TPM 的 drop-in replacement，命令集是 `install / update / clean / source / tui / ...`，**没有 `pack` 子命令**，文档里也没有 `.tpack` 文件格式。

「tpack 兼容」实际等价于「**遵循 TPM 插件规范**」：`set -g @plugin` 声明 + `*.tmux` 入口 + 放在 `$TMUX_PLUGIN_MANAGER_PATH`。

## 与加载顺序的关系

`source_plugins.sh` 由 oh-my-tmux 的 `__apply_plugins` 通过 `tmux run -b`（**后台**）调用 —— 这决定了**插件永远在 `.local` 之后加载**，宿主的同名绑定会被插件的 `unbind-key` + `bind-key` 静默覆盖。详见 [[concepts/config-load-order-and-override]]。

推论：插件开发者**不该**依赖"我的绑定会被用户的 `.local` 覆盖"——事实相反。

## 反模式

- ❌ 插件里只放 `.conf`，期望被自动加载
- ❌ 用 `#{plugin_root_path}` 或 `$TMUX_PLUGIN_MANAGER_PATH`（都不存在）
- ❌ 把开发中的插件符号链接进 `$TMUX_PLUGIN_MANAGER_PATH`（会被 clean 删掉）
- ❌ 为"支持 tpack"去发明一种包格式

## Related

- [[concepts/config-load-order-and-override]] — 插件为何总在最后加载
- [[entities/gpakosz-tmux]] — `__apply_plugins` 与 dirty 配置的来源
- [[entities/tmux-notify]] — 一个真实插件，其 `tnotify.tmux` 正是本页说的入口形式
- [[skills/tmux]] — 插件管理速查

## Sources

- [[_raw/_archived/2026-10-21-tpm-plugin-layout-and-clean|tpm-plugin-layout-and-clean]]（tmux-whistle session）
- 本机 `~/.config/tmux/plugins/tpm/scripts/source_plugins.sh`