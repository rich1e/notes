---
title: "Fail2Ban / CrowdSec Setup — 应用层入侵检测"
category: skills
tags:
  - fail2ban
  - crowdsec
  - ssh-hardening
  - ids
  - skill
summary: "Fail2Ban / CrowdSec 应用层 IDS skill（对照上游 HEAD 2b58e49）：Fail2Ban 用 jail.local + jail.d/ssh.local（banaction = ufw、logpath = %(sshd_log)s、maxretry = 5）+ fail2ban-client 启停与解封；CrowdSec 装完 Security Engine **必须另装 Remediation Component** 才真封，cscli metrics 验证、cscli decisions delete 解封。"
sources:
  - "https://github.com/imthenachoman/How-To-Secure-A-Linux-Server#application-intrusion-detection-and-prevention-with-fail2ban"
  - "https://github.com/imthenachoman/How-To-Secure-A-Linux-Server#application-intrusion-detection-and-prevention-with-crowdsec"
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
relationships:
  - target: "[[entities/imthenachoman-how-to-secure-a-linux-server]]"
    type: derived_from
  - target: "[[concepts/linux-server-hardening-checklist]]"
    type: extends
  - target: "[[concepts/fail2ban-vs-crowdsec]]"
    type: related_to
---

# Fail2Ban / CrowdSec Setup — 应用层入侵检测

> 从 imthenachoman/How-To-Secure-A-Linux-Server（HEAD `2b58e49`，2026-09-07）蒸馏的应用层 IDS skill。上游这两节在 **The Network** 下：`Application Intrusion Detection And Prevention With Fail2Ban` 与 `Application Intrusion Detection And Prevention With CrowdSec`（不是 UFW 那一节）。

## Fail2Ban

### 为什么需要（上游 Why）

UFW 决定「哪些门封上、哪些门放行」，PSAD 盯网络层的扫描尝试；但防火墙放行进来的应用（SSH、Apache）仍然会被暴力破解 —— Fail2Ban 盯**应用日志**，发现短时间内多次失败就自动封 IP。

### 安装

```bash
sudo apt install fail2ban
```

### `/etc/fail2ban/jail.local`（上游模板）

上游明确**不要改** `/etc/fail2ban/fail2ban.conf` / `jail.conf`（以后升级会覆盖），改用 `jail.local`：

```ini
[DEFAULT]
# 要忽略的 IP 段（上游留 [LAN SEGMENT] 让你填自己的网段）
ignoreip = 127.0.0.1/8 [LAN SEGMENT]

# 告警发到哪
destemail = admin@yourdomain.com

# 发件人
sender = fail2ban@yourdomain.com

# 上游用 exim4 发信，所以 mta = mail（不是 sendmail）
mta = mail

# 邮件告警 action（mw = mail + whois，l = log）
action = %(action_mwl)s
```

> 上游原文用 `[your e-mail]` 占位；本页保留了 vault 里已填好的告警地址，`[LAN SEGMENT]` 需按自己的网段替换。服务器必须**能发邮件**，否则收不到封禁告警。

### SSH jail 单独放 `/etc/fail2ban/jail.d/ssh.local`

```ini
[sshd]
enabled = true
banaction = ufw
port = ssh
filter = sshd
logpath = %(sshd_log)s
maxretry = 5
```

- `banaction = ufw`：fail2ban **自带** `/etc/fail2ban/action.d/ufw.conf`，不需要自己写 action 文件
- `logpath = %(sshd_log)s`：用 fail2ban 自己的变量，不要硬写 `/var/log/auth.log`
- `maxretry = 5`：上游示例值（不是 3）

### 启用 + 状态

```bash
sudo fail2ban-client start
sudo fail2ban-client reload
sudo fail2ban-client add sshd   # 有些系统默认已加，这步会失败，可忽略

sudo fail2ban-client status
sudo fail2ban-client status sshd
```

### 解封

```bash
fail2ban-client set [jail] unbanip [IP]
# 例：
fail2ban-client set sshd unbanip 192.168.1.100
```

### 自定义 jail：上游还没写

上游 `Custom Jails` 一节原文："I have not needed to create a custom jail yet. Once I do, and I figure out how, I will update this guide." —— TODO 列表里 `Custom Jails for Fail2ban` 仍未勾选。所以下面这段是本 vault 补充 ^[inferred]：

```ini
# /etc/fail2ban/filter.d/<name>.conf
[Definition]
failregex = ^.* authentication failed for .* from <HOST>.*$
ignoreregex =
```

`<HOST>` 是 Fail2Ban 保留字，自动匹配 IP。nginx 之类的新服务要各自加 filter + jail 条目（例如 `nginx-http-auth` / `nginx-botsearch`），上游没有给模板。

## CrowdSec

### 与 Fail2Ban 的差别（上游 How It Works）

同样盯应用日志，但 CrowdSec **和社区耦合**：检测到恶意 IP 后加进本地 decision list，并把情报共享回 CrowdSec 用于更新 **Community Blocklist**；某个 IP 的恶意活动到阈值后会自动传播给所有 CrowdSec 用户做前置拦截。

### 安装 Security Engine（IDS）

```bash
curl -s https://install.crowdsec.net | sudo sh
sudo apt install crowdsec
```

