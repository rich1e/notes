---
title: Trek 插件系统（Addon System）
category: concepts
tags:
  - addon
  - extensibility
  - feature-flags
  - system-architecture
sources:
  - "_raw/_archived/trek.md (Gitingest export, 2026-07-02)"
created: 2026-07-02T00:00:00Z
updated: 2026-12-23T02:03:52Z
summary: Trek 的插件系统允许管理员按需启用/禁用功能模块，每个插件有独立的数据库表、API 路由和前端组件，通过 addons 表中的 enabled 标志控制。
tier: supporting
lifecycle: reviewed
lifecycle_changed: 2026-08-03
lifecycle_reason: "auto-promoted by wiki-lint --consolidate: age>30d, confidence>0.7"
base_confidence: 0.80
provenance:
  extracted: 0.80
  inferred: 0.20
  ambiguous: 0.00
relationships:
  - target: "[[projects/trek/trek]]"
    type: related_to
  - target: "[[projects/trek/concepts/architecture-overview]]"
    type: related_to
  - target: "[[projects/trek/concepts/mcp-server]]"
    type: related_to
snapshots:
  - "[[_raw/_archived/trek.md|trek]]"
---

# Trek 插件系统（Addon System）

> 核对基准：源快照根 `package.json` 的 `version` 为 **3.1.4**（Gitingest 2026-07-02）；插件清单以 `seedAddons()` 的 `defaultAddons` 为准。

Trek 采用**插件（Addon）架构**将可选功能模块化。管理员可在管理面板的 **Admin > Addons** 页面按需启用或禁用插件。

## 内置插件列表

`seedAddons()` 写入 10 个默认插件，另有一次迁移补入 `memories`（显示名 **Photos**），合计 11 个：

| id | 显示名 | 功能 | 类型 | 默认启用 | sort_order |
|---|---|---|---|---|---|
| `packing` | Lists | 行李清单 + 待办事项（含模板、成员分配、可选行李追踪） | trip | 是 | 0 |
| `budget` | Costs | 费用追踪，含分摊和结算（谁欠谁）、多货币 | trip | 是 | 1 |
| `documents` | Documents | 行程/地点/预订的文件附件 | trip | 是 | 2 |
| `collab` | Collab | 群聊、笔记、投票、每日出行确认 | trip | 是 | 6 |
| `memories` | Photos | 照片集成（由迁移补入，不在 `defaultAddons` 里） | trip | 否 | 7 |
| `vacay` | Vacay | 个人假期规划，含日历、100+ 国家假日、结转追踪 | global | 是 | 10 |
| `atlas` | Atlas | 已访问国家世界地图、愿望清单、旅行统计、连续追踪 | global | 是 | 11 |
| `mcp` | MCP | 通过 OAuth 2.1 将 Trek 暴露给 AI 助手（150+ 工具，30 个资源） | integration | 否 | 12 |
| `naver_list_import` | Naver List Import | 从共享的 Naver Maps 列表导入地点 | trip | 是 | 13 |
| `airtrail` | AirTrail | 连接自托管 AirTrail 实例，把航班导入并同步到预订 | integration | 否 | 14 |
| `journey` | Journey | 杂志风格旅行日志，含条目、照片（Immich/Synology）、地图、心情 | global | 否 | 35 |

## 数据库实现

插件配置存储在 `addons` 表：

```sql
CREATE TABLE addons (
  id TEXT PRIMARY KEY,          -- 如 'mcp', 'atlas', 'collab'
  name TEXT NOT NULL,
  description TEXT,
  type TEXT NOT NULL DEFAULT 'global',
  icon TEXT DEFAULT 'Puzzle',
  enabled INTEGER DEFAULT 0,    -- 0=禁用, 1=启用
  config TEXT DEFAULT '{}',     -- JSON 配置
  sort_order INTEGER DEFAULT 0
);
```

插件的数据库表（如 `vacay_plans`、`collab_notes`、`collab_polls` 等）在 schema 初始化时始终创建，但只有插件启用后才能通过 API 访问。^[inferred]

## Guard 模式

后端通过专用 Guard 实施插件门控：

- `server/src/nest/journey/journey-addon.guard.ts` — Journey 插件门控
- `server/src/nest/integrations/airtrail-addon.guard.ts` — AirTrail 插件门控

Guard 在请求到达 Controller 之前检查 `addons` 表的 `enabled` 状态，插件未启用时返回 `404` 或 `403`。

## MCP 插件感知

MCP 服务器是插件感知的：当插件被启用/禁用时：
1. 所有活跃 MCP 会话失效
2. 用户需重新建立 MCP 连接
3. 新会话只注册当前已启用插件对应的工具

## 前端插件感知

前端通过 `addonStore.ts` 管理插件状态，组件在渲染前检查插件是否启用。Navbar、设置页等 UI 元素会根据插件状态动态显示/隐藏相应入口。

## 相关页面

- [[projects/trek/trek]] — 项目概览（功能列表）
- [[projects/trek/concepts/architecture-overview]] — 整体架构
- [[projects/trek/concepts/mcp-server]] — MCP 插件详解
