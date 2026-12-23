---
title: "Linux Intrusion Detection Stack — 入侵检测工具全景"
category: concepts
tags:
  - ids
  - security
  - linux
  - stack
  - concept
summary: "Linux 入侵检测工具全景（对照上游 HEAD 2b58e49）：The Network（PSAD / Fail2Ban / CrowdSec）+ The Auditing（AIDE / ClamAV / rkhunter / chkrootkit / logwatch / ss / Lynis / OSSEC）逐个给上游原样命令与 WIP 状态；「网络层 / 主机层 / 日志层」三分法是本页归纳，上游没有这样分。"
sources:
  - "https://github.com/imthenachoman/How-To-Secure-A-Linux-Server#the-auditing"
  - "https://github.com/imthenachoman/How-To-Secure-A-Linux-Server#the-network"
created: "2026-08-13T10:17:00Z"
updated: "2026-12-23T08:19:22Z"
provenance:
  extracted: 0.82
  inferred: 0.13
  ambiguous: 0.05
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
tier: supporting
relationships:
  - target: "[[entities/imthenachoman-how-to-secure-a-linux-server]]"
    type: derived_from
  - target: "[[concepts/linux-server-hardening-checklist]]"
    type: extends
  - target: "[[concepts/fail2ban-vs-crowdsec]]"
    type: related_to
---

# Linux Intrusion Detection Stack — 入侵检测工具全景

> imthenachoman/How-To-Secure-A-Linux-Server（HEAD `2b58e49`，2026-09-07）里的 IDS 工具分布在两章：**The Network**（PSAD / Fail2Ban / CrowdSec）与 **The Auditing**（AIDE / ClamAV / rkhunter / chkrootkit / logwatch / ss / Lynis / OSSEC）。上游**没有**「网络层 / 主机层 / 日志层」这个三分法 —— 那是本页的归纳 ^[inferred]。

## 3 层架构（vault 归纳 ^[inferred]）

```
[Internet / Network]
        ↓
   ┌────────────────┐
   │ Network 层 IDS │  ← 攻击到达边界时拦截
   └────────────────┘
        ↓
   ┌────────────────┐
   │ Host 层 IDS    │  ← 攻击已上机时检测
   └────────────────┘
        ↓
   ┌────────────────┐
   │ Log 层 IDS     │  ← 攻击后续 + 长期趋势
   └────────────────┘
```

## Network 层 — 攻击到达边界时拦截

| 工具 | 类型 | 触发源 | 响应 | 适用 |
|---|---|---|---|---|
| **UFW / iptables** | 防火墙（静态规则）| 配置 | drop / accept | 基础 — 所有服务器 |
| **PSAD** | 扫 iptables/ip6tables 日志 | 防火墙日志（要先让 UFW 记录全部流量）| 可选自动封禁（`ENABLE_AUTO_IDS`）| 已用 UFW/iptables 时叠加 |
| **Fail2Ban** | 应用日志匹配 | SSH / Apache 等应用日志 | ban（上游 `banaction = ufw`）| 应用层 brute-force |
| **CrowdSec** | 应用日志 + 社区情报 | 多种 log | 本地 decision + bouncer 才真封 | 现代 / 多机 / 容器 |

### PSAD（上游要点）

- 装 `sudo apt install psad`；配置 `/etc/psad/psad.conf`，上游点名要看的项：`EMAIL_ADDRESSES`、`HOSTNAME`、`EXPECT_TCP_OPTIONS Y;`、`ENABLE_PSADWATCHD Y;`、`ENABLE_AUTO_IDS Y;`、`ENABLE_AUTO_IDS_EMAILS Y;`
- 必须让 UFW **记录全部流量**：改 `/etc/ufw/before.rules` 与 `/etc/ufw/before6.rules`（加在 `COMMIT` 行之前）
- 与 Fail2Ban 的分工（上游引 serverfault 的 FINESEC）：Fail2Ban 扫**应用日志**（apache / ssh / ftp）封自动化登录尝试；PSAD 扫 **iptables/ip6tables 日志**（通常 `/var/log/messages`）检测并可选封禁扫描、DDoS、OS 指纹探测 —— 两者**层级不同、可以同时用**

