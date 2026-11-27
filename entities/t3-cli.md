---
title: t3 CLI
category: entities
tags: [t3-code, cli, ai-agents]
sources:
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/install.md"
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md"
source_url: "https://github.com/pingdotgg/t3code/blob/main/docs/user/install.md"
created: 2026-11-23T09:41:41Z
updated: 2026-11-23T09:41:41Z
summary: >-
  t3 命令行是全套能力入口：起 server、开项目、排 thread、配对、后台服务、远程、诊断；
  数据目录 ~/.t3，运行时状态在 userdata/ 下。
provenance:
  extracted: 0.9
  inferred: 0.07
  ambiguous: 0.03
base_confidence: 0.9
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: supporting
---

# t3 CLI

## 版本与安装

本机：`t3 v0.1.11`（2026-11-23）。安装：`curl -fsSL https://t3.codes/install.sh | sh`，落在 `~/.local/bin`；或 `npx t3@latest` 临时运行。

## 子命令全表（v0.1.11 本地 `--help`）

| 命令 | 作用 |
|---|---|
| `t3 [cwd]` | 起 server 并打开 web app |
| `t3 serve` | 只起 server，不打开浏览器（后台服务跑这个） |
| `t3 app [path]` | 在运行中的桌面 app 里打开项目 |
| `t3 up` | 配远程访问 + 后台服务（`--connect` / `--lan` / `--yes` / `--headless`） |
| `t3 status [--json]` | 查看服务与远程访问设置 |
| `t3 service install/restart/uninstall/status/protect` | 后台服务管理 |
| `t3 pair` | 为运行中的 server 生成配对 token（二维码）；`--scope` 控制权限，`--ttl` 默认 5m |
| `t3 auth pairing/session/connect-device` | headless 认证控制面 |
| `t3 environment link/list/unlink` | 关联其他 T3 环境，跨机派活 |
| `t3 project add/remove/rename` | 项目管理 |
| `t3 thread list/start/send/show` | 线程操作（`--wait`、`--project`、`--worktree`、`--branch`、`--provider/--model/--option`） |
| `t3 browser setup` | 配置本机 headless 浏览器（Linux） |
| `t3 theme set/clear/show` | 环境级主题 |
| `t3 doctor [--fix] [--dry-run]` | 诊断并修复数据目录 |
| `t3 policy show/check/templates` | 管理员托管策略 |
| `t3 triage [--agent claude\|codex\|antigravity]` | 用 agent 排查 T3 问题并准备 issue |
| `t3 trace` | 查看本地 server trace |
| `t3 update [version]` / `t3 install` / `t3 uninstall` | 自我更新与卸载（项目和线程保留） |
| `t3 connect login/link/publish/status/unlink/logout` | T3 Connect |

全局标志：`--base-dir`（等同 `T3CODE_HOME`）、`--log-level`、`--completions <shell>`。

## 常用参数

- `--mode web|desktop`、`--port`、`--host`、`--lan`、`--tailscale-serve`
- `--auto-bootstrap-project-from-cwd`：启动时把当前目录建成项目
- `--log-websocket-events`：排查推送问题

## 数据目录（本机实测）

```
~/.t3/
├── bin/t3                 # launcher
├── userdata/              # 运行时状态
│   ├── settings.json      # 服务端设置（providerInstances 等）
│   ├── client-settings.json
│   ├── keybindings.json   # {key, command, when} 数组
│   ├── model-manifest.json
│   ├── secrets/
│   ├── statev2.sqlite     # 项目/线程状态
│   ├── logs/
│   └── themes/
├── worktrees/             # 线程 worktree
├── caches/  tools/  scratch/
```

环境变量：`T3CODE_HOME`、`T3CODE_LAN`、`T3CODE_TELEMETRY_ENABLED`、`T3CODE_CHANNEL`、`T3CODE_VERSION`。

## 与 MCP 的关系

`t3 thread start/send/show/list` 是本机的无登录能力；跨产品/跨机才走 MCP（见 [[concepts/t3-code-outside-agent-mcp-bridge]]）。

## 关联

- [[entities/t3-code]]
- [[concepts/t3-code-remote-access-modes]]
- [[concepts/t3-code-composer-keybindings-and-sidebar]]
- [[synthesis/Research: T3 Code]]
