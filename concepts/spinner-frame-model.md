---
title: "spinner 的帧模型：从字符串到多行矩阵"
category: concepts
tags:
  - cli
  - animation
  - design-patterns
  - rust
  - concept
sources:
  - "https://github.com/vyfor/rattles"
  - "https://github.com/cbmongithub/cli-loaders"
created: 2026-11-12T09:01:01Z
updated: 2026-11-12T09:01:01Z
summary: "cli-loaders 的帧是 string[]；rattles 的帧是 &[&str] 数组外加 Size(width,height)，类型上支持多行/多列动画；inline 宏只生成单行帧，多行需路径形式。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-12"
base_confidence: 0.65
provenance:
  extracted: 0.7
  inferred: 0.27
  ambiguous: 0.03
relationships:
  - target: "[[entities/rattles]]"
    type: derived_from
  - target: "[[concepts/cli-loader-keyframe-model]]"
    type: related_to
  - target: "[[references/rattles-api]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-vyfor-rattles.md|github-vyfor-rattles.md]]"
---

# spinner 的帧模型：从字符串到多行矩阵

> 同样是「一组帧」，两个库对帧的形状做了不同假设：一个是字符串列表，一个是字符串矩阵。

## 两种形状

| 库 | 帧类型 | 一帧是什么 | 尺寸信息 |
|---|---|---|---|
| [[entities/cli-loaders]] | `keyframes: string[]` | 一个字符串 | 无 |
| [[entities/rattles]] | `FRAMES: &'static [&'static [&'static str]]` | 一组字符串（行） | `Size { width, height }` |

`cli-loaders` 的播放器只写 `keyframes[index]` [[references/cli-loaders-api]]；`rattles` 的 `current_frames()` 返回整行切片，`current_frame()` 只取第一行 [[references/rattles-api]]。

## 多行帧怎么来

`rattle!` 宏有两条路径 [[references/rattles-api]]：

- **内联字面量**：`rattle!(T, f, 1, 80, ["⠋", "⠙"])`。宏把每个字符串包成 `&[$frame]`，所以**每一帧只有一行** [[references/rattles-api]]。
- **路径形式**：`rattle!(T, f, (width, height), 80, FRAMES_PATH)`。直接把一个静态矩阵交给 `FRAMES`，此时一帧可以有多行 [[references/rattles-api]]。

也就是说：**类型支持多行，但仓库里的 56 个预设全部走内联形式，因此都是单行帧** [[references/rattles-api]] ^[inferred]。多行是留给调用方的扩展点，而不是现成能力 ^[inferred]。

## `Size` 解决什么问题

`Size { width, height }` 让调用方在渲染前就知道要预留多少空间 [[references/rattles-api]]。在 `ratatui` 里这直接对应布局约束：知道 spinner 占 1 行还是 3 行，才能在 `Layout` 里分配 `Constraint::Length(n)` [[skills/ratatui-spinner-integration]]。

`cli-loaders` 没有尺寸信息，宽度只能靠调用方观察帧字符串得出 [[concepts/cli-loader-keyframe-model]]。

## 宽度残留的共性

两个库都没有强制「所有帧等宽」：cli-loaders 靠调用方补齐，rattles 的 `Size.width` 是声明值，不会自动截断或填充 [[concepts/terminal-carriage-return-animation]] ^[inferred]。多行帧的残留问题更复杂：短帧覆盖时，不只是行尾，整行都可能留下上一帧的内容 ^[inferred]。

## Related

- [[concepts/cli-loader-keyframe-model]] — 字符串帧模型
- [[references/rattles-api]] — `Rattle` trait 与宏
- [[concepts/terminal-carriage-return-animation]] — 覆盖写与残留
- [[skills/ratatui-spinner-integration]] — 尺寸如何进入布局
- [[entities/rattles]] — 项目本体

## Sources

- `_raw/_archived/github-vyfor-rattles.md` — gitingest 抓取（2026-11-12）
- `_raw/_archived/github-cbmongithub-cli-loaders.md` — gitingest 抓取（2026-11-12）
- https://github.com/vyfor/rattles
- https://github.com/cbmongithub/cli-loaders
