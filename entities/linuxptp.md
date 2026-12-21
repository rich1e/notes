---
title: LinuxPTP
category: entities
tags: [ptp, linux, open-source, tool]
sources: ["https://github.com/Lularible/ptp-book"]
created: 2026-07-03T09:00:00Z
updated: 2026-12-21T09:22:36Z
summary: "Linux 平台的工业级 PTP 实现，包含 ptp4l（协议）、phc2sys（时钟同步）和 pmc（管理）工具"
base_confidence: 0.88
lifecycle: reviewed
lifecycle_changed: 2026-08-03
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
tier: core
provenance:
  extracted: 0.88
  inferred: 0.10
  ambiguous: 0.02
relationships:
  - target: "[[concepts/ptp-ieee1588]]"
    type: implements
  - target: "[[concepts/ptp-bmca]]"
    type: implements
  - target: "[[skills/ptp-implementation]]"
    type: related_to
  - target: "[[synthesis/ptp-ieee1588 × linuxptp]]"
    type: related_to
---

# LinuxPTP

LinuxPTP 是 Linux 平台上最成熟的开源 [[concepts/ptp-ieee1588|PTP]] 实现，Richard Cochran 主导开发，广泛用于 5G 基站、电信设备、工业自动化。

> **源码口径**：本书第三章基于 **v4.4**（commit `0188667`）逐文件实测行数；项目主页 <https://linuxptp.org/>，内核要求 Linux 3.0+。全书 148 个 `.c`/`.h` 文件合计 38,528 行（`.c` 71 个 / 31,090 行，`.h` 77 个 / 7,438 行）。

## 核心组件

### ptp4l — PTP 协议引擎

运行完整的 PTP 协议栈，包括 [[concepts/ptp-bmca|BMCA]] 选举、[[concepts/ptp-port-state-machine|端口状态机]]、[[concepts/ptp-delay-measurement|延迟测量]]。

```bash
# 以硬件时间戳模式运行，L2 多播，E2E 机制
ptp4l -i eth0 -m

# 从时钟模式（slaveOnly）
ptp4l -i eth0 -m -s

# 使用配置文件
ptp4l -f /etc/ptp4l.conf
```

### phc2sys — PHC 与系统时钟同步

将 PTP Hardware Clock（PHC，网卡硬件时钟）同步到系统时钟（CLOCK_REALTIME），或反向。

```bash
# 将系统时钟同步到 PHC（ptp4l 已将 PHC 同步到 PTP 网络后）
phc2sys -s /dev/ptp0 -c CLOCK_REALTIME -w

# 也可以直接读取 ptp4l 的 UNIX domain socket
phc2sys -a -r
```

### pmc — 管理命令行工具

通过 PTP 管理协议查询和设置 ptp4l 的运行状态，对应书中 2.14 章的管理协议。

```bash
# 查询当前数据集
pmc -u -b 0 'GET CURRENT_DATA_SET'
pmc -u -b 0 'GET PARENT_DATA_SET'
pmc -u -b 0 'GET TIME_PROPERTIES_DATA_SET'

# 查询端口状态
pmc -u -b 0 'GET PORT_DATA_SET'

# 设置 Grandmaster 参数（字段名是 currentUtcOffset，不是 utcOffset）
pmc -u 'SET GRANDMASTER_SETTINGS_NP clockClass 248 clockAccuracy 0xfe offsetScaledLogVariance 0xffff currentUtcOffset 37 leap61 0 leap59 0 currentUtcOffsetValid 1 ptpTimescale 1 timeTraceable 1 frequencyTraceable 1 timeSource 0xa0'

# 订阅事件
pmc -u 'SET SUBSCRIBE_EVENTS_NP duration 60 NOTIFY_PORT_STATE on NOTIFY_TIME_SYNC on'
```

## 关键源码模块

行数为 v4.4 实测 `wc -l`：

| 文件 | 行数 | 功能 |
|------|------|------|
| `port.c` | 3816 | 端口状态机 + 报文收发 + 延迟测量（**全库最大文件**）|
| `clock.c` | 2323 | 时钟单例、四大数据集、伺服调度、主循环 `clock_poll` |
| `tlv.c` | 1291 | TLV 编解码 + 管理 ID 二级分派 |
| `raw.c` | 526 | L2 原始以太网 + BPF 报文过滤 |
| `pi.c` | 231 | **PI 伺服控制器本体**（默认伺服）|
| `clockadj.c` | 238 | 实际执行 `adjtimex` 调整 |
| `servo.c` | 179 | 伺服工厂 + 阈值判定等公共逻辑（**不是** PI 控制器本身）|
| `bmc.c` | 175 | `portid_cmp` / `dscmp` / `dscmp2` / `bmc_state_decision` |
| `phc.c` | 139 | PHC 的 ioctl 封装（`PHC_SETTIME` / `ADJTIME`）|
| `transport.c` | 133 | 传输工厂 + 包装函数 |

