---
title: Linux Server Hardening Checklist
category: concepts
tags:
  - linux
  - security
  - hardening
  - checklist
  - concept
summary: "从 imthenachoman/How-To-Secure-A-Linux-Server 蒸馏的 Linux server 加固全栈清单：威胁建模 → SSH → 基础（sudo/su/sandbox/时间/密码/自动更新）→ 网络（UFW/PSAD/Fail2Ban/CrowdSec + Docker 绕过）→ 审计（完整性/rootkit/反病毒）→ 内核（sysctl 121 条）→ 日志/告警。"
sources:
  - "https://github.com/imthenachoman/How-To-Secure-A-Linux-Server"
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
---

# Linux Server Hardening Checklist

> 从 imthenachoman/How-To-Secure-A-Linux-Server 蒸馏的全栈 Linux server 加固清单。**不是完整指南** — 蒸馏核心节点，详细步骤见各 skill 页。

## 7 层加固栈

### Layer 0 — Threat Modeling（前置）

不先建模 = 在黑暗中加固。问自己：

| 问题 | 选项 |
|---|---|
| 为什么加固？ | 防止数据泄露 / DDoS 节点 / 勒索软件 / 监管合规 |
| 物理访问是攻击向量吗？ | 是 → disk encryption + BIOS 密码 + GRUB 密码 |
| 端口暴露？ | 是 → 仅暴露 22 + reverse proxy |
| 文件共享？ | 是 → Samba / NFS 上 SMB signing + 强认证 |
| **锁回自己怎么办？** | **永远先准备恢复路径**：Live USB + 物理访问 + 救援模式 |

> "If you don't know the answer to that question, I advise you research it first."
> — Why Secure Your Server, imthenachoman

### Layer 1 — SSH 加固（公网入口）

SSH 是**最常见的攻击面** — bot 一秒钟扫描一次 22 端口。加固顺序：

1. **SSH 公私钥** — 在**客户端** `ssh-keygen -t ed25519`，公钥追加到服务器 `~/.ssh/authorized_keys`（`ssh-copy-id user@server`），再 `PasswordAuthentication no`
2. **创建 `sshusers` 组 + `AllowGroups`** — `sudo groupadd sshusers` / `sudo usermod -a -G sshusers user1`，只允许该组登录
3. **`/etc/ssh/sshd_config` 关键配置** — 见 [[skills/ssh-server-hardening]]（分「无论什么配置都要改」与「按需设置」两张清单）
4. **删除弱 Diffie-Hellman 密钥** — 上游门槛是 **3072 位**（Mozilla 基线），不是 2048：`sudo awk '$5 >= 3071' /etc/ssh/moduli | sudo tee /etc/ssh/moduli.tmp && sudo mv /etc/ssh/moduli.tmp /etc/ssh/moduli`（上游**不**重新生成 moduli）
5. **2FA/MFA for SSH** — `libpam-google-authenticator` PAM 模块；上游默认配置下**只有密码登录需要 TOTP**，公钥登录不需要，要强制得自己配 `AuthenticationMethods`

### Layer 2 — 基础用户/进程加固

- **限制 sudo** — 仅 wheel 组 / NOPASSWD 仅限服务账号
- **限制 su** — 仅 wheel 组可 `su`
- **FireJail 沙箱** — `sudo apt install firejail firejail-profiles`，用 symlink 包一层浏览器，`firejail --list` 看运行中沙箱
- **NTP 客户端** — **Debian 13（Trixie）起经典 `ntp` 包已移除**，改用预装的 `systemd-timesyncd`（`sudo timedatectl set-ntp true`，配 `/etc/systemd/timesyncd.conf` 的 `NTP=` / `FallbackNTP=`）；Debian 12 及更早才装 `ntp` 并把 `server` 换成 `pool pool.ntp.org iburst`
- **`/proc` 加固** — `/etc/fstab` 里给 `/proc` 加 `hidepid=2`（用户只看得到自己的进程），可 `sudo mount -o remount,hidepid=2 /proc` 免重启生效；上游**没有**提 kcore
- **强密码策略** — `sudo apt install libpam-pwquality`，改 `/etc/pam.d/common-password` 的 `pam_pwquality.so` 行（`retry=3 minlen=10 difok=3 ucredit=-1 lcredit=-1 dcredit=-1 ocredit=-1 maxrepeat=3 gecoscheck=1`）；**不是** `libpam-cracklib`
- **自动安全更新** — `sudo apt install unattended-upgrades apt-listchanges apticron`，配置写到**新文件** `/etc/apt/apt.conf.d/51myunattended-upgrades`（`20auto-upgrades` / `50unattended-upgrades` 会被升级覆盖），先跑 dry-run
- **诱饵密码** — `pamduress`：用 panic/secondary 密码登录后**执行破坏性脚本**（删文件/配置/引导并把 RAM+CPU 打满逼重启），**不是封 IP**；上游这节是用户贡献脚本，标题里还漏出一行 `## ***** EDIT THIS SCRIPT TO YOUR PROPOSES *****#`

