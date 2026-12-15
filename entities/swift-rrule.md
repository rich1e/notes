---
title: swift-rrule
category: entities
tags: [swift, ios, entity, open-source]
aliases: [RRULE, swift-rrule]
sources:
  - "repo:github.com/mattt/swift-rrule"
  - "https://nshipster.com/cron-and-calendar-recurrencerule"
summary: >-
  Mattt 的 Swift 库，解析 RFC 5545 的 RRULE 字符串、按 RFC 语义惰性展开日期，并用英/德/西/法四种语言描述规则；补上 Foundation `Calendar.RecurrenceRule` 不能解析字符串、不能自然语言描述的缺口。
provenance:
  extracted: 0.90
  inferred: 0.08
  ambiguous: 0.02
base_confidence: 0.66
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
created: 2026-12-02T07:20:20Z
updated: 2026-12-02T09:27:38Z
relationships:
  - target: "[[concepts/icalendar-recurrence-rules]]"
    type: implements
  - target: "[[references/swift-rrule-internals]]"
    type: related_to
  - target: "[[concepts/swift-fundamentals]]"
    type: related_to
  - target: "[[misc/web-nshipster-com-cron-calendar-recurrencerule]]"
    type: related_to
---

# swift-rrule

`mattt/swift-rrule` 是一个 Swift Package，围绕 RFC 5545 的 `RRULE` 提供三件事：**解析**规则字符串、**展开**规则对应的日期、用**自然语言**描述规则。它的存在理由很直接：Foundation 的 `Calendar.RecurrenceRule` 能列日期，却既不能解析 `RRULE` 字符串，也不能把规则说成人话。^[inferred]

作者 Mattt Thompson 在 2026-11-23 的 NSHipster 文章 [[misc/web-nshipster-com-cron-calendar-recurrencerule]] 中介绍了这个包，并说明它以 RFC 5545 中的每个示例作为测试基准。

- 仓库：<https://github.com/mattt/swift-rrule>
- 作者：Mattt Thompson
- License：MIT
- 版本：README 示例以 `from: "0.1.0"` 起步
- Swift 6.1+ / Xcode 16.3+

## API 速览

```swift
import RRULE

let rule = try RecurrenceRule.parse("FREQ=WEEKLY;INTERVAL=2;BYDAY=MO,WE,FR")
rule.localizedDescription(in: Locale(identifier: "en_US"))
// Every other week on Monday, Wednesday, and Friday, with weeks starting on Monday
rule.formatted(.recurrence(locale: Locale(identifier: "de_DE")))
// Alle 2 Wochen am Montag, Mittwoch und Freitag, mit Wochenbeginn am Montag
String(describing: rule)
// FREQ=WEEKLY;INTERVAL=2;BYDAY=MO,WE,FR
```

| 能力 | 入口 |
|---|---|
| 解析（抛错） | `RecurrenceRule.parse(_:)` → `ParseError` |
| 解析（可失败） | `init?(parsing:)` |
| 序列化回 RFC 字符串 | `description`（省略默认值，`UNTIL` 写成 UTC） |
| 惰性展开日期 | `recurrences(of:in:calendar:)` |
| 自然语言描述 | `formatted()` / `formatted(_:)` / `localizedDescription(in:startingAt:)` |
| 自定义 `FormatStyle` | `RecurrenceRule.FormatStyle` 与 `.recurrence` 静态工厂 |
| 转 Foundation | `Calendar.RecurrenceRule(_:calendar:)` |
| 从 Foundation 转回 | `RecurrenceRule(_:)`，并可用 `localizedDescription` 描述 Foundation 规则 |

模型字段与 RFC 部件一一对应：`frequency`、`interval`、`count`/`until`、`bySeconds`、`byMinutes`、`byHours`、`byWeekdays`（支持 `1SU`、`-1MO` 这类带序号形式）、`byMonthDays`、`byYearDays`、`byWeeks`、`byMonths`、`bySetPositions`、`weekStart`。初始化器会去重并保留首次出现的顺序。

