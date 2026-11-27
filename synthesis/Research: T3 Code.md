---
title: >-
  Research: T3 Code
category: synthesis
tags: [t3-code, ai-agents, cli, workflow, research]
sources:
  - "https://t3.codes"
  - "https://t3.codes/download"
  - "https://github.com/pingdotgg/t3code"
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/install.md"
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md"
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/permission-modes.md"
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/source-control.md"
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/outside-agents.md"
  - "https://github.com/pingdotgg/t3code/blob/main/docs/user/faq.md"
created: 2026-11-23T09:41:41Z
updated: 2026-11-23T09:41:41Z
summary: >-
  T3 Code 使用指南综合：MIT 开源 agent 控制平面，本机跑 Claude Code/Codex 等、多端统一控制，
  四档权限 + worktree/PR 工作流 + 四种远程访问 + MCP 外部接入；含官网与仓库的差异和版本注意事项。
provenance:
  extracted: 0.85
  inferred: 0.12
  ambiguous: 0.03
base_confidence: 0.9
lifecycle: draft
lifecycle_changed: 2026-11-23
tier: core
---

# Research: T3 Code

## Overview

T3 Code 是一个 **MIT 开源的 coding agent 控制平面**：agent（Claude Code、Codex、OpenCode 等）仍在你自己机器上运行，T3 Code 提供一个常驻 server 和桌面 / 网页 / 手机三种客户端，把「多开终端」变成「一个控制台」。它不卖模型、不转售 token，能力完全来自你已登录的 agent CLI。

本页回答「怎么用」：先讲最短上手路径，再讲四个核心机制（线程模型、权限、worktree/PR、远程），最后列出来源的矛盾与版本注意点。

## 最短上手路径

1. **在要跑 agent 的机器上装 T3 Code**
   ```sh
   curl -fsSL https://t3.codes/install.sh | sh    # 或桌面 app / brew --cask t3-code
   ```
2. **确认至少一个 agent 已登录**（如 `claude auth login` 或 `codex login`），且在该机器 PATH 上
3. **启动** `t3`（起 server + 打开 web app）；或打开桌面 app
4. **加项目**：把文件夹拖进侧边栏，或 `t3 project add <path>`
5. **开 thread**：选 provider / 模型 / 权限模式 / workspace，发第一条消息
6. **审阅与提交**：看 turn diff → commit / push / 开 PR
7. **（可选）远程**：`t3 up` 选 T3 Connect / LAN / Tailscale

## Key Findings

- **模型不是 T3 提供的**：它只是外壳，驱动你本机已登录的 agent CLI ^[来自 [[sources/t3-code-docs-faq]]]
- **一个 server 支撑所有客户端**：状态在 server，桌面/网页/手机看到同一批 thread ^[来自 [[sources/t3-code-github-readme]]]
- **初始默认权限是 Full access**，这是使用时最先要改的设置 ^[来自 [[sources/t3-code-docs-permission-modes]]]
- **每 thread 可独立 worktree**，一个 turn 的 diff 只算该 turn 的改动 ^[来自 [[sources/t3-code-docs-source-control]]]
- **merge 只认「最后读过的 commit」**，规避读后变更的竞态 ^[来自 [[sources/t3-code-docs-source-control]]]
- **四种远程模式各有信任边界**：Connect（账号）/ LAN（配对码）/ Tailscale（tailnet）/ SSH ^[来自 [[sources/t3-code-docs-remote-access]]]
- **T3 本身也暴露 MCP server**，可被 Claude Code / Codex / ChatGPT 反向调用，但线程内工具不可用 ^[来自 [[sources/t3-code-docs-outside-agents]]]
- **免费**：T3 Code 免费，T3 Connect 免费 3 台机器 ^[来自 [[sources/t3-code-official-site]]]

## Core Concepts

- [[concepts/t3-code-project-thread-worktree-model]] — project / thread / worktree 三层组织，一个 server 多客户端
- [[concepts/t3-code-permission-modes]] — Supervised / Auto-accept / Auto / Full access 四档，provider 支持不等价
- [[concepts/t3-code-worktree-pr-workflow]] — worktree → turn diff → commit/push/PR → stacked PR
- [[concepts/t3-code-remote-access-modes]] — 四种远程模式、配对、scope、headless
- [[concepts/t3-code-outside-agent-mcp-bridge]] — 外部 agent 通过 MCP 反向驱动 T3
- [[concepts/t3-code-composer-keybindings-and-sidebar]] — 五个选择器快捷键、侧边栏分组、Cmd+K 搜索

## Entities & Tools

- [[entities/t3-code]] — 产品本体：MIT、pingdotgg、v0.1.11、免费
- [[entities/t3-cli]] — `t3` 子命令全表、常用参数、`~/.t3` 目录结构
- [[entities/t3-connect]] — 云中转服务与容量限制

## 来源矛盾与版本注意

1. **支持的 agent 数不一致**：官网列 6 个，README 列 11 个 + 任意 ACP agent。以 README 为准，官网更新滞后 ^[ambiguous]
2. **`t3 workflow` 在文档里有、本地 v0.1.11 没有**：`docs/user/workflows.md` 描述了 `t3 workflow start/list/show`，但本机 `t3 --help` 没有 `workflow` 子命令，且 app 包内检索不到 `workflowsEnabled`。推断为文档领先于发布版本，或需新版/实验室开关 ^[ambiguous]
3. **文档举的 `composer.md` 等页面存在但未逐页核**：本页对 composer 的描述来自 keybindings 与 thread-sidebar 两篇
4. **「500,000 devs」是营销口径**，无第三方核验 ^[ambiguous]
5. **Grok 命名**：官网叫 Grok CLI，README 叫 Grok Build

## 本机观察（2026-11-23）

- `t3 v0.1.11`；应用包 `com.t3tools.t3code`
- `t3 status --json`：后台服务未安装、T3 Connect 已启用、LAN 未启用
- `~/.t3/userdata/settings.json` 的 `providerInstances` 现有 `opencode` 与 `codex` 两项 —— 即本机同时接了两种 agent
- 数据目录与 CLI 细节见 [[entities/t3-cli]]

## 使用建议（针对本 vault 场景）

- 权限默认改 **Supervised**；跑本 vault 这类大量文件改写的仓库尤其如此（对比 [[concepts/safe-destroy-by-default]] 的思路）
- 用 worktree 隔离实验性 ingest，避免污染主分支
- 跨设备用 **T3 Connect**；纯本机不需要账号
- 把 `t3 thread start --wait` 当脚本化入口，比在 UI 里等更可控

## Sources Consulted

- [[sources/t3-code-official-site]]
- [[sources/t3-code-github-readme]]
- [[sources/t3-code-docs-install]]
- [[sources/t3-code-docs-remote-access]]
- [[sources/t3-code-docs-permission-modes]]
- [[sources/t3-code-docs-source-control]]
- [[sources/t3-code-docs-outside-agents]]
- [[sources/t3-code-docs-faq]]
