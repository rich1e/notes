---
title: "imthenachoman/How-To-Secure-A-Linux-Server — Linux Server Hardening Guide"
category: entities
tags:
  - linux
  - security
  - hardening
  - github-repo
  - entity
summary: "GitHub 仓库 imthenachoman/How-To-Secure-A-Linux-Server：CC-BY-SA 4.0 的 Linux server hardening 实用指南，覆盖 SSH/防火墙/审计/入侵检测/sysctl 内核加固全栈 + 同仓库 nginx.md 附录（nginx 安全响应头）。"
sources:
  - "https://github.com/imthenachoman/How-To-Secure-A-Linux-Server"
source_url: "https://github.com/imthenachoman/How-To-Secure-A-Linux-Server"
created: "2026-08-13T10:17:00Z"
updated: "2026-12-23T08:19:22Z"
provenance:
  extracted: 0.85
  inferred: 0.10
  ambiguous: 0.05
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
tier: supporting
---

# imthenachoman/How-To-Secure-A-Linux-Server — Linux Server Hardening Guide

> 一份**不断演进的 Linux 服务器安全加固实战指南**，作者 [imthenachoman](https://github.com/imthenachoman)，CC-BY-SA 4.0 开源。配套有 [moltenbit](https://github.com/moltenbit) 的 [Ansible Playbooks 实现](https://github.com/moltenbit/How-To-Secure-A-Linux-Server-With-Ansible)。

## 仓库规模

HEAD `2b58e49a893db2ff86e72b64ff70998d31931dc5`（2026-09-07 16:43:13 -0400，「Merge pull request #137 from harshvasudeva/fix-ssh-compression-recommendation」）。仓库根目录只有 4 个文件，**没有 `.gitmodules`、没有子模块**：

| 文件 | 用途 | 字节数 | 行数 |
|---|---|---|---|
| `README.md` | 主指南（Introduction / Guide Overview / Before You Start / SSH / Basics / Network / Auditing / Danger Zone / Miscellaneous / Left Over） | 177,620 | 4,108 |
| `linux-kernel-sysctl-hardening.md` | sysctl 内核加固表格（121 条 `key=value`） | 18,632 | 152 |
| `nginx.md` | nginx 安全响应头附录（`server_tokens off` / CSP / X-Frame-Options / X-Xss-Protection 等） | 1,411 | 45 |
| `LICENSE.txt` | CC-BY-SA 4.0（Attribution-ShareAlike 4.0 International） | 20,133 | — |

## 内容架构（按 TOC，HEAD 实测 69 个 h2/h3）

```
Introduction
├── Guide Objective
├── Why Secure Your Server
├── Why Yet Another Guide
├── Other Guides
└── To Do / To Add

Guide Overview
├── About This Guide
├── My Use-Case
├── Editing Configuration Files - For The Lazy
└── Contributing

Before You Start
├── Identify Your Principles
├── Picking A Linux Distribution
├── Installing Linux
├── Pre/Post Installation Requirements
├── Other Important Notes
└── Using Ansible playbooks to secure your Linux Server

The SSH Server
├── Important Note Before You Make SSH Changes
├── SSH Public/Private Keys
├── Create SSH Group For AllowGroups
├── Secure /etc/ssh/sshd_config
├── Remove Short Diffie-Hellman Keys
└── 2FA/MFA for SSH

The Basics
├── Limit Who Can Use sudo
├── Limit Who Can Use su
├── Run applications in a sandbox with FireJail
├── NTP Client
├── Securing /proc
├── Force Accounts To Use Secure Passwords
├── Automatic Security Updates and Alerts
├── More Secure Random Entropy Pool (WIP)
└── Add Panic/Secondary/Fake password Login Security System

The Network
├── Firewall With UFW (Uncomplicated Firewall)
├── Docker And UFW
├── iptables Intrusion Detection And Prevention with PSAD
├── Application Intrusion Detection And Prevention With Fail2Ban
└── Application Intrusion Detection And Prevention With CrowdSec

The Auditing
├── File/Folder Integrity Monitoring With AIDE (WIP)
├── Anti-Virus Scanning With ClamAV (WIP)
├── Rootkit Detection With Rkhunter (WIP)
├── Rootkit Detection With chrootkit (WIP)
├── logwatch - system log analyzer and reporter
├── ss - Seeing Ports Your Server Is Listening On
├── Lynis - Linux Security Auditing
└── OSSEC - Host Intrusion Detection

The Danger Zone
├── Proceed At Your Own Risk
├── Table of Contents
├── Linux Kernel sysctl Hardening
├── Password Protect GRUB
├── Disable Root Login
├── Change Default umask
└── Orphaned Software

The Miscellaneous
├── The Simple way with MSMTP
├── Gmail and Exim4 As MTA With Implicit TLS
└── Separate iptables Log File

Left Over
├── Contacting Me
├── Helpful Links
├── Acknowledgments
└── License and Copyright

To Do / To Add（全部未勾选）
├── Custom Jails for Fail2ban
├── MAC / LSM（SELinux、AppArmor）
├── disk encryption
├── Rkhunter and chrootkit
├── shipping/backing up logs
├── CIS-CAT
└── debsums
```

上游正文里还有一个疑似代码块漏出的标题 `## ***** EDIT THIS SCRIPT TO YOUR PROPOSES *****#`（在 Panic password 一节内），不是真实章节。

## 适用范围

> "**is** focused on **at-home** Linux servers. All of the concepts/recommendations here apply to larger/professional environments but those use-cases call for more advanced and specialized configurations that are out-of-scope for this guide."
> — About This Guide

- **面向家庭 Linux server**：桌面级电脑、单网卡、消费级路由器、动态 ISP WAN IP、WAN+LAN 走 IPv4、LAN 走 NAT、需要从外部未知机器/地点 SSH
- **distribution-agnostic**：目标是不绑定发行版，但**实际在 Debian 上编写与测试**，命令只给 `apt`（Debian 系），其他发行版需自行换包管理器与路径
- **不教 Linux 基础**：默认读者已会用 Linux（新手去 linuxjourney.com）
- **不在范围内**：物理安全、程序/工具的内部原理与「nook and crannies」、生产级加固
- **不要盲目复制粘贴**：上游明确「Do not **blindly** copy-and-paste without understanding what you're pasting」，用户名等需先改
- **建议先读 CIS Benchmarks**：先读本指南、再读 CIS，CIS 的建议**优先于**本指南

## 设计哲学

> "**aims** to make it easy by providing code you can copy-and-paste. You might need to modify the commands before you paste..."

- **可复制粘贴的代码片段**：**在可行处**提供 `echo` / `cat` / `sed` / `awk` / `grep` 片段；不是所有改动都能自动化（INI 类文件只能手改），且**片段不校验改动是否生效**
- **改前必备份**：所有会被改的文件都先备份（`cp --archive <file> <file>-COPY-$(date +"%Y%m%d%H%M%S")`）
- **顺序合理**：SSH 优先于防火墙 — 指南按作者认为合理的顺序组织，建议按序执行（乱序需注意前置依赖）
- **WIP 标记**：AIDE / ClamAV / rkhunter / chrootkit / More Secure Random Entropy Pool 仍标 (WIP)；指南自述「**is** a work in progress」
- **TODO 未完成**：Custom Jails for Fail2ban、MAC/LSM（SELinux、AppArmor）、disk encryption、Rkhunter and chrootkit、shipping/backing up logs、CIS-CAT、debsums

## 关键工具集（作者推荐栈）

| 类别 | 工具 | 章节 |
|---|---|---|
| **防火墙** | UFW（Uncomplicated Firewall） | The Network |
| **入侵检测** | Fail2Ban + CrowdSec | The Network |
| **入侵检测（iptables 层）** | PSAD | The Network |
| **审计** | AIDE + ClamAV + rkhunter + chrootkit + Lynis + OSSEC | The Auditing |
| **日志** | logwatch | The Auditing |
| **SSH 加固** | sshd_config + 2FA + Diffie-Hellman 移除 | The SSH Server |
| **沙箱** | FireJail | The Basics |
| **密码** | `libpam-pwquality`（`pam_pwquality.so`，改 `/etc/pam.d/common-password`） | The Basics |
| **更新** | `unattended-upgrades` + `apt-listchanges` + `apticron`（新配置写 `51myunattended-upgrades`） | The Basics |
| **时间** | Debian 13+ 用 `systemd-timesyncd`；Debian 12 及更早用 `ntp` 包 | The Basics |
| **诱饵密码** | `pamduress`（登录后跑**破坏性脚本**，不是封 IP） | The Basics |
| **内核** | sysctl（独立文件 `linux-kernel-sysctl-hardening.md`，18,632 B / 121 条） | The Danger Zone |
| **容器** | Docker + UFW 安全默认（loopback 绑定 / `DOCKER-USER` 链） | The Network |

## 评估

| 维度 | 评分 | 说明 |
|---|---|---|
| **覆盖度** | ★★★★☆ | 覆盖 SSH/网络/审计全栈，但 SELinux/AppArmor/disk encryption 待补 |
| **可执行性** | ★★★★★ | 每步都有可粘贴的代码片段 |
| **原理深度** | ★★☆☆☆ | "doesn't delve into nook and crannies" — 偏操作手册 |
| **可移植性** | ★★★★★ | distribution-agnostic |
| **持续维护** | ★★★☆☆ | 自述 work in progress；HEAD 2026-09-07（PR #137 修 SSH compression 建议），2026-08 快照之后仍在改 |
| **许可** | CC-BY-SA 4.0 | 可自由使用 + 衍生，但需同许可 + 署名 |

## 相关页面

- [[concepts/linux-server-hardening-checklist]] — 从本指南蒸馏的核心清单
- [[skills/ssh-server-hardening]] — SSH 章节蒸馏为可复用 skill
- [[skills/fail2ban-setup]] — Fail2Ban / CrowdSec 设置
- [[skills/sysctl-kernel-hardening]] — sysctl 子模块蒸馏
- [[references/sysctl-hardening-table]] — sysctl 完整加固表格
- [[concepts/fail2ban-vs-crowdsec]] — 两套入侵检测的对比
- [[concepts/intrusion-detection-stack]] — Linux 入侵检测工具栈全景
- moltenbit-ansible-playbooks — 配套 Ansible Playbooks

## 本轮核实（2026-12-23，对照 HEAD `2b58e49`）

- **SSH `Compression yes`**：HEAD 的 PR #137 修掉了旧建议——OpenSSH 6.7 起只支持 post-auth 压缩、7.4（2016）彻底移除 pre-auth 压缩，旧的 compression-oracle 攻击面在受支持版本上已不存在
- **新增 `Docker And UFW` 一节**：Docker 发布的端口走 DNAT + `FORWARD`/Docker 链，**绕过 UFW 的 INPUT 规则**，`ufw status` 也看不到 Docker 规则；安全默认是「只发布必须暴露的端口 / 私有服务绑 IPv4+IPv6 loopback / 远端访问用反代或 `DOCKER-USER` 链」，并警告 Docker Engine < 28.0.0 时 loopback 绑定仍可能被同二层网络访问
- **NTP 章节已适配 Debian 13（Trixie）**：经典 `ntp` 包已移除，`sudo apt install ntp` 会失败；推荐用预装的 `systemd-timesyncd`（不监听端口、攻击面更小），Debian 12 及更早才用 `ntp` 包
- **CrowdSec 语义**：Security Engine 只是**检测引擎**，默认**不封禁**；要拦截必须另装 Remediation Component（`crowdsec-firewall-bouncer-iptables`，UFW 后端不是 iptables 时用 `-nftables`）
- **Fail2Ban 落点**：`banaction = ufw`（fail2ban 自带 `/etc/fail2ban/action.d/ufw.conf`），SSH jail 单独放 `/etc/fail2ban/jail.d/ssh.local`，`logpath = %(sshd_log)s`、`maxretry = 5`
- **Rkhunter / chrootkit 仍同时是 WIP 章节 + 未勾选 TODO**（上游标题把 chkrootkit 写成 `chrootkit`）

## Open Questions

1. ~~**本指南的最新 commit 时间**~~ — 已答：HEAD `2b58e49`，2026-09-07 16:43:13 -0400（PR #137）
2. **WIP 章节何时完成** — AIDE / ClamAV / rkhunter / chrootkit / 随机熵池仍标 (WIP)，其中 AIDE 的 Why / How It Works / Goals 三节正文就是字面量 `WIP` ^[ambiguous]
3. **作者是否维护 Debian/Ubuntu/CentOS 发行版专章** — 指南自述 distribution-agnostic，但只在 Debian 上测、只给 `apt` 命令 ^[ambiguous]

## Related

- [[synthesis/concepts-linux-server-hardening-checklist × entities-imthenachoman-how-to-secure-a-linux-server]] — synthesis
