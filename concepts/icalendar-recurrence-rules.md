---
title: iCalendar 循环规则（RFC 5545 RRULE）
category: concepts
tags: [concept, programming, swift]
aliases: [RFC 5545, RRULE, iCalendar recurrence, 循环规则]
sources:
  - "repo:github.com/mattt/swift-rrule"
  - "https://nshipster.com/cron-and-calendar-recurrencerule"
  - "_raw/_archived/Dayfold 全球节日日历技术方案.md"
summary: >-
  RFC 5545 定义的 RRULE 语法与展开语义：FREQ 与 BY* 部件如何筛选/展开日期、DTSTART 如何补全信息、WKST 与周编号、夏令时边界，以及 400 年周期作为终止判据；附 cron 表达力对照。
provenance:
  extracted: 0.83
  inferred: 0.15
  ambiguous: 0.02
base_confidence: 0.66
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
created: 2026-12-02T07:20:20Z
updated: 2026-12-17T11:14:05Z
relationships:
  - target: "[[entities/swift-rrule]]"
    type: related_to
  - target: "[[references/swift-rrule-internals]]"
    type: related_to
  - target: "[[misc/web-nshipster-com-cron-calendar-recurrencerule]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/Dayfold 全球节日日历技术方案|Dayfold 全球节日日历技术方案]]"
---

# iCalendar 循环规则（RFC 5545 RRULE）

`RRULE` 是 iCalendar（RFC 5545）里描述「多久重复一次」的属性，被 Google Calendar、Outlook、Apple 日历等广泛使用。一条规则由分号分隔的 `KEY=VALUE` 部件组成，`FREQ` 必填：

```
FREQ=WEEKLY;INTERVAL=2;BYDAY=MO,WE,FR
FREQ=YEARLY;BYMONTH=11;BYDAY=4TH
FREQ=MONTHLY;BYMONTHDAY=-1
```

## 部件一览

| 部件 | 含义 | 取值范围 |
|---|---|---|
| `FREQ` | 重复粒度 | `SECONDLY` `MINUTELY` `HOURLY` `DAILY` `WEEKLY` `MONTHLY` `YEARLY` |
| `INTERVAL` | 每隔多少个周期 | ≥ 1 |
| `COUNT` | 总共产生多少次 | ≥ 1，与 `UNTIL` 互斥 |
| `UNTIL` | 截止日期（含当天） | UTC 日期时间为主，也接受本地时间/纯日期 |
| `BYSECOND` | 秒 | 0–60（60 表示闰秒，多数实现按 59 处理） |
| `BYMINUTE` | 分 | 0–59 |
| `BYHOUR` | 时 | 0–23 |
| `BYDAY` | 星期，可带序号 | `MO` … `SU`，或 `1SU`、`-1MO` 等 |
| `BYMONTHDAY` | 日 | ±1–31，负数从月末倒数 |
| `BYYEARDAY` | 年内第几天 | ±1–366 |
| `BYWEEKNO` | 年内第几周 | ±1–53 |
| `BYMONTH` | 月 | 1–12 |
| `BYSETPOS` | 在每轮候选集合中取第几个 | ±1–366，必须与其它 `BY*` 同时出现 |
| `WKST` | 一周从周几开始 | 默认 `MO` |

## 语义要点

### DTSTART 补全规则没说的部分

RFC 5545 §3.3.10 规定：规则本身没包含、但确定每次实例时间所需的信息，从事件的开始时间（`DTSTART`）派生。最典型的例子是 `FREQ=MONTHLY`——它自己没说「每月几号」，就取 `DTSTART` 的日号。同理，`FREQ=WEEKLY` 没写 `BYDAY` 时取开始日期的星期；只有 `BYWEEKNO` 的年规则由 `DTSTART` 提供星期。^[inferred]

### BY* 既是「展开」也是「筛选」

同一个 `BY*` 部件会随 `FREQ` 改变角色：在 `FREQ=YEARLY` 下，`BYMONTH` 是展开（从选定月份生成候选日）；在 `FREQ=MONTHLY` 下，`BYMONTH` 只是筛选（不等于该月的周期直接跳过）。带序号的 `BYDAY`（如 `1MO`）只在 `MONTHLY` / `YEARLY` 中按「当月/当年第几个星期几」计数；换到其它频率，它就退化成「所有该星期几」。^[inferred]

### BYSETPOS 的集合边界

`BYSETPOS` 在一个由 `FREQ` + `INTERVAL` 定义的**周期集合**内选位置，而不是从 `DTSTART` 开始数。例如 `FREQ=WEEKLY;BYDAY=MO,WE,FR;BYSETPOS=1` 取的是「每周的周一」，即使第一条实例早于 `DTSTART` 也不会被算进去。

### WKST 与周编号

- 一周从 `WKST` 指定的星期开始。
- 第 1 周是「该年至少含 4 天」的第一周，所以 1 月初可能属于上一年的最后一周，12 月末可能属于下一年的第 1 周。
- `WKST` 只在能改变日期时才影响结果：`INTERVAL>1` 且带 `BYDAY` 的周规则、带 `BYSETPOS` 且 `BYDAY` 不止一个星期的周规则、以及任何带 `BYWEEKNO` 的规则。

### 夏令时边界

RFC 5545 §3.3.5 对本地时间给出两条规则：

