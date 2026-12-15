---
title: "rattler 的四种驱动方式"
category: concepts
tags:
  - rust
  - cli
  - animation
  - concept
sources:
  - "https://github.com/vyfor/rattles"
created: 2026-11-12T09:01:01Z
updated: 2026-11-12T09:01:01Z
summary: "帧可以由全局时钟、外部时钟、帧序号或手动 tick 驱动；时钟归谁所有决定了能否 no_std、是否可重放，以及多个消费者能否同时读取。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-12"
base_confidence: 0.72
provenance:
  extracted: 0.7
  inferred: 0.27
  ambiguous: 0.03
relationships:
  - target: "[[references/rattles-api]]"
    type: derived_from
  - target: "[[concepts/no-std-spinner-design]]"
    type: related_to
  - target: "[[skills/ratatui-spinner-integration]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-vyfor-rattles.md|github-vyfor-rattles.md]]"
---

# rattler 的四种驱动方式

> `rattles` 的核心设计不是「怎么转」，而是**「谁来提供时间」**。同一个帧数据，有四种驱动方式。

## 四种方式

| 方式 | API | 时钟归谁 | 状态 | 典型场景 |
|---|---|---|---|---|
| 全局时钟 | `rattle.current_frame()` | 库（`std` 下的 `LazyLock<Instant>`） | 无状态 | 普通 CLI 循环 |
| 外部时钟 | `rattle.frame_at(elapsed)` | 调用方 | 无状态 | 游戏循环、`no_std`、自定义时钟 |
| 帧序号 | `rattle.frame(n)` | 无 | 无状态 | 按索引渲染、测试、并排展示 |
| 手动 tick | `rattle.into_ticked(); rattle.tick()` | 调用方 | **有状态** | 事件驱动、逐帧调试 |

四者共享同一份 `FRAMES` 数据 [[references/rattles-api]]。

## 无状态播放器为什么重要

`Rattler` 只保存 `interval_ms` 与 `offset`，不保存当前帧；帧是 `(elapsed / interval) % len` 的纯函数 [[references/rattles-api]]。这带来三个后果 ^[inferred]：

1. **没有累积误差**：掉帧、暂停、恢复都不会让动画越走越偏，因为它从不「累加」。
2. **可以多消费者**：同一个 `Rattler` 可以被状态栏、日志、测试同时查询，各自拿到同一时刻的帧。
3. **可以回溯**：给定任意 `elapsed`，能重放当时那一帧，适合截图与调试。

代价是每次取帧都要算一次除法与取模，但这是常数级开销 [[references/rattles-api]]。

## 有状态播放器补什么

`TickedRattler` 保存 `current`，`tick()` 才前进一帧 [[references/rattles-api]]。它适合两种情况：

- **没有时钟**：`no_std` 或事件驱动环境里，时间由外部事件隐含。
- **需要精确步进**：测试「第 3 帧长什么样」时，`tick_by(n)` 比构造一堆 `Duration` 更直接 [[references/rattles-api]]。

注意它必须存在渲染循环之外，否则每次重建都从第 0 帧开始 [[entities/rattles]]。

## 与输出解耦

四种方式都不负责「把帧写到终端」：`current_frame()` 只返回 `&'static str`，`printf`、`ratatui::Paragraph`、日志都由调用方决定 [[references/rattles-api]]。这正是它能同时服务 CLI、TUI 与 `no_std` 的原因 [[concepts/no-std-spinner-design]]。

## Related

- [[references/rattles-api]] — 两种播放器的方法集
- [[concepts/no-std-spinner-design]] — 没有全局时钟时怎么办
- [[skills/ratatui-spinner-integration]] — 在 TUI 循环里用哪种
- [[entities/rattles]] — 项目本体

## Sources

- `_raw/_archived/github-vyfor-rattles.md` — gitingest 抓取（2026-11-12）
- https://github.com/vyfor/rattles
