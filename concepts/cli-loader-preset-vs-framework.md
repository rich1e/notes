---
title: "loader 预设库 vs spinner 框架"
category: concepts
tags:
  - cli
  - design-patterns
  - open-source
  - concept
sources:
  - "https://github.com/cbmongithub/cli-loaders"
created: 2026-11-12T08:56:06Z
updated: 2026-11-12T09:03:26Z
summary: "cli-loaders 提供数据与最小播放器，不接管生命周期；ora/cli-spinners 一类框架接管 start/succeed/fail。选型取决于你要「复制帧」还是「托管状态」。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-12"
base_confidence: 0.6
provenance:
  extracted: 0.55
  inferred: 0.4
  ambiguous: 0.05
relationships:
  - target: "[[entities/cli-loaders]]"
    type: derived_from
  - target: "[[concepts/cli-loader-keyframe-model]]"
    type: related_to
  - target: "[[concepts/terminal-carriage-return-animation]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-cbmongithub-cli-loaders.md|github-cbmongithub-cli-loaders.md]]"
---

# loader 预设库 vs spinner 框架

> 两者都能转圈，但一个交付**数据**，一个交付**状态机**。

## 两层能力

| 能力 | `cli-loaders` | `ora` / `cli-spinners` 一类框架 |
|---|---|---|
| 帧数据 | ✅ 78 个 loader | ✅ 内置若干 spinner |
| 播放 | ✅ `initCliLoader`（约 20 行） | ✅ 内置 |
| 启动/停止 API | 只返回 interval id | `start()` / `stop()` / `succeed()` / `fail()` |
| 终态图标 | ❌ | ✅ ✔ / ✖ / ⚠ |
| TTY / CI 检测 | ❌ | ✅ 非 TTY 时降级 |
| 颜色 / 前缀文本 | ❌ | ✅ |
| Promise 集成 | ❌ | ✅ 常提供 `oraPromise` 之类 |
| 依赖重量 | 极少（只有数据 + 播放器） | 更大，含终端能力库 |

`cli-loaders` 的能力边界来自它的导出：78 个 `{speed,keyframes}` 与一个 `initCliLoader`，没有状态 API [[references/cli-loaders-api]]。README 的 Special Thanks 也说明部分数据源自 `cli-spinners` [[entities/cli-loaders]]。

## 什么时候选哪个

- **只要帧、想自己控制渲染**：选 `cli-loaders`。例如在已有日志系统里插入一行动画，或把帧复制到 shell 脚本 / 前端组件里 [[skills/cli-loaders-usage]]。
- **要 start/succeed/fail 与 CI 降级**：选框架。自己实现这些，等于把框架重写一遍 [[concepts/cli-loader-preset-vs-framework]] ^[inferred]。

## 一个结构性差异

`cli-loaders` 的「播放器」不知道任务的存在：它只按 interval 轮播字符串，任务结束由调用方 `clearInterval` [[references/cli-loaders-api]]。框架则把「任务生命周期」写进 API，因此能保证终态输出、清理与降级 [[concepts/terminal-carriage-return-animation]] ^[inferred]。

这也是为什么 `cli-loaders` 更像一个**素材库**：它的价值在 78 组帧数据和可复制的网站，而不在运行时 [[entities/cli-loaders]]。

## Related

- [[entities/cli-loaders]] — 项目本体
- [[references/cli-loaders-api]] — 播放器与导出
- [[concepts/cli-loader-keyframe-model]] — 数据模型
- [[concepts/terminal-carriage-return-animation]] — 渲染机制
- [[skills/cli-loaders-usage]] — 使用方式
- [[concepts/spinner-library-design-space]] — 扩展到 rattles 的三轴对照

## Sources

- `_raw/_archived/github-cbmongithub-cli-loaders.md` — gitingest 抓取（2026-11-12）
- https://github.com/cbmongithub/cli-loaders
