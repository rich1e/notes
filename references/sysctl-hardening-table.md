---
title: "sysctl Hardening Table — Linux Kernel Security Parameters"
category: references
tags:
  - sysctl
  - kernel
  - hardening
  - linux
  - reference-table
summary: "Linux kernel sysctl 安全加固参数索引表：上游 linux-kernel-sysctl-hardening.md（HEAD 2b58e49）全部 **121** 条 key=value，按域分组（fs 4 / kernel 11 / net.core 9 / net.ipv4 68 / net.ipv6 21 / net.unix 1 / vm 7），115 条带 Torvalds 文档链接、6 条无；含 eth0 / lo 接口行与「上游未收录的 9 条常见 key」清单。"
sources:
  - "https://github.com/imthenachoman/How-To-Secure-A-Linux-Server/blob/main/linux-kernel-sysctl-hardening.md"
source_url: "https://github.com/imthenachoman/How-To-Secure-a-Linux-Server/blob/main/linux-kernel-sysctl-hardening.md"
created: "2026-08-13T10:17:00Z"
updated: "2026-12-23T08:19:22Z"
provenance:
  extracted: 0.85
  inferred: 0.10
  ambiguous: 0.05
base_confidence: 0.85
lifecycle: reviewed
lifecycle_changed: "2026-12-23"
tier: peripheral
relationships:
  - target: "[[entities/imthenachoman-how-to-secure-a-linux-server]]"
    type: derived_from
  - target: "[[skills/sysctl-kernel-hardening]]"
    type: extends
---

# sysctl Hardening Table — Linux Kernel Security Parameters

> imthenachoman 合并的 Linux kernel sysctl 安全加固参数索引 — 来自 5 个独立来源（cyberciti / geektnt / linoxide / cloudpro / klaver sysctl）。上游文件 `linux-kernel-sysctl-hardening.md`（HEAD `2b58e49`，2026-12-23 核对；18,632 B / 152 行）共 **121 条 `key=value`**（旧版页写 122 条，实际 121 条 —— 表头 `|key=value|Note|[Documentation|` 那行不算）。**115 条**带 Torvalds Linux Documentation 链接，**6 条没有**。

## 适用 / 警告

> "I do not know what most of these settings do. This list is being provided just as reference material. I take no responsibility for anything."
> — Disclaimer, imthenachoman

- **不要盲目应用** — 上游在 README 的 `The Danger Zone` 里写明「Changing kernel settings with sysctl is risky and could break your server」，并**明确不提供** For the lazy 代码
- **逐项评估** — 参考 [[skills/sysctl-kernel-hardening]] 的分类与决策点
- **文档陈旧** — 上游说能找到的文档「seems to reference the 2.2 version kernel」，找不到更新的
- **来源** — 5 个站点（cyberciti / geektnt / linoxide / cloudpro / klaver sysctl）；作者的做法是「多个 reputable 站点都提到的设置大概安全」
- **上游无文档链接的 6 条** — `kernel.maps_protect`、`net.ipv4.neigh.default.gc_interval`、`net.ipv4.neigh.default.proxy_qlen`、`net.ipv4.route.flush`、`net.ipv4.tcp_tw_recycle`、`net.ipv6.route.flush`

## 域分组（121 条，按上游表格原值）

### `fs.*` — 文件系统保护（4 条）

| Key | 上游值 | 文档 | 备注 |
|---|---|---|---|
| `fs.file-max` | `65535` | [/sysctl/fs.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/fs.txt) |  |
| `fs.protected_hardlinks` | `1` | [/sysctl/fs.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/fs.txt) |  |
| `fs.protected_symlinks` | `1` | [/sysctl/fs.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/fs.txt) |  |
| `fs.suid_dumpable` | `0` | [/sysctl/fs.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/fs.txt) |  |

### `kernel.*` — 内核安全（11 条）

| Key | 上游值 | 文档 | 备注 |
|---|---|---|---|
| `kernel.core_uses_pid` | `1` | [/sysctl/kernel.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/kernel.txt) |  |
| `kernel.ctrl-alt-del` | `0` | [/sysctl/kernel.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/kernel.txt) |  |
| `kernel.kptr_restrict` | `2` | [/sysctl/kernel.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/kernel.txt) |  |
| `kernel.maps_protect` | `1` | —（上游无链接） |  |
| `kernel.msgmax` | `65535` | [/sysctl/kernel.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/kernel.txt) |  |
| `kernel.msgmnb` | `65535` | [/sysctl/kernel.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/kernel.txt) |  |
| `kernel.pid_max` | `65535` | [/sysctl/kernel.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/kernel.txt) |  |
| `kernel.randomize_va_space` | `2` | [/sysctl/kernel.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/kernel.txt) |  |
| `kernel.shmall` | `268435456` | [/sysctl/kernel.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/kernel.txt) |  |
| `kernel.shmmax` | `268435456` | [/sysctl/kernel.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/kernel.txt) |  |
| `kernel.sysrq` | `0` | [/sysctl/kernel.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/kernel.txt) |  |