### Fail2Ban / CrowdSec

→ 详细配置见 [[skills/fail2ban-setup]]，对比见 [[concepts/fail2ban-vs-crowdsec]]

### Network 层选型决策（vault 归纳 ^[inferred]）

```
单台 + 极简  →  UFW + Fail2Ban (传统组合)
多台 + 现代  →  CrowdSec (社区 + 跨机同步)
已有 iptables →  UFW + PSAD + Fail2Ban (三件套)
容器化       →  CrowdSec sidecar + firewalld-bouncer
```

## Host 层 — 攻击已上机时检测

| 工具 | 类型 | 检测对象 | 状态 | 输出 |
|---|---|---|---|---|
| **AIDE** | 文件完整性 | 文件/目录哈希变化 | WIP | 文件级 diff |
| **ClamAV** | 反病毒 | 病毒签名 | WIP | 病毒检测报告 |
| **rkhunter** | rootkit 检测 | rootkit 签名 + 异常检查 | WIP | rootkit 警告 |
| **chkrootkit** | rootkit 检测 | 类似 rkhunter | WIP | rootkit 警告 |
| **Lynis** | 全系统安全审计 | 系统健康 + 加固建议 | 成熟 | 审计建议 |
| **OSSEC** | HIDS（主机入侵检测）| 日志 + 文件 + 完整性 + rootkit | 成熟 | 中央 alert |

### AIDE — 文件完整性监控（上游 WIP 章节）

上游这节的 **Why / How It Works / Goals 三段正文就是字面量 `WIP`**，只有 Steps 可用：

```bash
# 安装（上游装两个包）
sudo apt install aide aide-common

# 备份 defaults 与配置目录
sudo cp -p /etc/default/aide /etc/default/aide-COPY-$(date +"%Y%m%d%H%M%S")
sudo cp -pr /etc/aide /etc/aide-COPY-$(date +"%Y%m%d%H%M%S")

# 建库（Debian 系）
sudo aideinit
# → AIDE initialized database at /var/lib/aide/aide.db.new

# 无变更时自检
sudo aide.wrapper --check
# → AIDE found NO differences between database and filesystem. Looks okay!!

# 制造变更后再测，然后重建库
sudo touch /etc/test.sh
sudo touch /root/test.sh
sudo aide.wrapper --check
sudo rm /etc/test.sh
sudo rm /root/test.sh
sudo aideinit -y -f
```

- 配置在 `/etc/aide/aide.conf` 与 `/etc/aide/aide.conf.d/`
- 想每天跑并发邮件：把 `/etc/default/aide` 的 `CRON_DAILY_RUN` 设成 `yes`（上游**没有**给自建 `/etc/cron.d/aide` 的写法）
- 关键：AIDE 数据库要在**系统干净时**初始化；之后任何文件变更都会被标记

### ClamAV — 反病毒（上游 WIP 章节）

```bash
sudo apt install clamav clamav-freshclam clamav-daemon
sudo cp --archive /etc/clamav/freshclam.conf /etc/clamav/freshclam.conf-COPY-$(date +"%Y%m%d%H%M%S")
sudo dpkg-reconfigure clamav-freshclam   # 或直接改 /etc/clamav/freshclam.conf
sudo service clamav-freshclam start
sudo service clamav-freshclam status
```

- 默认设置**每天更新 24 次**病毒库；要改频率看 `freshclam.conf` 的 `Checks`
- 扫描用 `clamscan`：`clamscan /path/to/file`、`clamscan -r /path/to/folder`
- 上游警告：`clamscan` 以执行它的用户身份运行、需要读权限；**用 root 跑很危险**（真病毒可能借 root 权限）

### rkhunter — rootkit 检测（上游 WIP 章节）

```bash
sudo apt install rkhunter

# 备份 defaults
sudo cp -p /etc/default/rkhunter /etc/default/rkhunter-COPY-$(date +"%Y%m%d%H%M%S")

# 不改 /etc/rkhunter.conf，改用 .local
sudo cp -p /etc/rkhunter.conf /etc/rkhunter.conf.local
```

`/etc/rkhunter.conf.local` 上游推荐的两项：

