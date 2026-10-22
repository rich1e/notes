---
title: Owner Profile
category: _meta
tags: [meta/profile]
sources: [conversation]
created: 2026-10-22
updated: 2026-10-22
generated_by: obsidian-wiki memory profile
---

# Owner Profile

*Durable facts about the vault owner, injected into an agent's context at session
start. Written by `obsidian-wiki memory profile set`; safe to edit by hand — the
table round-trips. Confidence is the writer's own calibration, not a measurement.*

| Fact | Value | Confidence | Source | Updated |
|---|---|---|---|---|
| capture_autoprompt | 已确认关闭方式为 WIKI_STOP_CAPTURE=false 写入 ~/.claude/settings.json 的 env 块(2026-10-22 因 auto mode 分类器拦截未落盘,待用户手动或切出 auto mode 补上)。注意该 hook 不读 vault 配置,写 .env 无效 | 0.90 | session:2026-10-22 | 2026-10-22 |
| shell_preference | shell 脚本偏好 POSIX sh + 零第三方运行时依赖；开发侧用 bats/shellcheck/shfmt | 0.85 | session:2026-10-21 | 2026-10-21 |
| tmux_setup | tmux 3.8 + oh-my-tmux（gpakosz fork），自定义层在 ~/.config/tmux/tmux.conf.local | 0.90 | session:2026-10-21 | 2026-10-21 |
| vault_structure | 混合 vault:552 页 wiki 层(有 category:)+ 900 页个人层(buckets/Chronicle/Clippings)。框架 lint/graph 扫全库,missing_frontmatter 等指标几乎全是个人层噪音 —— 读任何指标前先按 category: 分层 | 0.80 | session:2026-10-22 | 2026-10-22 |
