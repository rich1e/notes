---
title: Owner Profile
category: _meta
tags: [meta/profile]
sources: [conversation]
created: 2026-11-23
updated: 2026-11-23
generated_by: obsidian-wiki memory profile
---

# Owner Profile

*Durable facts about the vault owner, injected into an agent's context at session
start. Written by `obsidian-wiki memory profile set`; safe to edit by hand — the
table round-trips. Confidence is the writer's own calibration, not a measurement.
A fact with an Until date drops out of the session recap once that date passes.*

| Fact | Value | Confidence | Source | Updated | Until |
|---|---|---|---|---|---|
| capture_autoprompt | WIKI_STOP_CAPTURE=false 已于 2026-10-22 写入 ~/.claude/settings.json 的 env 块(28 个键之一),Stop hook 仍注册但被 kill switch 短路 —— 保留登记、只停提醒。该 hook 不读 vault 配置,写 .env 或 ~/.obsidian-wiki/config 无效 | 0.90 | session:2026-10-22 | 2026-10-22 |  |
| codex_setup | codex CLI 0.167 走 devpilot 代理 provider za（wire_api=responses，model=qwen-3-8-max，另有 deepseek-v4-1-flash）；凭据来自 ~/.zshenv 的 OPENAI_API_KEY，轮换后需 codex app-server daemon restart | 0.90 | session:2026-11-13 | 2026-11-13 |  |
| opencode_setup | OpenCode V2 主用 TUI，配置在 ~/.config/opencode；cli.json 设 session.permissions=autoaccept、thinking=show；自建 statusline TUI 插件在 ~/.config/opencode/plugins/statusline/（REASON/COMPACT/CACHE/CTX/THINK） | 0.85 | session:2026-11-17 | 2026-11-17 |  |
| shell_preference | shell 脚本偏好 POSIX sh + 零第三方运行时依赖；开发侧用 bats/shellcheck/shfmt | 0.85 | session:2026-10-21 | 2026-10-21 |  |
| terminal_setup | 主终端是 iTerm2 3.7.4（Retina 2x，MapleMono-NF-CN-Regular 13pt，行高 18pt，标签栏 40pt）；tmux 状态栏与底边的缝隙由 ~/store/pkg/oh-my-tmux/iterm-fit.sh 处理，prefix+J 手动 + client-attached 自动 | 0.88 | session:2026-10-23 | 2026-10-23 |  |
| tmux_setup | tmux 3.8 + oh-my-tmux（gpakosz fork），自定义层在 ~/.config/tmux/tmux.conf.local | 0.90 | session:2026-10-21 | 2026-10-21 |  |
| vault_structure | 混合 vault,已用 vault-root .okignore 把个人层(buckets/Chronicle/Dashboard/Clippings 共约 900 页)挡在 wiki 扫描之外 —— 框架只扫 554 个知识页,index.md 也是这 9 段。文件仍在磁盘与 git 里。新增个人目录时同步加进 .okignore,否则 lint 会重新被个人层噪音淹没 | 0.85 | session:2026-10-22 | 2026-10-22 |  |
| wiki_page_count_scope | memory scan_pages 口径 = 615 知识页（排除根目录 index/hot/log/_insights 与 _readouts/_meta）；lint 报 621，因为额外计入这 4 个根文件 + 3 个 _readouts。manifest stats.total_pages 与 hot.md 的 pages 字段都取 615，所以 615≠621 不是漂移，不要改。另：memory hot --check 永远报 would-be-rebuilt，因为对比文本含 updated 时间戳。 | 0.90 | wiki-status 2026-11-23 | 2026-11-23 |  |
