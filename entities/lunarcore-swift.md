---
title: LunarCore-Swift
category: entities
tags: [swift, ios, open-source, entity]
aliases: [LunarCore, LunarCore-Swift]
sources:
  - "repo:github.com/wbx1-Ltd/LunarCore-Swift"
summary: >-
  wbx1 Ltd. 的 MIT 纯 Swift 农历库：按 GB/T 33661-2017 编排 1900–2100 的公历/农历转换、24 节气、干支生肖与农历生日，用 Meeus 天文算法离线生成紧凑索引，并以 HKO 数据验证。
valid_from: 2026-12-03
provenance:
  extracted: 0.88
  inferred: 0.09
  ambiguous: 0.03
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-12-03
tier: supporting
created: 2026-12-03T06:48:15Z
updated: 2026-12-03T06:48:15Z
relationships:
  - target: "[[concepts/chinese-lunar-calendar-rules]]"
    type: implements
  - target: "[[references/lunarcore-swift-astronomical-engine]]"
    type: related_to
  - target: "[[skills/swift-lunar-calendar-usage]]"
    type: related_to
---

# LunarCore-Swift

LunarCore 是一个**纯 Swift 的中国农历库**，覆盖 **1900–2100**。它用 Meeus 天文算法 + GB/T 33661-2017 编算规则，把支持范围内的农历数据离线编译成紧凑索引，运行时以查表为主、天文计算为兜底。

- 仓库：<https://github.com/wbx1-Ltd/LunarCore-Swift>
- 许可：MIT © 2026 wbx1 Ltd.
- 版本：README 安装示例 `from: "1.2.0"`
- Swift 6.2+；iOS 15+ / macOS 12+ / tvOS 15+ / watchOS 8+ / visionOS 1+
- 零第三方依赖；`Sendable`

## 能力

| 能力 | 说明 |
|---|---|
| 公历 ↔ 农历 | 1900–2100 双向转换 |
| 24 节气 | 1900–2100 的日期查询；表外可用天文算法兜底 |
| 干支 | 年、月、日干支（年以立春为界，月以节为界，日为连续循环） |
| 生肖 | 12 生肖，中/英/emoji |
| 农历生日 | 下一次发生日期，支持闰月回退 |
| Formatter | 中文「正月初一」/ 英文「1st Month, Day 1」 |
| Foundation 互操作 | `SolarDate` ↔ `Date`，默认 `Asia/Shanghai` |

## 数据与精度

- **农历年表**：201 年 × 4 bytes = **804 bytes**（`LunarYearData`，UInt32 位编码）。
- **节气表**：201 年 × 24 项 × 2 bytes ≈ **9.6 KB**（`SolarTermYearData`，`0xMMDD`）。
- 声称精度：1929 年至今新月/节气与官方数据零偏差；1900–2100 闰月与月大小 100%；干支/生肖纯数学循环 100%。
- 验证：HKO 2023–2027 共 1,826 天逐日匹配；HKO 年表覆盖近 100 个完整公历年；Apple `Calendar(.chinese)` 2000–2030 交叉验证。
- 测试：247 个测试函数、约 2,888 个参数化用例、行覆盖率 94.49%。

这些数字来自 README/SPEC 的自述；未在本机复跑测试，属于**来源声明**而非独立验证。^[ambiguous]

## 公开类型

`LunarCalendar`（主入口）、`SolarDate`、`LunarDate`、`SolarTerm`、`GanZhi`、`TianGan`、`DiZhi`、`ChineseZodiac`、`LunarFormatter`。

## 边界

- 时间标准固定为 **UTC+8**；不处理其他时区的农历日期归属。
- 只覆盖 1900–2100；范围外没有承诺。
- 与 Apple `Calendar(.chinese)` 的一致性只在 2000–2030 被验证；更长区间以 HKO 数据为准。
- 不提供八字/命理等扩展，只做历法编算。

## Related

- [[concepts/chinese-lunar-calendar-rules]] — GB/T 33661-2017 规则
- [[references/lunarcore-swift-astronomical-engine]] — Meeus 算法与索引编码
- [[skills/swift-lunar-calendar-usage]] — API 用法
- [[concepts/icalendar-recurrence-rules]] — 另一套日历规则系统（格里高利历）
- [[concepts/swift-fundamentals]] — Swift 值类型与协议导向背景
- [[references/swift-rrule-internals]] — 日期展开引擎的对照

## Sources

- <https://github.com/wbx1-Ltd/LunarCore-Swift> — README、SPEC.md、Package.swift、源码（2026-12-03 克隆读取；无本地快照）
