---
title: ThrottleStop Guide (UltrabookReview, 2026)
category: references
tags: [throttlestop, undervolt, intel, reference, ultrabookreview]
sources:
  - https://ultrabookreview.com/31385-the-throttlestop-guide
source_url: https://ultrabookreview.com/31385-the-throttlestop-guide
created: 2026-08-23
updated: 2026-12-23T09:49:56Z
summary: UltrabookReview 的 ThrottleStop 长篇指南（标题「The ThrottleStop Guide (2026)」，页面时间 2025-01-01，作者自述 2017 年曾为 Notebookcheck 写过 TS 指南）。覆盖 9.7 稳定版与 9.7.3 beta（2025-04）、主窗口全部控件、FIVR 降压流程（-80 mV 保守起点、Core 与 Cache 同值、Adaptive、5 mV 回退步进）、Speed Shift EPP 0–255、BD PROCHOT、profile 与 DTS 告警、Task Scheduler 自启。
provenance:
  extracted: 0.88
  inferred: 0.07
  ambiguous: 0.05
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照指南原文（直连 403 → r.jina.ai 抓取 27,740 B，2026-12-23）重写；删除原文零命中的平台支持矩阵、MSR 0x150 RO、i5-14500HX 灰显、m16 R1 / Alienware / Surface、Ryzen Controller、PL1/PL2/Tau 数值等断言"
---

# ThrottleStop Guide (UltrabookReview, 2026)

来源：https://ultrabookreview.com/31385-the-throttlestop-guide

## 抓取与版本信息

- 页面标题「**The ThrottleStop Guide (2026): Lower Temperatures, Increase Performance and Battery Life**」，页面时间 **2025-01-01**；直连 403，用 `r.jina.ai` 抓到全文（27,740 B）
- 作者自述：首版是为 UltrabookReview 写的降压/调参指南的一部分，**2017 年曾为 Notebookcheck 写过 ThrottleStop 指南**，本页是更新版
- 稳定版 **ThrottleStop 9.7**：更新 FIVR 里面向**解锁的 Intel 10 代及更新 HX/K 处理器**的调参选项，并新增**按 profile 调整 Turbo power limits 与 PROCHOT offset**、更新 RAM 监控方式
- **9.7.3 beta（2025-04 发布）**：新增 **Arrow Lake** 硬件支持

## ThrottleStop 是什么 / 与 XTU 的关系

- Kevin Glynn（a.k.a.「UncleWebb」）的原创程序，用来对抗现代 PC 上的三种 throttling：**Thermal / Power Limit / VRM**
- 起初比 Intel XTU 简单受限，如今功能与稳定性都更强，可用于降压、「设好就不用管」的温度/频率 profile、benchmark、SST 调参与温度监控
- XTU 的理论优势是 PL 与降压设置能自动保持、不需要程序常驻；但 XTU 有**丢设置**与**从睡眠恢复时硬崩**的 bug，作者本人已弃用 XTU 改用 TS
- **迁移警告**：从 XTU 换到 TS 前，务必先把 XTU 设置重置为默认、卸载、重启，再第一次运行 TS；否则 **TS 会把 XTU 改过的 CPU 寄存器设置当成默认值**
- 「There has never been a CPU damaged by this software to my knowledge.」

## 安装与重置

- 解压到固定目录（**不要放桌面** —— 后面要用 Task Scheduler 做开机自启，移动目录就得重做）
- 报 `MFC120u.dll` 缺失 → 装 **2013 Visual C++ Redistributable（64 位与 32 位都要）**
- 打开后所有设置初始都是厂商默认值；**重置方法**：把 `ThrottleStop.ini` 改名或删除，然后**冷关机**（不是重启），即可清掉程序写入的设置与寄存器

## 主窗口：底部按钮

- `Save`（存到 ThrottleStop.ini）/ `Options` / `Turn Off(On)` / `TS Bench` / `Batt` / `GPU` / 折叠箭头
- **Turn On/Off**：开发者最近承认这个按钮**多年前确实有用，现在基本什么都不做了**；只要 TS 在运行，就当它在管你的 CPU
- **TS Bench**：内置 benchmark，「**Though not strenuous**」，但能看出刚做的调整在负载下的影响

