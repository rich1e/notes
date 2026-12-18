---
title: "cli-loaders（cbmongithub） × 终端里用回车符做动画"
category: synthesis
tags:
  - cli
  - animation
  - design-patterns
  - typescript
  - synthesis
sources:
  - "[[concepts/cli-loader-keyframe-model]]"
  - "[[concepts/cli-loader-preset-vs-framework]]"
  - "[[concepts/spinner-frame-model]]"
  - "[[entities/rattles]]"
  - "[[references/cli-loaders-api]]"
  - "[[skills/cli-loader-in-shell]]"
  - "[[skills/cli-loaders-usage]]"
summary: "cli-loaders 的 {speed,keyframes} 不含任何终端语义，而回车符动画的正确性条件全在包外；宽度补齐只能在数据、播放器、不补三处选一处，每处都要付代价。"
provenance:
  extracted: 0.2
  inferred: 0.7
  ambiguous: 0.1
base_confidence: 0.65
lifecycle: draft
lifecycle_changed: "2026-12-18"
created: 2026-12-18T02:04:43Z
updated: 2026-12-18T02:04:43Z
---

# cli-loaders × 终端里用回车符做动画

## The Connection

[[entities/cli-loaders]] 的结论是「这是一个素材库」：78 个 `{speed, keyframes}` 数据对象，加一个约 20 行的播放器，生命周期（启动 / 停止 / TTY 检测 / 终态图标）全部留给调用方。[[concepts/terminal-carriage-return-animation]] 的结论是「终端动画不是画出来的，是同一行反复覆盖出来的」，并给出这种渲染方式的三条隐含假设——输出是 TTY、这一行只归 loader 使用、调用方负责收尾——外加一个失效模式：帧宽不一致时短帧盖不住长帧，尾部残留。

两页各自自洽。叠起来才看得见一个在任一页里都不显形的事实：**这三条假设恰好就是这个包公开 API 里没有任何字段能表达的东西** ^[inferred]。`{speed, keyframes}` 里没有「终端」，返回的 `intervalId` 里没有「生命周期」，播放器只做 `process.stdout.write('\r' + frame)`。所以「预设库 vs 框架」不是作者的口味偏好，而是渲染机制的推论：要托管回车符动画的正确性，必须先托管输出通道与任务状态，而那会让 78 组纯数据变成一个运行时 ^[inferred]。

## Where They Co-occur

七页把这对概念拉到一起，各自贡献一段论证：

| 页面 | 在这条链上提供什么 |
|---|---|
| [[concepts/cli-loader-keyframe-model]] | 帧是纯字符串数组，**没有宽度约束**——数据层不保证残影不会发生 |
| [[references/cli-loaders-api]] | 播放器只有两行：`\r` + 写帧；停止靠 `clearInterval`，自己不打印换行 |
| [[concepts/cli-loader-preset-vs-framework]] | 能力对照表：TTY / CI 检测、终态图标、Promise 集成全部缺位 |
| [[skills/cli-loaders-usage]] | 同一个 `dots_14` 被搬进 React，用 `useState` + `setInterval` 轮播——**帧数据可以完全脱离回车符** |
| [[skills/cli-loader-in-shell]] | README 的 Oh My Zsh 版本用 `printf "\r%s "` 重写同一机制，尾随一个空格 |
| [[concepts/spinner-frame-model]] | rattles 的对照：帧类型里多了 `Size{width,height}`，但它只是**声明值**，不截断也不填充 |
| [[entities/rattles]] | 同源谱系的另一端：时钟与输出都交给调用方 |

## Cross-cutting Insight

**帧数据是渲染器无关的；回车符只是它的一个消费者。所以残影不是 loader 的缺陷，而是「输出通道的拥有者没有执行宽度不变量」的必然结果。**

这条链需要三页合看才成立：

1. [[skills/cli-loaders-usage]] 里 React 组件只取 `dots_14.keyframes` 与 `speed`，完全不碰回车符，残影问题**不存在**——因为那是 DOM 的整体替换，不是终端的原地覆盖 ^[inferred]。
2. [[skills/cli-loader-in-shell]] 里 shell 版用 `printf "\r%s "` 手工补了一个空格 ^[inferred]——同一份数据，换一个消费者就要重新发明一次补齐。
3. [[concepts/spinner-frame-model]] 里 rattles 把 `Size{width,height}` 写进了类型，残影却依然存在——**在类型里声明不变量 ≠ 执行不变量** ^[inferred]。

（残影是否真的出现在这 78 组数据上，三页当既成事实、一页当假设，见 Strongest Objection ^[ambiguous]。）

由此得到一条两页单独都推不出的规则：**宽度不变量只能在输出通道的拥有者手里被执行，而补齐的位置只有三个，每个都要付代价** ^[inferred]。

