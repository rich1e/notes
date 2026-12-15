---
title: "在 Rust 项目里使用 rattles"
category: skills
tags:
  - rust
  - cli
  - skill
sources:
  - "https://github.com/vyfor/rattles"
created: 2026-11-12T09:01:01Z
updated: 2026-11-12T09:01:01Z
summary: "cargo add 后用一个循环渲染 current_frame；支持改间隔、反转、偏移与自定义 rattle! 宏；no_std 时改用 frame_at / frame(n) / tick。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-12"
base_confidence: 0.72
provenance:
  extracted: 0.85
  inferred: 0.13
  ambiguous: 0.02
relationships:
  - target: "[[references/rattles-api]]"
    type: derived_from
  - target: "[[concepts/rattler-drive-modes]]"
    type: related_to
  - target: "[[skills/ratatui-spinner-integration]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-vyfor-rattles.md|github-vyfor-rattles.md]]"
---

# 在 Rust 项目里使用 rattles

> 最短路径：`cargo add rattles`，拿一个预设，循环打印 `current_frame()`。

## 1. 安装

```sh
cargo add rattles
```

[[entities/rattles]]

## 2. 最小示例

```rust
use std::{io::Write, time::Duration};
use rattles::presets::prelude as presets;

fn main() {
    let rattle = presets::waverows();

    loop {
        print!("\r{}", rattle.current_frame());
        std::io::stdout().flush().unwrap();
        std::thread::sleep(Duration::from_millis(20));
    }
}
```

[[entities/rattles]]

三个细节：

- `current_frame()` 需要 `std` feature；它内部读全局时钟 [[references/rattles-api]]。
- 必须 `flush()`，否则帧会攒在缓冲区里 [[entities/rattles]] ^[inferred]。
- 循环的 `sleep(20ms)` 与 spinner 的 `INTERVAL`（waverows 默认 80ms）是两回事：每 20ms 查询一次，每 80ms 才会换一帧 [[references/rattles-api]]。

## 3. 配置

```rust
let rattle = presets::waverows()
    .set_interval(Duration::from_millis(100))
    .reverse()
    .offset(3);
```

- `set_interval`：改间隔，内部 `max(1ms)` [[references/rattles-api]]。
- `reverse`：编译期切换 `REVERSED`，索引反转 [[references/rattles-api]]。
- `offset`：起始帧偏移，对帧数取模；多个 spinner 并排时用来错开相位 [[references/rattles-api]]。

## 4. 自定义帧

```rust
rattle!(
    Custom,
    custom,
    1,
    100,
    ["⣾", "⣷", "⣯", "⣟", "⣻", "⣽"]
);
```

宏生成 `Custom` 类型与 `custom()` 构造函数，返回 `Rattler<Custom>` [[references/rattles-api]]。

## 5. 没有 std 时

```sh
cargo add rattles --no-default-features
```

然后三选一 [[concepts/no-std-spinner-design]]：

```rust
rattle.frame_at(elapsed);          // 外部时钟
rattle.frame(index);               // 帧序号
let mut r = presets::dots().into_ticked(); r.tick(); r.current_frame(); // 手动
```

## 常见坑

1. **忘了 `flush`**：`print!` 不带换行，缓冲不刷就没有动画 [[entities/rattles]] ^[inferred]。
2. **stop 之后没换行**：帧停在原地，后续输出接在同一行 [[concepts/terminal-carriage-return-animation]]。
3. **用 `current_frame()` 取多行帧**：它只返回第一行，多行要用 `current_frames()` [[references/rattles-api]]。
4. **在 `no_std` 下调用 `current_frame()`**：方法不存在，编译期就会报错 [[references/rattles-api]]。

## Related

- [[references/rattles-api]] — 完整方法集
- [[concepts/rattler-drive-modes]] — 四种驱动方式
- [[concepts/no-std-spinner-design]] — no_std 约束
- [[skills/ratatui-spinner-integration]] — 在 TUI 里用
- [[entities/rattles]] — 项目本体

## Sources

- `_raw/_archived/github-vyfor-rattles.md` — gitingest 抓取（2026-11-12）
- https://github.com/vyfor/rattles