## 主窗口：左侧开关

- **Clock Modulation / Chipset Clock Modulation**：为对抗旧式「按百分比限速」的 throttling 而设计，现代芯片基本不用，在 TS 里打开**没有效果**
- **Set Multiplier**：过时设置；现代 CPU 上把默认值 +1 = 跑满 turbo 倍频，再高无效，更低等于不设
- **Speed Shift / EPP**：Skylake 起的硬件级（非软件）调速器，取代 SpeedStep；Skylake 及以后应启用。取值 **0–255**：**0 = 偏好最高频率（进 turbo 区间）**，**255 = 偏好最低基频**；推荐插电/最大性能用 **0–32**，拔电/省电用 **≥128**
- **Power Saver**：legacy，仅在禁用 turbo 时可用；比 Core 2 Duo 新的 CPU 上都冗余
- **Disable Turbo**：勾选后 CPU 不再超过基频；适合限制功耗尖峰（如 XPS 15 9550/9560/9570 这类 VRM throttling 机器）或在独显同时工作时控温
- **BD PROCHOT**：PROCHOT 是 CPU 到达最高温（**100 或 105°C**）时的紧急降频；**双向** PROCHOT 指 GPU 等其他部件到达设定温度时也会让 CPU 降频。取消勾选会关掉这个功能，**作者不建议禁用**（「I would not recommend disabling it」），可能导致机身温度更高
- **Task Bar**：勾选后不最小化到托盘而留在任务栏；也决定点 VID / MHz 时最小化到哪
- **Log File**：在 TS 目录生成带时间戳的文本日志，跑 benchmark 逐秒记录频率与温度时有用，不用就关
- **Stop Monitoring**：切换传感器与记录功能
- **Speed Step**：pre-Skylake 的软件级调速开关
- **C1E**：移动办公或不需要最低系统延迟（DAW 等）时应保持开；关掉会**阻止 turbo boost 自动关核**，频率接近最高、更耗电
- **On Top** / **More Data**（每秒记录 8 次而非 1 次）

## 主窗口：右侧监控与底部模块按钮

- 线程表列：**FID**（频率标识/倍频）/ **C0%**（该线程处于最高性能态的时间占比）/ **Mod**（对应 Clock Modulation，现代 CPU 应为 100%）/ **Temp** / **Max**（该核达到过的最高温；各核差距过大说明散热片翘曲或硅脂涂得不好，可点 `CLR` 清零）
- **Package Power**（整颗 CPU 的功耗估算）/ **Temp**（芯片传感器读数，常与各核温度不同）
- **Limit Reasons**：`TDP Throttle` 单选框被填 = 因 TDP 限制降过频；`PROCHOT [#]C` 被勾 = 曾达到 OEM 设定的最高温（作者的 ThinkPad X1E Gen 2 被 Lenovo 在某次 BIOS 更新里设为 **92°C**）
- 底部 6 个按钮：**FIVR / TPL / BCLK / C# / DTS / CLR**，只有前两个真正重要，`C[#%]` 用于确认线程是否正确进入低功耗态
  - `CLR` 重置降频与温度记录
  - `DTS` 把温度读数改成「距热限制的度数」（例如 25 DTS ≈ 80°C，0 DTS 在很多芯片上 ≈ 105°C）
  - `BCLK` 请求重新计算总线与时钟速度
- **TPL**：主要用于在 **BIOS 更新里没启用 Speed Shift 的机器**上把它打开（即 **XPS 9550 / 9560**）；有些用户声称能通过它设 PL1 / PL2，**作者本人没能成功**

## Options

- 4 个 profile 可改名；可设托盘图标、温度告警、电池 profile、关闭行为、热键
- 建议至少设一个 AC profile + 一个电池 profile，并开 `Start Minimized` / `Minimize on Close`
- 有独显时勾对应的 Nvidia / AMD 框，**关掉再重开 TS** 才会显示 GPU 温度；不打算用 GPU 温度触发 profile 就不必勾（轮询 GPU 温度可能偶尔唤醒 GPU，但对续航影响应该很小）

## 降压流程（FIVR）

