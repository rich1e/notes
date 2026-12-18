---
title: >-
  节日日期规则引擎（四类规则与可扩展历法）
category: concepts
tags:
  - design-patterns
  - programming
  - swift
  - extensibility
sources:
  - "_raw/_archived/Dayfold 全球节日日历技术方案.md"
summary: >-
  离线节日日历的日期计算模型：固定日期、每月第 N 个星期几、复活节、相对偏移四类规则，用带类型标识的 Codable 结构而非关联值枚举，便于 JSON 编码与扩展农历 / 伊斯兰历。
provenance:
  extracted: 0.82
  inferred: 0.15
  ambiguous: 0.03
base_confidence: 0.37
lifecycle: draft
lifecycle_changed: 2026-12-17
tier: supporting
created: 2026-12-17T11:14:05Z
updated: 2026-12-17T11:14:05Z
relationships:
  - target: "[[projects/dayfold/references/dayfold-global-holiday-calendar]]"
    type: derived_from
  - target: "[[concepts/icalendar-recurrence-rules]]"
    type: related_to
  - target: "[[concepts/chinese-lunar-calendar-rules]]"
    type: related_to
  - target: "[[concepts/holiday-date-timezone-safety]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/Dayfold 全球节日日历技术方案|Dayfold 全球节日日历技术方案]]"
---

# 节日日期规则引擎（四类规则与可扩展历法）

除固定日期外，节日日期不是查表常量，而是"年份 + 规则"的函数。[[projects/dayfold/references/dayfold-global-holiday-calendar|Dayfold 节日日历方案]] 首期定义了四类规则，本页把它的建模决策抽成可复用的引擎设计。

## 四类规则

| 规则 | 适用场景 | 例子 | 结构要点 |
|---|---|---|---|
| `fixed` 固定日期 | 每年日期固定 | 元旦 1-1、情人节 2-14、圣诞 12-25、美国独立日 7-4 | `month` + `day` |
| `nthWeekday` 每月第 N 个星期几 | 浮动但规则简单 | 美国母亲节 5 月第二个周日、感恩节 11 月第四个周四、劳动节 9 月第一个周一 | `month` + `weekday` + `occurrence` |
| `easter` 复活节 | 教会历法推算 | Easter Sunday 及其衍生节日 | 独立 `EasterCalculator` |
| `relative` 相对日期 | 以另一节日为基准 | Good Friday = Easter − 2 天 | `baseHolidayID` + `offsetDays` |

`weekday` 建议统一用 ISO 星期定义（Monday = 1 … Sunday = 7），`occurrence` 表示第几个。

## 复活节与衍生节日

- 西方教会通常按格里高利历计算，复活节落在 **3 月 22 日至 4 月 25 日**之间，需要独立的 `EasterCalculator`（`calculate(year:calendar:)`）。
- 衍生节日用相对偏移表达：

| 节日 | 相对复活节 |
|---|---|
| Easter Sunday | 当天 |
| Good Friday | −2 天 |
| Easter Monday | +1 天 |
| Palm Sunday | −7 天 |
| Ash Wednesday | −46 天 |

- 不同宗教传统可能采用不同的复活节计算体系，方案首期只实现西方教会算法——其他传统的算法与差异在来源里没有展开。^[ambiguous]

## 建模：用类型标识结构体，不用关联值枚举

`HolidayCalculation` 建议是带 `type: RuleType` 的 Codable 结构体，`month` / `day` / `weekday` / `occurrence` / `offsetDays` / `baseHolidayID` 全部为可选字段，不同规则只填对应字段。理由是避免关联值枚举带来的 JSON 编码复杂度；后续要加农历、伊斯兰历时只需扩展 `RuleType`。

相对规则依赖基准节日先算出来，所以规则之间存在求值顺序，引擎需要按依赖解析而不是简单遍历。^[inferred]

## 与既有规则系统的关系

- `nthWeekday` 等价于 [[concepts/icalendar-recurrence-rules|RRULE]] 的 `FREQ=YEARLY;BYMONTH=5;BYDAY=2SU` 这类受限子集——只覆盖"某月第 N 个星期几"，不需要 RRULE 的完整表达力。^[inferred]
- 农历节日（春节、端午、中秋）不能用固定公历日期，必须有独立的农历转换能力，规则细节见 [[concepts/chinese-lunar-calendar-rules]]。
- 伊斯兰历节日（斋月、开斋节）还要考虑历法与地区差异，来源未给算法。

## Open Questions

- 固定日期落在 2 月 29 日时，非闰年如何处理？来源未定义。
- 相对规则的基准链是否允许循环依赖，需要引擎显式检测吗？
- 相对偏移跨年（如 12-31 + 1 天）时，年度缓存如何归年？
- 伊斯兰历与农历规则接入后，`HolidayCalculation` 的可选字段模型是否仍然够用？

## Sources

- [[_raw/_archived/Dayfold 全球节日日历技术方案.md]] — 第 6 节"节日计算规则"与第 7 节"数据模型设计"
