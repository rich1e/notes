---
title: "magpie CLI 命令参考"
category: references
tags: [llm, ai-tools, reference]
sources:
  - "url:https://github.com/yetone/magpie"
summary: >-
  magpie 的命令行入口速查：provider / group / models / quota / profile / backup / 同步后端 / plugin / library / accounts 与本机形态切换，全部设置都能落命令，可与 GUI 混用。
valid_from: 2026-12-17
provenance:
  extracted: 0.90
  inferred: 0.08
  ambiguous: 0.02
base_confidence: 0.60
lifecycle: draft
lifecycle_changed: 2026-12-17
tier: supporting
created: 2026-12-17T03:12:37Z
updated: 2026-12-17T03:12:37Z
relationships:
  - target: "[[entities/magpie]]"
    type: related_to
  - target: "[[skills/magpie-usage]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]"
---

# magpie CLI 命令参考

本命令集来自本机安装版本 `magpie 0.1.6499`（`magpie --help`）与 README。**全部 GUI 设置都有对应命令**，两者可混用。

## 形态

```shell
magpie tray                      # 仅菜单栏
magpie panel                     # 打开菜单栏快捷面板
magpie autostart [on|off]        # 登录时自启
magpie tui [--gateway]           # 终端界面；无 magpie 在跑时兼作 gateway
magpie web [--addr host:port] [--lan] [--no-open] [--gateway] \
           [--tls-cert <file> --tls-key <file>]
```

## Provider 与模型

```shell
magpie presets                             # 已知厂商（加 key 即可）
magpie providers                           # 已配：host / key / models / 谁在用
magpie provider add <preset> <key|->       # 例：magpie provider add deepseek sk-…
magpie provider add <name> k=v…            # 自定义厂商（字段见 magpie provider）
magpie provider key|models|test|rm <id>
magpie provider fallback <id> <provider/model>…   # 断供/超额时的后备
magpie provider set <id> max-images=<n> image-size=<n> stream=off …
magpie models [<agent>]                    # 每个 agent 可选的全部 provider/model
magpie import [-y] <link>                  # 按 magpie://import?… 链接加 provider
```

## 路由组

```shell
magpie group add "Opus anywhere" \
  models=claude/claude-opus-5-5,copilot/claude-opus-5.5 routing=smart
magpie claude group/opus-anywhere
```

`routing=` 取值：`smart` / `order` / `rotate` / `usage` / `pace`（语义见 [[concepts/llm-gateway-routing-modes]]）。

## 把 agent 跑到某个模型上

```shell
magpie claude deepseek/deepseek-v4-pro     # Claude Code 跑在 DeepSeek 上
magpie codex moonshot/kimi-k2.5            # Codex 跑在 Kimi 上
magpie ls                                  # 检测到的 agent 及其当前设置
```

## Profile（快照式配置切换）

```shell
magpie save <name>        # 把每个 agent 的当前设置存成一个 profile
magpie use <name>         # 应用
magpie profiles           # 列表
magpie rename <old> <new>
magpie rm <name>
```

## 配额与用量

```shell
magpie quota              # 每张 plan / key / 账号还剩多少
```

GUI 侧对应 Usage 页：token 与成本（含缓存读写、推理与调用次数，按 list price 折算美元/人民币，可自定价）、余额与配额窗口、会话列表（可一键在终端重开）、上下文占用与缓存占比、账单（按账号 / 按上游 key，可 OTLP 导出）。

## 备份与多机同步（任选其一）

```shell
magpie backup [--no-keys] [--no-library] [file]   # 单文件，口令加密
magpie restore [--no-agents] [--no-library] <file>
magpie webdav [on <address>|set k=v…|now|off]
magpie s3     [on s3://<bucket>[/<prefix>]|set k=v…|now|off]
magpie github [on github://<owner>/<repo>[/<folder>]|set k=v…|now|off]
magpie azure  [on https://<account>.blob.core.windows.net/<container>|…]
magpie drive  [on [folder=…]|set k=v…|now|off]
magpie data   [move <folder>|move --home]         # 数据目录迁移（留符号链接）
```

## 插件与 Library

```shell
magpie plugin add opencode-gemini-auth      # npm 上的 OpenCode 插件
magpie plugin add ./alias.middleware.js     # 本地中间件
magpie plugin login <name>                  # 插件自己的登录流程
magpie plugin options model-map '{"mapping":{"fast":"deepseek/deepseek-chat"}}'
magpie library [sync|instructions|mcp|skill]  # 写进每个 agent 的指令/MCP/skill
```

## 账号发现与隐私开关

```shell
magpie accounts discovery off|on       # 是否读取各 agent 的登录态
MAGPIE_NO_ACCOUNTS=1 magpie …          # 仅本次不读登录态
MAGPIE_NO_KEYCHAIN=1 magpie …          # 仅本次不碰系统钥匙串
DO_NOT_TRACK=1 magpie …                # 关闭遥测
```

## 其他

```shell
magpie settings set theme dark         # 任何设置项都能从终端改
magpie tool generate_image "prompt" -o hero.png   # 直接调用 magpie 的图/视觉/搜索工具
magpie artifacts [open <id>|delete <id>] [--json]
magpie uninstall [--yes]               # 断开所有 agent，还原各自原设置，再移除服务与文件
```

## Related

- [[entities/magpie]] — 产品与架构
- [[skills/magpie-usage]] — 实际操作流程
- [[concepts/llm-gateway-routing-modes]] — `routing=` 的语义

## Sources

- 本机 `magpie --help` / `magpie --version`（0.1.6499）
- https://github.com/yetone/magpie
- 快照：[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]
