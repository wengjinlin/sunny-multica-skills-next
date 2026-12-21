---
name: aicoding-harness-bootstrap
description: 为由 sf-cli 生成的新框架业务仓叠加 Multica 托管层：检测到 .sunny-harness.json 时绝不重铺骨架，直接调 fw harness sync 保持内核最新、补写 docs/multica-collab.md、并在 AGENTS.md 自由区块追加一行引用；支持首次活库导表。TRIGGER：「建设仓库 harness」「对接 Multica harness」「aicoding-harness-bootstrap」。
metadata:
  author: sunny-next
  version: '3.0'
---

# aicoding-harness-bootstrap：新框架仓库 Multica Harness 对接（零骨架冲突）

> **核心升级**：由 `sf-cli` 生成的 Vue 3 + Java 21 仓库已自带完整 AI Harness v3.0 内核（`AGENTS.md`、`REVIEW.md`、`.claude/hooks/guard_write.py`、`.githooks/pre-commit`、`.mcp.json`、`docs/index.md`、`docs/templates/design-review-template.md`、`docs/human-test-reports/_template.md`、`docs/lessons/index.md`、`.sunny-harness.json`）。本 skill **绝不重铺或覆写内核文件**，彻底消除与 `sf-cli` 的双源冲突。

## 执行流程（全程在当前会话内直接完成）
1. **检出与建分支**：`git fetch origin` → 基于最新 `origin/master` 建 `feature/init-multica-harness`。
2. **检测 `.sunny-harness.json`**：
   - **已存在（标准路径）**：若本机已安装 `fw-cli`，执行 `fw harness sync --repo-root .` 确保底座托管区最新；
   - **不存在**：提醒先通过 `sf-cli` 初始化仓库或补建 `.sunny-harness.json`。
3. **叠加 Multica 协作层（仅增不覆）**：
   - 将 `skeleton/docs/multica-collab.md` 拷贝到仓库 `docs/multica-collab.md`，替换 `{{MR_TARGET_BRANCH}}` 并与 `multica agent list` 对齐 4 角色速查表；
   - 在根目录 `AGENTS.md` 的「本业务系统专属规范」自由区块（`<!-- END SUNNY-HARNESS MANAGED -->` 之后）追加一行：`- Multica 托管协作契约见 [docs/multica-collab.md](docs/multica-collab.md)。`（已存在则幂等跳过）。
4. **首次活库导表与存量老仓只读挂载（按需）**：
   - 若用户已提供开发/测试库连接信息，调用 `aicoding-db-schema-export` 填充 `docs/database/`；否则记入人工待办，禁止手编字段；
   - 若 `.sunny-harness.json` 中 `stranglerMode: true` 且配置了 `legacyRefs`，执行 `fw legacy mount --repo-root .` 完成老后端/老前端稀疏只读挂载（`.legacy-ref/` 已被 `.gitignore` 忽略且受 `guard_write.py` 防写）。
5. **自检与推送**：运行 `fw gate check --repo-root .`（确保 0 违规）→ commit → `git push origin feature/init-multica-harness` → 建 MR 交人工合并。
