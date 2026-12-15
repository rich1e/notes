---
title: "在 ratatui 里集成 rattles"
category: skills
tags:
  - rust
  - cli
  - skill
sources:
  - "https://github.com/vyfor/rattles"
created: 2026-11-12T09:01:01Z
updated: 2026-11-12T09:01:01Z
summary: "在 ratatui 的 draw 循环里直接取 current_frame()，渲染频率与 spinner 间隔解耦；多 spinner 用 offset 错开相位，showcase 用 enum 包住 Forward/Reverse。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-12"
base_confidence: 0.7
provenance:
  extracted: 0.85
  inferred: 0.13
  ambiguous: 0.02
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

# 在 ratatui 里集成 rattles

> ratatui 每帧重绘整个界面，rattles 的 spinner 只需要在 draw 回调里回答「现在第几帧」。

## 最小集成

README 的 ratatui 示例 [[entities/rattles]]：

```rust
ratatui::run(|terminal| {
    loop {
        terminal.draw(|frame| {
            let spinner = Paragraph::new(presets::dots().current_frame());
            frame.render_widget(spinner, layout[1]);
        })?;

        if event::poll(Duration::from_millis(10))? {
            break;
        }
        std::thread::sleep(Duration::from_millis(33));
    }
    Ok(())
})
```

三个要点：

1. **在 draw 里取帧**：`current_frame()` 是纯查询，不推进状态；每次重绘都拿「此刻」的帧 [[concepts/rattler-drive-modes]]。
2. **两个频率解耦**：渲染循环 33ms（约 30fps），spinner 默认 80ms 换帧；两者互不绑定 [[references/rattles-api]]。
3. **无需保存状态**：`Rattler` 只存 interval 与 offset，可以在 draw 闭包里临时构造 [[references/rattles-api]]。

## 布局预留

`Rattle::SIZE` 是 `Size { width, height }`，可以用来决定布局约束 [[references/rattles-api]]：

```rust
let h = presets::dots().size().height;
let layout = Layout::default()
    .constraints([Constraint::Fill(1), Constraint::Length(h as u16), Constraint::Fill(1)])
    .split(area);
```

对单行预设 `height = 1`；多行帧需要按 `height` 预留行数 [[concepts/spinner-frame-model]]。

## 多个 spinner

`showcase` 示例展示了两种组织方式 [[entities/rattles]]：

- **相位错开**：对每个 spinner 调 `.offset(n)`，避免所有动画同步跳动 [[references/rattles-api]]。
- **方向切换**：用 `enum DirectionalRattler<T> { Forward(Rattler<T,false>), Reverse(Rattler<T,true>) }` 包住两种 const-generic 实例，再配 `Rc<RefCell<...>>` 共享给多个回调 [[entities/rattles]]。

后者是因为 `reverse()` 改变了类型参数（`Rattler<T,false>` → `Rattler<T,true>`），不能原地赋值，只能整体替换 [[references/rattles-api]]。

## 常见坑

1. **每帧重建 `TickedRattler`**：会永远停在第 0 帧；有状态播放器必须存在渲染循环之外 [[concepts/rattler-drive-modes]]。
2. **用 `current_frame()` 渲染多行帧**：只画第一行，其余行丢失 [[references/rattles-api]]。
3. **渲染循环比 spinner 间隔还慢**：会让动画跳跃，但不会累积误差，因为帧是时间纯函数 [[concepts/rattler-drive-modes]]。

## Related

- [[skills/rattles-usage]] — CLI 循环里的用法
- [[concepts/rattler-drive-modes]] — 为什么 draw 里取帧是安全的
- [[references/rattles-api]] — `Size` 与 `current_frames`
- [[entities/rattles]] — 项目与示例

## Sources

- `_raw/_archived/github-vyfor-rattles.md` — gitingest 抓取（2026-11-12）
- https://github.com/vyfor/rattles
