---
title: "SSH Server Hardening — sshd_config 关键配置 + 2FA"
category: skills
tags:
  - ssh
  - security
  - hardening
  - sshd
  - skill
summary: "SSH 服务端硬化 skill（对照上游 HEAD 2b58e49）：sshd_config 分「无论什么配置都改」与「按需设置」两张清单（MaxAuthTries 2 / MaxSessions 2 / Compression yes / TCPKeepAlive no / RequiredRSASize 3072）+ 剔除 <3072 位 Diffie-Hellman moduli + libpam-google-authenticator 2FA（KbdInteractiveAuthentication yes、nullok 语义）+ 重复设置检查与 sshd -T 验证。Pre-flight：上游要求留第二个终端。"
sources:
  - "https://github.com/imthenachoman/How-To-Secure-A-Linux-Server#the-ssh-server"
created: "2026-08-13T10:17:00Z"
updated: "2026-12-23T08:19:22Z"
provenance:
  extracted: 0.92
  inferred: 0.06
  ambiguous: 0.02
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
tier: supporting
relationships:
  - target: "[[entities/imthenachoman-how-to-secure-a-linux-server]]"
    type: derived_from
  - target: "[[concepts/linux-server-hardening-checklist]]"
    type: extends
---

# SSH Server Hardening — sshd_config 关键配置 + 2FA

> 从 imthenachoman/How-To-Secure-A-Linux-Server（HEAD `2b58e49`，2026-09-07）蒸馏的 SSH 服务端硬化 skill。**改 SSH 配置前必读** — 锁出自己是真实风险。

## ⚠️ Pre-flight 警告

上游的原文建议是**留第二个终端**：

> "It is highly advised you keep a 2nd terminal open to your server **before you make and apply SSH configuration changes**. This way if you lock yourself out of your 1st terminal session, you still have one session connected so you can fix it."
> — Important Note Before You Make SSH Changes

上游**没有**「先准备 console 物理访问」这句；console fallback 是本 vault 的补充建议 ^[inferred]：

1. **第二个 SSH session 不关**（上游原文）— 当前 session 用于测试新配置
2. **Console 物理访问**（KVM / IPMI / VM console / 物理显示器键盘）^[inferred]
3. **回滚计划** — 上游每步都先备份：`sudo cp --archive /etc/ssh/sshd_config /etc/ssh/sshd_config-COPY-$(date +"%Y%m%d%H%M%S")`
4. **`sshd -t`** 验证配置语法（上游在重启之前必跑）

## Step 1: 公私钥登录

上游要求在**客户端**（不是服务器）生成 Ed25519 密钥：

```bash
# 客户端生成密钥（已有可跳过）
ssh-keygen -t ed25519

# 推送公钥到服务器（追加到服务器上该用户的 ~/.ssh/authorized_keys）
ssh-copy-id user@server

# 验证可密钥登录后再禁用密码（PasswordAuthentication no）
```

- 选 Ed25519 的理由（上游引 linux-audit）："It is using an elliptic curve signature scheme, which offers better security than ECDSA and DSA. At the same time, it also has good performance."
- 公钥必须落在**你要登录的那个用户的 home** 下的 `~/.ssh/authorized_keys`；也可以用 U 盘物理拷贝
- 密钥可设 passphrase，但设了就不能用于自动化脚本；`ssh-agent` + `ssh-add` 可把解密后的私钥在内存里保留一段时间
- `PasswordAuthentication no` 之后，没有私钥就登不进来

## Step 2: 创建 sshusers 组 + AllowGroups

```bash
# 创建组（上游组名就是 sshusers）
sudo groupadd sshusers

# 把允许 SSH 的账号加入此组（每个都要加）
sudo usermod -a -G sshusers user1
sudo usermod -a -G sshusers user2
```

## Step 3: `/etc/ssh/sshd_config`

### 3.1 备份并去掉注释

```bash
sudo cp --archive /etc/ssh/sshd_config /etc/ssh/sshd_config-COPY-$(date +"%Y%m%d%H%M%S")
sudo sed -i -r -e '/^#|^$/ d' /etc/ssh/sshd_config
```