安装 Security Engine 时会**自动发现已装应用并装好对应 parser / scenario**（大多数 Linux 服务器开箱就有 ssh，所以 sshd 会自动配好）—— 不需要手动 `cscli parsers install` / `cscli scenarios install`。

### 装 Remediation Component（IPS）才会真的封

CrowdSec 本身**只是检测引擎**；现代架构里前面常有上游防火墙/WAF，所以它**默认不封 IP**，要封得另装 Remediation Component：

```bash
sudo apt install crowdsec-firewall-bouncer-iptables
```

UFW 后端不是 iptables 时改用 `crowdsec-firewall-bouncer-nftables`（二进制相同，只是配置文件不同）。同机部署时安装过程会自动配好与 Security Engine 的对接（Security Engine 跑在容器里时除外）。

### 验证

```bash
sudo cscli metrics
```

`cscli metrics` 输出六块（上游逐块解释）：

- **Acquisition Metrics** — 引擎在读/解析哪些日志；`Lines unparsed` 有数说明日志解析不了（配置或格式问题）
- **Local API Decisions** — 引擎已有的 decision；`Count` 有数说明检测到恶意活动并已封；`Origin` 是来源（示例里是 CAPI）
- **Local API Metrics** — Local API 被调用次数（引擎与 Remediation Component 通信用）
- **Local API Bouncers Metrics** — Remediation Component 打 Local API 的次数
- **Local API Machines Metrics** — Security Engine 打 Local API 的次数（多引擎集中部署会看到多个 ID）
- **Parser / Scenario Metrics** — 正在用的 parser 与 scenario；`Unparsed` 有数说明解析失败

### 解封

```bash
cscli decisions delete --ip [IP]
# 例：
cscli decisions delete --ip 192.168.1.100
```

## Fail2Ban vs CrowdSec 选型（vault 归纳 ^[inferred]）

上游**没有**对比表，只说两者「similar」、CrowdSec 多了社区情报共享。下表是本 vault 归纳：

| 维度 | Fail2Ban | CrowdSec |
|---|---|---|
| 成熟度 | 20+ 年 | 5+ 年 |
| 学习曲线 | 简单（配置文件 + 正则）| 中（engine + bouncer + hub）|
| 社区共享 | ❌ 无 | ✅ Community Blocklist |
| Dashboard | ❌ 无 | ✅ 可选 console |
| 多机器同步 | 需自建 | ✅ 内置 |
| 资源占用 | 极低 | 中（Go runtime + hub sync）|
| 容器友好 | 一般 | ✅ 一等公民 |
| WAF / API 保护 | 需手动配 | ✅ 内置 HTTP scenarios |

→ 详细对比见 [[concepts/fail2ban-vs-crowdsec]]

## 与防火墙联动

- **Fail2Ban + UFW**：jail 里写 `banaction = ufw` 即可，fail2ban 自带 `/etc/fail2ban/action.d/ufw.conf`；**不需要**自己写 `action.d/ufw.conf`，也不需要 `[sshd] action = ufw`
- **CrowdSec + UFW/NFTables**：必须显式装 bouncer（`crowdsec-firewall-bouncer-iptables` 或 `-nftables`），CrowdSec **不会**自动注册 bouncer

## 告警与告警去噪（vault 补充 ^[inferred]）

上游只给 `action = %(action_mwl)s`（邮件 + whois + log），没有去噪章节，也没有持久化 ban。以下为通用实践：

- **不要每个 jail 都开 mail 告警** — 只对关键 jail 告警
- **bantime 渐进** — 首次 ban 5min，二次 1h，三次 24h（fail2ban `recidive` jail）
- **whitelist 内部 IP** — 防止自己锁自己（上游 `ignoreip` 也是这个作用）
- **持久化 ban**（重启后保留）— `dbfile = /var/lib/fail2ban/fail2ban.sqlite3` + `dbpurgeage = 86400`
- **更严的匹配** — `mode = aggressive`（一次失败即 ban）vs `normal`（按 `maxretry`）

```ini
[recidive]
enabled = true
filter = recidive
logpath = /var/log/fail2ban.log
bantime = 604800  ; 7 days
findtime = 86400  ; 1 day
maxretry = 5
```

## 反向论证

| 误区 | 实际 |
|---|---|
| 「Fail2Ban 装上就安全」 | 默认配置不 ban，需要 jail.local / jail.d 启用 sshd 等关键 jail |
| 「CrowdSec 替代防火墙」 | **不是替代** — 是防火墙的补充层（封禁已知恶意 IP），且要另装 bouncer 才真封 |
| 「ban IP 后攻击者不会再来」 | bot net 有数百万 IP，单 IP ban 无意义 |
| 「Fail2Ban 防 DDoS」 | 抗不住大流量 DDoS，需要 CDN + WAF + 流量清洗 |
| 「CrowdSec 中央控制台是免费的」 | community edition 免费；enterprise 收费 |

## 相关页面

- [[concepts/linux-server-hardening-checklist]] — Layer 3 在整体清单
- [[skills/ssh-server-hardening]] — SSH hardening（Fail2Ban 的主要对象）
- [[concepts/fail2ban-vs-crowdsec]] — 详细对比
- [[concepts/intrusion-detection-stack]] — Linux IDS 工具全景
- [[entities/imthenachoman-how-to-secure-a-linux-server]] — 源仓库
