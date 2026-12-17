---
title: "magpie docs/ 目录清点快照（27 文件 + 互链图）"
category: sources
tags: [magpie, ai-coding, documentation]
sources:
  - "repo:github.com/yetone/magpie"
repo: "github.com/yetone/magpie"
created: 2026-12-17T06:40:00Z
updated: 2026-12-17T06:40:00Z
summary: "magpie docs/ 的机器清点：27 个文件的规模、互链出/入度、19 个子系统是否都被 README 收录。"
---

# magpie docs/ 清点快照

> 2026-12-17，checkout `e10b0f3`，`docs/` 全量。脚本解析 `](*.md)` 链接得到互链图。

## 一、规模与互链

| 文件 | 行 | 大小 | 出链 | 入链 |
|---|---:|---:|---:|---:|
| `code-standards.md` | 333 | 39 KB | 2 | 3 |
| `contributors.md` | 126 | 11 KB | 1 | 0 |
| `integrating.md` | 216 | 12 KB | 1 | 1 |
| `reference.md` | 5,687 | 370 KB | 7 | 5 |
| `session-relocation.md` | 60 | 3 KB | 0 | 1 |
| `subsystems/README.md` | 53 | 5 KB | 19 | 1 |
| `subsystems/agent-wiring.md` | 679 | 557 KB | 2 | 7 |
| `subsystems/artifacts.md` | 1,214 | 74 KB | 1 | 4 |
| `subsystems/claude-subscription-bridge.md` | 3,390 | 212 KB | 5 | 8 |
| `subsystems/fast-tools.md` | 119 | 7 KB | 0 | 1 |
| `subsystems/gateway-middleware.md` | 74 | 18 KB | 5 | 5 |
| `subsystems/gateway-request-hooks.md` | 260 | 16 KB | 2 | 4 |
| `subsystems/gateway-routing.md` | 5,994 | 1234 KB | 13 | 10 |
| `subsystems/gateway-sessions.md` | 2,824 | 182 KB | 5 | 8 |
| `subsystems/gui-shell.md` | 3,140 | 398 KB | 9 | 6 |
| `subsystems/library.md` | 310 | 365 KB | 10 | 7 |
| `subsystems/mcp-router.md` | 80 | 76 KB | 6 | 8 |
| `subsystems/memory.md` | 1,001 | 62 KB | 2 | 4 |
| `subsystems/plugin-runtime.md` | 585 | 75 KB | 6 | 5 |
| `subsystems/plugin-tools.md` | 71 | 17 KB | 5 | 6 |
| `subsystems/provider-plugins.md` | 781 | 254 KB | 6 | 12 |
| `subsystems/providers-accounts.md` | 1,419 | 560 KB | 9 | 7 |
| `subsystems/skill-router.md` | 51 | 20 KB | 3 | 4 |
| `subsystems/sync-backup.md` | 1,346 | 86 KB | 4 | 6 |
| `subsystems/tui-driving.md` | 216 | 12 KB | 1 | 2 |
| `translating.md` | 283 | 15 KB | 1 | 0 |

合计 md 文件 26 个；非 md 资产 1 个（`screenshots/font-settings.png`）。

## 二、收录完整性

`subsystems/README.md` 的表格收录 19 个条目，`subsystems/*.md` 实有 19 个（不含 README）——**无遗漏、无多余**。

## 三、docs 内部入链为 0 的文件

`contributors.md`、`translating.md`。它们的入口不在 docs 内部，而在根 `AGENTS.md` 的路由表。

## 四、`subsystems/README.md` 的三段流程

1. **Maintain a reference** — 变更触及职责/接口/状态转换/运行时路径/兼容规则/失败行为时，同一个 PR 内更新对应参考；纯内部重构不需要改散文。
2. **Describe a PR's semantic changes** — 逐个子系统说明可观察变化、触发条件、before/after、接口与兼容性影响，并链接实现与验证证据。
3. **Review a change** — 定位真实运行时路径 → 对比 base/head → 检查契约是否进了对应参考、源码链接是否仍解析 → 检查所引测试是否真的覆盖该行为。
