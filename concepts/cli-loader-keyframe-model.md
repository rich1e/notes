---
title: "CLI loader 的 keyframe 模型"
category: concepts
tags:
  - cli
  - animation
  - design-patterns
  - concept
sources:
  - "https://github.com/cbmongithub/cli-loaders"
created: 2026-11-12T08:56:06Z
updated: 2026-11-12T09:03:26Z
summary: "把 loader 抽象成 {speed, keyframes[]} 两个字段：渲染器只按间隔轮播字符串，数据与播放分离；78 个 loader 是同一模型的不同数据，速度集中在 80–120ms。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-12"
base_confidence: 0.7
provenance:
  extracted: 0.82
  inferred: 0.16
  ambiguous: 0.02
relationships:
  - target: "[[entities/cli-loaders]]"
    type: derived_from
  - target: "[[references/cli-loaders-api]]"
    type: related_to
  - target: "[[concepts/terminal-carriage-return-animation]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-cbmongithub-cli-loaders.md|github-cbmongithub-cli-loaders.md]]"
---

# CLI loader 的 keyframe 模型

> `cli-loaders` 的全部 78 个 loader，本质上只是同一个二元组的 78 组取值：**速度 + 帧序列**。

## 模型

每个 loader 是一个对象 [[references/cli-loaders-api]]：

```ts
{
  speed: 100,
  keyframes: ['←', '↖', '↑', '↗', '→', '↘', '↓', '↙'],
}
```

- `speed`：毫秒/帧，决定播放节奏。
- `keyframes`：字符串数组，决定视觉内容；播放器只做 `index = (index + 1) % length` 循环 [[references/cli-loaders-api]]。

**数据与播放分离**是这个模型的核心：新增一个 loader 不需要写渲染代码，只需加一组数据 [[entities/cli-loaders]] ^[inferred]。

## 速度分布（78 个 loader）

从 `src/cli-loaders.ts` 统计 [[references/cli-loaders-api]]：

| speed | 数量 |
|---|---|
| 80 | 24 |
| 100 | 22 |
| 120 | 10 |
| 200 | 6 |
| 50 | 4 |
| 300 | 3 |
| 70 / 180 | 各 2 |
| 250 / 400 / 17 | 各 1 |

绝大多数落在 80–120ms，即每秒 8–12 帧；17ms 的 `bars_3` 是明显的异类，接近 60fps [[references/cli-loaders-api]] ^[inferred]。这组分布说明：作者把「看起来顺滑」的默认值收敛在一个窄区间，而不是让每个 loader 自由设定 ^[inferred]。

## 数据与查找

v3.0.0 的改动点之一是「常量时间访问对象 + tree shaking」[[entities/cli-loaders]]：78 个 loader 以命名导出存在，按名查找走对象属性，而不是遍历列表 [[references/cli-loaders-api]]。`cliLoaders` 聚合对象同时导出，便于 `cliLoaders[name]` 的动态访问 [[references/cli-loaders-api]]。

## 模型的边界

- **没有状态**：只有「第几帧」，没有 progress / percent / done 的概念 [[references/cli-loaders-api]]。
- **没有宽度约束**：keyframes 长度不一，覆盖写会留下残影 [[concepts/terminal-carriage-return-animation]]。
- **没有颜色**：帧是纯字符串，颜色需要调用方自己包 ANSI 转义 [[references/cli-loaders-api]] ^[inferred]。

所以它是「视觉数据模型」，不是「任务状态模型」；后者属于 `ora` 一类框架 [[concepts/cli-loader-preset-vs-framework]]。

## Related

- [[entities/cli-loaders]] — 项目本体
- [[references/cli-loaders-api]] — 播放器实现
- [[concepts/terminal-carriage-return-animation]] — 渲染机制与残影
- [[concepts/cli-loader-preset-vs-framework]] — 与状态型框架的分工
- [[concepts/loader-naming-taxonomy]] — 78 个 loader 如何命名
- [[concepts/spinner-frame-model]] — 对照：rattles 的帧是字符串矩阵 + Size

## Sources

- `_raw/_archived/github-cbmongithub-cli-loaders.md` — gitingest 抓取（2026-11-12）
- https://github.com/cbmongithub/cli-loaders