### `net.core.*` — 网络核心（9 条）

| Key | 上游值 | 文档 | 备注 |
|---|---|---|---|
| `net.core.default_qdisc` | `fq` | [/sysctl/net.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/net.txt) |  |
| `net.core.dev_weight` | `64` | [/sysctl/net.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/net.txt) |  |
| `net.core.netdev_max_backlog` | `16384` | [/sysctl/net.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/net.txt) |  |
| `net.core.optmem_max` | `65535` | [/sysctl/net.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/net.txt) |  |
| `net.core.rmem_default` | `262144` | [/sysctl/net.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/net.txt) |  |
| `net.core.rmem_max` | `16777216` | [/sysctl/net.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/net.txt) |  |
| `net.core.somaxconn` | `32768` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.core.wmem_default` | `262144` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.core.wmem_max` | `16777216` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |

### `net.ipv4.*` — IPv4 加固（最大一类）（68 条）

| Key | 上游值 | 文档 | 备注 |
|---|---|---|---|
| `net.ipv4.conf.all.accept_redirects` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.all.accept_source_route` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.all.bootp_relay` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.all.forwarding` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.all.log_martians` | `1` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.all.proxy_arp` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.all.rp_filter` | `1` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.all.secure_redirects` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.all.send_redirects` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.default.accept_redirects` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.default.accept_source_route` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.default.forwarding` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.default.log_martians` | `1` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.default.rp_filter` | `1` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.default.secure_redirects` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.default.send_redirects` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.eth0.accept_redirects` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) | change `eth0` to your network interface |
| `net.ipv4.conf.eth0.accept_source_route` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) | change `eth0` to your network interface |
| `net.ipv4.conf.eth0.log_martians` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) | change `eth0` to your network interface |
| `net.ipv4.conf.eth0.rp_filter` | `1` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) | change `eth0` to your network interface |
| `net.ipv4.conf.lo.accept_redirects` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.lo.accept_source_route` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.lo.log_martians` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.conf.lo.rp_filter` | `1` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.icmp_echo_ignore_all` | `1` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.icmp_echo_ignore_broadcasts` | `1` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.icmp_ignore_bogus_error_responses` | `1` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.ip_forward` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.ip_local_port_range` | `2000 65000` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.ipfrag_high_thresh` | `262144` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.ipfrag_low_thresh` | `196608` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.neigh.default.gc_interval` | `30` | —（上游无链接） |  |
| `net.ipv4.neigh.default.gc_thresh1` | `32` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.neigh.default.gc_thresh2` | `1024` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.neigh.default.gc_thresh3` | `2048` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.neigh.default.proxy_qlen` | `96` | —（上游无链接） |  |
| `net.ipv4.neigh.default.unres_qlen` | `6` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.route.flush` | `1` | —（上游无链接） |  |
| `net.ipv4.tcp_congestion_control` | `htcp` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_ecn` | `1` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_fastopen` | `3` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_fin_timeout` | `15` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_keepalive_intvl` | `15` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_keepalive_probes` | `5` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_keepalive_time` | `1800` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_max_orphans` | `16384` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_max_syn_backlog` | `2048` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_max_tw_buckets` | `1440000` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_moderate_rcvbuf` | `1` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_no_metrics_save` | `1` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_orphan_retries` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_reordering` | `3` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_retries1` | `3` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_retries2` | `15` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_rfc1337` | `1` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_rmem` | `8192 87380 16777216` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_sack` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_slow_start_after_idle` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_syn_retries` | `5` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_synack_retries` | `2` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_syncookies` | `1` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_timestamps` | `1` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_tw_recycle` | `0` | —（上游无链接） |  |
| `net.ipv4.tcp_tw_reuse` | `1` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_window_scaling` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.tcp_wmem` | `8192 65536 16777216` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.udp_rmem_min` | `16384` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv4.udp_wmem_min` | `16384` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |

### `net.ipv6.*` — IPv6（21 条）

| Key | 上游值 | 文档 | 备注 |
|---|---|---|---|
| `net.ipv6.conf.all.accept_ra` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.conf.all.accept_redirects` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.conf.all.accept_source_route` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.conf.all.autoconf` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.conf.all.forwarding` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.conf.default.accept_ra_defrtr` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.conf.default.accept_ra_pinfo` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.conf.default.accept_ra_rtr_pref` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.conf.default.accept_ra` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.conf.default.accept_redirects` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.conf.default.accept_source_route` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.conf.default.autoconf` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.conf.default.dad_transmits` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.conf.default.forwarding` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.conf.default.max_addresses` | `1` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.conf.default.router_solicitations` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.conf.eth0.accept_ra` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) | change `eth0` to your network interface |
| `net.ipv6.conf.eth0.autoconf` | `0` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) | change `eth0` to your network interface |
| `net.ipv6.ip6frag_high_thresh` | `262144` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.ip6frag_low_thresh` | `196608` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |
| `net.ipv6.route.flush` | `1` | —（上游无链接） |  |

