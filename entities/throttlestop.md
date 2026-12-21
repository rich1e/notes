---

title: ThrottleStop
category: entity
tags: [throttlestop, intel, unclewebb, fivr, windows]
relationships:
  - target: "[[references/techpowerup-m16-r1-undervolt-thread]]"
    type: related_to
  - target: "[[references/ultrabookreview-throttlestop-guide-2026]]"
    type: related_to
  - target: "[[references/dell-kb-alienware-high-cpu-temp]]"
    type: related_to
  - target: "[[synthesis/research-throttlestop-alienware-thermals]]"
    type: related_to
  - target: "[[concepts/throttlestop-options]]"
    type: related_to
  - target: "[[concepts/throttlestop-fivr-undervolting]]"
    type: related_to
summary: Kevin "UncleWebb" Glynn 开发的 Windows 笔记本 CPU 调参工具（2009 起 / 稳定版 9.7，最新 beta 9.7.3 / freeware）。通过 MSR 0x150 写 FIVR Offset Voltage 实现降压，配套 FIVR / TPL / Speed Shift / BD PROCHOT 等开关控制 thermal throttling。是 Intel XTU 受限情况下的事实标准替代品。
sources:
  - https://www.techpowerup.com/download/techpowerup-throttlestop/
  - https://www.techpowerup.com/forums/threads/throttlestop-official-thread.255311/
  - https://ultrabookreview.com/31385-the-throttlestop-guide
  - https://maketecheasier.com/reduce-cpu-temperature-undervolting/
  - https://throttlestop.en.lo4d.com/windows
  - https://www.bleepingcomputer.com/news/security/avast-norton-and-other-avs-are-removing-the-winring0-driver/
  - https://m.kaspersky.co.uk/about/press-releases/kaspersky-uncovers-throttlestop-flaw-in-brazil-ransomware-attack
created: 2026-08-23
updated: 2026-12-21T09:29:34Z
base_confidence: 0.8
lifecycle: reviewed
lifecycle_changed: "2026-10-20"
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
provenance:
  extracted: 0.6
  inferred: 0.2
  ambiguous: 0.2

---
# ThrottleStop

## 身份

- **作者**：Kevin Glynn（论坛化名 UncleWebb）
- **首发**：2009 年 ^[extracted]（lo4d 列 "Initial Release" 为 2009 年）
- **当前稳定版**：**9.7**（ReadMe 标注 2024-12-24 构建，TechPowerUp 上架 2024-12-26）^[extracted]
- **最新 beta**：**9.7.3**（ReadMe 标注 2025-03-29 构建，TechPowerUp 上架 2025-04-03）；中间版本 9.7.1（2024-12-29）、9.7.2（2025-01-03）。**截至 2026-12-12 的 TechPowerUp 下载页快照，9.7.3 之后没有更新版本** ^[extracted]
- **类型**：Freeware（免费） / 闭源 / 便携式 ZIP
- **体积**：v9.7 zip 1,790,707 B（≈1.71 MiB）；v9.7.3 zip 1,797,702 B（≈1.71 MiB）^[extracted]
- **SHA256**（v9.7 zip）：`d83d3edbd037a926d9319c6f4db62f84657a39d47bd4fae5fa26f692790e800d` —— 2026-12-21 实测下载与 TechPowerUp 公布值一致 ^[extracted]
- **SHA256**（v9.7.3 zip）：`7b5e1a650a845cdab200bd6a7766d8f56ae458f633a6f2f3df5a9ec72847098a` ^[extracted]
- **平台**：Windows 11 / 10 / 8 / 7，32+64 位
- **CPU 支持**：Intel Core 2 → 14 代 Arrow Lake（**Arrow Lake 为 9.7.2 起加入的 beta 支持**，不是稳定特性）；部分 ARM/AMD 不支持
- **分发**：TechPowerUp（官方）。**下载页地址已变**：`https://www.techpowerup.com/throttlestop/` 现返回 **404**，现址为 `https://www.techpowerup.com/download/techpowerup-throttlestop/`。Notebookcheck / UltrabookReview 是公告转载；lo4d 是镜像分发（SHA256 公开）
- **zip 内容**（v9.7 / v9.7.3 实测）：只有 `ThrottleStop.exe`（约 4 MB）、`logo.png`、`ReadMe.txt` 和 4 个 `.url` 书签。**包里没有任何 `.sys` 驱动文件**——驱动以加密二进制内嵌在 exe 里，运行时解密安装 ^[extracted]

## 官方 ReadMe 版本变更（v9.7 → v9.7.3）

直接摘自官方 zip 内 `ReadMe.txt`：

