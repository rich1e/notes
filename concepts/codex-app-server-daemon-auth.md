---
title: "Codex 托管 app-server daemon 与凭据解析"
category: concepts
tags: [zsh, shell, ai-agents, macos]
sources:
  - "agent:claude-session codex-daemon-auth session (2026-11-13)"
created: 2026-11-13T02:39:00Z
updated: 2026-11-13T02:39:00Z
summary: "codex 0.167 把模型调用放进常驻的托管 app-server daemon，provider 的 env_key 在 daemon 进程内解析；daemon 环境是启动快照，改 shell 配置后必须重启 daemon 才生效。"
provenance:
  extracted: 0.80
  inferred: 0.20
  ambiguous: 0.0
base_confidence: 0.90
lifecycle: draft
lifecycle_changed: 2026-11-13
relationships:
  - target: "[[concepts/zsh-shell-config-patterns]]"
    type: related_to
  - target: "[[concepts/chezmoi-templating]]"
    type: related_to
---

# Codex 托管 app-server daemon 与凭据解析

codex-cli 0.167 起，TUI 不再自己发模型请求，而是把工作交给一个常驻的本地 daemon。

## 架构

- `codex`（npm shim）转发到 Rust 二进制，TUI 只负责交互。
- TUI 通过 unix socket 连接 `codex app-server --listen unix:// --managed-daemon`；日志里表现为 `rpc.transport="unix_socket"`、`app_server.client_name="codex-tui"`。
- daemon 由第一次启动的 codex 进程 spawn，脱离终端长期存活；`~/.codex/app-server-daemon/` 维护 pid、socket 与 updater，updater 还会自行升级 daemon 包。
- 模型请求、auth prewarm、会话循环（`codex_core::session::*`）都在 daemon 进程内执行。

## 失败模式：env_key 在 daemon 里解析

自定义 provider 用 `env_key = "OPENAI_API_KEY"` 指定凭据，这个变量由 daemon 在自己的环境里读取，TUI 不会把当前终端的环境透传过去。^[inferred]

daemon 的环境是 spawn 那一刻的快照：之后在新终端 `export`、或往 `.zshrc` 追加 export，对已经在跑的 daemon 都不生效。典型症状是终端里 `echo $OPENAI_API_KEY` 有值，codex 却报：

```
Missing environment variable: `OPENAI_API_KEY`
```

## 诊断路径

1. 查日志：`~/.codex/logs_2.sqlite` 的 `logs` 表，搜 `Missing environment variable`，记录带 `codex_core::session::startup_prewarm` 前缀。
2. 对比环境：取 `~/.codex/app-server-daemon/daemon.pid` 的 pid，与 TUI 进程分别执行 `ps eww -p <pid> | tr ' ' '\n' | grep -c '^OPENAI_API_KEY='`。daemon 为 0、TUI 为 1 即命中此失败模式。
3. 启动期告警另见 `~/.codex/app-server-daemon/daemon.stderr.log`。

## 修复与持久化

```bash
# key 移到 ~/.zshenv：非交互 zsh、脚本、zsh -c 启动的 daemon 也能读到
# （~/.zshrc 只对交互式 shell 生效）
codex app-server daemon restart
```

验证：`codex exec --skip-git-repo-check -m <model> "..."` 正常返回，日志不再出现 prewarm 失败。

**轮换 key 后必须再重启一次 daemon**——这是该架构的持久化约束，不是一次性操作。

## 模型目录条目的最小可用形状

`model_catalog_json` 指向的 `~/.codex/model-catalog.json` 可只保留核心字段：`slug`、`display_name`、`description`、`context_window`/`max_context_window`、`effective_context_window_percent`、`input_modalities`、`supported_reasoning_levels`、`supports_parallel_tool_calls`、`truncation_policy`、`priority`、`shell_type`、`visibility`。`model_messages` 与超长 `base_instructions` 可省略，模型仍会拿到 Codex 内置提示词（现有 qwen 条目即为此形状）。

改完目录同样重启 daemon，再以 `codex exec -m <slug> "..."` 验证 slug 被解析且上游接受。

## Related

- [[concepts/zsh-shell-config-patterns]] — zsh 启动文件加载矩阵与配置优化模式
- [[concepts/chezmoi-templating]] — 用模板管理 API key 的另一条路径
