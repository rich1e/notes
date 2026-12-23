---

title: Alienware HX 平台 BIOS UnderVolt 解锁
category: concept
tags: [alienware, bios, undervolt-protection, smokeless-umaf, m16-r1]
relationships:
  - target: "[[references/techpowerup-m16-r1-undervolt-thread]]"
    type: related_to
  - target: "[[references/dell-kb-alienware-high-cpu-temp]]"
    type: related_to

summary: ThrottleStop 报 Undervolt Protection enabled 时无法用 TS 降压，必须在开机前于 BIOS 隐藏菜单里禁掉；notebooktalk 2024-05-15 给出 M16R1/M18R1 的 Smokeless UMAF 菜单路径与建议值，techpowerup 线程给出解锁原理与 Windows 侧配套（Core / P Cache 为主、IccMax、倍频锁、导热材料）。
sources:
  - https://notebooktalk.net/topic/2310-m16r1m18r1-smokeless-umaf-bios-options
  - https://www.techpowerup.com/forums/threads/how-to-unlock-alienware-m16-r1-undervolt-for-throttlestop.319229/
created: 2026-08-23
updated: 2026-12-23T09:26:09Z
base_confidence: 0.75
lifecycle: reviewed
lifecycle_reason: "对照 notebooktalk 线程（2024-05-15）、techpowerup 线程 Wayback 2024-11-05 快照（贴 #1–#25）与 Smokeless_UMAF 上游 README（2026-12-23 读取）重写；删除源不支持的 1.13.0 / Secure Boot / 备份 dump / MSR 0x150 断言"
lifecycle_changed: "2026-12-23"
provenance:
  extracted: 0.85
  inferred: 0.1
  ambiguous: 0.05

---
# Alienware HX 平台 BIOS UnderVolt 解锁

## 核心结论

- ThrottleStop 报 **Undervolt Protection is enabled** 时无法用 ThrottleStop 降压；**必须在开机前**（BIOS 里）禁掉它 —— unclewebb（ThrottleStop & RealTemp 作者），techpowerup 线程 #3，2024-02-19
- 「视频里那个 advanced menu 就是你要进的」；禁掉后开机，FIVR 窗口里不该再出现 Undervolt Protection
- 自测技巧：与其降压，不如先设 **+5 mV 小幅过压**点 Apply —— 无论 Undervolt Protection 是否开启都会立刻反映在 FIVR 监控表里（unclewebb #3）
- BIOS 里设的降压值是 **Windows 侧工具（ThrottleStop 等）能访问的上限**（notebooktalk，Naberius，2024-05-15）

## BIOS 菜单路径与建议值（notebooktalk，2024-05-15）

作者 Naberius，机器 `AW M18 R1 | i9-13900HX | RTX4090 | 64GB DDR5`，版块 Alienware 18 and M18x：

| 路径 | 建议值 | 备注 |
|---|---|---|
| `Power & Performance > CPU - Power Management Control > CPU Lock Configuration > CFG Lock` | Disabled | 作者原话「Not sure if this does anything tbh」 |
| `… > CPU Lock Configuration > Overclocking Lock` | Disabled | — |
| `OverClocking Performance Menu > UnderVolt Protection` | Disabled | 仅 **1.12.1 及更早**可用，之后菜单项消失 |
| `OverClocking Performance Menu > Processor > Per Core Ratio Override` | `OCLV2 = 57/57/54/54/52/52/49/49` | 更激进的 P-core 降压可能要把 57/57 降到 56/56 |
| `… > Processor > P-core Voltage Offset [P Core]` | 因硅体质而异 | **-50 一般安全** |
| `… > Ring > Ring Voltage Offset [P Cache]` | 因硅体质而异 | 无公认安全值 |
| `… > GT > GT Voltage Offset [Intel GPU Core]` | 因硅体质而异 | 无公认安全值 |
| `CPU Configuration > Legacy Game Compatibility Mode` | Enabled | Scroll Lock 现在会 park / un-park e-core；游戏主线程被丢到 e-core 时有用，别拿 Scroll Lock 干别的 |

UnderVolt Protection 那一项的三条作者原话要点：

1. 「Only available 1.12.1 and earlier. After that, the option is missing from the menu.」
2. 「You can still under-volt from here, however. In Windows, the values you set here will represent the maximum value that ThrottleStop etc will be able to access.」
3. 「We probably need to use grubx64 from here out to change this value.」^[ambiguous] —— 只有这一句推测，无操作细节

## 已知缺口（作者自述，2024-05-15）

- 不先把 Dell BIOS 的 performance menu 设成 **OCLV2**，per-core ratio override 能在 BIOS 里设但进 Windows 后不生效（作者没找到被切换的那个开关）
- 没找到改 **e-cache 电压**的设置
- reddit 上有人提到 **ACLL**，作者不认识这个缩写；常见说法是「set it to 70 from 56」，他猜是 power level long limits，未去验证
- 想放开 **330W PSU 上限**（到顶时从电池取电），手上有 780W PSU；2025-05-16 有用户问同一问题，线程内无回答

