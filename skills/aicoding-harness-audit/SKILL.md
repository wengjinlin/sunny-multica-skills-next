---
name: aicoding-harness-audit
description: 结构文档增量对账（双模通用）：对比 docs/index.md 登记的基线 commit 至 origin/master 的变更 diff，识别模块字典/能力表/隐性约定/数据库文档漂移；Multica 场景自动提 MR，单机会话直接输出对账清单或本地分支修改。TRIGGER：「文档对账」「结构文档同步」「harness 审计」「harness audit」。
metadata:
  author: sunny-next
  version: '3.0'
---

# aicoding-harness-audit：结构文档增量对账（双模）

**定位**：文档漂移第二道防线（第一道为同一 Change 随行更新）。**只改 `docs/` 文档，严禁修改任何业务代码。**

## 执行流程

1. **读基线**：读取 `docs/index.md`「结构文档同步状态」表的基线 commit。
   - 若为空（首次运行）：登记基线 = 当前 `origin/master`（或 `origin/main`）HEAD 后收工，不追溯全量历史。
2. **拉取增量 diff**：
   ```bash
   git fetch origin
   git log --name-only --oneline <基线>..origin/master
   ```
3. **按变更信号映射对账目标**：
   - `pom.xml` / `package.json` 依赖变动 → 核对 `.sunny-harness.json` 与 `docs/capabilities.md` / `docs/frontend-capabilities.md`（建议顺手执行 `fw harness sync --dry-run` 检查托管区是否落后）；
   - 新增/重命名 `controller` / `entity` / `views/` → 核对 `docs/architecture/index.md` 模块定位字典；
   - `db/ddl/**/*.sql` 变更 → **只提醒人工**执行 `aicoding-db-schema-export` 重生成受影响域表文档，不代连生产/测试库；
   - 枚举 / 字典常量变动 → 提醒核对 `docs/product/index.md` 状态机。
4. **双模输出**：
   - **单机会话**：在对话输出精简对账表（需自动更新项 / 待人工确认项），用户确认后直接落盘并更新 `docs/index.md` 基线；
   - **Multica 托管（DocKeeper Autopilot）**：
     - 若已存在未合并的 `feature/doc-audit-*` 分支/MR → 幂等跳过，不重复建；
     - 无可自动更新项 → 静默结束不刷评论；
     - 有可自动项 → 建 `feature/doc-audit-{yyyymmdd}` 分支更新文档与新基线 → push → 经 GitLab/GitHub API（JSON body 文件传参）建 MR 交人审。