## 设计取舍

- **严格解析是刻意的。** 解析器拒绝未知、重复、格式错误与越界的部件，因为「描述必须覆盖规则的每一个部件」——如果解析时放过一个无法描述的部件，生成的句子就会悄悄丢信息。
- **两种失败语义并存。** 接受不可信文本用 `parse(_:)` / `init(parsing:)`（报告错误、不 trap）；用值构造的公开初始化器则在越界时 trap，与 Foundation 其它值类型一致。^[inferred]
- **日期展开不依赖 `Calendar`。** RFC 5545 定义在格里高利历上，库内部用 proleptic Gregorian 的日序号算术，`Calendar` 只贡献时区。
- **本地化只写句子模板。** 星期/月名、列表连接词、序数、数字、时间格式全部取自 Foundation 的 CLDR 数据，内置语言为英语、德语、西班牙语、法语，其余语言回退英语。

## 平台与版本门槛

| 能力 | 最低要求 |
|---|---|
| 库本身 | macOS 13 / iOS 16 / tvOS 16 / watchOS 9 / visionOS 1 |
| `Calendar.RecurrenceRule(_:calendar:)` | macOS 15 / iOS 18 / tvOS 18 / watchOS 11 / visionOS 2 |
| `RecurrenceRule(_:)`（从 Foundation 转回） | macOS 15.2 / iOS 18.2 / tvOS 18.2 / watchOS 11.2 / visionOS 2.2 |

## 限制与陷阱

- **Foundation 的展开结果不等同 RFC 5545。** 截至 macOS 27 SDK，`FREQ=MONTHLY;INTERVAL=2;BYDAY=TU` 这类「无序号星期」规则、`BYSETPOS` 与 `BYWEEKNO` 组合，Foundation 给出的日期都与 RFC 不同；`FREQ=YEARLY;BYDAY=20MO` 甚至会搜索 30 秒以上然后 trap。要列日期，用本库的 `recurrences(of:in:calendar:)`。
- 在 macOS 15 / 26 上，转成 Foundation 后带序号星期的规则也会偏，例如 `FREQ=YEARLY;BYMONTH=11;BYDAY=4TH` 从 2026 年起被算成 11 月 19 日而非 26 日。作者已就相关偏差提交 swift-foundation issue [#2464](https://github.com/swiftlang/swift-foundation/issues/2464)（无序星期月规则）与 [#1387](https://github.com/swiftlang/swift-foundation/issues/1387)（周一起始时的序号星期）。
- `UNTIL` 没写时区时，按当前时区解释。
- 转换是**全有或全无**：Foundation 无法表达 `FREQ=SECONDLY`、闰秒 `BYSECOND=60`、闰月或非格里高利月历，转换返回 `nil`，而不是悄悄丢部件。

## 何时选用

需要「解析第三方日历（Google Calendar / iCalendar 导出）里的 RRULE」「把规则讲给用户听」「严格按 RFC 而非 Foundation 的近似语义展开」时用它。只是需要 Foundation 已有的日期枚举、且规则完全由代码构造时，可以不用它。^[inferred]

## Related

- [[misc/web-nshipster-com-cron-calendar-recurrencerule]] — 作者本人的介绍文章：cron 的局限、Foundation 偏差与 Easter 边界
- [[concepts/icalendar-recurrence-rules]] — RFC 5545 规则语义本身
- [[references/swift-rrule-internals]] — 解析器、展开引擎与本地化的内部设计
- [[concepts/swift-fundamentals]] — Swift 类型系统与协议导向背景
- [[concepts/swift-concurrency]] — 模型的 `Sendable` / 值语义

## Sources

- <https://github.com/mattt/swift-rrule> — 仓库（2026-12-02 克隆读取 README、DocC 与源码；无本地快照）
- <https://nshipster.com/cron-and-calendar-recurrencerule> — 作者介绍文章（2026-11-23）
