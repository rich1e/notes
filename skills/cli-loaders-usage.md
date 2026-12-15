---
title: "在项目里使用 cli-loaders"
category: skills
tags:
  - cli
  - typescript
  - skill
sources:
  - "https://github.com/cbmongithub/cli-loaders"
created: 2026-11-12T08:56:06Z
updated: 2026-11-12T08:56:06Z
summary: "安装、按名/按对象初始化、改 speed/keyframes、用返回的 intervalId 停止；含 Next.js 组件的受控轮播写法与三个常见坑。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-12"
base_confidence: 0.7
provenance:
  extracted: 0.88
  inferred: 0.1
  ambiguous: 0.02
relationships:
  - target: "[[references/cli-loaders-api]]"
    type: derived_from
  - target: "[[entities/cli-loaders]]"
    type: related_to
  - target: "[[concepts/terminal-carriage-return-animation]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-cbmongithub-cli-loaders.md|github-cbmongithub-cli-loaders.md]]"
---

# 在项目里使用 cli-loaders

> 目标：在一个 Node / 前端项目里用 `cli-loaders` 显示加载动画，并能可靠地停下来。

## 1. 安装

```bash
npm install cli-loaders
# 或 yarn add / bun install
```

[[entities/cli-loaders]]

## 2. 按名称初始化

```ts
import { initCliLoader } from 'cli-loaders';

initCliLoader('dots_1');
```

[[references/cli-loaders-api]]

## 3. 自定义速度与帧

```ts
initCliLoader('dots_1', 150);
initCliLoader(dots_14, 100, ['⠋','⠙','⠹','⠸','⠼','⠴','⠦','⠧','⠇','⠏']);
initCliLoader({ speed: 100, keyframes: ['..', '.'] });
```

三种入参都支持：名称 + 可选 speed / keyframes，或直接传自定义对象 [[references/cli-loaders-api]]。

## 4. 停止

```ts
const intervalId = initCliLoader('dots_1');
setTimeout(() => clearInterval(intervalId), 5000);
```

`initCliLoader` 返回 `setInterval` 的 id；停止后记得自己打印换行，否则后续输出会接在最后一帧后面 [[references/cli-loaders-api]]。

## 5. 在 Next.js 组件里用

README 给的组件写法是把 loader 当作**受控数据**，只取 `speed` 与 `keyframes`，自己用 `setInterval` 驱动 [[entities/cli-loaders]]：

```tsx
import { dots_14 } from 'cli-loaders';

const [frame, setFrame] = useState(dots_14.keyframes[0]);
useEffect(() => {
  let i = 0;
  const id = setInterval(() => {
    setFrame(dots_14.keyframes[i]);
    i = (i + 1) % dots_14.keyframes.length;
  }, dots_14.speed);
  return () => clearInterval(id);
}, []);
```

这样做的原因：`initCliLoader` 直接写 `process.stdout`，在浏览器里不能用；组件只能复用数据 [[references/cli-loaders-api]] ^[inferred]。

## 三个常见坑

1. **错误不抛异常**：名称不对或参数非法时只 `console.error`，返回 `undefined`；`clearInterval(undefined)` 不会报错，但 loader 也没启动 [[references/cli-loaders-api]]。
2. **浏览器里不能用播放器**：`process.stdout.write` 是 Node API；前端只能复用 keyframes [[references/cli-loaders-api]]。
3. **输出被重定向时没有动画**：`\r` 只在 TTY 上有视觉效果 [[concepts/terminal-carriage-return-animation]]。

## Related

- [[references/cli-loaders-api]] — 完整的签名与校验
- [[entities/cli-loaders]] — 项目与版本
- [[concepts/terminal-carriage-return-animation]] — 为什么浏览器里不能用
- [[skills/cli-loader-in-shell]] — 不用 Node 的 shell 版本

## Sources

- `_raw/_archived/github-cbmongithub-cli-loaders.md` — gitingest 抓取（2026-11-12）
- https://github.com/cbmongithub/cli-loaders