### `net.unix.*` — UNIX 域套接字（1 条）

| Key | 上游值 | 文档 | 备注 |
|---|---|---|---|
| `net.unix.max_dgram_qlen` | `50` | [/networking/ip-sysctl.txt](https://github.com/torvalds/linux/blob/master/Documentation/networking/ip-sysctl.txt) |  |

### `vm.*` — 内存与调度（7 条）

| Key | 上游值 | 文档 | 备注 |
|---|---|---|---|
| `vm.dirty_background_ratio` | `5` | [/sysctl/vm.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/vm.txt) |  |
| `vm.dirty_ratio` | `30` | [/sysctl/vm.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/vm.txt) |  |
| `vm.min_free_kbytes` | `65535` | [/sysctl/vm.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/vm.txt) |  |
| `vm.mmap_min_addr` | `4096` | [/sysctl/vm.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/vm.txt) |  |
| `vm.overcommit_memory` | `0` | [/sysctl/vm.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/vm.txt) |  |
| `vm.overcommit_ratio` | `50` | [/sysctl/vm.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/vm.txt) |  |
| `vm.swappiness` | `30` | [/sysctl/vm.txt](https://github.com/torvalds/linux/blob/master/Documentation/sysctl/vm.txt) |  |

## Per-interface 注意

- 上游有 **6 条 `eth0` 专属行**（`net.ipv4.conf.eth0.*` 4 条 + `net.ipv6.conf.eth0.*` 2 条），备注统一是「change `eth0` to your network interface」—— 现代命名常是 `ens3` / `enp0s3`，要按实际接口名改
- 上游另有 **4 条 `conf.lo.*`**（loopback）行，别漏
- `all` / `default` 之外的口径：上游同时给了 `all`、`default`、`eth0`、`lo` 四组，不是只有 `all`

```bash
# 自动检测默认出口接口名并应用（vault 补充 ^[inferred]）
INTERFACE=$(ip route | grep default | awk '{print $5}' | head -1)
sudo sysctl -w net.ipv4.conf.$INTERFACE.rp_filter=1
sudo sysctl -w net.ipv4.conf.$INTERFACE.accept_redirects=0
```

## 应用方式（上游原样）

```bash
# 1) 先临时测试（key=value 里不能有空格，包括等号前后）
sudo sysctl -w kernel.ctrl-alt-del=0

# 2) 测过没问题再写进 /etc/sysctl.conf 永久化
sudo cat /etc/sysctl.conf
# kernel.ctrl-alt-del = 0
# fs.file-max = 65535
# kernel.sysrq = 0

# 3) 重载（或重启）
sudo sysctl -p

# 4) 快速找出无效设置（错误写 stderr）
sudo sysctl -p >/dev/null
```

上游在本节**不提供** For the lazy 批量脚本。`/etc/sysctl.d/99-hardening.conf` + `sudo sysctl --system` 是现代常见替代写法，上游未提 ^[inferred]。

## 验证

```bash
# 看当前值（vault 补充 ^[inferred]）
sudo sysctl -a 2>/dev/null | grep -E "(randomize_va_space|kptr_restrict|rp_filter|syncookies|accept_redirects)" | sort

# 上游在 Auditing 一节给的审计工具
sudo lynis audit system
```

上游在 `Other Guides` / `Pre/Post Installation Requirements` 里要求先读 [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks/)，并说明 CIS 的建议**优先于**本指南。

## 上游未收录的常见 key（旧版页曾写，源里查不到）

以下 9 条在旧版本页里出现过，但上游 121 条里**没有**，不要当成源结论：

- `fs.protected_fifos`、`fs.protected_regular`
- `kernel.dmesg_restrict`、`kernel.yama.ptrace_scope`、`kernel.unprivileged_bpf_disabled`、`kernel.kexec_load_disabled`、`kernel.perf_event_paranoid`
- `net.ipv6.conf.all.disable_ipv6`、`net.ipv6.conf.default.disable_ipv6`

## 相关页面

- [[skills/sysctl-kernel-hardening]] — 5 大域分类与决策点
- [[concepts/linux-server-hardening-checklist]] — Layer 5 在整体清单
- [[entities/imthenachoman-how-to-secure-a-linux-server]] — 源仓库
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks/) — 工业级对照标准