| 版本 | 构建日期 | 变更 |
|---|---|---|
| 9.7.3 | 2025-03-29 | 12 代及以上 CPU 增加 **per-core 调整**；日志文件分别记录 P core / E core；TPL 窗口跟随当前 profile 打开 |
| 9.7.2 | 2025-01-03 | 修复 PROCHOT Offset Lock 状态的保存；**加入 Arrow Lake beta 支持** |
| 9.7.1 | 2024-12-29 | 从 Lock MMIO 功能里移除 max multiplier 代码 |
| 9.7 | 2024-12-24 | turbo power limit / Speed Shift Min Max / PROCHOT offset 改为 **per-profile**；**FIVR 窗口为 unlocked 10 代及更新 HX / K 系列加入 core 与 cache 的 V/F 曲线调校**；修复 Win11 通知区图标；电源计划选择项 8 → 12；**BD PROCHOT 被禁用时自动锁定**；更换 DDR 内存速度监控方式；新增 Safe Start 开关 |

ReadMe 另附 Windows 11 兼容性说明：使用 Speed Shift 设置时要用「高性能」电源计划；**必须关闭 Windows 11 VBS（core isolation / memory integrity）**，否则 ThrottleStop 拿不到 FIVR 电压控制寄存器的直接访问权。

## 主要功能

### 核心调参

| 功能 | 实现层 | 目的 |
|---|---|---|
| **FIVR** | MSR 0x150 | 负 offset → CPU 降压 |
| **TPL (Turbo Power Limits)** | MSR 0x610 / 0x618 | PL1 / PL2 / PL4 限制 |
| **Speed Shift EPP** | IA32_HWP_REQUEST | CPU 调频响应曲线 (0-128) |
| **BD PROCHOT** | MSR 0x1FC | 关闭 dGPU 反向触发的 CPU throttle |
| **C States** | ACPI | 控制低功耗 C-state 进出 |
| **TjMax Control** | MSR 0x1A2 | 自定义 thermal throttle 阈值（默认 100°C） |

### 辅助功能

- **TS Bench**：内置压力测试（5-15 分钟）
- **温度监控**：实时显示 Package / Core 温度
- **Multiplier Control**：手动锁定 / 解锁倍频
- **Clock Modulation**：旧式降频兼容
- **Profiled Persistence**：FIVR offsets 写 ThrottleStop.ini，重启后重新应用
- **Task Scheduler 集成**：开机自动加载，附带 admin 权限
- **GPU Clock Control**（部分 beta）：显卡侧 Clock/Memory 微调

## 优势

- **跳过 Intel XTU 的 OEM 屏蔽**：XTU 在 Dell / HP / Lenovo 部分 SKU 上无法写入 MSR，ThrottleStop 直接调用 `wrmsr` 绕过
- **OEM 不一致 BIOS 兼容性**：未签 OEM 定制 BIOS 仍能用
- **持久化 vs XTU**：offset 写 ini 文件而不是注册表，重装系统保留友好
- **独立开发者维护 16 年**：跨 6 代到 14 代 Intel 实际口碑
- **多场景 profile**：每 profile 独立存 offset（Gaming / Battery / Office 等）

## 局限

### 平台限制

- **仅 Windows**：Linux 用户走 intel-undervolt、pstate-frequency、coreboot patch 或直接 msr-safe
- **仅 Intel**：AMD 用户走 Ryzen Controller / Curve Optimizer 或 AMD CBS（BIOS 层）
- **依赖 MSR 0x150 写入权限**：VBS / Memory Integrity 未关会屏蔽写入；BIOS 锁 UnderVolt Protection 时完全失效
- **不支持笔记本 dGPU / 外接显卡**：不在目标场景

### 安全与审计

- **完全闭源**：无 SBoM / 第三方审计
- **CVE-2025-7771**（Kaspersky 披露，NVD 收录）：`ThrottleStop.sys` 是合法驱动，但暴露**两个 IOCTL 接口**，可通过 `MmMapIoSpace` 任意读写物理内存 → 恶意用户态程序能打补丁运行中的 Windows 内核并以 ring-0 调用任意内核函数（本地提权、关闭安全软件、绕过内核级防护）。^[extracted]
  - 受影响版本：**`ThrottleStop.sys` 3.0.0.0 及可能的其他版本**；CVSS v4 **8.7 / HIGH**（`AV:L/AC:H/AT:N/PR:H/UI:N/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H`）；修复建议 "Apply updates per vendor instructions" ^[extracted]
  - 在野利用：Kaspersky 2025-08-06 披露的巴西事件中，攻击者用 **BYOVD（Bring Your Own Vulnerable Driver）** 手法把 `ThrottleStop.sys` 当 **AV killer**，杀掉 Avast / BitDefender / CrowdStrike / ESET / Kaspersky / McAfee / Microsoft Defender 的进程后投放 **MedusaLocker 变种**（`Trojan-Ransom.Win32.PaidMeme.*`）；该 AV killer 至少自 **2024-10** 起在野流通 ^[extracted]
  - 补丁状态：Kaspersky 原文（2025-08）称「据我们了解，厂商正在准备补丁」；**截至 2026-12 的 TechPowerUp 下载页，仍无 9.7.3 之后的新版本**，官方 zip 的 ReadMe 也未提及该 CVE —— 修复是否已随版本发布**无法确认** ^[ambiguous]
