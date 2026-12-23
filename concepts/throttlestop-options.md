---

title: ThrottleStop 选项速查
category: concept
tags: [throttlestop, fivr, speed-shift, bd-prochot, undervolt]
relationships:
  - target: "[[synthesis/research-throttlestop-alienware-thermals]]"
    type: related_to
  - target: "[[references/techpowerup-m16-r1-undervolt-thread]]"
    type: related_to
  - target: "[[references/ultrabookreview-throttlestop-guide-2026]]"
    type: related_to
  - target: "[[entities/kevin-glynn]]"
    type: related_to

summary: ThrottleStop 主窗口按区域划分的功能速查：FIVR（6 个元素里只需管 CPU Core / CPU Cache / Intel GPU，-80 mV 保守起点、Core 与 Cache 同值、Adaptive、必须勾 Unlock Adjustable Voltage）/ TPL（主要用途是在 BIOS 没开 Speed Shift 的机器上启用它，作者本人没能通过它设 PL1/PL2）/ Speed Shift EPP（0–255，不是 0/128 两端）/ Disable Turbo / BD PROCHOT（不建议禁用）/ C1E / TS Bench。
sources:
  - https://ultrabookreview.com/31385-the-throttlestop-guide
  - https://maketecheasier.com/reduce-cpu-temperature-undervolting/
created: 2026-08-23
updated: 2026-12-23T09:49:56Z
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
lifecycle_reason: "对照 UltrabookReview 2026 指南原文（r.jina.ai 抓取）与 maketecheasier 2023-07-26 原文重写；修正 FIVR 轨道数（4 → 6 个元素）、Speed Shift EPP 取值范围（0–255）、TPL 用途与 PL1/PL2 数值、Turn On/Off 口径；删除 mV Boost @ 800 MHz = +100 mV 等无源断言"
provenance:
  extracted: 0.85
  inferred: 0.1
  ambiguous: 0.05

---
# ThrottleStop 选项速查

> 主窗口按功能切成多个区域。常规降温至少要动 FIVR / Speed Shift EPP / Disable Turbo / BD PROCHOT；TPL 的实际用途比旧教程说的窄得多。

## FIVR — 电压轨

`FIVR control` 下有 **6 个元素**，实际只需要关心三个：**CPU Core / CPU Cache / Intel GPU**（UltrabookReview 2026 指南）。

| 轨道 | 建议 | 出处与备注 |
|---|---|---|
| CPU Core | 保守起点 **-80 mV**（指南）；maketecheasier 建议 **-100 mV** 起步 | 现代移动 CPU 通常能到 -125 ~ -165 mV；3/4 代 Core 可能只有 40–50 mV |
| CPU Cache | **与 Core 同值** | 指南：「should almost always be set to the same value」；maketecheasier：「It's crucial that CPU Core and CPU Cache always have the same Voltage Offset」 |
| Intel GPU（iGPU） | 拿不准就留 **0** | 历史上建议 -50 mV，但现在有争议：有人称从 Standby 唤醒时不稳定、对温度帮助也小 |
| E-Cache | 0 | unclewebb（TechPowerUp 线程 #7）：降 E Cache 收益不大 |
| System Agent | 0 | unclewebb：多数人不降 |
| iGPU Unslice | 与 Intel GPU 一起降 | unclewebb：有独显时 iGPU 基本不耗电，要降就 Intel GPU 与 iGPU Unslice 一起降 |

附加：

- **Unlock Adjustable Voltage**：必须勾。**灰显 = 这台机器不支持用 ThrottleStop 降压**（maketecheasier），可改试 Intel XTU；某些笔记本被锁掉降压时，FIVR 菜单里会出现 **"Locked"** 标记（maketecheasier）
- **Adaptive**：必须选中（指南明确要求）；只调 Offset Voltage
- 调完点 **Apply**，电压生效且没立刻崩就选 `OK – Save voltages immediately`，否则测试崩溃后要重填所有电压
- **步进**：maketecheasier 稳定后继续 **-10 mV** 往下试；指南说崩溃后**每次回调 5 mV**

## TPL — Turbo Power Limits

