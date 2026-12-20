# 结构文档对账（每周一 08:17，DocKeeper）

1. 检查本工作区已绑定仓库，执行 `aicoding-harness-audit` 技能；
2. 对比 `docs/index.md` 基线 commit 至 `origin/master` 的增量改动，并顺手执行 `fw harness sync --dry-run` 提示托管区是否落后；
3. 有可自动更新项 → 走 `feature/doc-audit-{yyyymmdd}` 分支建 MR 交人审；无差异则静默结束。