- **WinRing0.sys AV 误报（仅限 8.x 及更早）**：Avast / Norton / Kaspersky / Windows Defender 等曾把 WinRing0 驱动标记为风险；属启发式误报（驱动有 IOCTL 写 MSR 权限）。**实测 v8.70.6（2019-01）zip 确实附带 `WinRing0.sys` / `WinRing0x64.sys` / `WinRing0.dll` / `WinRing0x64.dll`；v9.7 / v9.7.3 的 zip 里已经没有任何 WinRing0 文件**，驱动改为加密内嵌在 `ThrottleStop.exe` 中运行时安装（即 CVE-2025-7771 所指的 `ThrottleStop.sys`）^[extracted]
- **Admin 权限强制**：必须以管理员身份运行；ini 文件可被改 → 写入设置时需注意文件完整性

### 已知约束

- **9.7 在 14500HX 上选项灰显**（社区报告）^[ambiguous] —— 2026-12-21 复核时 TechPowerUp 官方线程被 bot check 拦截，**无法确认是否已在 9.7.2 / 9.7.3 修复**
- **12 代 K/KF 的 offset 支持**：Intel 侧对部分 SKU 收回了 MSR 0x150 写入，但官方 ReadMe 明确 v9.7 起为 **unlocked 10 代及更新 HX / K 系列**提供 FIVR **core + cache V/F 曲线调校**，v9.7.3 起为 **12 代及以上**加入 **per-core 调整** —— 12 代 K/KF 不是一律锁死，unlocked SKU 走 V/F 曲线路径 ^[extracted]
- **多 profile 同时运行会冲突**：只应启用一个 profile 的 Voltages

## 替代品对比

| 工具 | 平台 | 优势 | 何时不用 TS |
|---|---|---|---|
| **Intel XTU** | Windows | Intel 官方 | OEM MSR 屏蔽后失效 |
| **XTU + ThrottleStop 共存会冲突** | — | — | 二选一，迁前必须 reset |
| **Ryzen Controller** | Windows / AMD | AMD V/F 曲线下移 | AMD 用，Intel 不可用 |
| **AMD Ryzen Master** | Windows / AMD | AMD 官方 | 同上 |
| **intel-undervolt** | Linux | Linux 命令行 | 必须非 Windows |
| **coreboot Patch** | BIOS | 改 ME / FIVR 默认 | 不愿刷 BIOS 时不用 |

## 安装与配置流程（精简）

1. 从 `https://www.techpowerup.com/download/techpowerup-throttlestop/` 下载 `ThrottleStop_9.7.zip`（稳定版）或 `ThrottleStop_9.7.3.zip`（最新 beta）；lo4d 等镜像注意 SHA256 比对
2. 解压到非系统盘文件夹
3. 右键 `ThrottleStop.exe` → **以管理员身份运行**
4. 默认 profile 是 "Gaming"，可改名 / 新建 `Battery` `Office` 等
5. 关闭 VBS / Memory Integrity（先决条件 — 否则写入被静默屏蔽）
6. 进 FIVR → Unlock Adjustable Voltage → CPU Core / Cache 改 -100 mV → Save
7. Task Scheduler → At log on + Highest privileges → 启动 ThrottleStop.exe

详见 [[throttlestop-alienware-thermals]]。

## 关联人物 / 工具

- **作者**：[[kevin-glynn]]（UncleWebb）
- **BIOS 解锁搭档**：[[smokeless-umaf]]
- **官方支持线程**：TechPowerUp Forums（255311）
- **官方教程**：Notebookcheck 2017 + UltrabookReview 2026 升级版（[[ultrabookreview-throttlestop-guide-2026]]）

## 相关 wiki 页面

- [[throttlestop-options]] — 选项速查
- [[throttlestop-fivr-undervolting]] — 原理层
- [[cpu-undervolting]] — 概念层
- [[throttlestop-alienware-thermals]] — Alienware 完整流程
- [[kevin-glynn]]
- [[research-throttlestop-alienware-thermals]]

## Related
- [[synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting|CPU 降压的物理模型 × FIVR Offset 的实际语义]] — synthesis(offset 与 mV Boost 是一个方案的两半,不可拆开使用)
- [[concepts/throttlestop-fivr-undervolting]]
- [[concepts/throttlestop-options]]
- [[synthesis/research-throttlestop-alienware-thermals]]
- [[references/dell-kb-alienware-high-cpu-temp]]
- [[references/ultrabookreview-throttlestop-guide-2026]]

- [[references/techpowerup-m16-r1-undervolt-thread|Techpowerup M16 R1 Undervolt Thread]] — shares #throttlestop/#undervolt (references)

