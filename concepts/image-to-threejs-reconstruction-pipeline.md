---
title: 图像到程序化 Three.js 的分阶段重建管线
category: concepts
tags: [javascript, ai-agents, design-patterns, concept]
aliases: [image to threejs pipeline, staged sculpting pipeline]
sources:
  - "repo:github.com/img2threejs/img2threejs"
summary: >-
  从一张参考图重建可动画 Three.js 模型的分阶段管线：适用性 → 评估 → ObjectSculptSpec → 锁定 pass 生成 → 几何门 → 渲染色觉复核 → 自纠；核心是「脚本强制执行，模型只做视觉判断」。
valid_from: 2026-12-03
provenance:
  extracted: 0.72
  inferred: 0.25
  ambiguous: 0.03
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-12-03
tier: supporting
created: 2026-12-03T06:44:28Z
updated: 2026-12-03T06:44:28Z
relationships:
  - target: "[[entities/img2threejs]]"
    type: derived_from
  - target: "[[references/img2threejs-forge-architecture]]"
    type: related_to
---

# 图像到程序化 Three.js 的分阶段重建管线

[[entities/img2threejs]] 的核心不是“让模型一次性写个 Three.js 场景”，而是一条**分阶段、带门禁、可自纠**的 sculpt 管线：把机械验证交给确定性脚本，把模型 token 只花在视觉判断与代码上。

## 管线顺序

```text
参考图
  → 适用性探测（probe / suitability）
  → Pre-Spec Assessment：object/character/hybrid、复杂度、qualityContract
  → ObjectSculptSpec：组件层级、材质、光照、pivots/sockets/colliders
  → 校验：strict-quality、chirality、detailInventory
  → 锁定 pass 生成：
      blockout → structural → form → material → surface → lighting → interaction → optimization
  → 几何门（渲染之前）
  → 浏览器渲染 + 截图 + 并排比较图
  → 确定性 review + agent 视觉评分
  → 自纠：continue / refine-spec / refine-code / request-input / stop
  → 从组件树推导 rig，绑定 SkinnedMesh
```

违反顺序的代价很高：**几何门必须在浏览器之前**。bald patch、自交、手性错误都能在点上检测；先渲染再发现，等于浪费一整个 pass。^[inferred]

## 「脚本强制执行，模型只做判断」

这是整条管线的经济学基础：

- Python 脚本（纯标准库、零依赖）负责：图片探测、复杂度评估、spec 校验、PBR 证据提取、比较图打包、pass 状态、review 记录。
- 脚本**从不给视觉打分**；模型的 token 只用于“看一张并排图，决定 pass/fail”和写代码。
- 代码生成器**只输出当前解锁的 pass**，不重生成整个模型；每个迭代都小而有界。
- strict-quality 在代码生成前拦截过浅 spec，避免“渲染一个从开始就欠定义的东西”。

这与 [[concepts/no-llm-hot-path]] 同构：确定性部分不进模型上下文，模型只处理不可确定的部分。^[inferred]

## 门禁不是装饰

几个能说明设计意图的具体门：

| 门 | 判据 | 为什么 |
|---|---|---|
| 路由 | 置信度 < 0.82 → `request-input` | 不猜“这是武器还是角色” |
| 内部差异 | 必须在剪影内部测量 | 剪影 IoU 只覆盖约 11% 的 figure cells，删掉脸也能得 0.8803^[ambiguous] |
| 手性 | 每个 `-l`/`-r` 必须是镜像，不是旋转 | 旋转保持手性，两个轴取负会得到同一只手两次 |
| 头皮暴露 | 硬门，几何阶段先跑 | 秃块在内部，轮廓指标看不见 |
| 曲线 | `swept_arc_gate` | 直锥体也能占据大致正确的剪影 |
| 材质 | 逐区域比较 + UV/贴图绑定存活检查 | 颜色不能单独决定材质身份 |

`divine_eye.py` 是确定性优先，VLM 只是最后一层且不在硬门失败时咨询。^[inferred]

## 自纠决策

每个 pass 结束只能选一个动作：`continue`、`refine-spec`、`refine-code`、`request-input`、`stop`。

- `refine-spec`：spec 错了/太浅——重新校验，不要用代码绕过。
- `refine-code`：spec 正确但几何/材质/光照不匹配。
- 默认每 pass 最多 3 次纠正、总计 6 次；达到上限是硬停，不能靠对话记忆继续。

状态由 `forge/state.py` 的 JSON 清单承载；`next.py` 报告下一步、证据状态与 loop 计数。对话上下文可丢弃，状态文件是本地权威。^[inferred]

## 代价与张力

- **门禁越细，维护成本越高**：21k+ 行 Python、几十个门；新域要写插件与专属 review gate。
- **视觉判断仍是主观最后一公里**：确定性门能抓住可测量错误，但“像不像”最终由 agent vision 决定。
- **单图信息不足**：背面、遮挡、材质微观结构不可见；管线只能标低置信或请求更多视角，不能凭空补全。
- **成本模型是估算**：`TOKEN_COST.md` 给出约 80k–180k tokens/对象、角色 150k–350k，但明确不是实测基准。

## Strongest Objection

这套管线可能**过度工程化**：对简单物体，几十个 gate 与 spec 层级的成本远高于收益；而对真正复杂的角色，agent vision 的评分又未必比人眼可靠。所谓“脚本强制、模型判断”只是把主观性推迟到最后一层，并没有消除它。

> test: 取一个简单物体（如一个纯色球），比较完整管线与“直接让模型写 50 行 Three.js”的总 token、迭代次数与最终相似度；若简单物体上管线不划算，应明确适用范围而不是默认全量。

## Open Questions

- gate 阈值（0.82、内部差异阈值、纠正上限）是如何校准的？是否有跨对象/跨模型的稳定性数据？
- 多视角 visual hull 在只有一张图时是否反而制造虚假精度？
- 域插件（cs2、character）的 review gate 能否泛化到新品类，还是每个品类都要重写？

## Related

- [[entities/img2threejs]] — 实现与产品边界
- [[references/img2threejs-forge-architecture]] — forge/grimoire/插件/状态机
- [[skills/img2threejs-usage]] — 安装与运行
- [[concepts/no-llm-hot-path]] — 确定性脚本承担机械工作
- [[concepts/deterministic-agent-memory]] — 证据可回放 vs 概率判断

## Sources

- <https://github.com/img2threejs/img2threejs> — SKILL.md、docs/ARCHITECTURE.md、docs/TOKEN_COST.md（2026-12-03 克隆读取）