### Layer 3 — 网络防火墙 + 入侵检测

| 工具 | 角色 | 适用 |
|---|---|---|
| **UFW** | 用户态防火墙（iptables 前端）| 入门 — Debian/Ubuntu 友好 |
| **iptables** | 内核 netfilter 前端 | 高级 — 规则最细 |
| **PSAD** | 扫 iptables/ip6tables 日志 → 可选自动封禁 | 要先让 UFW 记录全部流量（改 `/etc/ufw/before.rules` + `before6.rules`） |
| **Fail2Ban** | 应用日志匹配 → ban（上游用 `banaction = ufw`） | 应用层 brute-force；与 PSAD **层级不同、可同时用** |
| **CrowdSec** | 社区共享情报 + 本地 decision | **只是检测引擎**，封禁要另装 Remediation Component（bouncer） |

**Docker 会绕过 UFW**（上游 `Docker And UFW` 一节）：发布端口走 DNAT + `FORWARD`/Docker 链，不经过 UFW 管的 `INPUT`，`ufw status` 也**看不到** Docker 规则，`sudo ufw deny 8080/tcp` 不保证端口不可达。安全默认：只发布必须暴露的端口；仅本机访问的服务同时绑 IPv4+IPv6 loopback（`--publish 127.0.0.1:8080:80 --publish '[::1]:8080:80'`）；必须远端访问时用主机反代，或在 **`DOCKER-USER`** 链加显式策略（不是塞到 Docker 托管链或 `FORWARD` 末尾）。Docker Engine < 28.0.0 时 loopback 绑定仍可能被同二层网络访问，应升级而非依赖绑定。

→ 详细对比见 [[concepts/fail2ban-vs-crowdsec]]

### Layer 4 — 审计 / 入侵检测

| 工具 | 角色 | 状态 |
|---|---|---|
| **AIDE** | 文件/目录完整性监控 | WIP |
| **ClamAV** | 反病毒扫描 | WIP |
| **rkhunter** | rootkit 检测 | WIP |
| **chkrootkit** | rootkit 检测（另一实现）| WIP（上游标题误写为 `chrootkit`，包名与命令是 `chkrootkit`） |
| **Lynis** | 全系统安全审计 | 成熟 |
| **OSSEC** | 主机入侵检测（HIDS）| 成熟 |
| **logwatch** | 日志摘要 + 邮件告警 | 成熟 |
| **ss** | 监听端口查看 | 工具 |

→ 完整栈分析见 [[concepts/intrusion-detection-stack]]

### Layer 5 — 内核加固（sysctl）

上游独立文件 `linux-kernel-sysctl-hardening.md`（18,632 B / 152 行 / **121 条 `key=value`**）见 [[references/sysctl-hardening-table]]。核心维度：

- 网络栈加固：`net.ipv4.*` / `net.ipv6.*` / `net.core.*` / `net.unix.*`
- ASLR / 内核指针限制：`kernel.randomize_va_space = 2` / `kernel.kptr_restrict = 2` / `kernel.maps_protect = 1`
- 文件系统保护：`fs.protected_hardlinks` / `fs.protected_symlinks` / `fs.suid_dumpable` / `fs.file-max`
- 内存与调度：`vm.*`（`dirty_ratio` / `min_free_kbytes` / `mmap_min_addr` / `overcommit_*` / `swappiness`）
- 上游**没有** `kernel.yama.ptrace_scope` / `kernel.unprivileged_bpf_disabled` / `fs.protected_fifos` / `fs.protected_regular`，别按本清单去源里找

→ 详细 skill 见 [[skills/sysctl-kernel-hardening]]

### Layer 6 — 日志与告警

