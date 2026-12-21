---

title: ThrottleStop 与 FIVR 降压原理
category: concept
tags: [throttlestop, fivr, msr-0x150, undervolt, intel]
relationships:
  - target: "[[references/ultrabookreview-throttlestop-guide-2026]]"
    type: related_to
  - target: "[[references/techpowerup-m16-r1-undervolt-thread]]"
    type: related_to
  - target: "[[references/dell-kb-alienware-high-cpu-temp]]"
    type: related_to
summary: ThrottleStop 通过 MSR 0x150 写入负向 Offset Voltage 到 Intel FIVR 的 CPU Core/Cache 通道，从而实现 CPU 降压。配合 Speed Shift EPP、BD PROCHOT 等开关控制 throttling 行为。
sources:
  - https://ultrabookreview.com/31385-the-throttlestop-guide
  - https://maketecheasier.com/reduce-cpu-temperature-undervolting/
created: 2026-08-23
updated: 2026-12-21T09:31:03Z
base_confidence: 0.9
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
provenance:
  extracted: 0.85
  inferred: 0.10
  ambiguous: 0.05

---
# ThrottleStop 与 FIVR 降压原理

## 工具身份

- **ThrottleStop** — 由 Kevin "UncleWebb" Glynn 开发的 Windows CPU 调参工具
- 主战场：笔记本 Intel CPU 的降压 / 限频 / 拒热（repel thermal throttling）
- 下载渠道：TechPowerUp 官方下载页 `https://www.techpowerup.com/download/techpowerup-throttlestop/`（旧的 `https://www.techpowerup.com/throttlestop/` 已 404）；官方讨论线程在 TechPowerUp Forums 255311。NotebookReview 官方线程**已停运**（只剩归档）

## FIVR 是什么

**FIVR（Fully Integrated Voltage Regulator）**：Intel 自 Haswell 起把大部分 VRM 集成进 CPU 自己的 die。ThrottleStop 的 FIVR 面板列出**多个独立电压域，个数随 CPU 世代变化**（UltrabookReview 2026 版指南说面板上有 6 个元素，但只有 3 个值得动）。常见域：

| 轨道 | 控制范围 | 建议 |
|---|---|---|
| **CPU Core** | 核心电压 | 主战场，offset 改这里 |
| **CPU Cache** | 末级缓存电压 | **必须与 Core 同值**（很多崩溃是 Cache 不一致导致） |
| **iGPU (Intel GPU)** | 核显电压 | 默认 0；社区对 -50 mV 有争议（可能唤醒不稳定且几乎不降温），存疑就留 0 |
| **System Agent** | 内存控制器 / PCIe | 默认 0 |
| **E-Cache**（12 代及以上部分平台） | 附加缓存电压域 | 默认 0 |

12 代及以上平台还会在 BIOS / FIVR 侧拆出 **P-core / E-core** 独立项 —— Alienware m16/m18 R1 的 Smokeless UMAF 菜单里就是 `P-core Voltage Offset [P Core]` / `Ring Voltage Offset [P Cache]` / `GT Voltage Offset [Intel GPU Core]` 三条。

## 9.7 / 9.7.3 带来的 FIVR 能力变化

来自官方 zip 内 `ReadMe.txt`（2026-12-21 实测下载 v9.7 与 v9.7.3）：

- **v9.7（2024-12-24 构建）**：FIVR 窗口为 **unlocked 10 代及更新 HX / K 系列**加入 **core 与 cache 的 V/F 曲线调校** —— 这些平台不再只有「整条曲线统一减一个标量 offset」一种玩法，可以按频率点单独整形。
- **v9.7.2（2025-01-03）**：加入 **Arrow Lake beta 支持**。
- **v9.7.3（2025-03-29）**：为 **12 代及以上 CPU** 加入 **per-core 调整**；日志文件分开记录 P core / E core。
- v9.7 同时把 turbo power limit / Speed Shift Min Max / PROCHOT offset 改成 **per-profile**，并让 **BD PROCHOT 在被禁用时自动锁定**。

## MSR 0x150 写入流程

