---
title: cron & Calendar.RecurrenceRule
category: misc
tags: [swift, ios, programming, concept]
sources:
  - "https://nshipster.com/cron-and-calendar-recurrencerule"
source_url: "https://nshipster.com/cron-and-calendar-recurrencerule"
summary: >-
  NSHipster 用「每月第一个周日」和「11 月第四个周四」解释 cron 的 OR 语义为何写不出序号星期，再对比 Foundation 的 Calendar.RecurrenceRule、swift-rrule，以及 Easter 这类任何循环规则都无法表达的计算。
valid_from: 2026-11-23
affinity: {}
promotion_status: misc
stub: false
provenance:
  extracted: 0.94
  inferred: 0.05
  ambiguous: 0.01
base_confidence: 0.45
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
created: 2026-12-02T09:27:38Z
updated: 2026-12-02T09:27:38Z
---

# cron & Calendar.RecurrenceRule

Mattt Thompson 于 2026-11-23 在 NSHipster 发布的文章。起因是他给自己写的一个周日回顾工具：cron 表达不了「每月第一个周日」，只能每周日启动、在命令里检查日期；而 11 月的第四个周四（美国感恩节）同样写不出来。文章由此展开 cron 与 iCalendar `RRULE` 的表达力差异，并介绍 Foundation 和作者自己的 [[entities/swift-rrule]]。

## cron 的五字段与 OR 语义

cron 表达式有五个字段：分、时、日（DOM）、月、星期（DOW）。DOW 取 0–7，周日同时占两端。

想表达「每月第一个周日」，很自然会写：

```plaintext
0 17 1-7 * 0
```

但 `crontab(5)` 规定：**如果 DOM 和 DOW 两个字段都被限制（都不是 `*`），命令在任一字段匹配时就会运行**。所以它在 2026 年 11 月会运行 11 次：1–7 日各一次，再加 8、15、22、29 日——而不是一次。这是 crontab 里少见的「多填一个字段反而跑得更频繁」。

常见规避是把判断放进命令：

```plaintext
0 17 * * 0  [ "$(date +\%d)" -le 7 ] && monthly-review
```

补充事实：

- 一些调度器扩展了语法，例如 Quartz 的 `FRI#3` 表示每月第三个周五；macOS 自带 cron 不支持。
- macOS cron 有一个「漏洞」：以 `*` 开头的日字段不算 restricted，所以 `0 17 1-7 * */7` 只会在第一个周日运行（`*/7` 匹配 0 和 7，都是周日）；其它调度器未必同样处理。
- `launchd` 也不解决问题。`StartCalendarInterval` 同时设置 `Day` 与 `Weekday` 时，man page 说「任一匹配即启动」，但在 macOS 27 的实测中，只按 weekday 匹配，日字段被忽略。

## 感恩节：三种规则，只差 BYDAY

美国感恩节的历史恰好是一组循环规则的对照：

- 1863 年林肯确定「11 月最后一个周四」；
- 1939 年 11 月有五个周四，罗斯福为延长购物季改成「倒数第二个周四」，23 个州跟随、22 个州保留旧日期、3 个州两个都过，被戏称 “Franksgiving”；
- 1941-12-26 国会立法定为「第四个周四」。

三者都以 `FREQ=YEARLY;BYMONTH=11` 开头，只差 `BYDAY`：

| 版本 | BYDAY | 1939 | 1940 | 1941 |
|---|---|---|---|---|
| 林肯 | `-1TH` | Nov 30 | Nov 28 | Nov 27 |
| 罗斯福 | `-2TH` | Nov 23 | Nov 21 | Nov 20 |
| 国会 | `4TH` | Nov 23 | Nov 28 | Nov 27 |

`RRULE` 来自 iCalendar（`.ics`）。1998 年成为 RFC 2445，由 Lotus 与 Microsoft 的工程师基于 1990 年代中期 Versit Consortium（Apple、AT&T、IBM、Siemens）的 vCalendar 写成；2009 年被 RFC 5545 取代。

与 cron 按字段匹配时钟不同，**RRULE 从 FREQ 出发、用 BY* 收窄**：`BYDAY=4TH` 是第四个周四，`BYDAY=-1TH` 是最后一个；「每月第一个周日」就是 `FREQ=MONTHLY;BYDAY=1SU`。

## Calendar.RecurrenceRule

EventKit 从 iOS 4 起就有 `EKRecurrenceRule`，但它依附于某个日历事件。iOS 18 / macOS 15 起 Foundation 有了自己的 `Calendar.RecurrenceRule`：

```swift
let calendar = Calendar(identifier: .gregorian)
let thanksgiving = Calendar.RecurrenceRule.yearly(
    calendar: calendar,
    months: [11],
    weekdays: [.nth(4, .thursday)]
)
let start = calendar.date(from: DateComponents(year: 2026))!
for date in thanksgiving.recurrences(of: start).prefix(3) { ... }
// Thursday, November 26, 2026
// Thursday, November 25, 2027
// Thursday, November 23, 2028
```