- 时钟回拨导致同一本地时间出现两次：取**第一次**。
- 时钟前拨导致本地时间不存在：使用**跳变前**的 UTC offset，于是 2:30 变成 3:30。
- 如果因此产生重复实例，按 §3.8.5.3 忽略重复项，且重复项不计入 `COUNT`。

### 不会匹配的规则如何终止

格里高利历每 400 年重复一次。如果一条规则在完整周期内都产生不了日期（例如 `FREQ=YEARLY;BYMONTH=2;BYMONTHDAY=30`），它永远不会有日期，展开应在检查完该周期后结束。实现上的搜索上限是 400 年（`INTERVAL=1`），其它规则最长为 400 × interval。

## cron 与 RRULE 的表达力差异

cron 与 RRULE 解决的是同一个问题，但模型不同：**cron 按字段匹配时钟，RRULE 从频率出发、用 BY* 收窄**。

### cron 的 OR 陷阱

cron 五字段：分、时、日（DOM）、月、星期（DOW）。当 DOM 与 DOW **都被限制**时，二者是「或」关系：

```
# 想表达「每月第一个周日」，实际会在 1-7 日以及每个周日都运行
0 17 1-7 * 0
```

2026 年 11 月，这条表达式会运行 11 次。标准规避是在命令内部检查日期（`[ "$(date +%d)" -le 7 ]`）。macOS cron 有一个实现漏洞：以 `*` 开头的日字段不算 restricted，`0 17 1-7 * */7` 只匹配第一个周日；Quartz 则扩展出 `FRI#3` 这类序号语法。`launchd` 的 `StartCalendarInterval` 同时设置 `Day` 与 `Weekday` 时，在 macOS 27 实测只按 weekday 匹配。

### RRULE 的序号星期

同一需求在 RRULE 里直接可写：

| 需求 | cron | RRULE |
|---|---|---|
| 每月第一个周日 | 无法直接表达 | `FREQ=MONTHLY;BYDAY=1SU` |
| 11 月最后一个周四 | 无法直接表达 | `FREQ=YEARLY;BYMONTH=11;BYDAY=-1TH` |
| 11 月第四个周四 | 无法直接表达 | `FREQ=YEARLY;BYMONTH=11;BYDAY=4TH` |

感恩节的三种历史规则就是同一 `FREQ=YEARLY;BYMONTH=11` 下的 `BYDAY=-1TH` / `-2TH` / `4TH`，只差一个部件。

### 连 RRULE 也表达不了的：Easter

RFC 5545 能为美国总统选举写出 `FREQ=YEARLY;INTERVAL=4;BYMONTH=11;BYDAY=TU;BYMONTHDAY=2,3,4,5,6,7,8`，但**复活节无法用任何循环规则表达**。复活节是「3 月 21 日或之后第一个教会满月后的周日」，由 computus 按表推算；规则的所有部件都只看格里高利历字段（月、日、星期、周），没有部件知道月亮。2009 与 2026 都是周四开始的平年、日历逐日相同，但复活节分别是 4 月 12 日与 4 月 5 日，按年运行的规则无法区分。复活节日期以 **5,700,000 年**为周期重复。

Apple 自己的美国假日日历也不尝试：感恩节写成 RRULE，复活节则是到 2029 年为止的逐条事件。需要 Easter 日期时只能调用 computus 算法（1876 年《Nature》刊登的版本仍在使用）。

## 对实现的启示

- **解析必须完整。** 如果某个部件解析成功却不参与描述或展开，系统就会静默丢信息；因此严格解析（拒绝未知/重复/越界）比「宽容忽略」更安全。
- **不要直接拿 `Calendar` 做展开。** 不同 `Calendar.Identifier` 的月份/天数可能不同，而 RFC 只定义在格里高利历上；实现应固定 proleptic Gregorian 算术，`Calendar` 只提供时区。^[inferred]
- **参考实现会分歧。** 即便都是成熟库，python-dateutil 与 Foundation 在上述边界（无序号的 `BYDAY`、`BYWEEKNO`、`BYSETPOS`、DST 重复时刻）上也可能给出不同结果，需要以 RFC 原文为准并显式记录差异。

## Related

- [[misc/web-nshipster-com-cron-calendar-recurrencerule]] — cron 与 RRULE 的对照及 Easter 论证
- [[concepts/chinese-lunar-calendar-rules]] — 另一套历法规则：天文定义朔/节气 vs 格里高利历的 RRULE
- [[entities/swift-rrule]] — 按本语义实现的 Swift 库
- [[references/swift-rrule-internals]] — 上述语义如何落到解析器与展开引擎
- [[concepts/swift-fundamentals]] — Swift 值类型与枚举建模
- [[concepts/holiday-date-rule-engine]] — 节日引擎的四类规则；其中「每月第 N 个星期几」等价于 `FREQ=YEARLY;BYMONTH=…;BYDAY=…` 的受限子集 ^[inferred]

## Sources

- <https://github.com/mattt/swift-rrule> — README 与 DocC 中引述的 RFC 5545 条款（2026-12-02 克隆读取）
- <https://nshipster.com/cron-and-calendar-recurrencerule> — cron 对照、感恩节历史与 computus 论证（2026-11-23）
- [[_raw/_archived/Dayfold 全球节日日历技术方案.md]] — 节日引擎的 `NthWeekdayRule` 建模（2026-12-17 摄入）
