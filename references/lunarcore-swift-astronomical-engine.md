---
title: LunarCore-Swift 天文引擎与索引编码
category: references
tags: [swift, reference, codebase-structure]
aliases: [LunarCore architecture, LunarCore astronomical engine]
sources:
  - "repo:github.com/wbx1-Ltd/LunarCore-Swift"
summary: >-
  LunarCore 的实现分层：儒略日、截断 VSOP87 太阳黄经、ELP-2000/82 月球黄经、Meeus 朔望 14 项修正、Newton-Raphson 节气、ΔT；以及 804B 农历年表与 9.6KB 节气表的位编码。
valid_from: 2026-12-03
provenance:
  extracted: 0.85
  inferred: 0.13
  ambiguous: 0.02
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-12-03
tier: supporting
created: 2026-12-03T06:48:15Z
updated: 2026-12-03T06:48:15Z
relationships:
  - target: "[[entities/lunarcore-swift]]"
    type: derived_from
  - target: "[[concepts/chinese-lunar-calendar-rules]]"
    type: implements
---

# LunarCore-Swift 天文引擎与索引编码

> 仓库约 7,468 行 Swift（不含测试），`Sources/LunarCore` 是库，`GenerateData` 生成表，`BenchmarkCLI` 跑热路径。

## 模块

| 路径 | 职责 |
|---|---|
| `Astro/JulianDay`（`Internal/`） | 公历 ↔ 儒略日；所有天文计算的基础 |
| `Astro/MeeusSun` | 截断 VSOP87 太阳地心视黄经（~1"） |
| `Astro/MeeusMoon` | 截断 ELP-2000/82 月球黄经（~10"） |
| `Astro/Nutation` | 章动修正 |
| `Astro/MoonPhase` / `LunarCalendarComputer` | 朔望计算、完整农历编排 |
| `Astro/SolarTermCalc` | 节气 = Newton-Raphson 求太阳黄经到目标角度 |
| `Astro/DeltaT` | TT − UT 的分段多项式 |
| `Data/LunarYearData` | 201 个 UInt32：月大小、闰月、春节日期 |
| `Data/SolarTermYearData` | 201 × 24 个 UInt16：`0xMMDD` |
| `Internal/LunarTableLookup` | 查表与解包 |
| `LunarCalendar` / `LunarFormatter` / `Models/` | 公共 API、格式化、值类型 |
| `GenerateData` / `BenchmarkCLI` | 离线生成、性能基准 |

## 计算链

```text
公历日期
  → Julian Day
  → Meeus 太阳黄经（VSOP87 截断）→ 节气目标角度的 Newton-Raphson
  → Meeus 月球黄经 + 朔望 14 项修正 → 朔日 JDE
  → ΔT：JDE(TT) → JD(UT)
  → +8h → UTC+8 日期
  → GB/T 33661-2017 编排：冬至月=十一月、无中气置闰、大小月
```

- **太阳黄经**：Meeus Ch.25，精度约 1"，对应节气时刻误差 < 30 秒。
- **月球黄经**：Meeus Ch.47，约 60 个周期项，精度约 10"，朔望时刻误差数十秒。
- **朔望**：Meeus Ch.49 的 14 个修正项 + 行星修正；平均误差约 4 秒，最大约 17 秒，足够判定日期。
- **节气**：先用平均太阳运动估初值，再 Newton-Raphson 迭代（通常 3–5 次，上限 50 次），处理 0°/360° 跨越。
- **ΔT**：1900–2100 分段多项式（Meeus Ch.10 / Morrison & Stephenson 2004 拟合）。

## 索引编码

### 农历年表（`LunarYearData`）

每年一个 `UInt32`：

| 位 | 字段 |
|---|---|
| 31 | 保留 |
| 30–19 | 12 个月的大小（1=30 天，0=29 天） |
| 18–15 | 闰月月份（0=无，1–12） |
| 14 | 闰月大小 |
| 13–9 | 正月初一的公历日（1–31） |
| 8 | 正月初一的公历月（0=1 月，1=2 月） |
| 7–0 | 保留/校验 |

201 × 4 = **804 bytes**。

### 节气表（`SolarTermYearData`）

每年 24 个 `UInt16`，高位月、低位日（`0xMMDD`），按 `SolarTerm.allCases` 顺序；201 × 24 × 2 ≈ **9.6 KB**。

## 运行时选择

- `precomputedIndices` 在首次访问时把 1900–2100 的表展开成按年索引，查表 O(1)。
- 表外年份走 `computeIndex`：实时调用 `SolarTermCalc`，并用 `NSLock` + 缓存避免重复计算。
- 农历年表没有实时兜底：超出 1900–2100 不在支持范围。

## 生成与验证

`GenerateData` 用同一套天文引擎计算 1900–2100 的所有朔日与节气，按 GB/T 规则编排，写出两个 Swift 常量数组。验证独立于数据生成：

- HKO Open Data 2023–2027 逐日比对（1,826 天）。
- HKO 在线年表覆盖近 100 个完整公历年 + 若干历史年份。
- Apple `Calendar(.chinese)` 2000–2030 交叉验证。
- 15 个已知边界案例（2033 闰十一月、1979 大寒 6 秒、2057 中秋等）。

## 文档与实现的漂移 ^[ambiguous]

SPEC.md §4.1 写「节气不存表，实时算」，并称省掉 ~9.4 KB；但 README 与代码实际包含 `SolarTermYearData`（约 9.6 KB），运行时优先查表、表外才实时算。  
**以代码为准**：节气是「离线表 + 算法兜底」，不是纯实时计算。这属于 SPEC 版本落后于实现，而不是实现错误。

## Related

- [[entities/lunarcore-swift]] — 库能力与边界
- [[concepts/chinese-lunar-calendar-rules]] — 规则层
- [[skills/swift-lunar-calendar-usage]] — 公共 API
- [[references/swift-rrule-internals]] — 另一套日期展开引擎的对照

## Sources

- <https://github.com/wbx1-Ltd/LunarCore-Swift> — SPEC.md §4–§5、Sources/LunarCore/（2026-12-03 克隆读取）
