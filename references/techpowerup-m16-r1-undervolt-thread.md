---

title: How to unlock Alienware m16 R1 undervolt for ThrottleStop (TechPowerUp Forum)
category: references
tags: [alienware, m16-r1, throttlestop, undervolt, techpowerup]
relationships:
  - target: "[[references/ultrabookreview-throttlestop-guide-2026]]"
    type: related_to
  - target: "[[references/dell-kb-alienware-high-cpu-temp]]"
    type: related_to
  - target: "[[entities/smokeless-umaf]]"
    type: related_to

sources:
  - https://www.techpowerup.com/forums/threads/how-to-unlock-alienware-m16-r1-undervolt-for-throttlestop.319229/
source_url: https://www.techpowerup.com/forums/threads/how-to-unlock-alienware-m16-r1-undervolt-for-throttlestop.319229/
created: 2026-08-23
updated: 2026-12-23T09:49:56Z
summary: TechPowerUp 论坛线程（2024-02-18 起，共 3 页）：m16 R1 / i9-13900HX / RTX 4070 / firmware 0.1.14.1 的 FIVR 被 protected，unclewebb（ThrottleStop 作者）给出「必须在开机前禁掉 Undervolt Protection」的原理与 +5 mV 过压自测法，kurosagi01 给出 6 步降温方案，OP 逐级试到 -120 mV 稳定。本页只核实了第 1 页（贴 #1–#25）。
provenance:
  extracted: 0.85
  inferred: 0.1
  ambiguous: 0.05
base_confidence: 0.78
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照 Wayback 20241105224526 快照（第 1 页 of 3，贴 #1–#25）重写；删除第 1 页零命中的 mV Boost @ 800 MHz = +100 mV、-100 mV Core + -100 mV Cache 验证配置、8-15°C 降幅、i9-13980HX 可达 -150 mV、1.13.0+ BIOS 等断言"

---
# How to unlock Alienware m16 R1 undervolt for ThrottleStop

来源：https://www.techpowerup.com/forums/threads/how-to-unlock-alienware-m16-r1-undervolt-for-throttlestop.319229/

## 抓取与覆盖范围

- 线程标题「How to unlock Alienware m16 r1 undervolt for ThrottleStop?」，Starter = **Alienware_Melting**，**2024-02-18**，版块 ThrottleStop，**共 3 页**
- live 站点返回 bot check 页（`?nojs=1` 同样、`r.jina.ai` 代理 403）；本页内容来自 Wayback 快照 `20241105224526`（697 行 / 27,599 字符）
- **只覆盖第 1 页（贴 #1–#25）**；CDX 只有 thread root 与 `/latest`（20250430151517，303）两条快照，**page-2 / page-3 无快照**，贴 #26 之后未核实

## OP 的机器与症状（#1，2024-02-18）

- Alienware **m16 R1 / i9-13900HX / RTX 4070**，firmware **0.1.14.1**（Windows 自动强更）
- FIVR 菜单显示被 protected；已关 BIOS 里全部虚拟化、已卸载 Windows 11 的虚拟化组件，仍然不行
- 旧机 Predator Helios 300 用了多年 ThrottleStop（「shave off several degrees」），换机后无法使用

## unclewebb（ThrottleStop & RealTemp 作者）的解锁原理（#3，2024-02-19）

- ThrottleStop 报 **Undervolt Protection is enabled** 时，无法用 ThrottleStop 降压；**必须在开机前**（BIOS 里）禁掉它
- 「The advanced menu shown in that video is exactly what you need to access.」禁掉后开机，FIVR 窗口里不该再出现 Undervolt Protection
- **自测技巧**：与其降压，不如先设 **+5 mV 小幅过压**点 Apply —— 无论 Undervolt Protection 是否开启，都会立刻反映在 FIVR 监控表里

## 结果与降压过程

- #4（OP，2024-02-20）：TS 已可用，「both benchmarks got a bit better, it was something like 4.7 and 45.xx IIRC」；当时**只对齐了 Cache**，问要不要把 Intel GPU 也对齐
- #13（OP）：在 TS 自带 performance profile 上只改 offset voltage，**-75.2 mV** 跑 Cinebench 稳定；后来把 Intel GPU 与 iGPU slice 设成同一降压值
- #20（OP，2024-02-21）：**-120 mV 稳定**（-100 也可），单核分数在 -100 → -120 之间**没有变化**；**-150 mV 会 Windows 冻结且无法登录**（TS 设在登录时启动而非系统启动），需要 reset undervoltage lock 才能进系统
- #20（OP）：「This 4070 GPU seems to run cool on those tests, the heat problem is 99% the processor.」
- OP 旧机对照：Helios 300（i7-7700HQ）稳定在 **-150.4 mV** 用了 4 年；并认为继续往下压对温度帮助有限，Speed Shift 与关掉 boost 通常更有效

