# 编排兜底巡检（30 分钟 cron，run_only，Mika）

每 30 分钟巡检本工作区进行中的 change issues，仅处理“上游已完成但编排接力信号漏触发”的卡滞任务：
1. 若 `Architect-PM` 已完成 OpenSpec 产出且无待人工执行的 DDL 阻塞 → 派发给 `Developer`；
2. 若 `Developer` 已完成开发、通过 `fw gate check` 并建好 MR：
   - 评论含 `SKIP_REVIEW`（改动 < 80 行且非高风险）→ 置 `in_review` 通知人工合并；
   - 评论含 `READY_FOR_REVIEW` → 派发给 `Reviewer` 执行 Gate 1 四项语义审查；
3. 若 `Reviewer` 通过 → 置 `in_review` 通知人工合并；若打回（< 2 次）→ 路由回 `Developer` 返工；连续 2 次打回 → `@human-reviewer` 升级人工。
4. 无卡滞任务时静默结束，不发多余评论。
