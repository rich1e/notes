---
title: "spinner 预设的两种分类法"
category: concepts
tags:
  - cli
  - design-patterns
  - api-design
  - concept
sources:
  - "https://github.com/vyfor/rattles"
  - "https://github.com/cbmongithub/cli-loaders"
created: 2026-11-12T09:01:01Z
updated: 2026-11-12T09:01:01Z
summary: "rattles 按字形家族分 4 类（arrows/ascii/braille/emoji，56 个）；cli-loaders 按形状与运动分 10 类（78 个）。分类轴不同，命名策略也不同。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-12"
base_confidence: 0.68
provenance:
  extracted: 0.85
  inferred: 0.13
  ambiguous: 0.02
relationships:
  - target: "[[entities/rattles]]"
    type: derived_from
  - target: "[[concepts/loader-naming-taxonomy]]"
    type: related_to
  - target: "[[entities/cli-loaders]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-vyfor-rattles.md|github-vyfor-rattles.md]]"
---

# spinner 预设的两种分类法

> 两个库都把预设分组，但一个按**字形家族**分，一个按**形状与运动**分。

## 对照

| 维度 | [[entities/rattles]] | [[entities/cli-loaders]] |
|---|---|---|
| 类别数 | 4 | 10 |
| 预设数 | 56 | 78 |
| 类别 | arrows 2 / ascii 15 / braille 33 / emoji 6 | arrows 5 / bars 5 / circles 6 / dots 17 / emojis 9 / lines 4 / numbers 5 / squares 9 / symbols 4 / togglers 14 |
| 命名 | 描述性 snake_case（`waverows`、`circle_halves`、`dots14`） | `{category}_{n}`（`arrows_1`、`dots_14`） |
| 入口 | `presets::prelude::*` + 每类子模块 | 命名导出 + `cliLoaders` 聚合对象 |

rattles 的类别来自 `src/presets/` 的四个模块 [[references/rattles-api]]；cli-loaders 的类别来自 `src/cli-loaders.ts` 的前缀 [[references/cli-loaders-api]]。

## 分类轴不同

- **rattles 按字形**：arrows（箭头）、ascii（ASCII 字符）、braille（盲文字符）、emoji（表情）。它回答的是「这些帧由什么字符构成」[[concepts/spinner-preset-taxonomy]]。
- **cli-loaders 按形状/运动**：bars（进度条）、circles（圆）、squares（方块）、togglers（开关）等。它回答的是「看起来像什么在动」[[concepts/loader-naming-taxonomy]]。

前者利于统一视觉语言，后者利于按用途检索；两者不互斥，但混用会让命名失去一致性 ^[inferred]。

## 分布观察

rattles 的 56 个预设里 braille 占 33 个（约 59%），ascii 15 个、emoji 6 个、arrows 2 个 [[references/rattles-api]]。braille 字符的像素密度高，适合做细粒度动画；这也解释了它为什么成为默认视觉语言 ^[inferred]。

cli-loaders 的 78 个里 dots 17、togglers 14、emojis 9、squares 9，分布更平均 [[references/cli-loaders-api]]。

## 共同源头

两个库都致谢 `sindresorhus/cli-spinners`；rattles 还额外致谢 `gunnargray-dev/unicode-animations` [[entities/rattles]] [[entities/cli-loaders]]。所以它们的「dots / braille」预设存在同源重叠，但命名与分组各走各的 ^[inferred]。

## Related

- [[concepts/loader-naming-taxonomy]] — `{category}_{n}` 命名法
- [[references/rattles-api]] — rattles 的 preset 模块
- [[references/cli-loaders-api]] — cli-loaders 的导出
- [[entities/rattles]] / [[entities/cli-loaders]] — 两个项目本体

## Sources

- `_raw/_archived/github-vyfor-rattles.md` — gitingest 抓取（2026-11-12）
- `_raw/_archived/github-cbmongithub-cli-loaders.md` — gitingest 抓取（2026-11-12）
- https://github.com/vyfor/rattles
- https://github.com/cbmongithub/cli-loaders