## kurosagi01 的方案（X16 R1 / i9-13900HK / RTX 4080 / 330W 充电器）

- #2：只能靠 BIOS 解锁才能在 BIOS 里降压（「which is what I had to do on my x16r1」）；他主要用 ThrottleStop **锁 P-core / E-core 倍频**，不让 CPU 冲到最高速（日常 4 GHz 够用）
- #5：把 CPU + GPU 都压到 **75°C 以下**（平均 60–72°C）；**CPU 只设到 -40 mV（BIOS 里的上限）**。6 步：
  1. 先在 Alienware Command Center 设好 RGB，然后卸载 Command Center 相关组件
  2. 装 `T-Troll/alienfx-tools` 手动控制 CPU + GPU 风扇曲线
  3. 装 MSI Afterburner 设 GPU 降压曲线（先确认 GPU 默认 boost clock，4080 是 2280 MHz）
  4. 让 MSI Afterburner 与 alienfx-tools 开机自启
  5. ThrottleStop 里把 P-core & E-core 倍频锁到日常值（他用 **40x = 4 GHz**，不让冲到 5.4 / 5.8 GHz）
  6. 买 IETS 散热垫

## 降压对象与 IccMax

- #7 unclewebb：有独显时 Intel GPU 基本不耗电，多数人不降；**要降就 Intel GPU 与 iGPU Unslice 一起降**；多数人不降 System Agent；降 E Cache 收益不大；**Core 与 P Cache 才是最重要的两个电压**；Alienware 能拉到近 **160W** 基本到顶
- #8 A&P211（Asus G16 / i9-13980HX / 330W）：160W 是笔记本散热上限的上上限，他的 G16 在 **-100 mV** 下约 **110–120W**；他试过 -155 mV 不稳，提到 -120，最终保持 **-105 mV**
- #14 Bogus5：标准 IccMax **230 A vs 240 A** 的差异影响很大；**iGPU / iGPU Unslice 降超过 50 mV 没意义**；真正有效的调法是**降 CPU Core 的 IccMax、给其余组件加**

## 导热材料

- #12 kurosagi01：2023 年至今所有新 Alienware 都用 **Element 31**（液金 + 导热膏混合物）
- #21 PHVM_BR：**RTX 4070 及以下的 m16 用出厂默认导热膏，Element 31 只在 RTX 4080 及以上**；换 **PTM 7950** 最多约 **15%** 热余量；并建议 cache 保持 -120 mV、core 继续往下试（可能到 -140 / -150 mV）
- #24 PHVM_BR：**M16 R1 用好 PTM 7950 可维持约 160/170W**，只有液金能更高（约 180/185W）；#23 Bogus5 反驳称 PTM 在高功耗笔记本上失去优势

## 源未覆盖（勿当结论用）

- **「mV Boost @ 800 MHz = +100 mV」** —— 第 1 页零命中（`mV Boost` / `800 MHz` / `+100` 均无）；可能来自第 2/3 页，无快照可核实
- 「验证可行的 FIVR 配置：-100 mV Core + -100 mV Cache」—— 第 1 页没有这个结论，OP 是 -75.2 → -100 → -120 逐级试出来的
- 「温度降幅 8-15°C @ 全核负载」—— 第 1 页无此数据
- 「部分体质好的 i9-13980HX 可达 -150 mV 稳定」—— **与源相反**：A&P211 的 i9-13980HX 在 -155 mV 不稳，最终保持 -105 mV
- 「CPU Core / Cache 必须同步、E-Cache 不动」—— 第 1 页只说 Core 与 P Cache 最重要、E Cache 收益不大，没有「必须同步」的表述（该口径出自 UltrabookReview 指南与 maketecheasier）
- 「BIOS 1.13.0+ 菜单消失」—— 本线程零命中；这是 notebooktalk 线程的口径，且原文只说 1.12.1 及更早可用

## 相关 wiki 页面

- [[throttlestop-alienware-thermals]]
- [[alienware-bios-undervolt-unlock]]
- [[throttlestop-fivr-undervolting]]
- [[throttlestop]]
- [[kevin-glynn]]
- [[research-throttlestop-alienware-thermals]]

## Related

- [[references/ultrabookreview-throttlestop-guide-2026|ThrottleStop Guide (UltrabookReview, 2026)]] — shares #throttlestop/#undervolt (references)
- [[references/dell-kb-alienware-high-cpu-temp|Dell KB — 外星人笔记本 CPU 高温排查]] — shares #alienware (references)
- [[entities/smokeless-umaf|Smokeless_UMAF]] — shares #alienware (entities)
