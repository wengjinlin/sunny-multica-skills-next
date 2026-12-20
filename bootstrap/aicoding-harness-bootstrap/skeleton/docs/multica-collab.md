# Multica 多 Agent 协作契约（`docs/multica-collab.md`）

> 本文件仅在 **Multica 托管运行模式** 下生效；单机会话开发者无需关注本文件。仓库技术宪法见 [AGENTS.md](../AGENTS.md)，审查清单见 [REVIEW.md](../REVIEW.md)。

## 1. 精简 4 角色速查表

| 角色 | 职责 | 触发条件 |
| --- | --- | --- |
| `Architect-PM` | 需求澄清 + OpenSpec 四件套 + 前端 5 表人审 + 平铺 DDL 草案 | 中大型需求首步（小 Bug 可跳过） |
| `Developer` | TDD 全栈编码 + 真 HTTP/契约测试 + `fw gate check` + push 与自动建 MR | 所有代码变更 |
| `Reviewer` | Gate 1 轻量语义审查（只看 `git diff` 审 4 项，只读不改代码） | 仅 ≥ 80 行或涉及 DDL/鉴权/事务/保护目录 |
| `DocKeeper` | 周级异步结构文档对账（`harness-audit`）与人工测试复盘（`human-test-retro`） | 周一定时 Autopilot |

## 2. 分支与 MR 策略
- 所有 Change 在 `feature/{change-id}` 开发并即时 `git push`；
- MR 目标分支：`{{MR_TARGET_BRANCH}}`（保护分支禁直推，MR 一律由人工合并）；
- DDL 永不自动执行：人工在目标库执行后于 issue 评论回执 `@Mika` 解锁下游。

## 3. 变更联动与打回升级
- `Developer` 发现 `design.md` 漏字段 → 评论 `blocked` + `@Mika` 回调 `Architect-PM`，严禁擅自扩边界；
- `Reviewer` 同一任务连续 **2 次打回** → `@human-reviewer` 升级人工裁决；
- 教训统一写入零冲突碎片 `docs/lessons/{YYYYMMDD}-{role}-{slug}.md`。
