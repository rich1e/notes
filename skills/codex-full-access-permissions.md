---
title: >-
  Codex 完全放权：danger-full-access 与无审批配置
category: skills
tags:
  - ai-agents
  - settings
  - security
  - cli
  - tools
sources:
  - conversation:2026-11-17
  - https://learn.chatgpt.com/docs/agent-approvals-security
  - https://learn.chatgpt.com/docs/config-file/config-reference
created: 2026-11-17T05:44:37Z
updated: 2026-11-17T05:44:37Z
summary: >-
  Codex 真正“完全放权”意味着同时关闭审批与沙箱：一次性使用 --dangerously-bypass-approvals-and-sandbox，持久配置使用 approval_policy=never 与 danger-full-access。
valid_from: 2026-11-17
provenance:
  extracted: 0.90
  inferred: 0.08
  ambiguous: 0.02
base_confidence: 0.90
lifecycle: draft
lifecycle_changed: "2026-11-17"
tier: supporting
relationships:
  - target: "[[concepts/ai-agent-sandbox]]"
    type: related_to
  - target: "[[concepts/codex-app-server-daemon-auth]]"
    type: related_to
---

# Codex 完全放权：danger-full-access 与无审批配置

> [!WARNING]
> 这里的“完全放权”是**无审批 + 无沙箱**，不是 Auto-review。启用后，agent 可以执行当前 macOS/Linux 用户有权限执行的任意命令，包括读写或删除文件、读取凭据、安装软件和访问网络。

## 定义

Codex 的本地执行边界由两个独立控制组成：

| 控制 | 普通值 | 完全放权值 | 作用 |
|---|---|---|---|
| 审批 | `on-request` / `granular` | `never` | 不暂停等待人工或自动审查 |
| 沙箱 | `read-only` / `workspace-write` | `danger-full-access` | 不限制文件与命令网络访问 |

只有当两项同时放开时，才是真正意义上的“完全放权”。只设置 `approval_policy = "never"` 但保留 `workspace-write`，仍然会受到工作区边界限制。

## 一次性启动

最直接的方式：

```bash
codex --dangerously-bypass-approvals-and-sandbox
```

官方别名：

```bash
codex --yolo
```

该模式等价于：无沙箱、无审批。

## 全局持久配置

写入 `~/.codex/config.toml`：

```toml
approval_policy = "never"
sandbox_mode = "danger-full-access"
```

新版 permission profile 也可以写成：

```toml
approval_policy = "never"
default_permissions = ":danger-full-access"
```

注意：`sandbox_mode` 与 `default_permissions` 只能二选一，不能同时配置。持久配置需要新会话或重启 Codex 后才完全生效。

## 项目级配置

在项目根目录创建 `.codex/config.toml`：

```toml
approval_policy = "never"
sandbox_mode = "danger-full-access"
```

项目必须先在用户级 `~/.codex/config.toml` 中标记为 trusted：

```toml
[projects."/absolute/path/to/project"]
trust_level = "trusted"
```

未受信任的项目不会加载项目级 `.codex/` 配置。

## 推荐使用独立 Profile

为了避免把用户所有 Codex 会话都变成无沙箱模式，可以建立专用 profile：

```toml
# ~/.codex/yolo.config.toml
approval_policy = "never"
sandbox_mode = "danger-full-access"
```

需要时显式选择：

```bash
codex --profile yolo
```

这比把完全放权写进全局 `config.toml` 更容易审计和撤销。

## 与相邻模式的区别

| 目标 | 配置或命令 | 实际边界 |
|---|---|---|
| 完全放权 | `never` + `danger-full-access` | 无审批、无沙箱 |
| 不弹审批但仍保留工作区沙箱 | `never` + `workspace-write` | 无审批，越界操作被阻止 |
| Auto-review | `on-request` + `approvals_reviewer = "auto_review"` | 保持沙箱，审批请求交给 reviewer agent |
| 只读静默模式 | `never` + `read-only` | 无审批，只读 |

`approval_policy = "never"` 时不会生成审批请求，因此同时配置 `approvals_reviewer = "auto_review"` 没有实际作用。

## 更安全的中间档

如果目标只是减少反复确认，但不想把主机完全暴露给 agent：

```bash
codex --ask-for-approval never --sandbox workspace-write
```

对应配置：

```toml
approval_policy = "never"
sandbox_mode = "workspace-write"
```

这种方式不会弹审批，但工作区之外的文件修改和未授权网络访问仍会被沙箱拒绝。

## 风险与防护

- **执行权限等于当前用户权限**：完全放权不会自动获得 root，但可以操作当前用户能访问的主目录、SSH key、云凭据、浏览器数据和项目文件。
- **网络与 web search 也会放开**：完全访问模式下，联网能力与 web search 的默认行为随之扩大。^[inferred]
- **优先使用外部隔离边界**：一次性 VM、容器、Dev Container 或专用低权限用户，比直接在真实工作机上 `--yolo` 安全。
- **不要在用户主目录直接运行**：至少缩小 workspace，并把敏感目录移出可访问范围。
- **保留 Git 恢复点**：先在干净分支提交或生成 patch，避免 agent 直接改写未备份文件。
- **检查组织策略**：企业或团队可能通过 `requirements.toml` 禁止 `never`、`danger-full-access` 或 `--yolo`，本地配置不能绕过管理员策略。
- **使用独立 profile**：把完全放权限制为显式 opt-in，而不是所有项目的默认值。

## 验证

检查当前 CLI 是否暴露完全放权参数：

```bash
codex --help | grep -E 'dangerously-bypass|yolo'
```

检查配置文件语法时可以要求严格解析：

```bash
codex --strict-config doctor --summary
```

`doctor` 同时检查模型、数据库、网络和其他运行时状态，因此整体退出码非零不一定代表 TOML 配置错误；应查看 `Configuration → config.toml parse` 一行。若配置了组织级 `requirements.toml`，还需用实际账号和项目验证该模式是否被允许。

## Related

- [[concepts/ai-agent-sandbox]] — agent 隔离与工作树边界；本页描述的是取消这层边界的模式
- [[concepts/codex-app-server-daemon-auth]] — Codex 常驻 daemon 与凭据环境；完全放权会扩大其可访问范围
- [[skills/tmux]] — 常与 agent 并行运行；不要用 `pkill tmux` 等方式清理 agent 留下的进程

## Sources

- [Agent approvals & security](https://learn.chatgpt.com/docs/agent-approvals-security) — 官方审批、沙箱与完全访问组合说明
- [Configuration Reference](https://learn.chatgpt.com/docs/config-file/config-reference) — `approval_policy`、`sandbox_mode`、`default_permissions` 字段
- conversation:2026-11-17 — 本机 Codex CLI 0.169.0 参数验证与本次配置讨论
