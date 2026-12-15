---
title: "no_std 环境下的 spinner 设计"
category: concepts
tags:
  - rust
  - cli
  - programming
  - concept
sources:
  - "https://github.com/vyfor/rattles"
created: 2026-11-12T09:01:01Z
updated: 2026-11-12T09:01:01Z
summary: "no_std 下没有全局时钟与标准库 I/O，rattles 用 feature 开关剥掉 std 专属方法，让调用方用外部时间、帧序号或手动 tick 驱动；零依赖、无堆分配。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-12"
base_confidence: 0.7
provenance:
  extracted: 0.82
  inferred: 0.16
  ambiguous: 0.02
relationships:
  - target: "[[entities/rattles]]"
    type: derived_from
  - target: "[[concepts/rattler-drive-modes]]"
    type: related_to
  - target: "[[references/rattles-api]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-vyfor-rattles.md|github-vyfor-rattles.md]]"
---

# no_std 环境下的 spinner 设计

> `rattles` 的 `no_std` 支持不是「移植」，而是**把 std 专属能力做成可选层**。

## 开关

`lib.rs` 第一行就是条件 `no_std` [[references/rattles-api]]：

```rust
#![cfg_attr(not(feature = "std"), no_std)]
```

`Cargo.toml` 里 `default = ["std"]`，`std = []` [[references/rattles-api]]。关闭默认特性后 crate 进入 `no_std`，并落进 crates.io 的 `no-std` 与 `no-std::no-alloc` 分类 [[entities/rattles]]。

## 没有 std 时消失的东西

- `clock` 模块（`LazyLock<Instant>` 的全局时钟）只在 `std` 下编译 [[references/rattles-api]]。
- `Rattler::current_frame()` / `current_frames()` / `index()` 与它的 `Iterator` 实现都带 `#[cfg(feature = "std")]` [[references/rattles-api]]。

保留下来的核心是：`frame(index)`、`frame_at(elapsed)`、`Size`、`interval`、`offset`、`reverse`、`into_ticked()` [[references/rattles-api]]。

## 三种替代驱动

README 给出三条路 [[entities/rattles]]：

1. **外部时钟**：`rattle.frame_at(elapsed)`，时间由调用方提供。
2. **帧序号**：`rattle.frame(n)`，完全无时间概念。
3. **手动 tick**：`presets::dots().into_ticked()`，调用方持有状态并 `tick()`。

这三条正好对应 [[concepts/rattler-drive-modes]] 里的后三种方式。

## 零分配

`FRAMES` 是 `&'static` 静态数据，`Size` 是 Copy 值，播放器只保存 `u64` 与 `usize` [[references/rattles-api]]。没有 `Vec`、没有 `Box`，所以能在 `no-alloc` 环境里工作 [[entities/rattles]] ^[inferred]。

## 设计教训

把「时间源」从「动画数据」里拆出来，`no_std` 支持几乎是免费的：不需要条件编译动画逻辑，只需要条件编译**取时间**的那一小块 [[concepts/rattler-drive-modes]] ^[inferred]。

反例是 `cli-loaders` 一类实现：`setInterval` 与 `process.stdout` 写死在播放器里，换到无 Node 的环境就只能复用帧数据 [[concepts/cli-loader-keyframe-model]]。

## Related

- [[concepts/rattler-drive-modes]] — 四种驱动方式
- [[references/rattles-api]] — feature 与方法可见性
- [[entities/rattles]] — 项目本体
- [[concepts/cli-loader-keyframe-model]] — 对照：数据与播放耦合的实现

## Sources

- `_raw/_archived/github-vyfor-rattles.md` — gitingest 抓取（2026-11-12）
- https://github.com/vyfor/rattles