其他伺服实现：`linreg.c`（352，最小二乘线性回归）、`ntpshm.c`（168）、`refclock_sock.c`（163）、`nullf.c`（82，只观测不调整）。`tsproc.c`（242）负责 t1/t2/t3/t4 → offset / delay。

## PI 伺服控制器

PTP 同步不仅是相位对齐，还需要频率同步——否则时钟会不断漂移回来。

LinuxPTP 使用 PI（比例-积分）控制器：

```
offset_error = slave_time - master_time
freq_adj = Kp × offset_error + Ki × ∫offset_error dt

# 调用 adjtimex(2) 调整本地时钟频率
```

**Kp / Ki 默认是自适应的，不是固定 0.7 / 0.3。** `config.c:331-338` 的八项默认值：

```ini
[global]
pi_proportional_const     0.0
pi_proportional_scale     0.0
pi_proportional_exponent -0.3
pi_proportional_norm_max  0.7
pi_integral_const         0.0
pi_integral_scale         0.0
pi_integral_exponent      0.4
pi_integral_norm_max      0.3
```

- **默认（自适应）**：`const` 与 `scale` 都是 `0.0`，Kp / Ki 随 Sync 间隔变化——间隔越长 Kp 越小（`×interval^-0.3`）、Ki 越大（`×interval^0.4`），并分别被 `norm_max` 0.7 / 0.3 封顶。`0.7` / `0.3` 只是 `pi.c:28-29` 在**硬件时间戳**下的回落常量（软件时间戳是 `pi.c:30-31` 的 `0.1` / `0.001`）。
- **固定模式**：两个 `const` 都非 0 才进入（`pi.c:210`）。此时 `kp_scale` / `ki_scale` 取 `pi.c:214-215` 的 `0.7` / `0.3`，两个 exponent 强制为 `0.0`，两个 `norm_max` 强制为 `1.0` / `2.0`。

```ini
# 固定 Kp / Ki（两个 const 必须成对给）
pi_proportional_const 0.7
pi_integral_const     0.3

# 或保留自适应，只调 scale（必须成对给，pi.c:220）
pi_proportional_scale 0.7
pi_integral_scale     0.3
```

> 旧配置键 `clockServoPKP` / `clockServoI` 在 v4.4 的 `config.c` 里已不存在，改用上面的 `pi_proportional_*` / `pi_integral_*`。

## 硬件时间戳支持

通过 `SO_TIMESTAMPING` socket 选项启用（`sk.c`，650 行）。书中只分两级，配置项 `time_stamping` 则有五个合法值：

| 级别 | 精度 | 说明 |
|------|------|------|
| 软件时间戳 | 微秒级 | 在内核协议栈打时间戳，延迟受调度/中断影响，不建议用于 PTP |
| 硬件时间戳 | 纳秒级 | 在网卡时间戳单元（MAC 或 PHY）打时间戳，最接近物理传输 |

`time_stamping` 合法值（`config.c:225-232`）：`hardware` / `software` / `legacy` / `onestep` / `p2p1step`。

检查网卡是否支持硬件时间戳：

```bash
ethtool -T eth0
# 查找 hardware-transmit / hardware-receive / hardware-raw-clock
# PTP Hardware Clock: 0  →  /dev/ptp0；为 -1 表示不支持硬件时间戳
# 单步时钟支持：ethtool -T eth0 | grep onestep
```

## 典型配置示例

```ini
# /etc/ptp4l.conf（从时钟配置）
[global]
clientOnly 1                  # slaveOnly 是已废弃的旧名（config.c:787-788）
logMinDelayReqInterval -4    # 每秒 16 次 Delay_Req
logSyncInterval -4           # 每秒 16 次 Sync
pi_proportional_const 0.7    # 伺服控制器 Kp（固定模式）
pi_integral_const     0.3    # 伺服控制器 Ki（固定模式）
tx_timestamp_timeout 10
time_stamping hardware

[eth0]
```

其他 v4.4 常用默认值：`clock_type OC`（配多个 `-i` 会自动升级为 BC）、`delay_mechanism E2E`、`network_transport UDPv4`、`priority1` / `priority2` 均 `128`、`logAnnounceInterval 1`、`announceReceiptTimeout 3`、`twoStepFlag 1`、`domainNumber 0`。
