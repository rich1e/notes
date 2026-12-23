---
title: Hot Cache
updated: 2026-12-23T08:46:19Z
pages: 694
generated_by: obsidian-wiki memory hot
---

# Hot Cache

*Generated snapshot of recent vault activity. Rebuilt by `obsidian-wiki memory hot` — edits to the generated sections are overwritten, so put durable prose in `## Key Takeaways`, which survives every rebuild.*

## Recent Activity

- [2026-12-23] REFRESH batch=16 pages=3 cluster=deepseek-harness ...
- [2026-12-23] REFRESH batch=17 pages=6 cluster=how-to-secure-a-linux-server ...
- [2026-12-23] REFRESH batch=18 pages=3 cluster=gemini-notebook-mcp-cli ...

## Active Threads

- **t5** Agent Teams 的缺失 session 层是否在路线图内?若 /resume 永不恢复 teammates,跨会话边界的 team 工作流必须外部维护状态,对 AOS 文件层构成额外负担(来自 synthesi... — synthesis/concepts-claude-code-three-modes × entities-claude-code-agent-teams-feature.md (touched 2026-10-20)
- **t6** 验证 dayfold 尺寸链是否可泛化:用不含 NSTextAttachment / UITextView 的普通 UILabel,文本含超宽不可断词,观察是裁剪还是撑大父视图。若撑大则「只会增长不会裁剪」为 UIKi... — synthesis/projects-dayfold-图文混排尺寸协商链 × concepts-swiftui-framework.md (touched 2026-10-20)
- **t7** 验证 treehouse return 对 dirty 工作树的行为:在 slot 里做未提交修改后执行 return,观察是拒绝、警告还是静默 reset。拒绝/警告 → 合成页应改写为「契约未覆盖已有实现」;静默... — synthesis/concepts-git-worktree-pool-pattern × concepts-safe-destroy-by-default.md (touched 2026-10-20)
- **t8** 验证 FIVR offset 稳定性悬崖的真实位置:同一颗 CPU 上 offset 从 0 扫到 -150mV(步进 5mV),记录 WHEA 事件并做 idle/wake 循环,看悬崖是落在 0.7-0.9V 预测... — synthesis/concepts-cpu-undervolting × concepts-throttlestop-fivr-undervolting.md (touched 2026-10-20)
- **t9** skills/tmux-gpakos-config.md 第 6 节自相矛盾:第 135 行示例写了 set -g @plugin 'tmux-plugins/tpm',第 140 行警告说不要写(主 conf 已自带... — skills/tmux-gpakos-config.md (touched 2026-10-21)
- **t10** 实测 tmux-notify 的假阴性/假阳性:(1) starship 或 oh-my-zsh 的 pane 里跑 sleep 300 后按 prefix + m,看 5 分钟后是否通知(自定义提示符 → 应不通知)... — concepts/appearance-based-process-completion-detection.md (touched 2026-10-21)
- **t11** tmux-whistle: 在 tmux 里 prefix+r 激活插件并跑 doctor；macOS 需先给 Script Editor 通知授权 — tmux-whistle (touched 2026-10-21)

## Key Takeaways

批 18 刷新 jacob-bd/gemini-notebook-mcp-cli 簇 3 页（concepts/mcp-multi-tool-installer 8 / references/…known-issues 7 / references/…tools 6，入链和 21），对照上游 HEAD 6d3a702（v0.21.2，2026-12-21，requires-python>=3.11）。硬错误：① 工具数 **43 → 55**（`mcp/tool_groups.py` 的 `TOOL_GROUPS` 16 组 55 名覆盖全部注册工具；`docs/MCP_GUIDE.md` 标题写 55，但 "Available groups" 只列 14 组，漏 `aliases` 与 `usage`）；② 版本 v0.9.x → **v0.21.2**；③ tools 页旧表漏 12 个工具（`source_search` 实验性默认关，需 `NOTEBOOKLM_ENABLE_NATIVE_SOURCE_SEARCH=1`；`chat_save_to_note`、`chat_delete`、`collection_*` 5 个、`alias`、`profile`、`usage_get`、`report`），把 `notebook_query_start`/`_status` 的 CLI 等价物写成不存在的 `nlm notebook query --async/--status`（CLI 只有同步 query + `nlm chat start` REPL），并把 download/export 三工具的组错标成 `notebooks_read`（实为 `studio`）；④ installer 页路径表错：Cline 应为 `~/.cline/data/settings/cline_mcp_settings.json`、Antigravity 应为 `~/.gemini/antigravity/mcp_config.json`（原写"各不相同"）、Claude Desktop 的 `Claude/` 与 `Claude-3p/` 是两套并行 profile 而非新旧版本；client 漏 `codex`（`$CODEX_HOME/config.toml`，TOML `mcp_servers`），`opencode` 顶层 key 是 `mcp`，Copilot 新增 `--scope user`；⑤ 行为纠正：只有 claude-desktop 拒绝创建缺失 profile，其余 8 个 client 直接建文件；"进程运行拒写"只针对 Claude Desktop；新增改前备份 + 原子写 + 拒符号链接/JSONC；⑥ known-issues：上游 KNOWN_ISSUES 8 节（新增 Chat/Cowork skill 上传、Protected Mode 与 keystore），debug_page.html 已成 legacy，新增 `nlm auth refresh`（headless / `--http-only`）、自动恢复预算、RPC 漂移现抛 `RPCDriftError` 且 override 需重启 server、`nlm usage` 双窗口查额度；⑦ 新增 v0.21.x 四条安全公告（GHSA-q56g-hvqw-f948 CVSS 7.0 credential helper 隔离 + 0.21.2 三条 confirm 门）。3 页 reviewed、base_confidence 0.88/0.88/0.92、trust-record 记 3 页；lint 只剩 duplicate_stems 2。

## Flagged Contradictions

- [[synthesis/entities-magpie × concepts-ai-tool-specialization]] contradicts [[concepts/ai-tool-specialization]]
- [[concepts/swiftui-safeareabar-vs-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
- [[concepts/swiftui-keyboard-toolbar-safeareainset-pattern]] contradicts [[references/volcengine-swiftui-keyboard-toolbar-zstack-offset]]
