---
title: "loader 的 {category}_{n} 命名法"
category: concepts
tags:
  - cli
  - design-patterns
  - api-design
  - concept
sources:
  - "https://github.com/cbmongithub/cli-loaders"
created: 2026-11-12T08:56:06Z
updated: 2026-11-12T09:03:26Z
summary: "cli-loaders 用 category_序号 作为公开 API：10 个类别 78 个 loader；2.2.0 删除 variant 关键字，3.0.0 宣布命名永久化。"
tier: supporting
lifecycle: draft
lifecycle_changed: "2026-11-12"
base_confidence: 0.75
provenance:
  extracted: 0.9
  inferred: 0.08
  ambiguous: 0.02
relationships:
  - target: "[[entities/cli-loaders]]"
    type: derived_from
  - target: "[[concepts/cli-loader-keyframe-model]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/github-cbmongithub-cli-loaders.md|github-cbmongithub-cli-loaders.md]]"
---

# loader 的 `{category}_{n}` 命名法

> 在 `cli-loaders` 里，loader 名字不是描述，而是**公开 API 的一部分**：`arrows_1`、`dots_14`、`togglers_9`。

## 规则

名字由两部分组成：类别 + 该类别内的序号 [[references/cli-loaders-api]]。

| 类别 | 数量 | 例子 |
|---|---|---|
| arrows | 5 | `arrows_1` |
| bars | 5 | `bars_3` |
| circles | 6 | `circles_2` |
| dots | 17 | `dots_14` |
| emojis | 9 | `emojis_1` |
| lines | 4 | `lines_1` |
| numbers | 5 | `numbers_1` |
| squares | 9 | `squares_5` |
| symbols | 4 | `symbols_1` |
| togglers | 14 | `togglers_2` |

共 78 个 loader [[references/cli-loaders-api]]。

## 为什么强调「命名是 API」

README 的用法是 `initCliLoader('dots_1')`——字符串名是调用入口；同时每个 loader 又以命名导出存在，可以 `import { dots_1 }` [[references/cli-loaders-api]]。改名或删除都会破坏调用方，所以 2.2.0 的改名被写进了 CHANGELOG [[concepts/loader-naming-taxonomy]] ^[inferred]。

## 改名史

- **2.2.0**：删除 `variant` 关键字，`arrows_variant_1` → `arrows_1`；`circle` → `circle_1`、`circleHalves` → `circle_2`、`balloon` → `balloon_1` 等一批驼峰名改成 `{category}_{n}` [[entities/cli-loaders]]。
- **2.3.0**：新增 `emojis_10`，并声明「命名约定最终版」[[entities/cli-loaders]]。
- **3.0.0**：声明命名约定「permanent」[[entities/cli-loaders]]。

## 双份数据的漂移风险

npm 包的 `src/cli-loaders.ts` 只有 `{ speed, keyframes }`；网站的 `website/lib/config/loaders.ts` 复制了一份数据并额外带 `category` 字段 [[references/cli-loaders-api]] ^[inferred]。新增或改名 loader 时两处都要改，否则网站与包会不一致 [[concepts/cli-loader-preset-vs-framework]] ^[inferred]。

## Related

- [[entities/cli-loaders]] — 项目本体与版本史
- [[references/cli-loaders-api]] — 命名导出与字符串入口
- [[concepts/cli-loader-keyframe-model]] — 每个名字背后的数据形状
- [[concepts/spinner-preset-taxonomy]] — 对照：rattles 按字形家族分类，命名是描述性 snake_case

## Sources

- `_raw/_archived/github-cbmongithub-cli-loaders.md` — gitingest 抓取（2026-11-12）
- https://github.com/cbmongithub/cli-loaders