| 设置 | 原因 |
|---|---|
| `WEB_CMD=""` | Debian 包默认禁掉了 rkhunter 自更新 |
| `USE_LOCKING=1` | 防止 rkhunter 同时跑多次 |

```bash
# 配置自检
sudo rkhunter -C

# 更新自身与数据库
sudo rkhunter --versioncheck
sudo rkhunter --update
sudo rkhunter --propupd

# 扫描
sudo rkhunter --check
```

- 每天跑并发邮件：Debian 自带 cron 脚本，`sudo dpkg-reconfigure rkhunter` 全选 `Yes`，或自己写脚本
- 上游**没有** `--sk` / `--cronjob` 这两个开关

### chkrootkit — rootkit 检测（上游标题误写成 `chrootkit`）

```bash
sudo apt install chkrootkit
sudo chkrootkit
sudo cp --archive /etc/chkrootkit.conf /etc/chkrootkit.conf-COPY-$(date +"%Y%m%d%H%M%S")
sudo dpkg-reconfigure chkrootkit   # 每天跑 + 邮件，第一个问题选 Yes
```

### Lynis — 全系统审计

上游用 **CISOFY 社区仓库**（不是发行版自带版本）：

```bash
sudo apt install ca-certificates host
sudo mkdir -p /etc/apt/keyrings
wget -O - https://packages.cisofy.com/keys/cisofy-software-public.key | sudo gpg --dearmor -o /etc/apt/keyrings/cisofy-lynis.gpg
echo "deb [signed-by=/etc/apt/keyrings/cisofy-lynis.gpg] https://packages.cisofy.com/community/lynis/deb/ stable main" | sudo tee /etc/apt/sources.list.d/cisofy-lynis.list
sudo apt update
sudo apt install lynis

sudo lynis update info
sudo lynis audit system
```

`audit system` 会扫全机、报 audit findings，并在末尾给 suggestions —— 上游要求花时间逐条过。（`Warnings` / `Suggestions` / `Hardening index 0-100` 这些输出块是工具通用说法，源里没列 ^[inferred]）

### OSSEC — 完整 HIDS（上游从源码装）

```bash
sudo apt install -y libz-dev libssl-dev libpcre2-dev build-essential libsystemd-dev
wget https://github.com/ossec/ossec-hids/archive/3.7.0.tar.gz
tar xzf 3.7.0.tar.gz
cd ossec-hids-3.7.0/
sudo ./install.sh
```

常用命令（上游原样）：

```bash
# agent 信息（AGENT_ID 默认 000，列全部用 -l）
sudo /var/ossec/bin/agent_control -i <AGENT_ID>
sudo /var/ossec/bin/agent_control -l

# 手动跑完整性 / rootkit 检查（默认每 2 小时自动跑一次）
sudo /var/ossec/bin/agent_control -u <AGENT_ID> -r

# 告警
tail -f /var/ossec/logs/alerts/alerts.log
sudo cat /var/ossec/logs/alerts/alerts.log | grep -A4 -i integrity
sudo cat /var/ossec/logs/alerts/alerts.log | grep -A4 "rootcheck,"
```

**OSSEC 特色**（上游引 ossec-hids README）："a full platform to monitor and control your systems. It mixes together all the aspects of HIDS (host-based intrusion detection), log monitoring and SIM/SIEM together in a simple, powerful and open source solution." —— 上游**没有**说它能「一站式替代 AIDE+rkhunter+logwatch」，也没给 apt / atomicorp 安装法。

## Log 层 — 攻击后续 + 长期趋势

| 工具 | 类型 | 用途 |
|---|---|---|
| **logwatch** | 日志摘要 + 邮件 | 每日邮件报告 |
| **ss** | 网络状态查询 | 实时监听端口查看 |
| **journalctl / logrotate** | systemd 日志 / 日志轮转 | vault 补充 ^[inferred] |

### logwatch 配置（上游做法：改 cron，不改配置文件）

- 默认配置在 `/usr/share/logwatch/default.conf/logwatch.conf`；上游特意**不改**它（升级可能覆盖），而是把选项写进每日 cron 的命令行
- 先备份并去掉备份件的执行位：

