---
title: zsh-config
category: project
tags: [zsh, shell, dotfiles, chezmoi, macos]
sources: [projects/zsh-config]
summary: >-
  个人 Zsh 配置的 chezmoi 管理版本：~/.zshrc 退化为薄壳，真正配置在
  ~/.config/zsh/{omz,extend,android}.zsh；密钥按需从 macOS Keychain 读取，
  codex 的 devpilot 凭据用 provider auth 命令注入。
provenance:
  extracted: 0.75
  inferred: 0.22
  ambiguous: 0.03
base_confidence: 0.59
lifecycle: draft
lifecycle_changed: 2026-12-07
tier: supporting
created: 2026-12-07T05:49:13Z
updated: 2026-12-07T05:49:13Z
relationships:
  - target: "[[concepts/zsh-shell-config-patterns]]"
    type: implements
  - target: "[[concepts/codex-app-server-daemon-auth]]"
    type: uses
  - target: "[[concepts/chezmoi-workflow]]"
    type: uses
  - target: "[[entities/chezmoi]]"
    type: uses
---

# zsh-config

个人 Zsh 配置的 chezmoi 管理版本。仓库 `github.com/rich1e/dotfiles` 里只保留声明式的源文件；`~/.zshrc` 退化为薄壳，只负责定位配置目录并加载 `omz.zsh` 与 `extend.zsh`。

## 目录布局

| 位置 | 角色 |
|---|---|
| `~/.local/share/chezmoi/dot_config/zsh/{omz,extend,android}.zsh` | 唯一真源（chezmoi 源目录，git 仓库的一部分） |
| `~/.local/share/chezmoi/dot_zshrc` | 薄壳源文件 |
| `~/.config/zsh/{omz,extend,android}.zsh` | `chezmoi apply` 生成的部署副本 |
| `~/.zshrc` | 部署后的薄壳 |
| `~/store/pkg/zsh-config/` | 源目录的软链接编辑视图（inode 与源相同；部署副本是另一份拷贝） |

三个职责文件：

- `omz.zsh` — Oh My Zsh 设置与插件。
- `extend.zsh` — 环境变量、版本管理器、函数、别名、插件加载；第 4 节加载 `android.zsh`。
- `android.zsh` — Android SDK / 模拟器 / AVD 配置。

## 加载链

```
~/.zshenv   → ~/.zprofile → ~/.zshrc（薄壳）
                              ├─ omz.zsh
                              └─ extend.zsh
                                   └─ android.zsh（第 4 节，可关）
```

配置目录的优先级：`$ZSH_CONFIG_DIR` > `$ZSH_EXTEND_DIR`（旧名兼容）> `$HOME/.config/zsh`。`extend.zsh` 第 1.0 节会把回落链统一归一化，因此直接 `source extend.zsh` 也认旧变量名。

Android 段默认加载；`ZSH_EXTEND_ANDROID=0` 可跳过（适用于未安装 Android SDK 的机器）。

## 密钥策略

- 源码在 git 中分发，**不导出任何密钥**。
- 官方凭据（GitHub / Stitch / Minimax / 官方 OpenAI）用 `extend.zsh` 第 1.5 节的函数按需从 macOS Keychain 读取：`github_token`、`openai_api_key`、`stitch_api_key`、`minimax_api_key`；底层是 `getBase64Key`（去 `go-keyring-base64:` 前缀后 base64 解码）。
- codex 的 devpilot 凭据不走环境变量：`~/.codex/config.toml` 的 `[model_providers.za.auth]` 在请求时调用 `/usr/bin/security`，从 Keychain 读 service=`devpilot-api-key`。详见 [[concepts/codex-app-server-daemon-auth]]。
- 早期尝试过 `{{ keyring ... }}` 模板导出，但 `extend.zsh` 没有 `.tmpl` 后缀，模板从未渲染，环境里只会拿到字面占位符。这条弯路见 [[concepts/unrendered-chezmoi-template-env-leak]]。

## 部署约束

```zsh
mkdir -p ~/.config/zsh          # 首次部署必备：chezmoi 不自动建父目录
chezmoi apply ~/.zshrc ~/.config/zsh/omz.zsh ~/.config/zsh/extend.zsh ~/.config/zsh/android.zsh
```

**必须用单文件 target。** 目录级 target（如 `chezmoi apply ~/.config`）和全量 `chezmoi diff` / `status` 会挂死 120s 以上：`~/.config/tmux/tmux.conf.local` 被外部改过，chezmoi 试图开 TTY 询问且无人应答。这是预先存在的问题，与本项目无关。

其他操作约束：

- `chezmoi` 路径映射按成分 1:1：`dot_config_zsh/` 会映射到 `.config_zsh/`，要得到 `~/.config/zsh/`，源侧必须是两级 `dot_config/zsh/`。
- chezmoi v2.73.3 已移除 `chezmoi rm`：改用 `chezmoi forget`（停管、保留文件）或 `chezmoi destroy`（连文件一起删）。

## 源/部署漂移（2026-12-07 案例）

源 `extend.zsh` 第 68 行曾是占位值 `export OPENAI_API_KEY="2222222"`，而部署副本 `~/.config/zsh/extend.zsh` 第 68 行是真 token——有人直接改了部署副本。后果：

- 交互式 shell 里 `extend.zsh` 会把 `.zshenv` 的真 token 覆盖成 `2222222`；非交互 / daemon 仍拿真 token，行为分叉。
- 按文档执行 `chezmoi apply` 会把部署副本的真 token 覆盖回占位值。

修复：token 移入 Keychain（service=`devpilot-api-key`），删除源与部署副本两端的 export，codex 改用 provider `auth` 命令，最后单文件 apply 让两端收敛。教训见 [[concepts/chezmoi-workflow]]。

## 历史与验证

2026-10-26 完成从 `~/zsh-extend.sh` + `~/android.zsh` 到 `~/.config/zsh/` 的集中化迁移。迁移前后验证：

- `print -l $path` 逐行一致（PATH 顺序未变）。
- 别名集合与函数集合完全一致（仅 `editconfig` / `editandroidconfig` 的值改指新位置）。
- Android 路径在 studio → brew → studio 切换中恒为 4 条。

## 常用函数与约定（节选）

- `ssh()` 包装 `command ssh`，加 `ServerAliveInterval=60` 保活；`rm` 别名到 `trash`（软删除）。
- `lg()` 包装 lazygit 并支持目录切换；`rgf` / `rgfn` 把 ripgrep 接到 fzf；`mkcd()` 建目录并进入。
- `setProxy()` / `unProxy()` 管理 `http_proxy` / `https_proxy` / `all_proxy`。
- 插件加载顺序：补全 → 功能插件 → 语法高亮（`zsh-syntax-highlighting` 必须最后）。
- `inshellisense` 是 shell wrapper 模式，必须放在配置最末尾并加 `ISTERM` 守卫；当前临时禁用。

## Related

- [[concepts/zsh-shell-config-patterns]] — 本项目的优化模式集合（HOMEBREW_PREFIX 缓存、setopt 兼容性、加载矩阵）
- [[concepts/codex-app-server-daemon-auth]] — codex 的 daemon 架构与凭据注入
- [[concepts/chezmoi-workflow]] — 四个动词、apply 与源/目标漂移
- [[concepts/unrendered-chezmoi-template-env-leak]] — 未渲染模板的 env 泄漏
- [[entities/chezmoi]] — chezmoi 本体
- [[skills/chezmoi-keyring-template]] — `{{ keyring ... }}` 的具体用法
