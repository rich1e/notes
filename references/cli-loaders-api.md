---
title: "cli-loaders API 速查"
category: references
tags:
  - cli
  - typescript
  - reference
  - api-design
sources:
  - "https://github.com/cbmongithub/cli-loaders"
created: 2026-11-12T08:56:06Z
updated: 2026-11-12T08:56:06Z
summary: "initCliLoader 的签名、默认值、校验规则与返回值；导出结构（命名 loader + cliLoaders 聚合 + initLoader）；错误行为是 console.error 后返回 undefined。"
tier: core
lifecycle: draft
lifecycle_changed: "2026-11-12"
base_confidence: 0.8
provenance:
  extracted: 0.95
  inferred: 0.05
  ambiguous: 0.0
relationships:
  - target: "[[entities/cli-loaders]]"
    type: derived_from
  - target: "[[concepts/cli-loader-keyframe-model]]"
    type: related_to
  - target: "[[skills/cli-loaders-usage]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-cbmongithub-cli-loaders.md|github-cbmongithub-cli-loaders.md]]"
---

# cli-loaders API 速查

> 全部来自 `src/init-cli-loader.ts` 与 `src/index.ts` 的实际代码；包版本 3.0.0。

## 导出结构

`src/index.ts` 只有三行 [[references/cli-loaders-api]]：

```ts
export * from './cli-loaders';              // 78 个命名 loader
export { default as cliLoaders } from './cli-loaders';
export { default as initLoader } from './init-cli-loader';
```

也就是说：既可以 `import { dots_1 } from 'cli-loaders'`，也可以用 `cliLoaders['dots_1']` 聚合访问；`initCliLoader` 在 README 中是名字，实际默认导出名是 `initLoader` [[references/cli-loaders-api]]。

## 签名

```ts
initCliLoader(
  loader: CustomLoaderProps | string,
  speed?: number,
  keyframes?: string[]
): NodeJS.Timeout | undefined
```

- `loader`：loader 名称字符串，或自定义对象 `{ speed, keyframes }` [[references/cli-loaders-api]]。
- `speed`：毫秒；省略时取所选 loader 的 `speed`，再省略则取 `dots_1.speed`（80）[[references/cli-loaders-api]]。
- `keyframes`：字符串数组；省略时取所选 loader 的 keyframes，再省略则取 `dots_1` 的盲文帧 [[references/cli-loaders-api]]。
- 返回值：`setInterval` 的 interval id；出错时返回 `undefined` [[references/cli-loaders-api]]。

## 默认值

`dots_1` 是默认 loader，默认 speed 为 80，默认 keyframes 是 `['⠋','⠙','⠹','⠸','⠼','⠴','⠦','⠧','⠇','⠏']` [[references/cli-loaders-api]]。

## 校验规则

`hasValidConfig(speed, keyframes)` 的顺序是 [[references/cli-loaders-api]]：

| 检查 | 失败输出 |
|---|---|
| `speed <= 0` | `Speed must be a positive number.` |
| `keyframes.length < 2` | `Keyframes must be two or greater.` |
| `!Array.isArray(keyframes)` | `Keyframes must be an array.` |

注意检查顺序：长度检查在数组检查之前，所以一个 1 字符的字符串会先报「至少两帧」，而不是「必须是数组」[[references/cli-loaders-api]] ^[inferred]。

## 错误路径

- loader 名不存在：`'<name>' is not a valid loader. Please check the loader name and try again.` [[references/cli-loaders-api]]
- loader 既不是对象也不是字符串：`Loader must be an object or string, received <type>.` [[references/cli-loaders-api]]
- 所有错误都走 `console.error`，然后 `return`（即 `undefined`）[[references/cli-loaders-api]]

这意味着调用方无法通过异常捕获错误，只能检查返回值是否为 `undefined` [[references/cli-loaders-api]] ^[inferred]。

## 播放器行为

`renderLoader(speed, keyframes)` 用 `setInterval` 每 `speed` 毫秒执行一次 [[references/cli-loaders-api]]：

```ts
process.stdout.write(`\r${keyframes[index]}`);
index = (index + 1) % keyframes.length;
```

`\r` 回到行首覆盖上一帧；停止由调用方 `clearInterval(intervalId)` 完成，函数本身不打印换行 [[references/cli-loaders-api]]。渲染原理见 [[concepts/terminal-carriage-return-animation]]。

## 类型

自定义 loader 的公开形状是 `{ speed: number; keyframes: string[] }`；`CustomLoaderProps` 定义在 `init-cli-loader.ts` 内，未从入口导出 [[references/cli-loaders-api]] ^[inferred]。

## Related

- [[entities/cli-loaders]] — 项目本体
- [[concepts/cli-loader-keyframe-model]] — 数据模型
- [[skills/cli-loaders-usage]] — 使用示例
- [[concepts/terminal-carriage-return-animation]] — 渲染机制

## Sources

- `_raw/_archived/github-cbmongithub-cli-loaders.md` — gitingest 抓取（2026-11-12）
- https://github.com/cbmongithub/cli-loaders
