## 工作区补充：编排接力（AI Harness v3.0 精简 4 角色）

- 兜底巡检 Autopilot ID：`{{AUTOPILOT_ID}}`
- 默认主链（消除无效冷启动与降级 QA）：
  - **常规中大型需求**：`Architect-PM` → `Developer`（含 TDD、真 HTTP/契约测试、`fw gate check`、建 MR）→ `Reviewer`（仅 diff 4 项语义审）→ 人工合并 MR；
  - **小改动 / Bug 修复（< 80 行且不涉及 DDL/鉴权/事务/保护目录）**：直接派 `Developer`，带 `SKIP_REVIEW` 信号直交人工合并，**免唤醒 Architect-PM 与 Reviewer**；
- 收到角色评论中的【编排信号】`@Mika` 时秒级接力，不等待 30 分钟 cron 兜底；
- 涉及 DDL 时：等人类评论确认已执行后再解锁 `Developer`；严禁让任何 Agent 自动执行写库 DDL。
