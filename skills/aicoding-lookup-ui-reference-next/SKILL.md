---
name: aicoding-lookup-ui-reference-next
description: Vue 3 + Java 21（@sunny-base-web/effects-next + @ui）前端 UI 选型与高频避坑薄路由：优先调用 sunny-web-mcp 的 effects-next/ui-selection-guide 与 effects-next/pitfalls 卡片（单一数据源），不生成业务代码。TRIGGER：写或评审 Vue 3 页面/弹窗/表单/表格/导入导出/附件前，或排错定位时使用。
metadata:
  author: sunny-next
  version: '3.0'
---

# aicoding-lookup-ui-reference-next：Java 21 前端 UI 选型与避坑速查

**定位**：只输出选型/排错结论，**不写业务代码**。所有详细组件 API、三层选型树与 12 条血泪踩坑均唯一维护在前端仓 `@sunny-base-web/mcp` 中（消除双源漂移）。

## 执行步骤（严格按序，省 Token）

1. **优先查 `sunny-web-mcp`**（`.mcp.json` 已预置）：
   - 选型决策：`get_card({ id: "effects-next/ui-selection-guide" })`
   - 排错避坑：`get_card({ id: "effects-next/pitfalls" })`
   - 具体 API：`search_cards({ query: "<组件或Hook关键词>" })` → `get_card({ id })`
2. **仅当当前会话未挂载 `sunny-web-mcp` 时，使用下方精简离线兜底**：
   - **三层选型（命中即停）**：
     1. 标准模块（`@sunny-base-web/effects-next`）：`useList` / `useListTabs` / `useDualList`（传 `pageKey`）、`useExport({ autoPollAsyncTask: true })`、`useImport`、`useFormMetadata`、`useInbox`、`BusinessResumeModal`、`SunnyModal + useForm / useFormTable`；
     2. 封装组件（`@sunny-base-web/ui`）：`SunnyForm`、`SunnyModal`、`SunnyBusinessSearch`、`SunnyCustomizeSelect`、`SunnyUpload`（走 `nextUploadAdapter` 短链）、`useSunnyQueryGrid`、`useSunnyEditGrid`；
     3. Arco 原生兜底（仅上两层未覆盖时）。
   - **硬避坑 6 条**：
     - 严禁导入 `@sunny-base-web/effects`（Java 8 老包）、严禁裸建 `axios`、严禁 `new Function`；
     - `toolbarButtons` 禁用 vxe 保留字 `'export'` / `'import'`（须加域前缀如 `'order/export'`）；
     - `SunnyModal` 用 `:model-value` + `@update:model-value`（禁用 `:visible`），校验失败不关闭用 `:on-before-ok` 返回 `false`；
     - 表单 Schema 与列定义统一放模块 `config.ts` 导出；
     - `SunnyBusinessSearch` 必配 `objectToValueFields`；字典值恒为 string；
     - `nextRequestClient` 已全局报错，业务 `catch` 勿再调 `Message.error()`。
3. **输出格式**（极简 3 行）：
   - `推荐方案：<方案/组件>（来自 <包>）`
   - `理由：<一句话>`
   - `参考卡片：<MCP card id 或文件路径>`