### 3.2 「无论什么配置都要改」的部分（上游原样）

```sshd_config
# Mozilla OpenSSH 6.7+ modern 基线（上游注明是 2019-01-01 快照）
HostKey /etc/ssh/ssh_host_ed25519_key
HostKey /etc/ssh/ssh_host_rsa_key
HostKey /etc/ssh/ssh_host_ecdsa_key

# KexAlgorithms / Ciphers / MACs 三行按 Mozilla modern 基线填（原文见源，勿自造）
LogLevel VERBOSE

# UsePrivilegeSeparation sandbox  # OpenSSH 7.5 起已废弃，上游保留为注释

PermitUserEnvironment no
Subsystem sftp  internal-sftp -f AUTHPRIV -l INFO

X11Forwarding no
AllowTcpForwarding no
AllowStreamLocalForwarding no
GatewayPorts no
PermitTunnel no
PermitEmptyPasswords no
IgnoreRhosts yes
UseDNS yes

# OpenSSH 6.7 起只支持 post-auth 压缩、7.4（2016）彻底移除 pre-auth 压缩，
# 旧的 compression-oracle 攻击面在受支持版本上已不存在（HEAD 的 PR #137 修的就是这条）
Compression yes

# TCP keepalive 跑在加密通道外、可被伪造 → 用 ClientAlive 代替
TCPKeepAlive no

AllowAgentForwarding no
PermitRootLogin no
HostbasedAuthentication no

# OpenSSH 9.1+ 才取消注释：强制 RSA 密钥 ≥ 3072 位（只影响 RSA，不影响 ED25519/ECDSA）
# RequiredRSASize 3072
```

### 3.3 「按你的需求设置」的部分（上游表格，示例值照抄）

| Setting | 上游示例值 | 说明 |
|---|---|---|
| `AllowGroups` | `AllowGroups sshusers` | 允许 SSH 的本地 UNIX 组 |
| `ClientAliveCountMax` | `ClientAliveCountMax 3` | 无响应时最多发几次 client alive |
| `ClientAliveInterval` | `ClientAliveInterval 15` | 多少秒后要求响应 |
| `ListenAddress` | `ListenAddress 0.0.0.0` / `ListenAddress 192.168.1.100` | sshd 监听地址（上游指向 Issue #1） |
| `LoginGraceTime` | `LoginGraceTime 30` | 登录超时秒数 |
| `MaxAuthTries` | `MaxAuthTries 2` | 单次连接最多尝试次数（**不是 3**） |
| `MaxSessions` | `MaxSessions 2` | 单连接最多会话数（**不是 5**） |
| `MaxStartups` | `MaxStartups 10:30:60` | 未认证连接上限 |
| `PasswordAuthentication` | `PasswordAuthentication no` | 是否允许密码登录 |
| `Port` | `Port 22` | 监听端口 |

上游**没有** `Protocol 2`、`Banner /etc/issue.net`、`PubkeyAuthentication yes`、`ChallengeResponseAuthentication no`；「改 2222 端口减少 80% 自动化扫描」也无源（上游示例就是 22）。

### 3.4 查重复设置 → 校验 → 重启 → 验证

```bash
# 重复且互相矛盾的设置必须 0 条（SSH 只认第一条）
awk 'NF && $1!~/^(#|HostKey)/{print $1}' /etc/ssh/sshd_config | sort | uniq -c | grep -v ' 1 '

# 语法校验
sudo sshd -t

# 重启（上游用 service，不是 systemctl reload）
sudo service ssh restart

# 验证实际生效的配置
sudo sshd -T
```

**测试**：开新 session 登录，确认能进再关旧 session。

## Step 4: 删除弱 Diffie-Hellman 密钥

上游按 Mozilla 基线要求 **所有 moduli ≥ 3072 位**（不是 2048）：

```bash
# 备份
sudo cp --archive /etc/ssh/moduli /etc/ssh/moduli-COPY-$(date +"%Y%m%d%H%M%S")

# 只保留 ≥ 3071 位的 moduli
sudo awk '$5 >= 3071' /etc/ssh/moduli | sudo tee /etc/ssh/moduli.tmp
sudo mv /etc/ssh/moduli.tmp /etc/ssh/moduli
```

