---
title: "Codex 托管 app-server daemon 与凭据解析"
category: concepts
tags: [zsh, shell, ai-agents, macos, security]
sources:
  - "agent:claude-session codex-daemon-auth session (2026-11-13)"
  - "rich1e session (2026-12-07)"
  - "https://learn.chatgpt.com/docs/config-file/config-advanced"
created: 2026-11-13T02:39:00Z
updated: 2026-12-07T05:49:13Z
summary: "codex 把模型请求放进托管 daemon；0.172+ 可用 [model_providers.<id>.auth] 命令在请求时取凭据（如 macOS Keychain），无需 env_key，daemon/GUI 启动同样生效。env_key 仍是自由命名的变量，但只在 daemon 启动快照里解析。"
provenance:
  extracted: 0.85
  inferred: 0.12
  ambiguous: 0.03
base_confidence: 0.90
lifecycle: draft
lifecycle_changed: 2026-11-13
relationships:
  - target: "[[concepts/zsh-shell-config-patterns]]"
    type: related_to
  - target: "[[concepts/chezmoi-templating]]"
    type: related_to
  - target: "[[projects/zsh-config/zsh-config]]"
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

## 0.172+ 的更好方案：auth 命令取凭据

`env_key` 只负责“去哪个环境变量读”，变量名是自由的——不必是 `OPENAI_API_KEY`，官方示例也有 `MISTRAL_API_KEY`、`AZURE_OPENAI_API_KEY`。只有内置 `openai` provider 默认认 `OPENAI_API_KEY`；自定义 provider（如 `za`）可任选名字。

从 0.172 起，自定义 provider 还可以改用 `auth` 子表，让 codex 在**每次请求前执行命令**、从 stdout 取 token：

```toml
[model_providers.za.auth]
command = "/usr/bin/security"
args = ["find-generic-password", "-w", "-s", "devpilot-api-key", "-a", "rich1e"]
timeout_ms = 5000
refresh_interval_ms = 300000
```

- token 从 stdout 读取，codex 自动 trim 首尾空白；空 token 视为错误。
- `refresh_interval_ms` 到期主动刷新；设 `0` 则只在认证重试后刷新。
- **不能与 `env_key`、`experimental_bearer_token`、`requires_openai_auth` 同时使用。**
- 命令由 daemon 执行，因此 GUI / 非交互启动也生效；密钥轮换只需改 Keychain，不必重启 shell 或改 dotfile。
- 已在 codex 0.172.0 验证：干净环境（`env -i`，无 `OPENAI_API_KEY`）下 `codex exec --skip-git-repo-check "Reply with exactly: ok"` 返回 `ok`。

相比 `env_key` + `.zshenv`，这条路把凭据从“进程环境快照”移到了“请求时查询”，消除了 daemon 启动顺序与 shell 加载顺序的耦合。^[inferred]

## 三种凭据注入路径

| 路径 | 适用 | 约束 |
|---|---|---|
| `[model_providers.<id>.auth]` 命令 | 0.172+，凭据在 Keychain / 取 token 的命令 | 不能与 `env_key` 并用；stdout 只能有 token |
| `env_key` + `~/.zshenv` | 旧版 codex，或必须用环境变量的场景 | daemon 是启动快照，改后需重启 daemon |
| shell wrapper 注入 | 仅交互式 shell 临时使用 | GUI / 非交互 / 已运行 daemon 不生效 |

## 多 provider 与多个 key

同一进程里同名环境变量只能有一个值。多 key 有两条路：

1. 每个 provider 用不同变量名（`za → DEVPILOT_API_KEY`、`mistral → MISTRAL_API_KEY`），再用 `model_provider` 选择；
2. 每个 provider 各自配 `auth` 命令，连变量名都不用。

要同时用内置官方 OpenAI 与自定义代理：内置 `openai` 用 `OPENAI_API_KEY`（改 base_url 用 `openai_base_url`，不要定义 `[model_providers.openai]`），自定义 provider 用 `auth`。用 `codex -p <profile>` 叠加 `~/.codex/<profile>.config.toml` 切换，互不冲突。

## 诊断路径

1. 查日志：`~/.codex/logs_2.sqlite` 的 `logs` 表，搜 `Missing environment variable`，记录带 `codex_core::session::startup_prewarm` 前缀。
2. 对比环境：取 `~/.codex/app-server-daemon/daemon.pid` 的 pid，与 TUI 进程分别执行 `ps eww -p <pid> | tr ' ' '\n' | grep -c '^OPENAI_API_KEY='`。daemon 为 0、TUI 为 1 即命中此失败模式。
3. 启动期告警另见 `~/.codex/app-server-daemon/daemon.stderr.log`。
4. 改用 `auth` 命令后，同一诊断思路转向检查命令本身：手动执行配置里的 `command` + `args`，确认 stdout 只有 token；再看 `timeout_ms` 是否过短。

## 修复与持久化（旧 env_key 路径）

```bash
# key 移到 ~/.zshenv：非交互 zsh、脚本、zsh -c 启动的 daemon 也能读到
# （~/.zshrc 只对交互式 shell 生效）
codex app-server daemon restart
```

验证：`codex exec --skip-git-repo-check -m <model> "..."` 正常返回，日志不再出现 prewarm 失败。

**轮换 key 后必须再重启一次 daemon**——这是 `env_key` 路径的持久化约束。改用 `auth` 命令后，这条约束消失。

## 模型目录条目的最小可用形状

`model_catalog_json` 指向的 `~/.codex/model-catalog.json` 可只保留核心字段：`slug`、`display_name`、`description`、`context_window`/`max_context_window`、`effective_context_window_percent`、`input_modalities`、`supported_reasoning_levels`、`supports_parallel_tool_calls`、`truncation_policy`、`priority`、`shell_type`、`visibility`。`model_messages` 与超长 `base_instructions` 可省略，模型仍会拿到 Codex 内置提示词（现有 qwen 条目即为此形状）。

改完目录同样重启 daemon，再以 `codex exec -m <slug> "..."` 验证 slug 被解析且上游接受。

## Related

- [[concepts/zsh-shell-config-patterns]] — zsh 启动文件加载矩阵与配置优化模式
- [[concepts/chezmoi-templating]] — 用模板管理 API key 的另一条路径
- [[projects/zsh-config/zsh-config]] — 本机 zsh 配置与 devpilot provider 的实际接线
- [[skills/chezmoi-keyring-template]] — `{{ keyring ... }}` 模板方式（需注意未渲染风险）