- **logwatch** — 每日日志摘要邮件：改 `/etc/cron.daily/00logwatch` 的执行行为 `/usr/sbin/logwatch --output mail --format html --mailto root --range yesterday --service all`（先备份并 `chmod -x` 备份件），手动验证 `sudo /etc/cron.daily/00logwatch`
- **`/var/log/auth.log`** — 上游只在 fail2ban `status sshd` 输出与 CrowdSec acquisition metrics 里出现（SSH 登录尝试）
- **iptables 日志分流** — 先给防火墙日志加 prefix，再用 rsyslog 新建 `/etc/rsyslog.d/10-iptables.conf` 把带 prefix 的行写进独立文件（量大时文件名前加 `-` 免每次写盘同步），改完 `sudo service rsyslog restart`
- **`/var/log/ufw.log`、`/var/log/fail2ban.log`** — 上游**未提及**，属通用实践，别当源结论
- 关键是：**日志不会自己产生价值** — 必须配邮件告警才有用；上游要求服务器**能发邮件**（不自己搭 MTA 就走 Gmail + Exim4 隐式 TLS 一节）

### Layer 7 — 应用层（nginx 附录）

同仓库的 `nginx.md`（1,411 B，**不是子模块**）只讲 nginx 安全响应头：`server_tokens off`、CSP（`default-src 'self'`）、`X-Frame-Options SAMEORIGIN`、`X-Xss-Protection` 等 — 应用层加固是单独议题。

## 加固顺序原则

> "**is** organized in an order that makes logical sense to me -- i.e. securing SSH before installing a firewall."
> — About This Guide

- **SSH 先于防火墙** — 否则可能被锁出
- **防火墙先于审计** — 不必要的端口不应出现在审计结果里
- **基础（Layer 2）先于网络（Layer 3）** — 用户/进程加固是底层
- **内核（Layer 5）可在 Layer 1 之前或之后** — 视风险偏好

## 与 vault 已有页面的呼应

- [[concepts/chezmoi-templating]] — chezmoi 用于管理 `~/.ssh/config`、`/etc/ssh/sshd_config` 的分发与版本化 — **直接对接 Layer 1**
- [[skills/chezmoi-bitwarden-secrets]] — SSH 私钥加密存储在 Bitwarden + chezmoi 注入 — **直接对接 Layer 1.1**
- [[concepts/dotfile-manager]] — 整个加固栈的「基础设施」 — dotfile-as-code 让加固可跨机器复现

## 反向论证（^[inferred]）

| 误区 | 实际 |
|---|---|
| 「家用 Linux 不需要加固」 | 一旦暴露公网 = 与企业服务器同等攻击面（bot 不知道你是谁）|
| 「装个防火墙就够了」 | 防火墙只是 Layer 3；Layer 0-2 + 5 才是基础 |
| 「自动更新就够了」 | 自动更新只补已知 CVE；0day 需要 Layer 4 审计 |
| 「SSH 密码够长就安全」 | 16 字符密码 vs 私钥，**私钥** 才是工业级 |
| 「审计是事后动作」 | AIDE 主动监控 → 入侵后 5 分钟内知道；不审计 = 入侵可能潜伏数月 |

## Open Questions

1. **Custom Jails for Fail2ban** — 上游 TODO 未勾选，正文只写「我还没需要自定义 jail，会了再补」 ^[ambiguous]
2. **MAC / LSM（SELinux、AppArmor）** — TODO 列表中 ^[ambiguous]
3. **disk encryption** — TODO 列表中 ^[ambiguous]
4. **Rkhunter and chrootkit** — 章节已存在但仍是 WIP，TODO 也仍未勾选 ^[ambiguous]
5. **shipping/backing up logs** — TODO 列表中 ^[ambiguous]
6. **CIS-CAT 自动化合规检查** — TODO 列表中 ^[ambiguous]
7. **debsums（Debian 包校验）** — TODO 列表中 ^[ambiguous]
8. **Ansible Playbooks 同步状态** — 配套 moltenbit 仓库是否保持与本文档同步；上游提醒跑 playbook **前要临时开 `PermitRootLogin yes`** ^[ambiguous]

## 相关页面

- [[entities/imthenachoman-how-to-secure-a-linux-server]] — 源仓库
- [[skills/ssh-server-hardening]] — Layer 1 操作 skill
- [[skills/fail2ban-setup]] — Layer 3 操作 skill
- [[skills/sysctl-kernel-hardening]] — Layer 5 操作 skill
- [[references/sysctl-hardening-table]] — sysctl 完整表格
- [[concepts/fail2ban-vs-crowdsec]] — Fail2Ban vs CrowdSec
- [[concepts/intrusion-detection-stack]] — Linux IDS 工具全景
- [[concepts/dotfile-manager]] — 加固基础设施
- [[concepts/chezmoi-templating]] — SSH 配置分发

## Related

- [[synthesis/concepts-linux-server-hardening-checklist × entities-imthenachoman-how-to-secure-a-linux-server]] — synthesis
