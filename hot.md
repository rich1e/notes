---
title: Hot Cache
updated: 2026-12-23T08:26:09Z
pages: 694
generated_by: obsidian-wiki memory hot
---

# Hot Cache

*Generated snapshot of recent vault activity. Rebuilt by `obsidian-wiki memory hot` — edits to the generated sections are overwritten, so put durable prose in `## Key Takeaways`, which survives every rebuild.*

## Recent Activity

- [2026-12-23] REFRESH batch=15 pages=3 cluster=openlore ...
- [2026-12-23] REFRESH batch=16 pages=3 cluster=deepseek-harness ...
- [2026-12-23] REFRESH batch=17 pages=6 cluster=how-to-secure-a-linux-server ...

## Active Threads

- **t5** Agent Teams 的缺失 session 层是否在路线图内?若 /resume 永不恢复 teammates,跨会话边界的 team 工作流必须外部维护状态,对 AOS 文件层构成额外负担(来自 synthesi... — synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature.md (touched 2026-10-20)
- **t6** 验证 dayfold 尺寸链是否可泛化:用不含 NSTextAttachment / UITextView 的普通 UILabel,文本含超宽不可断词,观察是裁剪还是撑大父视图。若撑大则「只会增长不会裁剪」为 UIKi... — synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework.md (touched 2026-10-20)
- **t7** 验证 treehouse return 对 dirty 工作树的行为:在 slot 里做未提交修改后执行 return,观察是拒绝、警告还是静默 reset。拒绝/警告 → 合成页应改写为「契约未覆盖已有实现」;静默... — synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default.md (touched 2026-10-20)
- **t8** 验证 FIVR offset 稳定性悬崖的真实位置:同一颗 CPU 上 offset 从 0 扫到 -150mV(步进 5mV),记录 WHEA 事件并做 idle/wake 循环,看悬崖是落在 0.7-0.9V 预测... — synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting.md (touched 2026-10-20)
- **t9** skills/tmux-gpakos-config.md 第 6 节自相矛盾:第 135 行示例写了 set -g @plugin 'tmux-plugins/tpm',第 140 行警告说不要写(主 conf 已自带... — skills/tmux-gpakos-config.md (touched 2026-10-21)
- **t10** 实测 tmux-notify 的假阴性/假阳性:(1) starship 或 oh-my-zsh 的 pane 里跑 sleep 300 后按 prefix + m,看 5 分钟后是否通知(自定义提示符 → 应不通知)... — concepts/appearance-based-process-completion-detection.md (touched 2026-10-21)
- **t11** tmux-whistle: 在 tmux 里 prefix+r 激活插件并跑 doctor；macOS 需先给 Script Editor 通知授权 — tmux-whistle (touched 2026-10-21)

## Key Takeaways

批 17 刷新 How-To-Secure-A-Linux-Server 簇 6 页（checklist 9 / entities 8 / intrusion-detection-stack 6 / fail2ban-setup 6 / ssh-server-hardening 6 / sysctl-hardening-table 5，入链和 40），对照上游 HEAD 2b58e49（2026-09-07，PR #137 fix-ssh-compression-recommendation；根目录仅 4 文件、无子模块）。硬错误：① sysctl **122 → 121 条**（表头不算），115 条有文档链接、6 条无；旧页 9 条 key 上游没有（fs.protected_fifos/regular、kernel.dmesg_restrict、yama.ptrace_scope、unprivileged_bpf_disabled、kexec_load_disabled、perf_event_paranoid、net.ipv6.conf.all/default.disable_ipv6）；补 net.unix 1 + vm 7 + conf.lo 4 + eth0 6（备注改接口名）；应用方式改回上游 sysctl -w → /etc/sysctl.conf → sysctl -p。② ssh：DH 门槛 2048→**3072**（awk '$5 >= 3071'，不重新生成）；MaxAuthTries 3→2、MaxSessions 5→2、Port 2222→22；删上游没有的 Protocol 2 / Banner / PubkeyAuthentication / ChallengeResponseAuthentication；补 HostKey×3、Mozilla Kex/Ciphers/MACs、LogLevel VERBOSE、Subsystem sftp、AllowStreamLocalForwarding/GatewayPorts/PermitTunnel no、IgnoreRhosts/UseDNS yes、TCPKeepAlive no、AllowAgentForwarding no、RequiredRSASize 3072、重复设置 awk、sshd -T、service ssh restart；**Compression yes**（6.7 起仅 post-auth、7.4 移除 pre-auth）；2FA 用 KbdInteractiveAuthentication yes + PAM nullok + 非 root 跑 google-authenticator + 默认仅密码登录要 TOTP；组名 sshusers；pre-flight 引文自造（上游只说留第二个终端）。③ fail2ban：sources 改到 Fail2Ban/CrowdSec 两节；mta sendmail→mail；SSH jail 移到 jail.d/ssh.local + banaction=ufw + logpath=%(sshd_log)s + maxretry 5（自带 action.d/ufw.conf）；启用用 fail2ban-client start/reload/add sshd；自定义 jail 上游仍 TODO。④ CrowdSec：安装改 curl -s https://install.crowdsec.net | sudo sh；自动装 parser/scenario；**只是检测引擎、默认不封**，须另装 crowdsec-firewall-bouncer-iptables/-nftables；验证 cscli metrics、解封 cscli decisions delete --ip。⑤ IDS：AIDE 装 aide+aide-common、用 aide.wrapper --check、CRON_DAILY_RUN=yes；rkhunter 用 rkhunter.conf.local + WEB_CMD="" + USE_LOCKING=1 + -C/--versioncheck/--update/--propupd/--check（无 --sk/--cronjob）；chkrootkit 包名（上游标题误写 chrootkit）；Lynis 走 CISOFY 仓库；OSSEC 源码装 3.7.0（非 atomicorp）+ agent_control + rootkit 每 2 小时；logwatch 改 /etc/cron.daily/00logwatch 执行行（--output mail --format html --mailto root --range yesterday --service all）；ss 用 sudo ss -lntup；三层分法是本页归纳。⑥ checklist/entities：libpam-cracklib→libpam-pwquality；/proc 用 hidepid=2（无 kcore）；诱饵密码 pamduress 跑破坏性脚本（不是封 IP）；NTP 适配 Debian 13（systemd-timesyncd）；新增 Docker And UFW（DNAT+FORWARD 绕过 UFW、loopback 绑 IPv4+IPv6、DOCKER-USER、Docker <28.0.0）；nginx.md 是附录 1,411 B；TODO 实为 7 项。6 页 draft→reviewed、base_confidence 0.85、trust-record 记 6 页；lint 只剩 duplicate_stems 2。

## Flagged Contradictions

- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] contradicts [[concepts/ai-tool-specialization]]
- [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