1. 点 **FIVR** 进 Turbo FIVR Control，确认选中的 profile（电压可按 profile 区分）
2. 在 `CPU Core Voltage` 下勾 **Unlock Adjustable Voltage**
3. `FIVR control` 下有 **6 个元素**，但只需关心三个：**CPU Core / CPU Cache / Intel GPU**
4. 确认选中 **Adaptive** 单选，只调 **Offset Voltage**
5. 起点：作者建议保守 **-80 mV**；现代移动 CPU 通常能降 **-125 ~ -165 mV**，3/4 代 Core 可能只能 40–50 mV
6. `CPU Cache` 重复同样步骤 —— **CPU Core 与 CPU Cache 几乎总是应设成同一个值**
7. iGPU：历史上建议 **-50 mV**，但目前有争议（有人称从 Standby 唤醒时不稳定、对温度帮助也小），**拿不准就留 0**
8. 点 **Apply**；电压生效且没立刻崩，就选 `OK – Save voltages immediately`（否则测试中崩溃后要重填所有电压）

## 稳定性与风险

- 降压**没有风险**（不同于过压），最坏结果是 freeze 或 BSOD（常在压力测试下，也可能出现在 idle）
- 先跑 benchmark：立刻崩 = 降太多；benchmark 能过但 idle 会崩也是降太多
- **降压在电池供电时最不稳定**；电池上 idle 与负载都稳，插电基本一定稳
- 崩了就把所有降压**每次回调 5 mV**；CPU 降太多表现为 freeze / BSOD，**Intel GPU 降太多表现为跑图形 benchmark 时崩溃**
- Apple 与 Razer 出厂已经给 CPU 降压；预降压的芯片仍可再降，但收益更小

## Profiles 与温度告警

- AC profile 用最高性能设置（作者建议 Speed Shift **≤64**）；勾 `Battery Profile` 后 TS 按电源自动切换
- 电池 profile：关心续航就勾 **disable turbo**，并用更保守的 Speed Shift（**128–256** 偏向续航）
- 第三个 **failsafe profile**：在 Options 的 `Alarm` 段设置触发条件（**DTS** 单位：DTS 1 在 i7-7700HQ 上 = 100°C，作者用 **DTS 20 = 80°C**；GPU 那个框是**摄氏度**不是 DTS），到温度后 TS 自动切到该 profile，降温后自动切回默认 AC profile
- failsafe profile 里可在 FIVR 左下角**降低最大 turbo 倍频**（例如设 32 = 该 profile 下永不超过 3.2 GHz）、或用更高的 EPP（128–256）、或勾 disable turbo（但现代 Intel 基频只有 1.x GHz，可能砍得太狠）

## 开机自启

- 用 **Task Scheduler** 让 TS 开机启动；作者提到有开发者本人写的分步指南

## 源未覆盖（本指南没有的，勿当结论用）

- **平台支持矩阵**（Skylake → Comet Lake 完美支持 / Alder Lake 起 K 系列被 Intel 收回 / HX 部分保留）—— 原文零命中
- 「ThrottleStop requires access to MSR 0x150」报错说明 BIOS 把 MSR 设成 RO、多见于 12 代 K/KF —— 原文零命中（`MSR` / `0x150` 均无）
- 「9.7 在某些移动 SKU（i5-14500HX）界面灰显」—— 原文零命中
- **m16 R1 / Alienware** —— 原文零命中（本指南只提 XPS 15 9550/9560/9570/7590 与 ThinkPad X1E Gen 2）
- **Surface** —— 原文零命中
- 「AMD 用户需另寻 Ryzen Controller」—— 原文零命中（maketecheasier 说的是 **AMD Ryzen Master**）
- **PL1 / PL2 / Tau / PL4 的具体数值** —— 原文只有一句「有些用户声称能通过 TPL 设 PL1/PL2，作者本人没能成功」
- 「BD PROCHOT 在 Dell 上常见」—— 原文零命中
- Prime95 / Cinebench —— 原文零命中

## 相关 wiki 页面

- [[throttlestop-alienware-thermals]]
- [[throttlestop-fivr-undervolting]]
- [[throttlestop-options]]
- [[cpu-undervolting]]
- [[throttlestop]]
- [[kevin-glynn]]
- [[research-throttlestop-alienware-thermals]]
