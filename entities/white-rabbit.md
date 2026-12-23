---
title: White Rabbit — 亚纳秒级时间同步
category: entities
tags: [ptp, time-sync, handheld, physics, cern]
sources: ["https://github.com/Lularible/ptp-book"]
created: 2026-07-03T09:00:00Z
updated: 2026-12-23T07:39:29Z
summary: "CERN 发起的 White Rabbit：在 PTP 上叠加 SyncE 频率同步、DDMTD 皮秒级相位测量和全链路校准，同步准确度亚纳秒、时间戳精度 ±4ps"
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: 2026-12-23
lifecycle_reason: "refreshed against ptp-book upstream HEAD 4bb6763 (2026-12-13)"
tier: peripheral
provenance:
  extracted: 0.80
  inferred: 0.18
  ambiguous: 0.02
relationships:
  - target: "[[concepts/ptp-ieee1588]]"
    type: extends
  - target: "[[concepts/ptp-tlv-extension]]"
    type: uses
  - target: "[[references/ptp-book-overview]]"
    type: related_to
  - target: "[[concepts/ptp-delay-measurement]]"
    type: extends
  - target: "[[synthesis/ptp-ieee1588 × linuxptp]]"
    type: related_to
---

# White Rabbit — 亚纳秒级时间同步

White Rabbit（WR）是 CERN（欧洲核子研究中心）开发的精密时间分发系统，基于 [[concepts/ptp-ieee1588|PTP]]（IEEE 1588）扩展，实现**亚纳秒级（<1ns）**时钟同步。

## 背景与来源

大型强子对撞机（LHC）是一条 27 公里长的环形隧道（首束流在 2008 年）。要让两束质子以接近光速对撞，控制系统必须精确控制**数千个加速组件**的时序。

一纳秒内质子前进约 0.3 米，时间误差 1 纳秒就意味着两束质子错位 0.3 米，对撞完全失败。CERN 需要**亚纳秒级、最好皮秒级**的同步准确度，而当时的主流技术是 NTP 毫秒级、PTP 微秒级（最好的情况几百纳秒）。

White Rabbit 项目由 **CERN 发起**，其后逐步公开并开源（OHWR，Open Hardware Repository）。名字取自《爱丽丝梦游仙境》里那只总是准时、拿着怀表的白兔。

## White Rabbit 的精度来源

标准 PTP 的精度瓶颈：

1. **软件时间戳**：内核生成时间戳要经过网卡 DMA、PCI 总线、中断处理、软件调度，延迟至少几十纳秒且抖动可达几百纳秒 → 改用 PHY 层硬件时间戳
2. **频率漂移**：Sync 间隔 2 秒、本地振荡器误差 100ppm 时，两个 Sync 之间的累积误差达 200 微秒 → 改用物理层频率同步（SyncE）
3. **相位测量分辨率**：用计数器测相位，125MHz 时钟一个周期 8 纳秒，分辨率就是 8 纳秒 → 改用 DDMTD 相位检测器

WR 的"三驾马车"：

| 增强 | 作用 |
|------|------|
| **同步以太网（SyncE）** | 从物理层恢复时钟并直接作为本地时钟参考，消除频率漂移 |
| **DDMTD 相位检测器** | 把相位分辨率从 8ns 提到约 0.5ps |
| **精确链路延迟测量** | 测量光纤不对称与设备内部延迟，全链路校准 |

注意 SyncE 只能同步频率、不能同步相位，所以 WR 是 **SyncE 管频率 + PTP 管相位** 的组合。

### 1. SyncE：把"时钟恢复"变成"时钟同步"

传统以太网接收方已经从数据信号里用 PLL 恢复了时钟，但只用它解码数据然后丢弃。SyncE 的核心是把这个恢复出来的时钟**同时作为本地时钟参考**。

