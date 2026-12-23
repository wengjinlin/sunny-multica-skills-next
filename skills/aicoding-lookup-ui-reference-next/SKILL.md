---
name: aicoding-lookup-ui-reference-next
description: Vue 3 + Java 21（@sunny-base-web/effects-next + @ui）前端 UI 选型与高频避坑薄路由：优先调用 sunny-web-mcp，未挂载 MCP 时通过 pnpm ui:card / pnpm ui:search 零依赖直读本地权威卡片，不生成业务代码。TRIGGER：写或评审 Vue 3 页面/弹窗/表单/表格/导入导出/附件前，或排错定位时使用。
metadata:
  author: sunny-next
  version: '3.1'
---

# aicoding-lookup-ui-reference-next：Java 21 前端 UI 选型与避坑速查（v3.1）

**定位**：只输出选型/排错结论，**不写业务代码**。所有详细组件 API、三层选型树与 12 条血泪踩坑均唯一维护在前端仓 `@sunny-base-web/mcp` 中（消除双源漂移）。

## 执行步骤（严格按三层回退链，严禁凭记忆猜 API）

1. **第 1 层（优先，已挂载 `sunny-web-mcp`）**：
   - 选型决策：`get_card({ id: "effects-next/ui-selection-guide" })`
   - 排错避坑：`get_card({ id: "effects-next/pitfalls" })`
   - 具体 API：`search_cards({ query: "<组件或Hook关键词>" })` → `get_card({ id })`
2. **第 2 层（未挂载 MCP 时，100% 跨工具本地 CLI 直读，与 MCP 输出一字不差）**：
   在 `frontend/` 目录运行终端命令（无需配置任何 MCP）：
   ```bash
   pnpm ui:card effects-next/ui-selection-guide
   pnpm ui:card effects-next/pitfalls
   pnpm ui:search <组件或Hook关键词>
   pnpm ui:card <card-id>
   ```
   > 若存量仓 `package.json` 尚未执行 `fw harness sync` 补齐 `ui:*` 脚本，直接运行 `pnpm exec sunny-mcp card effects-next/ui-selection-guide`。
3. **第 3 层（强类型真相源与离线速查，编码前必读样板）**：
   - 必读仓库样板：`frontend/src/views/orders/index.vue`、`config.ts`、`components/OrderFormModal.vue` 及 `node_modules/@sunny-base-web/{effects-next,ui}` 的 `.d.ts`；
   - **三层选型（命中即停，Gate 0 `FE-UI-LAYER-01` 强拦截降级手写）**：
     1. 标准模块（`@sunny-base-web/effects-next`）：`useList` / `useListTabs` / `useDualList`（传 `pageKey`）、`useExport({ autoPollAsyncTask: true })`、`useImport`、`useFormMetadata`、`useInbox`、`BusinessResumeModal`、`useForm` / `useFormTable`；
     2. 封装组件（`@sunny-base-web/ui`）：`Modal`（导出名 `Modal`，推荐 `v-model` + `:on-before-ok`）、`SunnyForm`/`useSunnyForm`、`SunnyBusinessSearch`、`SunnyCustomizeSelect`、`SunnyUpload`（走 `nextUploadAdapter` 短链）、`SunnyTimeline`、`useSunnyQueryGrid`、`useSunnyEditGrid`；
     3. Arco/vxe 原生兜底（仅上两层均无法覆盖时，且须在文件前 20 行写明 `// @harness-ui-fallback: <具体业务原因>` 接受 Gate 1 Reviewer 复核）。
   - **硬避坑 6 条**：
     - 严禁导入 `@sunny-base-web/effects`（Java 8 老包）、严禁裸引/裸建 `axios`、严禁 `new Function`；
     - `toolbarButtons` 禁用 vxe 保留字 `'export'` / `'import'`（须加域前缀如 `'order/export'`）；
     - 弹窗外壳强制用 `import { Modal } from '@sunny-base-web/ui'`，校验失败不关闭优先用 `:on-before-ok` 返回 `false`；
     - 表单 Schema 与列定义统一放模块 `config.ts` 导出；
     - `SunnyBusinessSearch` 必配 `objectToValueFields`；字典值恒为 string；
     - `nextRequestClient` 已全局报错，业务 `catch` 勿再调 `Message.error()`。
4. **输出格式**（极简 3 行）：
   - `推荐方案：<方案/组件>（来自 <包>）`
   - `理由：<一句话>`
   - `参考卡片：<MCP card id / CLI 命令或样板路径>`
