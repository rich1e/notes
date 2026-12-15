---
title: "rattles（vyfor）"
category: entities
tags:
  - rust
  - cli
  - open-source
  - entity
sources:
  - "https://github.com/vyfor/rattles"
created: 2026-11-12T09:01:01Z
updated: 2026-11-12T09:01:01Z
summary: "Rust 终端 spinner/throbber 库：零依赖、no_std 友好、56 个预设（arrows/ascii/braille/emoji），把「时钟」交给调用方，自己只提供帧数据与播放器。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-12"
base_confidence: 0.78
provenance:
  extracted: 0.9
  inferred: 0.08
  ambiguous: 0.02
relationships:
  - target: "[[concepts/rattler-drive-modes]]"
    type: uses
  - target: "[[references/rattles-api]]"
    type: related_to
  - target: "[[entities/cli-loaders]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-vyfor-rattles.md|github-vyfor-rattles.md]]"
---

# rattles（vyfor）

> 一个 Rust 的终端 spinner / throbber 库，卖点不是预设数量，而是**把时间与输出都交给调用方**。

## 是什么

`vyfor/rattles` 的自我描述是「Minimal, dependency-free terminal spinner/throbber library for Rust. It makes no assumptions about how the output will be used.」[[entities/rattles]] ^[原文出自 README]。仓库用 `master` 作为默认分支，双许可 MIT OR Apache-2.0，crate 版本 0.3.1 [[entities/rattles]]。

它不是「装一个 spinner 然后 start/stop」的框架，而是三层很薄的原语：一个 `Rattle` trait 描述帧数据，两个播放器（有状态的 `TickedRattler` / 无状态的 `Rattler`），以及一个生成自定义 rattle 的宏 [[references/rattles-api]]。

## 关键事实

| 项 | 值 |
|---|---|
| 语言 / 版本 | Rust，crate 0.3.1，edition 2024 |
| 许可 | MIT OR Apache-2.0 |
| 依赖 | 运行时零依赖；dev-deps 只有 crossterm / ratatui |
| no_std | 支持 `no_std` 与 `no-std::no-alloc` 分类；默认 `std` feature |
| 预设 | 56 个：arrows 2 / ascii 15 / braille 33 / emoji 6 |
| 示例 | `ratatui` / `no_std` / `showcase` 三个 |
| 来源致谢 | `cli-spinners`、`unicode-animations` |

来源：`Cargo.toml`、`src/presets/` 与 gitingest 快照 [[references/rattles-api]]。

## 设计脉络

它与 [[entities/cli-loaders]] 同源：两者的部分帧数据都来自 sindresorhus 的 `cli-spinners` [[entities/rattles]]。差别在抽象层：

- `cli-loaders` 固定了「用 `setInterval` 播放、写 stdout」这两件事 [[concepts/terminal-carriage-return-animation]]。
- `rattles` 把这两件事都参数化：你可以用全局时钟、外部时钟、帧序号或手动 tick 驱动，输出完全由调用方决定 [[concepts/rattler-drive-modes]]。

因此它能在 `no_std` 环境里工作：没有全局时钟，就不提供 `current_frame()`，改用 `frame_at(elapsed)` [[concepts/no-std-spinner-design]]。

## 仓库结构

```
src/
├── lib.rs        # Rattle trait + re-exports + prelude
├── ticked.rs     # TickedRattler（有状态）
├── timed.rs      # Rattler（无状态，时间驱动）
├── clock.rs      # std 下的全局 Instant
├── size.rs       # Size { width, height }
├── macros.rs     # rattle! 宏
├── util.rs       # 方向反转与时间→帧索引
└── presets/      # arrows / ascii / braille / emoji
```

来源：gitingest 快照 [[references/rattles-api]]。

## 与 vault 的关系

- 与 [[entities/cli-loaders]] 构成「JS 素材库 vs Rust 原语库」的对照 [[concepts/spinner-library-design-space]]。
- 帧模型比 cli-loaders 的 `string[]` 更一般：类型上支持多行帧 [[concepts/spinner-frame-model]]。
- 与 `ratatui` 的集成见 [[skills/ratatui-spinner-integration]]。

## Open Questions

- 多行帧（`FRAMES: &[&[&str]]`）在仓库内没有预设使用，是留给用户扩展的接口还是尚未落地的能力？[[references/rattles-api]]
- `frame_at(elapsed)` 在系统时钟回拨时会怎样？`Rattler` 本身不保存时间，理论上由调用方决定 [[concepts/rattler-drive-modes]]。
- 56 个预设里 braille 占 33 个，是否意味着作者把 braille 当作默认视觉语言？[[concepts/spinner-preset-taxonomy]]

## Related

- [[references/rattles-api]] — trait、播放器与宏
- [[concepts/rattler-drive-modes]] — 四种驱动方式
- [[concepts/spinner-frame-model]] — 帧的数据形状
- [[concepts/no-std-spinner-design]] — no_std 约束
- [[entities/cli-loaders]] — 同源的 JS 实现
- [[skills/rattles-usage]] — 上手

## Sources

- `_raw/_archived/github-vyfor-rattles.md` — gitingest 抓取（20 文件 / 约 16k tokens，2026-11-12；存档快照）
- https://github.com/vyfor/rattles