| 特性 | PTP 频率同步 | SyncE 频率同步 |
|------|-------------|---------------|
| 同步方式 | 报文携带频率信息，软件调整 | 物理层直接传递时钟信号 |
| 精度 | 依赖振荡器质量，ppm 级 | PLL 精度，ppb 级 |
| 稳定性 | 受网络抖动影响 | 物理层，无抖动 |
| 成本 | 软件实现 | 需要 SyncE PHY 芯片 |

### 2. DDMTD 相位测量（Digital Dual-Mixer Time Difference）

DDMTD 的思路是**把高频相位差变成低频相位差，从而放大分辨率**：用一个略低的辅助时钟 `f_PLL = N/(N+1) × f_in` 分别与两个输入时钟混频，得到两个差频信号，两者的相位差就是被放大了 N+1 倍的输入相位差。

标准里的示例实现参数（源自 CERN 的开源实现）：

```
输入时钟频率 f_in   = 125MHz
辅助时钟参数 N      = 2^14 = 16384
f_PLL               = 16384/16385 × 125MHz ≈ 124.992371MHz
差频 f_out          = f_in/(N+1) ≈ 7.63kHz
相位放大倍数        = N+1 = 16385
输出（粗）相位分辨率 = 8ns（125MHz 的一个周期）
输入相位分辨率      = 8ns / 16385 = 0.488251ps（标准另一处称"约 0.5ps"）
时间戳精度          = ±4ps
```

即：**相位分辨率约 0.5 皮秒、时间戳精度 ±4 皮秒**。注意标准给的是**精度（precision）**；同步**准确度**只说是"亚纳秒"。

### 3. 精确链路延迟测量与全链路校准

WR 把延迟拆成三层逐项测量：

| 层次 | 来源 | 处理 |
|------|------|------|
| **动态延迟** | PHY 芯片内部相位变化、温度、电源波动 | DDMTD 实时测量并动态校正 |
| **半静态延迟** | 位滑（bitslide）、链路协商过程 | 链路建立时测量，存为半静态参数 |
| **静态延迟** | 光纤长度（约 5ns/米）、设备内部固定延迟、PCB 走线 | 校准测量，存为静态参数 |

**光纤不对称测量**是最关键的校准。WR 用 **1000BASE-BX10 单纤双向**模块，两个方向使用不同波长共用同一根单模光纤。校准方法：准备长短两段同类介质，分别同步并测量参考信号（如 PPS）的时间差，算出介质相对延迟系数 α：

```
delayAsymmetry = constantAsymmetry + [α/(α+2)] × meanDelay
```

每个端口存储：`timestampCorrectionPortDS.egressLatency` / `.ingressLatency`、`asymmetryCorrectionPortDS.constantAsymmetry`、`asymmetryCorrectionPortDS.scaledDelayCoefficient`（α = 该值 / 2^62）。

### 4. L1_SYNC TLV：把物理层协同写进标准

[[concepts/ptp-tlv-extension|L1_SYNC TLV]]（`0x8001`，不传播）**不是"携带相位校正信息"**，而是 L1 同步性能增强的**协商载体**：

| 概念 | 含义 |
|------|------|
| **发送相干端口（Tx Coherent）** | L1 发送时钟信号与 Local PTP Clock 相干，发送时间戳精度高 |
| **接收相干端口（Rx Coherent）** | L1 从链路恢复的时钟与 Local PTP Clock 相干，接收时间戳精度高 |
| **同余端口（Congruent）** | L1 频率同步与 PTP 同步的定时流向相同，避免频率环冲突 |

TLV 的 `bitField` 声明需求（`txCoherentIsRequired` / `rxCoherentIsRequired` / `congruentIsRequired` / `optParamsEnabled`），`statusField` 回报实际达成情况（`isTxCoherent` / `isRxCoherent` / `isCongruent`）。

