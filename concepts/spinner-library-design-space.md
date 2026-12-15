---
title: "spinner 库的三个正交决定"
category: concepts
tags:
  - cli
  - design-patterns
  - animation
  - concept
sources:
  - "https://github.com/vyfor/rattles"
  - "https://github.com/cbmongithub/cli-loaders"
created: 2026-11-12T09:01:01Z
updated: 2026-11-12T09:01:01Z
summary: "帧怎么表示、时间由谁驱动、输出由谁负责——三个正交决定划出了 spinner 库的设计空间；cli-loaders 固定后两者，rattles 把三者都参数化。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-12"
base_confidence: 0.6
provenance:
  extracted: 0.4
  inferred: 0.55
  ambiguous: 0.05
relationships:
  - target: "[[entities/rattles]]"
    type: related_to
  - target: "[[entities/cli-loaders]]"
    type: related_to
  - target: "[[concepts/rattler-drive-modes]]"
    type: related_to
  - target: "[[concepts/cli-loader-preset-vs-framework]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-vyfor-rattles.md|github-vyfor-rattles.md]]"
---

# spinner 库的三个正交决定

> 比较两个 spinner 库时，参数数量不是重点；重点是它们在**哪三个问题上做了决定、又把哪些留给了调用方**。

## 三个轴

| 轴 | 问题 | cli-loaders 的选择 | rattles 的选择 |
|---|---|---|---|
| **帧表示** | 一帧是什么？ | `string` | `&[&str]` + `Size(width,height)` |
| **时间驱动** | 谁提供时钟？ | 库：`setInterval` | 调用方：全局时钟 / 外部 elapsed / 帧序号 / tick |
| **输出责任** | 谁写终端？ | 库：`process.stdout.write` | 调用方：只返回 `&str` |

`cli-loaders` 把后两项写死在约 20 行的播放器里 [[references/cli-loaders-api]]；`rattles` 把三项都做成可选参数 [[references/rattles-api]]。

## 三种组合的后果

1. **固定时间 + 固定输出**（cli-loaders）：上手最快，但只能在 Node 的 TTY 里用；换到浏览器或 shell 只能复用帧数据 [[concepts/cli-loader-keyframe-model]]。
2. **参数化时间 + 参数化输出**（rattles）：同一份帧可以服务 CLI 循环、ratatui 界面、`no_std` 固件；代价是调用方要自己写循环与 flush [[concepts/rattler-drive-modes]]。
3. **固定输出 + 状态机**（框架型实现）：把 start/succeed/fail 也接过来，调用方只描述任务；代价是更难嵌入已有渲染循环 [[concepts/cli-loader-preset-vs-framework]] ^[inferred]。

## 一个判断规则

如果你要的是**素材**（复制帧、自己控制渲染），选第一类；如果你要的是**原语**（在任意循环里取当前帧），选第二类；如果你要的是**任务状态**（成功/失败/重试），选第三类 [[concepts/cli-loader-preset-vs-framework]] ^[inferred]。

三个轴里最容易被忽略的是「时间驱动」：它决定了库能否 `no_std`、能否重放、能否被多个消费者同时读取 [[concepts/no-std-spinner-design]]。

## 证据边界

本页只对比了 vault 内已 ingest 的两个库（cli-loaders / rattles）；「框架型实现」一列是根据两者的对照推出的抽象，没有对应的一手页面 ^[inferred]。若要把它写成严格的分类法，需要再 ingest 一个框架型实现作为证据 [[concepts/cli-loader-preset-vs-framework]]。

## Related

- [[entities/cli-loaders]] — 固定时间与输出的实现
- [[entities/rattles]] — 参数化三项的实现
- [[concepts/rattler-drive-modes]] — 时间驱动轴
- [[concepts/spinner-frame-model]] — 帧表示轴
- [[concepts/cli-loader-preset-vs-framework]] — 素材库 vs 状态机

## Sources

- `_raw/_archived/github-vyfor-rattles.md` — gitingest 抓取（2026-11-12）
- `_raw/_archived/github-cbmongithub-cli-loaders.md` — gitingest 抓取（2026-11-12）
- https://github.com/vyfor/rattles
- https://github.com/cbmongithub/cli-loaders
