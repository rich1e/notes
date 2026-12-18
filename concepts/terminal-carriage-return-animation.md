---
title: "终端里用回车符做动画"
category: concepts
tags:
  - cli
  - animation
  - programming
  - concept
sources:
  - "https://github.com/cbmongithub/cli-loaders"
created: 2026-11-12T08:56:06Z
updated: 2026-12-18T02:12:02Z
summary: "用 \\r 回到行首 + process.stdout.write 覆盖同一行，配合 setInterval 轮播帧；不换行、不重绘屏幕，代价是宽度残留、日志穿插与清理责任。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-12"
base_confidence: 0.65
provenance:
  extracted: 0.75
  inferred: 0.22
  ambiguous: 0.03
relationships:
  - target: "[[concepts/cli-loader-keyframe-model]]"
    type: related_to
  - target: "[[concepts/cli-loader-preset-vs-framework]]"
    type: related_to
  - target: "[[concepts/appearance-based-process-completion-detection]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-cbmongithub-cli-loaders.md|github-cbmongithub-cli-loaders.md]]"
---

# 终端里用回车符做动画

> 终端的「加载动画」不是画出来的，是**在同一行反复覆盖**出来的。

## 机制

`cli-loaders` 的播放器只有两行动作 [[references/cli-loaders-api]]：

```ts
process.stdout.write(`\r${keyframes[index]}`);
index = (index + 1) % keyframes.length;
```

`\r`（carriage return）把光标移回行首，下一次写入从行首开始覆盖上一帧；`setInterval` 控制覆盖频率 [[references/cli-loaders-api]]。整个过程不打印 `\n`，所以视觉上是一行在原地变化 [[references/cli-loaders-api]]。

这与「全屏 TUI」是两种路线：后者要维护屏幕缓冲区、光标位置与重绘区域；前者只依赖一个控制字符，代价是控制力很弱 [[concepts/cli-loader-preset-vs-framework]] ^[inferred]。

## 三个隐含假设

1. **输出是 TTY**：重定向到文件或 pipe 时，`\r` 不会产生「动画」，只会留下一串被覆盖前的字节 [[references/cli-loaders-api]] ^[inferred]。
2. **同一行只归 loader 使用**：任何其他日志在 loader 运行期间打印，都会和它抢同一行 [[references/cli-loaders-api]] ^[inferred]。
3. **调用方负责收尾**：`initCliLoader` 返回 interval id，但不打印换行；`clearInterval` 之后如果不补 `\n`，后续输出会接在最后一帧后面 [[references/cli-loaders-api]]。

## 宽度残留

如果帧长度不一致（例如 `|█|` 与 `|█████|`），短帧覆盖长帧时只会覆盖前面的字符，长帧的尾部会残留 [[references/cli-loaders-api]] ^[inferred]。

常见修法是**把每帧补齐到同一宽度**（空格填充），或每帧前先 `\r` + 清行（`\x1b[2K`）；`cli-loaders` 的数据层没有强制宽度一致 [[concepts/cli-loader-keyframe-model]] ^[inferred]。

## 与「进程完成检测」的关系

loader 解决的是「让用户知道还在跑」，不解决「什么时候跑完」。后者需要另一层机制：shell 里轮询 PID，或从 pane 渲染内容反推提示符 [[concepts/appearance-based-process-completion-detection]]。两者经常一起用：loader 负责过程中的反馈，完成检测负责结束时的通知 [[skills/cli-loader-in-shell]]。

## Related

- [[concepts/cli-loader-keyframe-model]] — 帧数据模型
- [[references/cli-loaders-api]] — 播放器代码
- [[concepts/cli-loader-preset-vs-framework]] — 与全屏 TUI / spinner 框架的分工
- [[concepts/appearance-based-process-completion-detection]] — 另一层：如何知道进程结束
- [[skills/cli-loader-in-shell]] — shell 里的同类实现
- [[synthesis/entities-cli-loaders × concepts-terminal-carriage-return-animation]] — synthesis：渲染机制反推「预设库 vs 框架」

## Sources

- `_raw/_archived/github-cbmongithub-cli-loaders.md` — gitingest 抓取（2026-11-12）
- https://github.com/cbmongithub/cli-loaders
