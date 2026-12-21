---
name: aicoding-legacy-archaeology
description: 存量系统前后端联合考古与防呆逻辑下沉（双模通用）：自动挂载只读老后端与老 Vue 2 / Vue 3 前端仓（.legacy-ref/）、调用活库导表刷新真实 Schema、定向扫描老前端 5 类隐性业务/防呆逻辑并按 A/B/C 三类分流下沉至 Java 21 后端与 starter-form-metadata，产出中立的 legacy-analysis.md 交由 Developer 纯净编码。TRIGGER：「老代码考古」「绞杀分析」「迁移老模块」「提取老前端逻辑」「legacy archaeology」。
metadata:
  author: sunny-next
  version: '3.0'
---

# aicoding-legacy-archaeology：存量老仓联合考古与逻辑下沉

> **适用前提**：业务仓 `.sunny-harness.json` 中 `stranglerMode: true`（或涉及跨老系统取数/绞杀迁移老模块）。  
> **角色铁律**：**仅由 `Architect-PM`（或单机规划阶段）执行深度考古**；`Developer` 严禁在 `.legacy-ref/` 内自由漫游，彻底隔断老代码风格传染与 Token 爆炸。

---

## 1. 只读挂载老仓与刷新活库 Schema（禁止猜表结构）
1. **挂载老前后端参考仓**：执行 `fw legacy mount --repo-root .`（单机通过 `.sunny-harness.local.json` 建立零拷贝目录联接；Multica 容器自动对 `.sunny-harness.json` 的 `legacyRefs` 执行 `--depth 1 --sparse` 稀疏浅克隆并复用缓存，需拉最新老提交时加 `--refresh`）。
   - 支持同时挂载 `legacy-backend`、`legacy-web-vue3`、`legacy-web-vue2`；`.claude/hooks/guard_write.py` 物理禁写 `.legacy-ref/**`。
2. **刷新活库表结构**：严禁相信老代码仓里的过期表文档或老 Entity！检查 `docs/database/index.md` 导出时间，若涉及的老表缺失或过旧，必须先通过 `aicoding-db-schema-export`（`dump_schema.py`）直连开发/测试库导出最新真实表结构。

---

## 2. 前后端联合定向扫描（严禁漏掉老前端隐性防呆）
1. **扫老后端（`.legacy-ref/legacy-backend/`）**：仅定位目标模块的 Controller / Service / Mapper / SQL，提取业务校验、状态流转、事务边界、权限码与依赖表/外部接口。
2. **扫老前端（`.legacy-ref/legacy-web-vue2/` 或 `legacy-web-vue3/`）— 定向抓 5 个高危藏逻辑点**：
   - `rules` / `validator` / `beforeSubmit` / `handleSave`（提交前跨字段校验、默认值补全）
   - `watch` / `computed` / `@change`（字段联动、自动算值、显隐与只读切换）
   - `v-if` / `disabled` / 按钮权限判断（单据状态机与越权防呆）
   - `confirm` / `MessageBox` / `Modal.confirm`（带前置业务条件的弹窗阻断）
   - `api/*.js` 请求组装层（老前端硬编码传参或暗改字段值之处）

---

## 3. 老前端隐性逻辑三类分流铁律（业务逻辑 100% 后端落盘）

| 分类 | 老前端隐性逻辑特征 | 新架构强制落点 |
| --- | --- | --- |
| **A 类：业务校验 / 状态机 / 算值 / 越权防呆** | 跨字段校验、按状态禁改禁删、前端算金额/税额、提交硬塞默认值、仅靠隐藏按钮防越权 | **必须下沉 Java 21 后端 Domain/Service** + 标准错误码 + 单测兜底（确保 OpenAPI 与 MCP 调用同样受保护） |
| **B 类：动态显隐 / 必填 / 只读 / 字段联动** | 按单据类型/状态/审批节点切换字段显隐、只读或必填 | **优先落盘后端 `starter-form-metadata` 规则引擎**（DAG 无环联动 + 写前非法字段剥离） |
| **C 类：纯交互体验（UX）** | 防连点 loading、危险操作二次确认、未保存离开提醒、输入格式即时反馈 | **留在新 Vue 3 前端**（防重提交由后端叠加 `@RepeatSubmit` 双保险） |

---

## 4. 必须产出：`openspec/changes/{change-id}/legacy-analysis.md`
文件须精炼（建议 ≤ 120 行），包含 4 张紧凑清单，随后写入 `design.md` 与 `tasks.md` 交接给 `Developer`：
1. **老模块业务语义与状态机**（已去除 `c_`/`n_` 命名、`C_STOREMETHOD`、老响应壳等历史债）；
2. **《老前端隐性逻辑下沉清单》**：`| 老前端位置 (文件:行号) | 原始防呆/业务逻辑 | 分流类别 (A/B/C) | 新架构落点 |`；
3. **涉及老表写权与防腐层策略**：
   - 高频/丑字段/多表关联只读老表 → 规划平铺视图 DDL `V{YYYYMMDDHHmm}__create_v_legacy_<module>.sql`（全中文注释，经 `fw ddl export` 随正常发版上库）；
   - 偶发简单只读老表 → 登记 `sf.legacy.co-db.readonly-tables`，后端收口于 `infra/legacy/readonly/`；
   - 需调老模块写操作 → 后端封装 `infra/legacy/client/LegacyXxxClient`（**严禁新前端直调老 Java 8 接口**）；
   - 接管写权表 → 同步登记到 `docs/strangler-migration-guide.md` 文末台账；
4. **前端搬迁指引**：若来源为老 Vue 3 页面，给出精确的 `.legacy-ref/legacy-web-vue3/.../*.vue` 路径（供 `Developer` 复用 `<template>` 并删除已下沉后端的重业务逻辑）；若来源为老 Vue 2 页面，明确标注**零复用 UI、按 `@sunny-base-web/ui` + `@effects-next` 全新重写**。
