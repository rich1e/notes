---
title: img2threejs 架构：forge、grimoire 与插件状态机
category: references
tags: [javascript, ai-agents, codebase-structure, reference]
aliases: [img2threejs architecture, forge grimoire]
sources:
  - "repo:github.com/img2threejs/img2threejs"
summary: >-
  img2threejs 的工程结构：forge 的五个确定性 Python 阶段、grimoire 的按需路由文档、state/next 状态机、材质子管线、img2 插件域，以及纯标准库与 token 成本模型。
valid_from: 2026-12-03
provenance:
  extracted: 0.86
  inferred: 0.12
  ambiguous: 0.02
base_confidence: 0.54
lifecycle: draft
lifecycle_changed: 2026-12-03
tier: supporting
created: 2026-12-03T06:44:28Z
updated: 2026-12-03T06:44:28Z
relationships:
  - target: "[[entities/img2threejs]]"
    type: derived_from
  - target: "[[concepts/image-to-threejs-reconstruction-pipeline]]"
    type: related_to
---

# img2threejs 架构：forge、grimoire 与插件状态机

> 仓库约 7.1 万行 Python（215 个 `.py`）+ 34k SKILL.md + 46k README；`forge/` 是确定性工具，`grimoire/` 是按需路由的参考文档。^[inferred]

## 目录职责

| 路径 | 职责 |
|---|---|
| `bin/img2threejs.mjs` | npm CLI：把 skill 链接进 Hermes / Claude Code / Codex / OpenCode；`install` / `doctor` / `update`；不管理插件 |
| `forge/` | 确定性 Python：intake、spec、build、review、rig、materials、shared |
| `grimoire/` | 路由式知识：intake、character、build、feedback、readiness、review、glossary、scripts |
| `skills/generic-extract-skill.md` | 通用 skill 说明 |
| `integrations/` | `glb_character_pipeline`、`mesh3d`、`vision` 集成 |
| `scripts/` | `capture_threejs_playwright.py`、`character_audit.sh`、CI、issue triage、发布元数据 |
| `docs/` | 架构、安装、插件、材质、spec schema、标准 prompt、token 成本、实验记录 |

## forge 五个阶段

| 阶段 | 代表脚本 | 产出 |
|---|---|---|
| `stage1_intake` | `probe_image.py`、`probe_glb.py`、`extract_pbr_evidence.py`、`material_region_analysis.py` | 图片/GLB 探测、PBR 证据、材质区域 |
| `stage2_spec` | `new_pre_spec_assessment.py`、`new_sculpt_spec.py`、`validate_sculpt_spec.py`、`apply_material_analysis.py` | 复杂度评估、`ObjectSculptSpec`、严格校验 |
| `stage3_build` | `orchestrate_passes.py`、`generate_threejs_factory.py` | 锁定 pass 状态、当前 pass 的工厂代码 |
| `stage4_review` | `make_comparison_sheet.py`、`append_review.py`、`divine_eye.py`、`vlm_gate.py` | 并排比较图、评分与决策、视觉门 |
| `stage5_rig` | `validate_rig_payload.py` 等 | rig payload 校验、`THREE.Skeleton` 绑定 |

`_shared/` 放跨阶段能力：chirality、color metrics、GLB container、material physics、SDF primitives、subdivision、targets 等。`materials/reference.py` 是材质注册表运行时契约。

## 状态机

```bash
python3 forge/state.py init --state .img2threejs/state.json \
  --reference <img> --profile <generic|character|domain> --spec object-sculpt-spec.json
python3 forge/next.py --state .img2threejs/state.json [spec]
python3 forge/state.py mark <step-id> --state <state.json> --evidence <path>
```

- `next.py` 打印当前 step/pass、未完成 mandatory steps、确切下一条命令、`loop/max`；退出码 3 或 `status=stopped` 是硬停。
- 每个完成步骤必须有 evidence；非适用步骤只能 `skipped --reason`，禁止静默省略。
- 纠正次数来自 `reviewHistory`，默认每 pass 3 次、总计 6 次。
- 状态文件只是**可恢复索引**，不授予 pass；spec、render、review、deterministic gates 仍是权威。^[inferred]

## 材质子管线

```text
命名组件区域
  → 验证裁剪 + 观察
  → material-reference.json 解析
  → 参考推导 PBR maps + bounded prior
  → ObjectSculptSpec.materialReference/materialPipeline
  → 生成 material userData 与 color-space-safe maps
  → 多角度 zoom/microscope 截图
  → 逐区域比较 + bounded feedback
  → materialGate + material-pass unlock
```

注册表**不单凭颜色**决定材质；低置信区域保持 `probe` / `request-input`。材质门还检查 UV/map 绑定在 geometry、visual hull、skinning、collision、morph、LOD 变化后是否存活。旧 spec 没有 `materialPipeline` 仍向后兼容。

## 插件域

- `img2` harness（`~/.img2`）管理插件；`img2 add <id> --yes`、`img2 list`、`img2 doctor`、`img2 sync --check`。
- 内置 profile：`generic`、`character`；插件提供 `animated-character`、`cs2` 等。
- 插件贡献：checklist steps、证据收集、spec 增强（quality floors **raise-only**）、阻断式 review gate。
- 缺失 profile（如 `cs2`）会**报错并列出已安装项**，不会静默降级到 generic。
- 插件也可贡献 emission target（GLB 等）；导出是终端变换，不参与建模路径。

## 零依赖与测试

- 所有脚本纯 Python 3.10+ 标准库：无 pip、无 PIL、无 numpy、无 Playwright；PNG 读写用 `struct` + `zlib`。
- 测试：`python3 -m unittest discover -s forge/tests -p 'test_*.py'`；展示仓库 typecheck 需 `IMG2THREEJS_SHOWCASE_ROOT`，否则跳过；`IMG2THREEJS_REQUIRE_SHOWCASE=1` 把跳过变失败。
- 视觉重建还要求截图/参考循环门，结构测试不能替代。

## Token 成本模型

`docs/TOKEN_COST.md` 的估算（非实测）：

| 阶段 | tokens |
|---|---:|
| 确定性脚本 | ~2k–5k |
| 读参考图 | <1k |
| assessment + detail inventory + spec | ~15k–25k |
| 写/改 Three.js factory | ~20k–45k |
| render-review（5–8 轮） | ~30k–70k |
| **单对象总计** | **~80k–180k** |
| 角色 | ~150k–350k |

最大的成本杠杆是 review 轮数；一个 upfront 的好 spec 比任何下游微优化都值钱。

## Related

- [[entities/img2threejs]] — 产品与边界
- [[concepts/image-to-threejs-reconstruction-pipeline]] — 管线原则与 gates
- [[skills/img2threejs-usage]] — 安装与运行
- [[concepts/no-llm-hot-path]] — 确定性脚本承担机械工作

## Sources

- <https://github.com/img2threejs/img2threejs> — docs/ARCHITECTURE.md、docs/TOKEN_COST.md、forge/、grimoire/（2026-12-03 克隆读取）