L1Sync 端口状态机：`DISABLED → IDLE → LINK_ALIVE → CONFIG_MATCH → L1_SYNC_UP`。任意状态在 `L1SyncEnabled = FALSE` 或 `L1SYNC_RESET` 时回 DISABLED；`L1_SYNC_UP` 在 `!STATE_OK` 时退回 CONFIG_MATCH，`!CONFIG_OK` 退回 LINK_ALIVE，`!LINK_OK` 退回 IDLE。

## 高精度默认 Profile（IEEE 1588-2019）

IEEE 1588-2019 定义了三个默认 Profile，其中一个是**高精度默认 Profile**（`profileNumber = 3`、`primaryVersion = 1`、`revisionNumber = 0`），WR 的高精度实现被收进标准作为它的示例实现。

**强制选项**：

| 选项 | 要求 |
|------|------|
| L1 同步性能增强 | 必须实现 L1Sync |
| 外部配置机制 | 必须实现，但默认 inactive；启用后才由外部指定端口状态，否则层级仍按默认 BMCA 决定 |
| 时间戳校正 | 必须实现硬件延迟校正 |
| 不对称校正 | 必须实现路径不对称校正 |

**频率精度**：与主时钟时间尺度定义的秒偏差不超过 **4.6ppm**（普通 PTP 约 100ppm）。

**时钟模型**：Local PTP Clock 与时间戳时钟是同一个时钟，没有独立的"本地时钟"；L1 时钟恢复通过频率同步驱动 Local PTP Clock，从物理层消除漂移。

## 实测性能

| 指标 | 数值 |
|------|------|
| 时间戳精度（DDMTD 测量） | ±4 皮秒 |
| 同步准确度 | < 1 纳秒 |
| L1 频率同步带宽 | 30Hz |
| 最大相位增益 | 3.3dB（在 16Hz） |

标准还给出与 ITU-T G.8262 EEC 选项 1 / 选项 2 模板的 MTIE 与 TDEV 对比，但声明该测量**不是**用来验证 G.8262 合规性的，对比仅供参考。

## 应用场景

| 场景 | 精度需求 | 说明 |
|------|---------|------|
| 粒子加速器（CERN LHC）| 亚纳秒 | 最初应用场景，控制数千个加速组件时序 |
| 射电天文阵列 | 亚纳秒 | 多站点联合观测，合成孔径成像对相位精度要求极高 |
| 分布式传感器网络 | 亚纳秒 | 大型科学装置 |
| 科学实验 | 亚纳秒 | 光速测量、引力波探测等 |

## 与标准 PTP 的对比

| 特性 | 标准 PTP（硬件时间戳） | White Rabbit |
|------|---------------------|--------------|
| 频率同步 | PTP 报文 | SyncE（物理层） |
| 相位测量分辨率 | 纳秒级（受时钟频率限制） | 皮秒级（DDMTD） |
| 时间戳精度 | 纳秒级 | ±4 皮秒 |
| 同步准确度 | 亚微秒级 | 亚纳秒级 |
| 链路校准 | 有限（依赖硬件） | 全面（动态 + 半静态 + 静态） |
| 光纤不对称处理 | 配置静态值 | 动态测量校准 |
| 成本 | 普通网卡 + FPGA | 专用 WR 节点硬件 |

WR 硬件成本未必比高端 PTP 设备高多少，但**部署复杂度更高**：需要校准流程与专用单纤双向光纤。

## 与标准 PTP 的互操作性

WR 设备在不使用 WR 增强功能时完全兼容标准 PTP，可以与普通 PTP 设备混合组网——普通设备获得标准 PTP 精度，WR 设备之间获得亚纳秒精度。^[inferred]

## 相关

- [[synthesis/ptp-ieee1588 × linuxptp]] — PTP 协议文本规定的是协议行为的最少集合，LinuxPTP 揭示了协议必须解决的工程空白：PI 伺服、PHC 桥接、硬件时间戳三级精度分层。

## 相关页面

- [[synthesis/concepts-ptp-clock-types × entities-white-rabbit]] — synthesis