**旧口径错了**：指南明确写 TPL「mostly useful for enabling Speed Shift on supported notebooks that don't have it enabled in a BIOS update (i.e. the XPS 9550 and 9560)」；有些用户声称能通过它设 PL1 / PL2，**作者本人没能成功**。

- 不要把 TPL 当成「最高性价比降温按钮」—— PL1 / PL2 / Tau / PL4 的具体数值在本页两个源里都没有
- TPL 的可靠用途：在 BIOS/固件从未启用 Speed Shift 的 Skylake 机器（如 **Dell XPS 15 9560**）上勾 **Speed Shift** 打开它
- 9.7 起可以**按 profile 调整 Turbo power limits 与 PROCHOT offset**（版本说明）

## Speed Shift EPP

- Skylake 起的硬件级（非软件）调速器，取代 SpeedStep；Skylake 及以后应启用
- 取值 **0–255**（不是 0 / 128 两端）：**0 = 偏好最高频率（进 turbo 区间）**，**255 = 偏好最低基频**
- 指南推荐：插电 / 最大性能 **0–32**（AC profile 建议 **≤64**），拔电 / 省电 **≥128**（**128–256** 偏向续航）
- Dell XPS 15 9550/9560 这类机器 Speed Shift 从未在 BIOS/固件里启用 → 在 **TPL 对话框**里勾 Speed Shift 打开（不是进 BIOS 改）

## Disable Turbo

- 勾选后 CPU 不再超过基频
- 适用：限制功耗尖峰（XPS 15 9550/9560/9570 这类 VRM throttling 机器）、独显同时工作时控温、电池 profile 保续航
- 指南提醒：现代 Intel 基频只有 1.x GHz，failsafe profile 里直接 disable turbo 可能砍得太狠

## BD PROCHOT

- PROCHOT = CPU 到达最高温（**100 或 105°C**）时的紧急降频
- **双向** PROCHOT：GPU 等其他部件到达设定温度时也会让 CPU 降频
- 取消勾选会关掉该功能 —— **指南作者不建议禁用**（「I would not recommend disabling it」），可能导致机身温度更高；maketecheasier 也称它是「值得保持开启的安全措施」
- 旧页「会让 CPU 单跑时温度可达 100°C+，因为失去了跨设备保护」在两个源里都没有

## C States

