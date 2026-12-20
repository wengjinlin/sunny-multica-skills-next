---
name: aicoding-browser-qa-optional
description: 【可选按需】本地浏览器 QA 巡检（已移出默认流水线，不再作为必经关卡）：当本机前后端已启动、人工明确要求对复杂 Vue 3 页面执行自动化浏览器点击巡检时手动触发。只报告不修代码。TRIGGER：「手动跑浏览器QA」「页面浏览器巡检」。
metadata:
  author: sunny-next
  version: '3.0'
---

# aicoding-browser-qa-optional：按需本地浏览器 QA（非必经）

> **v3.0 定位说明**：日常需求验收优先由「后端真 HTTP 集成测试 + OpenAPI 契约 `pnpm api:gen && pnpm typecheck && pnpm build` + 人工测试复盘」闭环，**本技能不挂入默认自动流水线**，避免环境不全反复降级空耗 Token。仅当人工明确触发且本地服务已就绪时使用。

## 前置检查（任一不满足直接中止并告知原因，不退化为代码走读）
1. 确认目标前端 devServer 已在本地可达（如 `http://localhost:5173`，通过 `.env.development` 的 `VITE_BACKEND_ORIGIN` 代理后端 `8080`）；
2. 确认浏览器工具可用（内置浏览器代理或已安装 `gstack`）；若不可用，**直接输出原因并结束**，禁止退化为耗 Token 的全文代码走读。

## 巡检清单（只测核心交互与报错）
1. 打开目标页面，检查 `console` 无新增 Error、`network` 无 4xx/5xx；
2. 覆盖：列表加载、搜索/重置、视图方案切换、新增/编辑弹窗提交校验、导出/导入触发；
3. 输出分级结论（`critical` / `high` / `medium` / `low`）+ 截图路径，不修改业务代码。
