---
title: "用 magpie 把订阅接到多个 agent 上"
category: skills
tags: [llm, ai-tools, ai-agents, skill]
sources:
  - "url:https://github.com/yetone/magpie"
summary: >-
  从零到可用的最短路径：装 → 加 provider → 建路由组 → 给 agent 选模型 → 查配额 → 存 profile，外加隐私开关该在哪一步关掉。
valid_from: 2026-12-17
provenance:
  extracted: 0.78
  inferred: 0.18
  ambiguous: 0.04
base_confidence: 0.56
lifecycle: draft
lifecycle_changed: 2026-12-17
tier: supporting
created: 2026-12-17T03:12:37Z
updated: 2026-12-17T03:12:37Z
relationships:
  - target: "[[entities/magpie]]"
    type: related_to
  - target: "[[references/magpie-cli]]"
    type: related_to
  - target: "[[concepts/llm-subscription-pooling]]"
    type: uses
snapshots:
  - "[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]"
---

# 用 magpie 把订阅接到多个 agent 上

命令细节见 [[references/magpie-cli]]。这里只讲顺序和判断点。

## 0. 先决定要不要用

README 的判据很干脆：**用一两个 agent、只买一家、够用 → 别用。** 它解决的是「多 agent × 多 provider × 多账号」的组合爆炸。

## 1. 装

macOS / Windows / Linux 装桌面版（菜单栏 + 窗口）；服务器或 NAS 用 Docker（`ghcr.io/yetone/magpie`）后用 web UI 管；只想在终端用就 `magpie tui`。

## 2. 加 provider（两种）

- **有订阅**：在 Providers 里点登录，或 `magpie accounts add claude` 之类的账号流程。magpie 会去读 Claude Code / Codex 已有的登录文件与 Keychain —— **这一步之前先想清楚要不要让它读**：
  - 不想读：Settings → Privacy → Subscription accounts 关掉，或 `magpie accounts discovery off`；只想本次不读：`MAGPIE_NO_ACCOUNTS=1`。纯 API key 的 provider 不受影响。
- **有 key**：`magpie provider add deepseek sk-…`。模型列表自动从 models.dev 补齐，不需要手填。

同一定阅可加多个账号 → 自动 failover，配额窗口也会被一起纳入计算（见 [[concepts/llm-subscription-pooling]]）。

## 3. 建路由组（可选但推荐）

把「想混着用的一组模型」定义成一个组，给 agent 一个名字就行：

```shell
magpie group add "Opus anywhere" \
  models=claude/claude-opus-5-5,copilot/claude-opus-5.5 routing=smart
```

`smart` 的默认选择理由：它优先花掉**最快 reset 的额度**，等于把「快蒸发的资产」先用掉。若你要主备关系就用 `order`（见 [[concepts/llm-gateway-routing-modes]]）。

## 4. 给 agent 选模型

```shell
magpie claude group/opus-anywhere     # Claude Code
magpie codex  moonshot/kimi-k2.5      # Codex
magpie ls                             # 看检测到了哪些 agent、当前各是什么
```

GUI 的等价操作是 Agents 页给每个 agent 选一个模型，**新开会话才生效**。

## 5. 看配额，再调

```shell
magpie quota        # 每张 plan / key / 账号剩余
```

定期看 Usage 页的三件事：**缓存命中率、每 agent 成本、上下文占用**。如果发现某个组频繁切账号导致缓存全冷，把策略从 `rotate`/`usage` 改成 `order` 或收紧成员^[inferred]。

## 6. 固化：profile

```shell
magpie save work && magpie use work
```

profile 是「每个 agent 当前设置」的快照，适合在「工作 / 个人」「省钱 / 火力全开」之间切换。

## 7. 多机

选一个同步后端（WebDAV / S3 / 加密 GitHub 仓库 / Azure Blob / Google Drive）。注意区分两种共享：

- **同步（sync）**：多台机器各跑各的 magpie，配置一致；
- **Remote magpie**：笔记本直接借用桌面上那台的 provider / 账号 / 组，本机仍自己接线，**凭据不出桌面机**。后者更省事也更安全^[inferred]。

## 8. 隐私三件事（按敏感度排序）

1. `DO_NOT_TRACK=1` —— 关遥测（默认遥测只上报插件 id、市场条目 id 之类计数，不含名字/URL/账号/key/prompt/用量）；
2. `MAGPIE_NO_KEYCHAIN=1` —— 不碰系统钥匙串；
3. 开启 **privacy masking** —— 出网前把敏感值换占位符（见 [[concepts/privacy-masking-local-redaction]]）。

## 常见坑

| 现象 | 原因 | 处理 |
|---|---|---|
| 换了模型但 agent 没变 | 只对新会话生效 | 新开 session |
| 成本突然上升 | 路由换号导致 prompt cache 全冷 | 改 `order`、缩短组成员、检查会话粘性 |
| 用量记到错的 agent 名下 | 客户端谎报 User-Agent（见此文 [[concepts/agent-identity-attribution]]） | 给该 agent 单独的 key 或 `/agent/<id>/v1` 路径 |
| 中间件没生效 | 钩子是 fail-open，抛错即放行 | 查插件日志，别把安全拦截押在钩子上 |

## Related

- [[entities/magpie]] · [[references/magpie-cli]]
- [[concepts/llm-subscription-pooling]] · [[concepts/llm-gateway-routing-modes]]
- [[skills/gemini-notebook-mcp-cli-setup]] — 另一个「把外部能力接进 agent」的例子

## Sources

- https://github.com/yetone/magpie
- 本机 `magpie 0.1.6499`
- 快照：[[_raw/_archived/github-yetone-magpie|github-yetone-magpie]]
