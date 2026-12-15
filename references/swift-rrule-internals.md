---
title: swift-rrule 内部设计
category: references
tags: [swift, reference, codebase-structure]
aliases: [swift-rrule architecture, RRULE internals]
sources:
  - "repo:github.com/mattt/swift-rrule"
summary: >-
  swift-rrule 的模块划分与数据流：严格解析器 → 统一校验的模型 → 惰性日期展开引擎（DayFilter + 迭代器）→ 基于 CLDR 与语言模板的短语本；附 Foundation 桥接与差分测试策略。
provenance:
  extracted: 0.84
  inferred: 0.13
  ambiguous: 0.03
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-12-02
tier: supporting
created: 2026-12-02T07:20:20Z
updated: 2026-12-02T07:20:20Z
relationships:
  - target: "[[entities/swift-rrule]]"
    type: related_to
  - target: "[[concepts/icalendar-recurrence-rules]]"
    type: implements
  - target: "[[entities/swift-markdown]]"
    type: related_to
---

# swift-rrule 内部设计

这是一个约 3,200 行、13 个源文件的 Swift Package。代码量不大，但把「解析 / 校验 / 展开 / 本地化 / 平台桥接」五件事分得很清楚。

## 模块划分

| 文件 | 职责 |
|---|---|
| `RecurrenceRule.swift` | 模型：`Frequency`、`Weekday`、`WeekdayRule`、全部 `BY*` 字段；统一校验与去重；`Codable`；RFC 字符串输出 |
| `RecurrenceRuleParser.swift` | 字符串 → 模型；`ParseError` 的 9 种错误 |
| `RecurrenceRule+Recurrences.swift` | 惰性日期展开：`Recurrences`、`Iterator`、`DayFilter`；周期/日两种生成策略 |
| `Gregorian.swift` | proleptic Gregorian 日序号算术（Hinnant `days_from_civil` / `civil_from_days`）、floor 除法/取模、GCD |
| `RecurrenceRulePhrasebook.swift` | 语言模板协议：一组闭包，每种语言只提供句子模板 |
| `RecurrenceRulePhrasebook+en/de/es/fr.swift` | 四种内置语言 |
| `RecurrenceRulePhrasebook+Formatting.swift` | 子句拼装顺序、`WKST` 何时出现、`DTSTART` 隐含日、时间子句 |
| `RecurrenceRuleFormatStyle.swift` | `FormatStyle` 适配，`.recurrence` 静态工厂 |
| `Calendar+RecurrenceRule.swift` | 与 Foundation `Calendar.RecurrenceRule` 的双向转换及可用性守卫 |

## 数据流

```
RRULE 字符串
   │  RecurrenceRuleParser.parse
   ▼
RecurrenceRule.validated  ──► 归一化模型（去重、范围检查、组合约束）
   │
   ├─► description            → 回写 RFC 字符串（省略默认值）
   ├─► FormatStyle → Phrasebook → RecurrenceFormattingContext（CLDR）→ 自然语言
   ├─► recurrences → Iterator → DayFilter → 日期序列
   └─► Calendar.RecurrenceRule 桥接
```

**校验只有一个入口**：`RecurrenceRule.validated` 同时服务于解析器、公开初始化器、`Codable` 解码与 Foundation 转换。公开初始化器在失败时 `preconditionFailure`，解析路径则把 `nil` 翻译成具体的 `ParseError`。^[inferred]

## 解析器的严格性

- 接受可选 `RRULE:` 前缀；键名、频率、星期码大小写不敏感。
- 用 `seenKeys` 拒绝重复部件；空字符串、空部件、缺 `FREQ` 各有独立错误。
- `COUNT` 与 `UNTIL` 同时出现直接报 `invalidCombination`。
- `BYSETPOS` 没有其它 `BY*` 伴随也报 `invalidCombination`。
- `BYDAY` 解析取最后两个字符作星期码、前面作有符号序号，并用 `isValidSignedOrdinal(_:limit:)` 统一检查 ±1…±limit。

设计意图：**描述要覆盖每一个部件**，所以解析阶段不能接受「能读懂但描述不出来」的输入。^[inferred]

## 展开引擎

### 两种生成策略

- **日及更长的频率**（DAILY 以上）：按「周期」生成。年 → 月 → 日；周 → 7 天；月 → 该月所有候选日。周期内的时/分/秒组合预计算成 `timesOfDay`。
- **亚日频率**（HOURLY / MINUTELY / SECONDLY）：按「天」生成，在一天内按 `step` 网格推进，`periodOffsets` 给出周期内偏移。

### DayFilter：把规则预编译成逐日判定

`DayFilter` 在迭代开始前把 `BYMONTH`、`BYWEEKNO`、`BYYEARDAY`、`BYMONTHDAY`、`BYDAY` 编译成布尔数组/集合，并提供：