| 补齐放在哪 | 谁付代价 | 代价是什么 |
|---|---|---|
| 数据层（导出时 pad 到最大宽） | 所有非终端消费者 | React 会渲染出看不见的尾随空格；网站复制帧会把空格一起交出去；纯数据 / tree shaking 的承诺被污染 |
| 播放器（写帧前清行 `\x1b[2K` 或补空格） | 包的身份 | 播放器从「约 20 行的最小回放」变成「带终端能力判断的渲染器」，开始与 `ora` 一类框架重叠（[[concepts/cli-loader-preset-vs-framework]]） |
| 不补（现状） | 每个集成方 | 残影在每个消费者里各出现一次、各修一次 |

`cli-loaders` 在这条链上的特殊之处是：它是**唯一握着输出通道**（`process.stdout.write` 就在播放器里）**却仍然不执行不变量**的库 ^[inferred]。rattles 不执行是结构性的——它根本不拥有输出；`cli-loaders` 不执行是选择性的，而这个选择与它「零依赖、tree shaking、素材库」的定位完全自洽：补齐一旦进入数据或播放器，它就不再是一份能随手复制到 shell / 前端的帧素材。

## Tensions and Trade-offs

- **可移植性 vs 渲染正确性**：帧越「纯」，能去的消费者越多（Node TTY / 浏览器 / shell / ratatui），能在包内被保证的正确性就越少。两者是同一个自由度的两端 ^[inferred]。
- **极简播放器 vs 握着输出通道**：`cli-loaders` 握着 stdout 却只用它做一件事（写帧）。这既让它比 rattles 更开箱即用，也让残影的修复权责无处落点——包说自己不是框架，调用方以为包管了渲染 ^[inferred]。
- **声明式不变量 vs 执行式不变量**：rattles 的 `Size` 把残影从「运行时才看得见」提前到「编译期可声明」，但失败率不变；真正的差别只在谁握着输出通道 ^[inferred]。
- **网站副本 vs 包数据**：`website/lib/config/loaders.ts` 另存了一份带 `category` 字段的副本（[[entities/cli-loaders]]），任何落在数据层的补齐都必须同步两处，漂移风险随修改次数上升 ^[inferred]。

## Strongest Objection

**最强的反驳是：整套「补齐位置三选一」建立在残影确实存在之上，而 vault 里没有任何一页实测过它。** [[concepts/terminal-carriage-return-animation]] 用的是假设句式（「如果帧长度不一致」），[[entities/cli-loaders]] 的 Open Questions 明说「78 个 loader 的 keyframes 是否有宽度一致性校验」尚无答案；但 [[concepts/spinner-frame-model]] 与 [[skills/cli-loader-in-shell]] 已经把它当既成事实写进边界清单。若 78 组 keyframes 事实上已经等宽（emojis / squares 类除外），那么「不变量无处安放」就是给一个不存在的问题造理论，本页应降级为「播放器缺少 TTY 检测与收尾兜底」这一条 ^[ambiguous]。

> test: 拉取 `src/cli-loaders.ts`，对 78 组 `keyframes` 逐组按**显示宽度**（East Asian Width + emoji 宽度规则，不要用 `str.length`）计算组内最大宽与最小宽之差，统计差值 > 0 的 loader 数并按 category（dots / emojis / squares / bars …）分桶。若为 0，本页洞见失效，应改写为「数据层已规避残影，缺口只在 TTY 检测与收尾」；若 > 0 且集中在 emojis / squares，则洞见成立，并可顺带检验 shell 版 `printf "\r%s "` 的尾随空格是否正是针对该类别的临时补齐。

## Open Questions

- 补齐若落在数据层，v3.0.0 的「常量时间查表 + tree shaking」纯数据承诺还成立吗？（[[entities/cli-loaders]]）
- 播放器若加清行序列，在非 TTY / pipe 下会写出什么？「输出是 TTY」正是这条改动的边界（[[concepts/terminal-carriage-return-animation]]）。
- 「谁握着输出通道」之外有没有更可操作的判据，比如「声明值是否被渲染路径读取」？rattles 的 `Size` 目前看起来只对 ratatui 布局起作用（[[skills/ratatui-spinner-integration]]）^[inferred]。
- 网站副本与包数据之间是否存在生成脚本？仓库里没看到（[[entities/cli-loaders]]）。

## Related

- [[entities/cli-loaders]] — 素材库本体：78 组帧数据 + 约 20 行播放器
- [[concepts/terminal-carriage-return-animation]] — 渲染机制、三条隐含假设与宽度残留
- [[concepts/cli-loader-keyframe-model]] — 数据模型没有宽度约束
- [[references/cli-loaders-api]] — 播放器的两行实现与返回 `intervalId`
- [[concepts/cli-loader-preset-vs-framework]] — 不接管生命周期的对照表
- [[concepts/spinner-frame-model]] — rattles 的 `Size` 声明了但未执行
- [[entities/rattles]] — 谱系另一端：输出交给调用方
- [[skills/cli-loaders-usage]] — 帧数据脱离回车符的实证（React 受控轮播）
- [[skills/cli-loader-in-shell]] — shell 消费者与它的临时补齐
- [[concepts/spinner-library-design-space]] — 三轴对照（帧表示 / 时间驱动 / 输出责任）
- [[concepts/rattler-drive-modes]] — 「时间由谁驱动」这一轴的细节
