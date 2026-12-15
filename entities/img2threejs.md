---
title: img2threejs
category: entities
tags: [javascript, ai-agents, open-source, entity]
aliases: [img2threejs skill]
sources:
  - "repo:github.com/img2threejs/img2threejs"
summary: >-
  把一张参考图重建成「纯代码」的程序化 Three.js 模型的 agent skill：分阶段 sculpt pipeline + 确定性 Python gates + agent 视觉自纠，输出可动画的 TypeScript Group 工厂。
valid_from: 2026-12-03
provenance:
  extracted: 0.90
  inferred: 0.08
  ambiguous: 0.02
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-12-03
tier: supporting
created: 2026-12-03T06:44:28Z
updated: 2026-12-03T06:44:28Z
relationships:
  - target: "[[concepts/image-to-threejs-reconstruction-pipeline]]"
    type: implements
  - target: "[[references/img2threejs-forge-architecture]]"
    type: related_to
  - target: "[[skills/img2threejs-usage]]"
    type: related_to
---

# img2threejs

img2threejs 是一个**面向编码 agent 的 skill**：给它一张物体/角色的参考图，它输出一个 TypeScript `THREE.Group` 工厂——用 primitives、程序化 shader 和生成几何体重建画面里的对象，并带运行时层级（pivots、sockets、colliders），因此结果可动画，而不是一块静态模型。

- 仓库：<https://github.com/img2threejs/img2threejs>
- 许可：Apache-2.0
- 版本：skill v2.0.1（2026-11-05）；npm CLI 0.2.0
- 运行环境：Node.js ≥ 18、Git、Python ≥ 3.10；macOS / Linux（Windows 暂不支持）
- 宿主：Hermes、Claude Code、Codex、OpenCode（agent-agnostic）

## 核心契约：code-only

它明确**不是** photogrammetry、mesh extraction 或下载美术资源包。模型必须由代码生成；`--target <kind>` 只是对已建好模型的**终端导出变换**，不是第二条建模路径。这条边界防止 agent 偷偷下载 mesh 或贴图来“作弊”。

## 它做什么

- **分类**：`object` / `character` / `hybrid`；对象走硬表面管线，角色走解剖感知轨道。
- **细节优先**：先生成 `detailInventory`（高光、倒角、铆钉、刻线、污渍等身份特征），每个细节必须映射到真实 component 或 material；strict-quality gate 在代码生成前拦截过浅的 spec。
- **多视角轮廓雕刻**（可选）：至少两张正交二值剪影求交，生成有界、焊接的 voxel mesh；看不见的区域标为低置信，而不是编造。
- **材质参考**：可见材质区域裁剪 → 分析 → 解析到版本化 Three.js 材质注册表 → 写入 spec → 多角度渲染 → 逐区域比较。
- **可恢复工作流**：`forge/state.py` 记录有序、带证据的步骤清单；`forge/next.py --state` 恢复并报告下一步，不能靠对话上下文猜进度。
- **插件域**：`img2` harness 提供 character、cs2、environment（私有）、hello-cube、img2glb 等插件；缺插件时失败并报出已安装项，绝不静默降级到 generic。

## 输出形态

| 模式 | 交付 |
|---|---|
| Analysis-only | 适用性判定 + 评分、宏观→微观层级、几何策略、材质/光照配方、动画/破坏可行性、计划与风险 |
| Implementation | 上述简要 + 代码编辑 + typecheck/build + 截图验证 |
| Not feasible | 明确阻塞点，要求更多视角/更清晰图片/接受风格化/缩小目标 |

## 诚实的边界

- 单张图片看不到背面与隐藏结构；输出必须标明 approximate/stylized/low-poly，不能假装有完整几何。
- 视觉验证是硬门：必须保存并回读截图，生成参考/渲染并排图、语义评分、像素/特征比较与 `diagnose_render.py` 输出；不能拿运行时就绪或结构测试冒充视觉通过。
- gate 通过不等于 3D 真实感；token 成本是工程估算，不是实测基准。

## Related

- [[concepts/image-to-threejs-reconstruction-pipeline]] — 分阶段 sculpt 管线与 gates
- [[references/img2threejs-forge-architecture]] — forge / grimoire / 插件 / 状态机
- [[skills/img2threejs-usage]] — 安装、调用与多会话恢复
- [[concepts/no-llm-hot-path]] — 确定性脚本承担机械工作、模型只做判断的同类原则
- [[concepts/deterministic-agent-memory]] — 可回放证据 vs 概率判断
- [[concepts/agent-operating-system]] — skill 作为 agent 能力层的背景

## Sources

- <https://github.com/img2threejs/img2threejs> — README、SKILL.md、docs/ARCHITECTURE.md、CHANGELOG（2026-12-03 克隆读取，v2.0.1；无本地快照）