- `selectsDays`：规则是否有部件在选择日期（否则由 `DTSTART` 提供）。
- `defaultWeekday`：年规则只有 `BYWEEKNO` 时，由 `DTSTART` 提供星期。
- `ordinalsCountWithinMonth`：带序号 `BYDAY` 在月内还是年内计数。
- `matchesWeekNumber`：按 `WKST` 与「第 1 周至少 4 天」定位 week-year，处理 1 月初/12 月末跨年。

### 终止判据

`prepareDaily` 计算 `searchLimit = cycle / gcd(cycle, interval)`，其中 yearly=400、monthly=4800、weekly=400 年天数/7、其余=400 年天数。连续 `searchLimit` 个周期没有产出就判定规则永远无解。亚日频率用 `gcd(step, 86400)` 判断「某时刻是否可能落在网格上」，并用 `gcd(400 年天数, daysPerGrid)` 求搜索上限。

### 时区与 DST

展开在「本地墙上时间」进行：`startWall` 是本地秒数，`resolve(_:)` 把墙上时间映射回 `Date`。

- 前后 offset 相同：直接映射。
- 回拨导致两个合法瞬间：取较早者。
- 前拨导致不存在：返回「前 offset」对应的瞬间，并标记 `isShifted`，放入 `pending` 队列；后续按时间顺序插入，保证输出单调。^[inferred]
- `deliver` 丢弃早于 `DTSTART`、重复、超过 `UNTIL`、越过 `range.upperBound` 的日期；`COUNT` 只统计真正交付的实例。

### 其它边界

- `BYSECOND=60` 在迭代器中夹到 59。
- `UNTIL` 是包含边界的。
- 无 `COUNT`/`UNTIL` 时序列无限，必须取 prefix 或传 `range`。
- 有 `range` 且规则无界时，会把起始周期直接跳到区间下界附近，避免从头扫描。

## 本地化架构

`RecurrenceRulePhrasebook` 是一个「属性为闭包」的值类型：每个部件对应一个子句闭包（frequency、monthsClause、weekdaysClause、hoursClause、countClause…）。它只负责**句子模板**；名字、列表连接词、序数、数字、日期、时间全部来自 `RecurrenceFormattingContext` 封装的 Foundation CLDR 数据。

三个值得注意的细节：

1. **语言一致性**：phrasebook 会检查请求 locale 的语言；不匹配时替换成该语言的代表 locale（如 `pt_BR` → `en_US`），避免英文模板配葡萄牙语月名。
2. **`WKST` 子句只在能改变日期时出现**：`weekStartChangesDates(of:)` 编码了 RFC 的三类条件；出现时星期列表按规则周序而非 locale 周序排列。
3. **时间子句不臆造分钟**：只有「时 × 分 × 秒」组合 ≤ 8 时才把分钟写进时间；否则只写小时，避免把 `DTSTART` 提供的分钟说成规则的一部分。

`startDate` 传入后，周/月/年规则若自身不选日，描述会补上隐含日（如 "Monthly on the 15th"）。

## Foundation 桥接

- `Calendar.RecurrenceRule(rule, calendar:)`：把 `WKST` 写成 `firstWeekday`、`minimumDaysInFirstWeek = 4`；`FREQ=SECONDLY`、`BYSECOND=60`、非格里高利月历返回 `nil`。
- `RecurrenceRule(foundationRule)`：要求月历与格里高利一致且无闰月；`@unknown default` 上返回 `nil`，防止未来 Foundation 新增频率被静默降级。
- 两边转换都是「全有或全无」，因为部分转换会得到另一条规则。

## 测试策略

- `UsageTests` 直接跑 README 示例，防止文档漂移。
- `RFCExampleTests` 覆盖 RFC 5545 §3.8.5.3 的官方示例。
- `DifferentialTests` 用 `Tests/generate_dateutil_fixture.py`（`uv run`，依赖 `python-dateutil==2.9.0.post0`）生成 fixture，再与 Swift 实现逐条比对。fixture 覆盖 6 个时区、20 年跨度、DST / 闰年 / 月末 / 第 53 周等策展用例。
- 对 dateutil 与 RFC 不一致的规则，测试里显式列出「RFC 给出的日期 + 依据条文」，而不是把 dateutil 当成唯一真值。
- CI 在 macOS 15 / 26 / 27 上跑 Swift 6.1 / 6.2 / 6.3 / 6.4（Xcode 16.3 / 26.0 / 26.4 / 27.0），先 `swift format lint --strict`，再 build、test。

## Related

- [[entities/swift-rrule]] — 库的能力与使用方式
- [[concepts/icalendar-recurrence-rules]] — 被实现的 RFC 语义
- [[entities/swift-markdown]] — 同为 Swift Package 的实体页，可对照其解析库设计
- [[concepts/swift-concurrency]] — `Sendable` 值类型与并发边界

## Sources

- <https://github.com/mattt/swift-rrule> — 源码、README、DocC 与测试（2026-12-02 克隆读取）
