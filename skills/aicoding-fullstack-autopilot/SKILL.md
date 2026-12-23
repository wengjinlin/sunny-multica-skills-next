---
name: aicoding-fullstack-autopilot
description: Sunny AI Harness v3.1 工具无关单机全托管编排 Skill：固化「需求澄清与 OpenSpec → 后端子 Agent → 前端干净上下文子 Agent → Gate 0 机器门禁 → 只读 Reviewer（最多 2 轮自动返工）」闭环，原生适配 Antigravity / Claude Code / Codex / Cursor 等任意 AI 工具。TRIGGER：「全托管开发」「按 v3.1 流程开发」「autopilot」「新建全栈模块」「迁移老模块」。
metadata:
  author: sunny-next
  version: '3.1'
---

# aicoding-fullstack-autopilot：单机全托管全栈编排协议（工具无关）

**核心原则**：
1. 开发者只需参与 **阶段 0（需求澄清 & OpenSpec 确认）**；确认开工后进入**全自动托管闭环**，中途无需人工干预。
2. **上下文物理隔离**：后端、前端、只读审查分属独立子 Agent，避免单会话 40W+ Token 膨胀导致前端遗忘 `@sunny-base-web/effects-next` / `@ui`。
3. **磁盘产物交接**：严禁子 Agent 之间靠长对话复述需求，全部通过 `openspec/`、`backend/target/openapi.json`、`git diff`、`fw gate check` 日志交接。
4. **严格工具中立**：本 Skill 只声明抽象角色与阶段契约，具体子 Agent 派生按当前 AI 工具能力自动映射到 L1 / L2 / L3。

---

## 快速通道判定（防过度仪式化）

先对照仓库根 `REVIEW.md §0` 判断变更规模：
- **小改动**（纯文档 / 纯单测 / 预计改动 `< 80` 行，且不涉及新页面、DDL、鉴权、事务、保护目录）：允许单步直接完成实现 + 实跑 `fw gate check` + 对应单测/构建 + 3 行自检交付，**无需强拆多子 Agent**。
- **中大型全栈 / 新页面 / 存量迁移 / 高风险改动**：**必须**执行下方 5 阶段全托管闭环。

---

## 5 阶段全托管状态机

### 阶段 0：需求澄清与 OpenSpec 落盘（唯一人机交互点）
1. 扮演 `.harness/agents/orchestrator.md`，**严禁在本阶段或后续直接编写业务源码**。
2. 若 `.sunny-harness.json` 中 `stranglerMode: true` 或涉及存量老系统迁移：
   - 派生只读子 Agent 加载 `.harness/agents/archaeologist.md`，产出 `openspec/changes/{change-id}/legacy-analysis.md`。
3. 生成 `openspec/changes/{change-id}/{proposal.md, specs.md, design.md, tasks.md}`（前端页面附 `docs/templates/design-review-template.md` 5 表人审；`tasks.md` 禁预写完整代码）。
4. 仅就业务模糊点一次性向开发者澄清；待开发者确认开工后，自动执行阶段 1 → 4。

### 阶段 1：后端开发（全自动，跳过条件：纯前端改动）
- 派生**全新独立子 Agent**，首段注入 `.harness/agents/backend-dev.md` + `openspec/changes/{change-id}/` 路径。
- **退出硬条件**：`cd backend && mvn -B verify`（独立后端仓为 `mvn -B verify`）退出码 `0`，且 `backend/target/openapi.json` 已更新。

### 阶段 2：前端开发（全自动，物理隔离全新上下文；跳过条件：纯后端改动）
- 派生**全新独立子 Agent**（严禁复用后端子 Agent 会话），首段注入 `.harness/agents/frontend-dev.md` + `openspec/changes/{change-id}/` 路径。
- **强制前序**：`pnpm api:gen` → 按三层回退链（MCP → `pnpm ui:card` → 样板页/`.d.ts`）输出每页面 3 行 UI 选型结论 → 拆分 `config.ts` 用 `@effects-next`/`@ui` 编码。
- **退出硬条件**：`cd frontend && pnpm typecheck && pnpm build` 退出码 `0`。

### 阶段 3：Gate 0 全栈机器门禁（全自动，0-Token）
- 在仓库根目录执行：
  ```bash
  fw gate check --repo-root . --change <change-id>
  ```
- 若返回非 0（如触发 `FE-UI-LAYER-01` 底座 UI 降级拦截、裸 `axios`、DDL 非平铺等）：
  - 将精确报错原样回传对应 `backend-dev` 或 `frontend-dev` 子 Agent 整改，重跑对应构建与 `fw gate check` 直至全绿。

### 阶段 4：Gate 1 独立只读审查与自动返工闭环（全自动，熔断上限 2 轮）
- 派生**严格只读**独立子 Agent，注入 `.harness/agents/reviewer.md`，传入：`openspec/changes/{change-id}/` 路径 + Gate 0 实证结果（含 `FE-UI-FALLBACK-AUDIT` 豁免清单）+ `git diff`。
- 判定分支：
  - **`PASS`**：进入最终交付，向开发者汇总变更清单、实证命令结果与审查结论。
  - **`REJECT`**（存在高置信度阻断项，或滥用 `@harness-ui-fallback:`）：
    - 若当前返工轮次 `< 2`：按打回项归属（`[BACKEND]`/`[FRONTEND]`）自动派回对应 `dev` 子 Agent 整改 → 重跑构建与阶段 3 Gate 0 → 重新派生只读 `reviewer` 复审；
    - 若第 2 轮复审仍 `REJECT`：**触发防死循环熔断**，立即停止自动循环，将具体分歧、证据与修改建议完整呈报开发者拍板。

---

## 跨 AI 工具三级适配映射

| 工具能力等级 | 代表工具 | 执行映射 |
| --- | --- | --- |
| **L1：原生支持动态 Subagent** | Antigravity、Claude Code、Codex、Cursor 等 | 主 Agent 直接调用工具内置子 Agent 原语，将 `.harness/agents/<role>.md` 全文或路径作为子 Agent 首段角色指令；`archaeologist` 与 `reviewer` 显式使用只读模式 |
| **L2：支持仓库声明式 Subagent** | Claude Code（`.claude/agents/*.md`）、Cursor（`.cursor/rules/`） | 运行 `fw harness init --tool <name>` 从 `.harness/agents/*.md` 一键生成薄适配文件，直接按角色名委派 |
| **L3：无子 Agent 能力的单会话工具（兜底）** | 轻量 IDE 插件 / 单会话模型 | 严禁跳过阶段顺序：进入前端前必须重新完整阅读 `.harness/agents/frontend-dev.md` 并执行 `pnpm ui:card effects-next/ui-selection-guide`；提交前强制执行 `fw gate check` 与 `REVIEW.md` 逐条自检 |