规则持有 calendar，因此能处理时区与夏令时；`recurrences(of:)` 返回序列，无结束的规则只要不取全部就没问题。

**但它并未完全遵循自己声称的 RFC 5545。** 截至 macOS 27，带「无序号星期」的月规则只给每月第一个该星期，而不是所有该星期：

```swift
let lastWeekday = Calendar.RecurrenceRule.monthly(
    calendar: calendar,
    weekdays: [.every(.monday), .every(.tuesday), .every(.wednesday),
               .every(.thursday), .every(.friday)],
    setPositions: [-1]
)
// macOS 27 实际给出：1 月 7 日（周三）、2 月 6 日（周五）、3 月 6 日（周五）
// RFC 语义应为每月最后一个工作日
```

带序号的星期（如 `4TH`）结果正确；macOS 27 之前，如果一周从周一开始，连序号星期也会出错。作者已提交 swift-foundation issue #2464 与 #1387。

## swift-rrule

Foundation 还缺两件事：没有从 `RRULE` 字符串初始化的入口，也没有把规则描述成人类语言的能力。`swift-rrule` 补齐三点——解析、英/德/西/法描述、自己计算日期，并以 RFC 中的每个示例作为测试基准：

```swift
let rule = try RecurrenceRule.parse("FREQ=YEARLY;BYMONTH=11;BYDAY=4TH")
rule.formatted()  // "Annually in November on the fourth Thursday"

let lastWeekday = try RecurrenceRule.parse("FREQ=MONTHLY;BYDAY=MO,TU,WE,TH,FR;BYSETPOS=-1")
// Friday, January 30, 2026 / Friday, February 27, 2026 / Tuesday, March 31, 2026
```

它还支持与 `Calendar.RecurrenceRule` 双向转换。

## 循环规则的边界：Easter 与 Computus

RFC 5545 甚至为「11 月第一个周一之后的周二」（美国总统选举）给出了绕口的写法：

```plaintext
FREQ=YEARLY;INTERVAL=4;BYMONTH=11;BYDAY=TU;BYMONTHDAY=2,3,4,5,6,7,8
```

但 **Easter 无法用任何循环规则表达**。复活节是「3 月 21 日或之后第一个满月后的周日」——不是天上的满月，而是按表推算的「教会满月」（农历月第 14 天），这套算法叫 computus。

关键论证：规则的每个部件都只检查格里高利历的字段（月、日、星期、年第几周），没有部件知道月亮。2009 与 2026 都是周四开始的平年，日历逐日相同，但复活节分别是 4 月 12 日与 4 月 5 日；任何按年运行的规则都无法区分。复活节日期确实会重复，周期是 **5,700,000 年**。

历法改革本身也是为了复活节：1582 年教皇格里高利十三世颁布《Inter gravissimas》，删掉 10 天、规定世纪年除非被 400 整除否则不闰，把春分拉回原位；英国及其殖民地直到 1752 年才跟进（删 11 天），`cal 9 1752` 至今能看到 9 月 3 日后直接跳到 14 日。

Apple 自己也不试图用规则表达复活节：美国假日日历是一个 iCloud 订阅的 `.ics`，感恩节写成 `FREQ=YEARLY;COUNT=5;BYDAY=4TH;BYMONTH=11`，复活节则是到 2029 年为止的五个独立事件。需要复活节日期时只能写代码，例如 1876 年《Nature》刊登的算法（文章附了 Swift 版，2026 年算出 4 月 5 日）。1928 年英国《Easter Act》想改成「4 月第二个周六后的周日」，规则很好写，但近一个世纪仍未生效。

## 一个观察

循环规则出现在意想不到的地方：ChatGPT 应用的定时任务，底层就是 iCalendar 事件，带 `RRULE`。文章结尾的论点是「默认值有惯性」：1970 年代定下的 cron 五字段、1998 年标准化的 RRULE、1582 年为复活节定下的闰年规则，都仍在影响今天的软件。

## Concepts

- [[concepts/icalendar-recurrence-rules]] — RRULE 的完整语法与语义
- [[entities/swift-rrule]] — 文章介绍的 Swift 实现
- [[references/swift-rrule-internals]] — 解析器与展开引擎
- [[skills/obsidian-wiki-daily-cron-macos]] — vault 自身的 cron 使用场景

## Open Questions

- Foundation 的偏差是文档与实现脱节，还是对 RFC 的有意简化？作者只记录了 bug，未给出官方解释。
- 除 `FRI#3` 外，还有哪些调度器扩展了 cron 的序号星期语法？文章只举了 Quartz。

## Related

- [[concepts/icalendar-recurrence-rules]]
- [[entities/swift-rrule]]
- [[references/swift-rrule-internals]]

## Sources

- <https://nshipster.com/cron-and-calendar-recurrencerule> — 原文（2026-11-23；本次通过 defuddle 抓取，无本地快照）
- swift-foundation issues：[#2464](https://github.com/swiftlang/swift-foundation/issues/2464)、[#1387](https://github.com/swiftlang/swift-foundation/issues/1387)