- 指南只讲 **C1E**：移动办公或不需要最低系统延迟（DAW 等）时应保持开；关掉会**阻止 turbo boost 自动关核**，频率接近最高、更耗电
- 主窗口底部 **C[#%]** 按钮用于确认各线程是否正确进入低功耗态
- 旧页「关闭 C-states 略升温但减少 wake latency、benchmark 更稳定」在两个源里都没有

## Benchmark（TS Bench）

- 内置压力测试，指南原话「**Though not strenuous**」，但能看出刚做的调整在负载下的影响
- 稳定性判据（指南）：先跑 benchmark；立刻崩 = 降太多；benchmark 能过但 idle 会崩也是降太多；**降压在电池供电时最不稳定**，电池上 idle 与负载都稳则插电基本一定稳
- 崩了就把所有降压每次回调 **5 mV**；CPU 降太多表现为 freeze / BSOD，**Intel GPU 降太多表现为跑图形 benchmark 时崩溃**
- 旧页「5 分钟 TS Bench 不崩 = 起点基本可用」无源；「更严格的稳定性要靠 Cinebench R23 循环 + Prime95 + 游戏实测」里的 Prime95 两个源都没提

## 主窗口其他开关

- **Turn On / Off**：**实际已无实质作用** —— 开发者最近承认这个按钮多年前确实有用、现在基本什么都不做了；只要 TS 在运行就当它在管你的 CPU。maketecheasier（2023-07-26 发布 / 2023-08-16 更新）仍写「点 OK 后再点 Turn On」，那是旧口径
- **Clock Modulation / Chipset Clock Modulation**：为旧式「按百分比限速」的 throttling 设计，现代芯片上打开**没有效果**
- **Set Multiplier**：过时；现代 CPU 上默认值 +1 = 跑满 turbo 倍频，再高无效，更低等于不设
- **Power Saver**：legacy，仅在禁用 turbo 时可用，比 Core 2 Duo 新的 CPU 上都冗余
- **Task Bar**：勾选后不最小化到托盘而留在任务栏；也决定点 VID / MHz 时最小化到哪（旧页写的「Notification Area」在指南里对应 Options 的托盘图标设置）
- **Log File** / **Stop Monitoring** / **Speed Step**（pre-Skylake）/ **On Top** / **More Data**（每秒 8 次而非 1 次）
- 底部 6 个模块按钮：**FIVR / TPL / BCLK / C# / DTS / CLR**；`CLR` 重置降频与温度记录，`DTS` 把温度读数改成「距热限制的度数」（25 DTS ≈ 80°C、0 DTS ≈ 105°C），`BCLK` 请求重算总线与时钟
- 右侧 **Limit Reasons**：`TDP Throttle` 被填 = 因 TDP 限制降过频；`PROCHOT [#]C` 被勾 = 曾达到 OEM 设定的最高温（指南作者的 ThinkPad X1E Gen 2 被 Lenovo 设为 92°C）

## 迁移与重置

- 从 Intel XTU 换到 TS 前：先把 XTU 设置重置为默认、卸载、重启，再第一次运行 TS，否则 **TS 会把 XTU 改过的寄存器当成默认值**
- 重置 TS：改名或删除 `ThrottleStop.ini` 后**冷关机**（不是重启）
- 报 `MFC120u.dll` 缺失 → 装 2013 Visual C++ Redistributable（64 位与 32 位都要）

## maketecheasier 的实测与 Windows 11 注意事项（2023-07-26 / 更新 2023-08-16）

- 作者实测：游戏温度从接近 **90°C** 降到 **70–75°C**
- **Windows 11**：部分从 Windows 10 升级的用户报告 ThrottleStop 失效，常见原因是**虚拟化（尤其 WSL 2）**；可以在 BIOS 里关虚拟化，但有些系统没有这个选项 —— 与 [[references/techpowerup-m16-r1-undervolt-thread]] 里 OP 的操作（关 BIOS 全部虚拟化 + 卸载 Windows 11 虚拟化组件）一致
- 安全性：降压通常完全安全，但只能小步前进；极端改动可能影响性能并导致崩溃甚至 BSOD；正确做甚至可能延长 CPU 寿命，出问题就回退
- AMD：ThrottleStop 可能不支持 Ryzen，替代品是 **AMD Ryzen Master**（不是 Ryzen Controller）
- GPU 降压 ThrottleStop 不管，用 **MSI Afterburner**

## 源未覆盖（勿当结论用）

- **「mV Boost @ 800 MHz = +100 mV」** —— 两个源（UltrabookReview 2026 指南、maketecheasier 2023）零命中；TechPowerUp 线程第 1 页也零命中，可能来自该线程第 2/3 页（无快照）
- 「不要选 Override（强制写死风险大）」—— 指南只要求选 Adaptive，没有评价 Override
- 「Memory：DDR5/XMP 配置相关（部分 OEM 把内存调参放在 TS 里）」—— 两个源都没有
- PL1 / PL2 / Tau / PL4 的具体数值区间 —— 见 TPL 一节

## 相关 wiki 页面

- [[throttlestop-alienware-thermals]]
- [[throttlestop-fivr-undervolting]]
- [[cpu-undervolting]]
- [[throttlestop]]

## Related

- [[synthesis/research-throttlestop-alienware-thermals|Research: Alienware 笔记本 ThrottleStop 降压降温]] — shares #fivr/#throttlestop/#undervolt (synthesis)
- [[references/techpowerup-m16-r1-undervolt-thread|How to unlock Alienware m16 R1 undervolt for ThrottleStop (TechPowerUp Forum)]] — shares #throttlestop/#undervolt (references)
- [[references/ultrabookreview-throttlestop-guide-2026|ThrottleStop Guide (UltrabookReview, 2026)]] — shares #throttlestop/#undervolt (references)
- [[entities/kevin-glynn|Kevin Glynn (UncleWebb)]] — shares #fivr/#throttlestop (entities)
