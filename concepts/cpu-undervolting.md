---

title: CPU 降压（Undervolting）
category: concept
tags: [undervolting, fivr, intel, throttlestop, 降压]
relationships:
  - target: "[[entities/kevin-glynn]]"
    type: related_to
  - target: "[[references/ultrabookreview-throttlestop-guide-2026]]"
    type: related_to
  - target: "[[concepts/throttlestop-options]]"
    type: related_to
  - target: "[[references/techpowerup-m16-r1-undervolt-thread]]"
    type: related_to

summary: 通过降低 CPU 工作电压（Vcore）在保持频率的同时降低功耗与发热。原理 P=C×V²×f。Intel CPU 通过 FIVR/Offset Voltage 实现，AMD 通过 PBO Curve Optimizer。
sources:
  - https://ultrabookreview.com/31385-the-throttlestop-guide
  - https://www.dell.com/support/article/en-us/sln308057
created: 2026-08-23
updated: 2026-12-21T09:31:46Z
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
provenance:
  extracted: 0.75
  inferred: 0.15
  ambiguous: 0.10

---
# CPU 降压（Undervolting）

## 物理动机

CPU 动态功耗近似满足：$P = C \times V^2 \times f$，其中 C 是开关电容、V 是电压、f 是频率。

把 Vcore 从 1.2V 降到 1.1V（约 −100mV），理论功耗下降到 $(1.1/1.2)^2 \approx 84\%$，即约 16% 节省，对应温度也相应下降。这是笔记本降压的物理基础。^[extracted]

## Intel 实现路径

Intel 把 CPU 电压调节集成进芯片，叫 **FIVR（Fully Integrated Voltage Regulator）**。开发者通过特定 MSR（Model Specific Register）写入 offset：

- **MSR 0x150 (Voltage / Current Misc)**：写入 negative offset 即降压
- **Offset 模式**：
  - **Adaptive**：根据 SKU 的 V/F 曲线表动态减电压（推荐笔记本用）
  - **Override**：强制写死电压（一般用于极端 debug，笔记本慎用）

## AMD 实现路径

AMD 不开放同一套 MSR。降压走：

- **Ryzen Controller** / **Curve Optimizer**：在 PBO（Precision Boost Overdrive）里给每核一个 negative value（magnitude），通过 V/F 曲线整体下移
- Ryzen 不支持 FIVR Offset 概念，但目标效果一样

## 支持世代与封锁

- **Skylake（6 代）~ Comet Lake（10 代）**：完整 FIVR offset 支持，老平台最稳
- **Alder Lake（12 代）起的 K/KF**：社区长期报告「Intel 收回了 offset，写 MSR 0x150 被忽略」^[ambiguous]。**但工具侧能力在 2025 年发生了变化**：ThrottleStop 官方 ReadMe 写明 v9.7（2024-12-24）为 **unlocked 10 代及更新 HX / K 系列**加了 FIVR **core + cache V/F 曲线调校**，v9.7.3（2025-03-29）为 **12 代及以上**加了 **per-core 调整**。所以 12 代 K/KF 不是一律锁死——unlocked SKU 走的是「按频率点整形 V/F 曲线」而不是「整条曲线减一个标量 offset」^[extracted]
- **12 代非-K H/HX**：部分 OEM 通过 BIOS setup 变量控制；Alienware HX 平台可以经 Smokeless UMAF 改写该 setup 变量恢复降压能力^[extracted]
- **AMD Ryzen 全系**：FIVR offset 不适用，走 Curve Optimizer 路径

> 世代封锁的**真正拦截点通常在 OEM BIOS**（例如 Alienware 的 `Overclocking Performance Menu > UnderVolt Protection`），而不是 Intel 硅片本身。该开关在 1.12.1 及更早 BIOS 可直接改，1.13.0 起从菜单消失，需 grubx64 + setup_var。

## 风险与稳定化方法

降压过度会出现：

- 蓝屏 / 死机 — 抬升 5 mV
- WHEA Logger 事件 ID 19 — 抬升 10-15 mV
- 黑屏唤醒 / 低负载崩溃 — 抬升 mV Boost（mV Boost @ 800 MHz 机制）

## 与 Overclocking 的区别

降压反向于超频：

| 操作 | 电压 | 频率 | 功耗 | 性能 |
|---|---|---|---|---|
| 降压（undervolt） | ↓ | 不变（多数负载） | ↓ | 不降反升（因为不 thermal throttle） |
| 超频（overclock） | ↑ 或不变 | ↑ | ↑ | ↑（前提散热够） |
| 降频（underclock） | ↓ | ↓ | ↓ | ↓ |

降压的优秀副产品：**CPU 不撞 thermal throttle 时甚至性能略升**，因为持续 turbo 时间更长。

## 工具栈

- **Intel**：ThrottleStop（首选，绕过 XTU 限制；稳定版 **9.7**、最新 beta **9.7.3**，官方下载页 `https://www.techpowerup.com/download/techpowerup-throttlestop/`）、Intel XTU（Intel 官方但功能受限）
- **AMD**：Ryzen Controller、AMD Ryzen Master
- **OEM 自有**：Alienware Command Center TCC Offset（与降压正交，温度天花板）
- **监控**：HWInfo64（看 CPU Package Temp / Power / Clock）、HWiNFO

## 相关 wiki 页面

- [[throttlestop-alienware-thermals]] — 实践层：Alienware + ThrottleStop 完整流程
- [[throttlestop-fivr-undervolting]] — 工具层：ThrottleStop 怎么实现 offset 写入
- [[alienware-bios-undervolt-unlock]] — Alienware HX 的 BIOS setup 变量解锁
- [[throttlestop]]
- [[research-throttlestop-alienware-thermals]]

## Related
- [[synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting|CPU 降压的物理模型 × FIVR Offset 的实际语义]] — synthesis(offset 收益在高频、风险在低频;AMD 走曲线下移而 Intel 走标量减法,mV Boost 是 Intel 方案的必要第二级旋钮)

- [[entities/kevin-glynn|Kevin Glynn (UncleWebb)]] — shares #fivr/#intel/#throttlestop (entities)
- [[references/ultrabookreview-throttlestop-guide-2026|ThrottleStop Guide (UltrabookReview, 2026)]] — shares #intel/#throttlestop (references)
- [[concepts/throttlestop-options|Throttlestop Options]] — shares #fivr/#throttlestop (concepts)
- [[references/techpowerup-m16-r1-undervolt-thread|How to unlock Alienware m16 R1 undervolt for ThrottleStop (TechPowerUp Forum)]] — shares #throttlestop (references)

