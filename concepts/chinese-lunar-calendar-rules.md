---
title: 中国农历编算规则（GB/T 33661-2017）
category: concepts
tags: [swift, programming, concept]
aliases: [Chinese lunar calendar rules, 农历规则, 无中气置闰]
sources:
  - "repo:github.com/wbx1-Ltd/LunarCore-Swift"
  - "_raw/_archived/Dayfold 全球节日日历技术方案.md"
summary: >-
  农历不是简单查表：朔日、24 节气、冬至所在月为十一月、无中气置闰、大小月都由 UTC+8 下的天文时刻决定；干支的年/月/日/生肖还各有不同的边界。
valid_from: 2026-12-03
provenance:
  extracted: 0.84
  inferred: 0.14
  ambiguous: 0.02
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-12-03
tier: supporting
created: 2026-12-03T06:48:15Z
updated: 2026-12-17T11:14:05Z
relationships:
  - target: "[[entities/lunarcore-swift]]"
    type: derived_from
  - target: "[[references/lunarcore-swift-astronomical-engine]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/Dayfold 全球节日日历技术方案|Dayfold 全球节日日历技术方案]]"
---

# 中国农历编算规则（GB/T 33661-2017）

农历常被误当成“一张固定表”，实际它是由**天文时刻 + 编算规则**共同决定的历法。[[entities/lunarcore-swift]] 的 SPEC 把 GB/T 33661-2017 的规则写得很清楚，这里提炼可复用的部分。

## 1. 时间标准

- 农历使用 **UTC+8**（东经 120° 标准时间，北京时间）。
- 合朔、节气等天文事件的时刻都按 UTC+8 判定日期归属。
- 若合朔恰好在 UTC+8 午夜 00:00:00，归入新一天。

这意味着同一时刻在不同时区可能对应不同的农历日；实现不能拿本地时区直接套。^[inferred]

## 2. 朔日 = 农历月初一

- **朔**：太阳与月球的地心视黄经相等的时刻（日月合朔）。
- 合朔时刻所在的 UTC+8 日期，就是该农历月的**初一**。

## 3. 二十四节气

- 以太阳地心视黄经定义，每 **15°** 一个节气。
- 春分 = 0°，清明 = 15°，谷雨 = 30°，……，惊蛰 = 345°。
- 交替分为**节**与**中气**：
  - 节：立春、惊蛰、清明、立夏、芒种、小暑、立秋、白露、寒露、立冬、大雪、小寒
  - 中气：雨水、春分、谷雨、小满、夏至、大暑、处暑、秋分、霜降、小雪、冬至、大寒
- 中气决定月份归属与闰月判定。

## 4. 月份命名

- 含**冬至**（太阳黄经 270°）的月份固定为**十一月**。
- 其余月份按中气对应命名：雨水→正月、春分→二月、谷雨→三月……^[inferred]

## 5. 闰月：无中气置闰

- 若从一个含冬至的十一月到下一个含冬至的十一月之间有 **13 个农历月**，则需要闰月。
- 闰月 = 这段区间内**第一个不含中气的月份**。
- 闰月名称 = 前一个月名加「闰」字；若有多个无中气月，只取第一个。

这是农历最容易被写错的地方：不是“某年固定闰几月”，而是由朔与中气的相对位置决定。^[inferred]

## 6. 大月与小月

- 相邻两个朔日相差 **30 天** → 大月。
- 相差 **29 天** → 小月。
- 完全由天文计算决定，没有简单周期；可以连续两个大月或两个小月。

## 7. 干支与生肖的四个不同边界

| 项目 | 边界 | 规则 |
|---|---|---|
| 干支年 | **立春** | `(year - 4) % 10` 天干、`% 12` 地支；2025 → 乙巳 |
| 干支月 | **节**（不是中气） | 五虎遁元推月干；正月起寅 |
| 干支日 | 连续循环 | 参考 2000-01-07 = 甲子日，`daysSince % 60` |
| 生肖 | **正月初一** | `(lunarYear - 4) % 12` |

注意：干支年以立春为界，生肖以春节为界——同一个公历日期可能“干支已换年、生肖还没换”。^[inferred]

## 8. 已知边界案例

这些是农历库最容易翻车的地方：

| 案例 | 要点 |
|---|---|
| 2033 年闰十一月 | 极罕见，很多库算错 |
| 1979 年大寒 | 节气时刻距午夜仅 6 秒 |
| 2057 年中秋 | 农历九月有争议的边界年 |
| 1900 第一天 / 2100 最后一天 | 支持范围上下界 |
| 腊月二十九 vs 三十 | 某些年腊月是小月，没有三十 |
| 1914 / 1916 / 1920 朔日 | 历史时间标准差异 |
| 连续两个小月 / 两个大月 | 农历允许 |
| 春节 1 月 vs 2 月 | 正月初一在 1/21–2/20 之间 |
| 闰月后的编号 | 闰四月后是五月，不是六月 |
| 年总天数 | 平年 353/354/355，闰年 383/384/385 |

## 9. 实现的两种路线

- **纯天文实时计算**：每次求朔/节气都迭代求根；灵活但慢，边界处理多。
- **离线编译索引 + 运行时兜底**：构建时用天文模型生成 1900–2100 的表，运行时 O(1) 查询；表外用算法兜底。LunarCore 选择后者。^[inferred]

> 注意：LunarCore 的 SPEC §4.1 写“节气不存表、实时计算”，但代码与 README 实际有 `SolarTermYearData`（~9.6 KB）并按年预计算索引——文档与实现存在版本漂移，详见 [[references/lunarcore-swift-astronomical-engine]]。^[ambiguous]

## Strongest Objection

把 GB/T 33661-2017 当成“唯一正确”可能过度：不同地区/历史时期使用过不同的时间标准与编算约定，HKO 数据、Apple `Calendar(.chinese)` 与国标在边界年也可能不一致。所谓“100% 准确”只是在特定验证集上的准确，不是对“农历真理”的证明。

> test: 取 2033 闰十一月、1979 大寒、2057 中秋三个边界年，比较 GB/T、HKO、Apple Calendar 与 LunarCore 的结果；若四者不一致，应记录分歧而不是宣称唯一正确。

## Open Questions

- 1900 年之前的农历日期如何编算？历史时区/历法差异如何处理？
- 闰月的“第一个无中气月”在合朔/中气几乎同刻时如何判定？国标是否给出容差？
- 农历生日在闰月回退到平月时，是否应保留“闰月生日”的语义，还是视为不同日期？

## Related

- [[entities/lunarcore-swift]] — 实现该规则的 Swift 库
- [[references/lunarcore-swift-astronomical-engine]] — 天文算法与索引编码
- [[skills/swift-lunar-calendar-usage]] — API 用法
- [[concepts/icalendar-recurrence-rules]] — 格里高利历的循环规则，对照“规则系统如何定义日期”
- [[concepts/swift-fundamentals]] — Swift 值类型与 `Sendable`
- [[projects/dayfold/references/dayfold-global-holiday-calendar]] — Dayfold 节日方案把春节 / 端午 / 中秋等农历节日列为 Phase 4，需要独立 `LunarCalendarCalculator`
- [[concepts/holiday-date-rule-engine]] — 节日规则引擎的四类规则，农历是待扩展的规则类型

## Sources

- <https://github.com/wbx1-Ltd/LunarCore-Swift> — SPEC.md §3、§8、§12（2026-12-03 克隆读取）
- [[_raw/_archived/Dayfold 全球节日日历技术方案.md]] — 节日方案对农历节日的需求描述（2026-12-17 摄入）
