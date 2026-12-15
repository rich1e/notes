---
title: "rattles API 速查"
category: references
tags:
  - rust
  - cli
  - reference
  - api-design
sources:
  - "https://github.com/vyfor/rattles"
created: 2026-11-12T09:01:01Z
updated: 2026-11-12T09:01:01Z
summary: "Rattle trait、Rattler / TickedRattler 的方法集、rattle! 宏的四种形式、Size 与 std/no_std 特性开关；含空帧、间隔下限与方向反转的边界行为。"
tier: core
lifecycle: draft
lifecycle_changed: "2026-11-12"
base_confidence: 0.85
provenance:
  extracted: 0.95
  inferred: 0.05
  ambiguous: 0.0
relationships:
  - target: "[[entities/rattles]]"
    type: derived_from
  - target: "[[concepts/rattler-drive-modes]]"
    type: related_to
  - target: "[[skills/rattles-usage]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-vyfor-rattles.md|github-vyfor-rattles.md]]"
---

# rattles API 速查

> 全部来自 crate 0.3.1 的 `src/lib.rs`、`timed.rs`、`ticked.rs`、`macros.rs` 与 `size.rs`。

## `Rattle` trait

```rust
pub trait Rattle: Copy + Default {
    const SIZE: Size;
    const INTERVAL: Duration;
    const FRAMES: &'static [&'static [&'static str]];
}
```

三个编译期常量：尺寸、默认间隔、帧集合 [[references/rattles-api]]。`FRAMES` 是「帧数组」，每个帧又是一组字符串（行）——类型上支持多行帧 [[concepts/spinner-frame-model]]。

## `Rattler<T, REVERSED>`（无状态 / 时间驱动）

`Rattler` 只保存 `interval_ms` 与 `offset`，不保存当前帧 [[references/rattles-api]]。主要方法：

| 方法 | 作用 | 需要 std |
|---|---|---|
| `new()` / `with_offset(n)` | 构造 | 否 |
| `frame(index)` / `frames(index)` | 按序号取帧 | 否 |
| `frame_at(elapsed)` / `frames_at(elapsed)` | 按外部时钟取帧 | 否 |
| `current_frame()` / `current_frames()` / `index()` | 用全局时钟取帧 | **是** |
| `set_interval(d)` / `offset(n)` / `reverse()` | 链式配置 | 否 |
| `into_ticked()` | 转成有状态播放器 | 否 |
| `Iterator::next()` | 每次取当前帧 | **是** |

## `TickedRattler<T, REVERSED>`（有状态 / 手动推进）

保存 `current` 索引，调用方负责调用 `tick()` [[references/rattles-api]]：

| 方法 | 作用 |
|---|---|
| `tick()` / `tick_by(n)` | 前进一帧 / n 帧 |
| `reset()` | 回到第 0 帧 |
| `current_frame()` / `current_frames()` / `index()` | 读取当前帧 |
| `into_timed()` | 转回时间驱动 |
| `Iterator::next()` | 每次 `tick()` 并返回帧 |

## `rattle!` 宏

四种形式 [[references/rattles-api]]：

```rust
rattle!(Type, ctor, width, interval_ms, [frames...]);
rattle!(Type, ctor, (width, height), interval_ms, [frames...]);
rattle!(Type, ctor, width, interval_ms, FRAMES_PATH);
rattle!(Type, ctor, (width, height), interval_ms, FRAMES_PATH);
```

宏生成一个 `pub struct Type`（实现 `Rattle`）和一个 `pub fn ctor() -> Rattler<Type>` [[references/rattles-api]]。内联字面量形式会把每个字符串包成单行帧；要写多行帧需要传入 `FRAMES_PATH` [[references/rattles-api]] ^[inferred]。

## `Size`

```rust
pub struct Size { pub width: usize, pub height: usize }
```

默认 `1 × 1` [[references/rattles-api]]。宏的四参形式允许显式指定宽高；仓库内所有预设都用单宽度形式，因此 `height = 1` [[references/rattles-api]]。

## 边界行为

- **空帧**：`len = 0` 时所有取帧方法返回空切片，索引为 0，不 panic [[references/rattles-api]]。
- **间隔下限**：`set_interval` 与构造时都把毫秒数 `.max(1)`，0ms 会变成 1ms [[references/rattles-api]]。
- **offset**：对帧数取模；空帧时归零 [[references/rattles-api]]。
- **reverse**：通过 const generic `REVERSED` 在编译期切换，索引按 `len - 1 - index` 反转 [[references/rattles-api]]。
- **时间→索引**：`(elapsed / interval.max(1)) % len`，纯函数，无累积误差 [[references/rattles-api]]。

## Features

- `default = ["std"]`；`std = []` [[references/rattles-api]]。
- 关闭 `std` 后 crate 进入 `no_std`，全局时钟与 `Rattler` 的 `current_*` / `Iterator` 实现消失，其余方法保留 [[concepts/no-std-spinner-design]]。

## Related

- [[entities/rattles]] — 项目本体
- [[concepts/rattler-drive-modes]] — 四种驱动方式
- [[concepts/spinner-frame-model]] — 帧形状
- [[skills/rattles-usage]] — 用法
- [[skills/ratatui-spinner-integration]] — ratatui 集成

## Sources

- `_raw/_archived/github-vyfor-rattles.md` — gitingest 抓取（2026-11-12）
- https://github.com/vyfor/rattles