## Windows 侧配套（techpowerup 线程，2024-02）

**降压对象**（unclewebb #7）：

- **Core 与 P Cache 是最重要的两个电压**；E Cache 降压收益不大；System Agent 多数人不降
- 有独显时 Intel GPU 基本不耗电，多数人不降；要降就 **Intel GPU 与 iGPU Unslice 一起降**

**IccMax**（Bogus5 #14）：

- 标准 IccMax 230 A vs 240 A 的差异影响很大
- iGPU / iGPU Unslice 降超过 50 mV 没意义
- 真正有效的调法是**降 CPU Core 的 IccMax、给其余组件加**

**kurosagi01 的 6 步**（X16 R1，i9-13900HK + RTX 4080，330W 充电器；CPU+GPU 都压到 75°C 以下，平均 60–72°C；CPU 只设到 **-40 mV**，即 BIOS 里的上限）：

1. 先在 Alienware Command Center 设好 RGB，然后卸载 Command Center 相关组件
2. 装 `T-Troll/alienfx-tools` 手动控制 CPU+GPU 风扇曲线
3. 装 MSI Afterburner 设 GPU 降压曲线（先确认 GPU 默认 boost clock，4080 是 2280 MHz）
4. 让 MSI Afterburner 与 alienfx-tools 开机自启
5. ThrottleStop 里把 P-core & E-core 倍频锁到日常值（他用 **40x = 4 GHz**，不让它冲到 5.4 / 5.8 GHz）
6. 买 IETS 散热垫

**OP 实测**（m16 R1，i9-13900HX + RTX 4070，firmware **0.1.14.1**，Windows 自动强更）：

- FIVR 显示被 protected；已关 BIOS 全部虚拟化 + 卸载 Windows 11 虚拟化组件，仍不行
- 解锁后两个 benchmark 都变好（约 4.7 / 45.xx），当时只对齐了 Cache
- 逐级试到 **-120 mV** 稳定；**-150 mV** 会 Windows 冻结且无法登录，需 reset undervoltage lock 才能进系统
- 单核分数在 -100 → -120 之间没有变化
- 「This 4070 GPU seems to run cool on those tests, the heat problem is 99% the processor.」

**散热上限与导热材料**：

- Alienware 能拉到近 **160W** 基本到顶（unclewebb #7）；160W 是笔记本散热上限的上上限，Asus G16（i9-13980HX）在 -100 mV 下约 110–120W（A&P211 #8）
- 2023 年至今所有新 Alienware 都用 **Element 31**（液金 + 导热膏混合物，kurosagi01 #12）；但 **RTX 4070 及以下的 m16 用出厂默认导热膏，Element 31 只在 RTX 4080 及以上**（PHVM_BR #21）
- 换 **PTM 7950** 最多约 **15%** 热余量（PHVM_BR #21）；M16 R1 用好 PTM 7950 可维持约 160/170W，只有液金能更高（约 180/185W）（PHVM_BR #24）；Bogus5 反驳称 PTM 在高功耗笔记本上失去优势（#23）

## 源未覆盖（勿当结论用）

- 「BIOS **1.13.0+** 选项消失」——源只说 1.12.1 及更早可用、之后菜单项消失，没有 1.13.0 这个版本号
- 「ThrottleStop FIVR 里 Unlock Adjustable Voltage 灰显 / Locked 提示 / offset 控件消失」——抓到的文本只说 TS 报 Undervolt Protection is enabled，截图细节不在文本里
- Secure Boot 必须关闭、FAT32 U 盘、F12 启动、Intel Advanced Menu 具体路径、备份 BIOS dump / Smokeless UMAF 的 Backup 功能、MSR 0x150 写入 RO 锁、Intel ME check、Intel XTU 也无法降压、CPU 撞 100°C 跌到 1 GHz —— 两个源均零命中
- 跨型号推广性清单（M15 R7 ⚠️ / X 系列）——源实际覆盖：M16 R1（i9-13900HX + RTX 4070，fw 0.1.14.1）、X16 R1（i9-13900HK + RTX 4080）、M18 R1（i9-13900HX + RTX 4090）、Asus G16（i9-13980HX，仅散热讨论）
- techpowerup 线程共 3 页，Wayback 只有第 1 页快照（2024-11-05，贴 #1–#25）；第 2/3 页无快照，live 站点被 bot check 拦

## 相关 wiki 页面

- [[throttlestop-alienware-thermals]]
- [[cpu-undervolting]]
- [[throttlestop-fivr-undervolting]]
- [[smokeless-umaf]]
- [[research-throttlestop-alienware-thermals]]

## Related

- [[references/techpowerup-m16-r1-undervolt-thread|Techpowerup M16 R1 Undervolt Thread]] — shares #alienware (references)
- [[references/dell-kb-alienware-high-cpu-temp|Dell Kb Alienware High Cpu Temp]] — shares #alienware (references)
