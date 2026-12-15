---
title: img2threejs 安装与重建工作流
category: skills
tags: [javascript, ai-agents, workflow, skill]
aliases: [img2threejs how to, img2threejs install]
sources:
  - "repo:github.com/img2threejs/img2threejs"
summary: >-
  把 img2threejs skill 装进 Claude Code/Codex/OpenCode/Hermes，按其输入契约发起重建，并用 state/next 与截图门完成多会话、可验证的 Three.js 模型交付。
valid_from: 2026-12-03
provenance:
  extracted: 0.88
  inferred: 0.10
  ambiguous: 0.02
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-12-03
tier: supporting
created: 2026-12-03T06:44:28Z
updated: 2026-12-03T06:44:28Z
relationships:
  - target: "[[entities/img2threejs]]"
    type: related_to
  - target: "[[concepts/image-to-threejs-reconstruction-pipeline]]"
    type: related_to
---

# img2threejs 安装与重建工作流

## 前置

- Node.js ≥ 18、Git、Python ≥ 3.10
- 一个宿主：Claude Code / Codex / OpenCode / Hermes
- macOS 或 Linux（Windows 暂不支持：目录 symlink 需要 Developer Mode，且脚本假定 `python3`）

## 安装基础 skill

```bash
npx --yes img2threejs@latest install   # 链接到它发现的每个 agent
npx --yes img2threejs@latest doctor    # 每个 agent 一行；managed 即已安装
```

Hermes 还要按 profile 再链一次（installer 只写 `~/.hermes/skills/`）：

```bash
ln -sfn ~/.hermes/skills/img2threejs \
  ~/.hermes/profiles/${HERMES_ACTIVE_PROFILE:-img2threejs}/skills/img2threejs
```

用 `ln -sfn`，不要用 `ln -s`：对已存在的目录链接再跑一次 `ln -s` 会在 skill checkout 里造一个多余链接。装完**重启 agent**。

## 可选：插件 harness

只在需要域插件时安装：

```bash
npx --yes @img2threejs/img2@latest install --yes
npx --yes @img2threejs/img2@latest plugins   # 实时目录
img2 add character --yes                      # 角色 rig/动画
img2 add cs2 --yes                            # CS2 武器皮肤
```

不要默认安装全部插件。缺失 profile 会失败并列出已安装项，不会静默降级到 `generic`。

## 发起重建

在 Claude Code 中附图片或给路径：

```text
/img2threejs Rebuild the object in ./reference.png as a procedural Three.js model.
Keep its proportions, silhouette and colours. Follow the quality gates.
Report the output files, render-review evidence and any inferred regions.
```

其它宿主：请 agent 使用已安装的 `img2threejs` skill 并给出图片路径。域工作流显式点名 profile：

```text
Use img2threejs with the installed cs2 domain and ./reference.png.
Follow the cs2 profile and its family-specific reconstruction and review gates.
```

### 必需输入

- 一张图片路径 / 截图 / URL / 附件（缺失或不可读就问）
- 预期用途：prop、game object、hero render、可玩/可破坏对象、动画 rig（默认：实时浏览器 prop）
- 域插件要求时，提供其权威记录；启发式识别不足以选择几何适配器

## 多会话恢复

```bash
python3 forge/state.py init --reference <image> --profile character \
  --spec object-sculpt-spec.json --state .img2threejs/state.json
python3 forge/next.py --state .img2threejs/state.json
python3 forge/state.py mark <step-id> --state .img2threejs/state.json --evidence <path>
```

`next.py` 是本地权威：报告下一步、证据状态、`loop/max`；退出码 3 或 `status=stopped` 必须停并请求输入。不要从聊天历史重建进度。

## 验证纪律

- 每个 pass 的 `continue` 需要：真实渲染 + 并排比较图 + agent vision 分数 ≥ 阈值 + 每个身份特征 ≥ 自身阈值。
- 视觉重建必须以**可读截图**为硬前提：保存固定参考视角与环绕视角 PNG/JPEG，回读确认尺寸，保留 reference/render 对比、语义评分、像素/特征比较与 `diagnose_render.py` 输出。
- 截图捕获、写盘、回读、比较、评分、诊断任一失败：停下修工具，不能用“运行时就绪”“结构测试”“内联预览”替代视觉证据。
- 输出必须标明 approximate / stylized / low-poly 与低置信区域。

## 输出

- **Analysis-only**：适用性 + 评分 + 结构/材质/光照/动画可行性 + 计划与风险。
- **Implementation**：简要分析 + 代码 + typecheck/build + 截图验证。
- **Not feasible**：说明阻塞，要求更多视角/更清晰图片/接受风格化/缩小目标。

## 已知限制

- 单图无法揭示背面与遮挡；不能保证精确几何。
- `doctor` 只证明安装状态，不证明视觉相似度或动画质量。
- `img2 update --check` 在有更新时退出 1，不只是错误。
- Node `fetch` 忽略 `HTTPS_PROXY`；代理环境需用 `--ref <tag>` 走 Git。

## Related

- [[entities/img2threejs]] — 能力与边界
- [[concepts/image-to-threejs-reconstruction-pipeline]] — 阶段与 gates
- [[references/img2threejs-forge-architecture]] — 脚本与状态机
- [[concepts/no-llm-hot-path]] — 确定性脚本原则

## Sources

- <https://github.com/img2threejs/img2threejs> — README、docs/INSTALL.md、SKILL.md、CLAUDE.md（2026-12-03 克隆读取）
