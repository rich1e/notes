---
title: T3 Code 官方文档 — 安装、首次运行与 Provider
category: sources
tags: [t3-code, ai-agents, cli]
sources:
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/install.md"
source_url: "https://raw.githubusercontent.com/pingdotgg/t3code/main/docs/user/install.md"
created: 2026-11-23T09:41:41Z
updated: 2026-11-23T09:41:41Z
summary: >-
  官方安装文档：跨平台安装与首次运行步骤、10 个 provider 的登录命令、CLI 命令清单与前提条件；
  核心原则是「agent 装在哪台机器，就在哪台机器的 server 上登录」。
provenance:
  extracted: 0.92
  inferred: 0.05
  ambiguous: 0.03
base_confidence: 0.92
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: supporting
---

# T3 Code 官方文档 — 安装、首次运行与 Provider

## URL

https://github.com/pingdotgg/t3code/blob/main/docs/user/install.md

## 安装

先装「跑 agent 的那台机器」，再至少装好并登录一个 provider CLI。命令行安装：

```sh
curl -fsSL https://t3.codes/install.sh | sh      # macOS / Linux
irm https://t3.codes/install.ps1 | iex          # Windows PowerShell
```

- `t3` 落在 `~/.local/bin`，可能需要加进 `PATH`
- `T3CODE_CHANNEL=nightly` 切换 nightly；`T3CODE_VERSION` 锁定版本
- 安装器不会覆盖非它安装的 `t3`

**Intel Mac 特例**：没有原生 `t3` 二进制。可只装桌面 app；要跑 server 需源码构建（`vp i && vp run build:desktop`，然后 `node apps/server/dist/bin.mjs`）。

其他安装路径：winget / Scoop / brew cask / AppImage / `.deb` / AUR / Nix / GitHub Releases。

## 首次运行

- 命令行安装后运行 `t3`：启动 server 并打开 web app；`t3 serve` 不打开浏览器
- 指定目录：`t3 ./my-project`
- 桌面 app 首次启动会设置 `t3` 命令；之后可在 **Settings → About → Install** 补装
- 也可以把文件夹拖进侧边栏，直接作为项目打开

## Provider 登录

**Settings → Providers** 里选目标环境并启用。必须在**该环境的 server 上**安装并登录，不能在手机上登录。CLI 必须在 server 的 `PATH` 里，否则在设置里填 **Binary path**。

| Provider | 登录命令 |
|---|---|
| Codex | ChatGPT 连接，或 `codex login` |
| Claude | `claude auth login` |
| Cursor | `agent login` |
| Grok Build | `grok login` |
| Kiro | `kiro-cli login` |
| OpenCode | `opencode auth login` |
| Antigravity | 在 provider 设置里用 Google 登录 |
| Pi | 运行 `pi` 后 `/login`（需 Node 22.19+） |
| Muse Code | `muse login` |
| fx | `fx login` |

## CLI 命令（文档版）

`t3`（server + web）、`t3 serve`（仅 server）、`t3 up`（远程访问）、`t3 service install`（后台服务）、`t3 update` / `t3 doctor` / `t3 uninstall`、`t3 help`、`t3 pair`（连到已运行的 server）、`t3 app [path]`。

## 前提条件

- **Node.js**：只在 `npx` 路径下需要；Pi 需 22.19+
- **git**：仅 Intel Mac 源码构建需要
- **Nix** 2.30+ 且启用 flakes

## 配置位置

文档未给配置路径。provider 的密钥/环境变量在 **Settings → Providers** 里配；超时等覆盖项走 server 环境变量（如 systemd 的 `Environment=`）。

## 一手核对

本机（2026-11-23）实测：`t3 v0.1.11`；数据目录 `~/.t3`，运行时状态在 `~/.t3/userdata`（`settings.json`、`client-settings.json`、`keybindings.json`、`model-manifest.json`、`secrets/` 等）。见 [[entities/t3-cli]]。

## 关联

- [[concepts/t3-code-project-thread-worktree-model]]
- [[concepts/t3-code-permission-modes]]
- [[sources/t3-code-official-site]]
- [[synthesis/Research: T3 Code]]
