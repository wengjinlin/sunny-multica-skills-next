# sunny-multica-skills-next

新一代 **Vue 3（`@sunny-base-web/effects-next`）+ Java 21（`sunny-framework`）** 全栈 AI Harness v3.1 技能与 Multica 编排仓库（与老系统 `sunny-multica-skills` 彻底隔离）。

> **核心理念**：一套平台无关的仓库内核（由 `sf-cli` 生成、`fw harness sync` 无损刷新），原生兼容 **单机会话开发（Antigravity / Claude Code / Codex / Cursor）** 与 **Multica 多 Agent 托管运行**；通过 **4 角色瘦身 + Gate 0 机器 0-Token 门禁 + 取消降级浏览器 QA + MCP 按需查卡片**，将单需求 Token 消耗降低 50%~70%。

---

## 仓库结构

### 1. `skills/` — 双模运行期技能（7 个，单机会话 & Multica 通用）

| 技能 | 定位 | 适用模式 |
| --- | --- | --- |
| `aicoding-fullstack-autopilot` | **工具无关单机全托管编排协议（v3.1）**：固化「需求澄清与 OpenSpec → 后端子 Agent → 全新干净上下文前端子 Agent → Gate 0 机器门禁 → 只读 Reviewer（最多 2 轮自动返工）」闭环，原生适配 Antigravity / Claude Code / Codex / Cursor | 单机多工具全托管（与仓内 `.harness/skills/` 同源） |
| `aicoding-lookup-ui-reference-next` | 前端 UI 选型与避坑薄路由（v3.1）：MCP 优先，无 MCP 时通过 `pnpm ui:card` / `pnpm ui:search` 零依赖直读本地权威卡片，再回退样板页与 `.d.ts` | 单机 + Multica（Architect-PM / Developer / Reviewer） |
| `aicoding-legacy-archaeology` | **存量前后端联合考古与防呆下沉**：`fw legacy mount` 只读挂载老后端/老 Vue 2/老 Vue 3 + 活库导表 + 定向扒取老前端 5 类隐性逻辑并按 A/B/C 下沉至 Java 21 后端与 `starter-form-metadata`，产出 `legacy-analysis.md` | 单机 + Multica（Architect-PM） |
| `aicoding-db-schema-export` | 活库表结构导出：连开发/测试库导出表/列/索引/约束/注释至 `docs/database/`（唯一权威通道，禁止手写连接脚本） | 单机 + Multica（Architect-PM / Developer / 初始化） |
| `aicoding-harness-audit` | 结构文档增量对账：对比 `docs/index.md` 基线 commit 至 `origin/master` 的 diff，同步模块字典/术语/能力表（Multica 走 MR，单机输出 diff/分支） | 单机手动 + Multica 周级 Autopilot（DocKeeper） |
| `aicoding-human-test-retro` | 人工测试报告复盘归因：消费 `docs/human-test-reports/` 未读报告，四源证据链归因并生成零冲突碎片 `docs/lessons/{YYYYMMDD}-{role}-{slug}.md`，复盘后自动归档 | 单机手动 + Multica 周级 Autopilot（DocKeeper） |
| `aicoding-browser-qa-optional` | **可选按需**本地浏览器 QA（已移出默认流水线，不再强制阻塞）；适配 Vite `pnpm dev` + `VITE_BACKEND_ORIGIN`，仅需深度页面巡检时手动触发 | 按需手动触发 |

### 2. `bootstrap/` — Multica 工作区建区脚手架（6 个）

| 脚手架 | 作用 |
| --- | --- |
| `aicoding-workspace-setup` | **一键安装主入口**：断点续传串联 技能入库 → 4 角色 Agent → 项目绑仓 → 编排 Autopilot → 仓库 Harness 对齐（检测到 `.sunny-harness.json` 直接调 `fw harness sync` + 补 `docs/multica-collab.md`） |
| `aicoding-skills-bootstrap` | 从本仓库与 `obra/superpowers` 批量导入 Skills 至 Multica |
| `aicoding-agent-bootstrap` | 批量创建 **4 个精简角色**：`Architect-PM`、`Developer`、`Reviewer`、`DocKeeper`（支持幂等对齐与中文 `@文件` 传参铁律） |
| `aicoding-project-init` | 初始化 Multica 项目并绑定 GitLab/GitHub 仓库 |
| `aicoding-orchestration-bootstrap` | 复现编排层：Mika 接力入口（含 `< 80` 行免独立 Reviewer 快速通道）+ 3 个 Autopilot（30m 兜底巡检 / 周一文档对账 / 周一人工测试复盘） |
| `aicoding-harness-bootstrap` | 仓库 Harness 对接：识别 `sf-cli` 生成的 `.sunny-harness.json`，调 `fw harness sync` 保持内核最新并仅叠加 `docs/multica-collab.md` + 首次活库导表 |

---

## 精简 4 角色主链（对比老 7 角色）

```text
中大型需求（≥80行 / 含DDL / 含鉴权）：
  Architect-PM（OpenSpec + 前端5表人审 + 平铺DDL）
    → Developer（TDD + 真HTTP集成测试 + fw gate check + push/建MR）
    → Reviewer（仅看 git diff 审 Gate 1 四项语义风险，只读不改）

小改动 / Bug 修复（<80行且无DDL/鉴权/保护目录）：
  Developer（TDD + fw gate check + 自检直出 MR，1次冷启动闭环！）

周级异步管家（不阻塞日常交付）：
  DocKeeper（harness-audit 结构文档对账 + human-test-retro 人工测试复盘）
```

---

## 一键建区（Multica）

```bash
# 仅需一次初始导入：打包 bootstrap/aicoding-workspace-setup 为 zip
multica skill import --file aicoding-workspace-setup.zip
multica agent skills add <Mika-ID> --skill-ids <skill-id>
# 随后对 Mika 说「安装工作区」即可全自动串联（仅开头问答 + 中段 1 次网页 env/GitLab 清单 + 结尾人审 MR）
```

## 单机会话直接复用
单机使用 Antigravity / Claude Code / Codex / Cursor 开发由 `sf-cli new ... --frontend vue3` 生成的仓库时，仓库已自带全部 v3.1 内核（`AGENTS.md` / `REVIEW.md` / `.mcp.json` / `.harness/agents/*` / `.harness/skills/aicoding-fullstack-autopilot/` / `fw gate check` 含 `FE-UI-LAYER-01`）；首次克隆执行 `fw harness doctor --fix` 与 `fw harness init --tool <claude|cursor|antigravity|codex>` 即可 10 秒完成对齐；如需全局复用，将本仓库 `skills/` 放入全局技能目录即可。