1. 用户在 FIVR 窗口填 Offset（-100 mV 等）
2. ThrottleStop 拼成 MSR 0x150 的合法位结构
3. 调用 `wrmsr` 把 MSR 写到目标 CPU 核
4. **若 VBS（Memory Integrity）开启**：写入被静默丢弃，电压表显示 0.000V —— 官方 ReadMe 的 Windows 11 兼容性段落明确要求关闭 VBS（core isolation / memory integrity）才能拿到 FIVR 电压控制寄存器的直接访问权
5. **若 BIOS 锁住 UnderVolt Protection**：写入返回 RO 值，FIVR "Locked" 标记

## mV Boost @ 800 MHz 机制

Intel V/F 曲线按频率给出电压。offset 是减法，对全频率段统一加 -100 mV：

- **高频（turbo 4-5 GHz）**：电压仍有 1.0-1.2V，扣 100 mV 后仍稳定
- **低频（800 MHz-2 GHz）**：原电压 0.7-0.9V，扣 100 mV 后可能跌到 0.6V 触发电气不稳定

`mV Boost @ 800 MHz = +100 mV` 表示**在 800 MHz 频率点上加 100 mV 补偿**，把对应那段曲线拉回安全区。开启后整条 V/F 曲线只在高频段有完整 -100 mV 收益，低频不受影响。^[extracted][inferred]

这是 m16 R1 社区验证的"安全 -100 mV 模板"的关键。

## 其他关键 FIVR 选项

- **Unlock Adjustable Voltage**：必须勾选，否则为只读
- **CPU Cache 与 Core 同步**：单独降 Cache 而不同步 Core 几乎必崩
- **Apply** → "Save voltages immediately"：固化到 TS 持久层，关掉软件再开仍生效

## ThrottleStop 主窗口速查

| 选项 | 用途 |
|---|---|
| Turn On / Off | **实际已无实质作用** —— UltrabookReview 2026 版指南明确写：「开发者最近承认这个按钮多年前确实有用，现在基本什么都不做了；只要 ThrottleStop 在运行，就当它在管你的 CPU」。老教程（含 2023 年的 maketecheasier）仍写「点 Turn On」，那是旧口径 |
| FIVR | 打开电压编辑 |
| TPL (Turbo Power Limits) | PL1/PL2/PL4 限制（轻松降功率） |
| Speed Shift | EPP 调频响应，**取值范围 0-255**：0 = 偏好最高频率（进 turbo），255 = 偏好最低基频。UltrabookReview 建议插电 profile 用 **0-32**（另一处写「64 或更低」取最大性能），电池 / 降温 profile 用 **128-256** |
| BD PROCHOT | 关掉 dGPU→CPU 的双向热信号（谨慎）；**v9.7 起，禁用时会自动锁定该状态** |
| C States | 控制睡眠 C-state 时钟 |
| Benchmark | TS 内置压力测试 |

## 与 AWCC TCC Offset 的协同

AWCC 的 **TCC Offset**（0-15）：

- 把 CPU 温度硬上限从 100°C 拉到 95°C（TCC=5）或 85°C（TCC=15）
- 是降压之前的零成本第一步
- **与降压正交**：TCC 是硬上限，降压是平均值；两者叠加温度更稳

## 相关 wiki 页面

- [[throttlestop-alienware-thermals]]
- [[cpu-undervolting]]
- [[alienware-bios-undervolt-unlock]]
- [[throttlestop-options]]
- [[throttlestop]]
- [[kevin-glynn]]
- [[research-throttlestop-alienware-thermals]]

## Related
- [[synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting|CPU 降压的物理模型 × FIVR Offset 的实际语义]] — synthesis(「安全 −100 mV 模板」本质是用频率形状的补偿曲线修补一个频率无关的标量)
- [[references/dell-kb-alienware-high-cpu-temp]]

- [[references/ultrabookreview-throttlestop-guide-2026|ThrottleStop Guide (UltrabookReview, 2026)]] — shares #intel/#throttlestop/#undervolt (references)
- [[references/techpowerup-m16-r1-undervolt-thread|How to unlock Alienware m16 R1 undervolt for ThrottleStop (TechPowerUp Forum)]] — shares #throttlestop/#undervolt (references)

