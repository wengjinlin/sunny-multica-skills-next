# 拉取本仓库与外部技能清单（`aicoding-workspace-setup` 阶段 ②）

1. 浅克隆 `https://github.com/wengjinlin/sunny-multica-skills-next.git`（分支 `main`）：
   - 遍历 `skills/*/` 与 `bootstrap/*/` 下每个含 `SKILL.md` 的子目录，打包为 zip 并执行 `multica skill import --file <zip>`。
2. 浅克隆 `https://github.com/obra/superpowers.git`（分支 `main`）：
   - 导入 `skills/test-driven-development`（Developer TDD 依赖）。
3. 追加挂载给 Mika：`aicoding-skills-bootstrap`、`aicoding-agent-bootstrap`、`aicoding-project-init`、`aicoding-orchestration-bootstrap`、`aicoding-harness-bootstrap`、`aicoding-db-schema-export`。
4. 清理临时目录；单个导入失败只记入终局报告，不中断流程。