上游**不**用 `ssh-keygen -G/-T` 重新生成 moduli，只做过滤。

## Step 5: 2FA/MFA for SSH

```bash
# 安装（Debian 系）
sudo apt install libpam-google-authenticator

# 用「要开 2FA 的那个账号」执行，**不要用 root**
google-authenticator
```

`google-authenticator` 会问一串问题（上游建议全部选默认 `y`），并给出 **5 个 emergency scratch codes** — 必须存好。它还会提示：

- 默认 token 有效期 30 秒，时间偏差窗口默认 ±1 分钟（window 3），可放宽到约 ±4 分钟（window 17）
- 登录尝试限速默认 **30 秒内最多 3 次**

```bash
# 备份 PAM 配置
sudo cp --archive /etc/pam.d/sshd /etc/pam.d/sshd-COPY-$(date +"%Y%m%d%H%M%S")

# 在 /etc/pam.d/sshd 追加（nullok = 还没有 ~/.google_authenticator 的用户可免码登录）
echo -e "\nauth       required     pam_google_authenticator.so nullok" | sudo tee -a /etc/pam.d/sshd

# sshd_config 里把旧的 kbdinteractive / challengeresponse 行注释掉，再加新的
sudo sed -i -r -e "s/^(kbdinteractiveauthentication|challengeresponseauthentication)( .*)$/# \1\2/I" /etc/ssh/sshd_config
echo -e "\nKbdInteractiveAuthentication yes" | sudo tee -a /etc/ssh/sshd_config

sudo sshd -t
sudo service ssh restart
```

**语义要点（上游 Notes）**：

- 默认配置下，**只有密码登录需要 2FA 码**，用 SSH 公钥登录**不需要**；要让公钥也必须输 TOTP，得自己配 `AuthenticationMethods`（要求 `publickey` 之后还要 `keyboard-interactive`）
- `nullok` 让还没 enroll 的用户能免码登录；要求全员强制 MFA 时，enroll 完要**去掉 `nullok`**
- 2FA 的两把钥匙是「密码 + 每 30 秒变一次的 6 位 token」，缺一不可
- 依赖手机上的 authenticator app — 丢了手机就靠 scratch codes 与 console fallback

## Step 6: host-based 认证关掉（可选）

上游在「无论什么配置」块里已经给了：

```sshd_config
HostbasedAuthentication no
```

`EnableSSHKeysign no`（失能 `ssh-keysign`）上游**没有**写，属本 vault 补充 ^[inferred]。

## 加固后验证清单

```bash
# 上游给的验证方式：打印 sshd 实际生效配置
sudo sshd -T
```

以下为通用做法，上游未列 ^[inferred]：

```bash
# 密码登录应失败
ssh -o PreferredAuthentications=password user@server

# 弱算法检查
nmap --script ssh2-enum-algos -p 22 server
```

## 反向论证

| 误区 | 实际 |
|---|---|
| 「非标准端口就安全」 | 仅减少自动化扫描，**不是安全措施** |
| 「公钥 + 密码双重认证最安全」 | 2FA 更强；密码可暴力 |
| 「禁用密码后一切安全」 | **没有 2FA = 一旦私钥泄露 = 直接 root** |
| 「改了 sshd_config 就生效」 | 必须 `sshd -t` + 重启，旧 session 不受影响 |
| 「防火墙挡 SSH 就行」 | 防火墙挡外网，挡不住已侵入的内网横向移动 |

## 相关页面

- [[concepts/linux-server-hardening-checklist]] — Layer 1 在整体清单中的位置
- [[skills/fail2ban-setup]] — Layer 3 入侵检测（封禁 SSH brute-force）
- [[concepts/chezmoi-templating]] — `~/.ssh/config` 跨机器同步
- [[skills/chezmoi-bitwarden-secrets]] — SSH 私钥加密存储
- [[entities/imthenachoman-how-to-secure-a-linux-server]] — 源仓库