```bash
sudo cp --archive /etc/cron.daily/00logwatch /etc/cron.daily/00logwatch-COPY-$(date +"%Y%m%d%H%M%S")
sudo chmod -x /etc/cron.daily/00logwatch-COPY*
```

- 把 `/etc/cron.daily/00logwatch` 的执行行改成：

```bash
/usr/sbin/logwatch --output mail --format html --mailto root --range yesterday --service all
```

- 手动验证：`sudo /etc/cron.daily/00logwatch`
- 手动看样本：`sudo /usr/sbin/logwatch --output stdout --format text --range yesterday --service all`
- stock service 文件在 `/usr/share/logwatch/scripts/services`
- 邮件因长行投递失败 → 见上游 issue #29（走 Gmail + Exim4 那节已处理过）

### ss 查看监听端口

```bash
sudo ss -lntup
```

开关含义（上游）：`l` = 只看监听 socket，`n` = 不解析服务名，`t` = TCP，`u` = UDP，`p` = 显示进程。看到不认识的端口/进程就查清楚再处理。

## 实测推荐栈 (^[inferred])

| 场景 | 推荐栈 | 备注 |
|---|---|---|
| **家用 Linux server** | UFW + Fail2Ban + AIDE + logwatch | 经典四件套，资源友好 |
| **小型业务服务器** | UFW + CrowdSec + AIDE + Lynis + logwatch | CrowdSec 加社区共享 |
| **多机微服务** | CrowdSec sidecar + OSSEC + 中央 ELK | 中央化运维 |
| **合规驱动（PCI-DSS / SOC2）** | OSSEC + AIDE + ClamAV + rkhunter + logwatch + auditd | 完整审计 + 入侵检测 |

## WIP 状态警告

imthenachoman 把以下章节标 (WIP)：**AIDE / ClamAV / rkhunter / chrootkit**（外加 The Basics 的 `More Secure Random Entropy Pool`）；其中 AIDE 的 Why / How It Works / Goals 正文就是 `WIP`。TODO 列表里 `Rkhunter and chrootkit` 也仍未勾选。

→ **实战参考前需自行查官方文档** 补充 ^[ambiguous]

## 与 vault 已有页面的呼应

- [[concepts/chezmoi-templating]] — chezmoi 用于 dotfile 管理；IDS 配置（jail.local / fail2ban filter）也是 dotfile — **可纳入 chezmoi 追踪**
- [[skills/chezmoi-bitwarden-secrets]] — IDS 邮件告警的 SMTP 凭证应放在 Bitwarden
- [[concepts/dotfile-manager]] — 把整套 IDS 配置纳入 dotfile = 让加固 stack 可跨机器复现

## 反向论证

| 误区 | 实际 |
|---|---|
| 「IDS 防住所有攻击」 | IDS 检测 + 响应；不防已知漏洞（补丁是基础）|
| 「OSSEC 太重，小机不必」 | 上游未给资源占用数据；OSSEC 要源码编译（依赖 libz / libssl / libpcre2 / build-essential / libsystemd-dev）^[inferred] |
| 「AIDE 配置一次就够」 | 应用更新会改文件 → 需 `sudo aideinit -y -f` 重建库 |
| 「rkhunter/chrootkit 是 rootkit 万灵药」 | 新 rootkit 可能无签名 → 行为检测必要 |
| 「logwatch 看一周日志够」 | 实时日志需 journal + alerting |

## Open Questions

1. **OSSEC vs Wazuh** — Wazuh 是 OSSEC fork，更活跃；imthenachoman 仍用 OSSEC（3.7.0 源码包）^[ambiguous]
2. **ClamAV 在 Linux server 上 false positive 率** — 比 Windows 场景低，但需要 manual exclude ^[inferred]
3. **Lynis vs OpenSCAP** — 都是审计工具，前者更轻量，后者更系统化 ^[ambiguous]

## 相关页面

- [[concepts/linux-server-hardening-checklist]] — Layer 3-4 在整体清单
- [[skills/fail2ban-setup]] — Network 层操作 skill
- [[concepts/fail2ban-vs-crowdsec]] — Network 层选型
- [[entities/imthenachoman-how-to-secure-a-linux-server]] — 源仓库
- [OSSEC / Wazuh 文档](https://wazuh.com/)
