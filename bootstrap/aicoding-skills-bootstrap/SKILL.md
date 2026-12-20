---
name: aicoding-skills-bootstrap
description: 从 GitHub/GitLab 仓库（默认 sunny-multica-skills-next + obra/superpowers）批量打包导入技能至 Multica 技能库（zip 通道保证附带脚本与参考完整）。TRIGGER：「拉取技能」「导入 skills」「aicoding-skills-bootstrap」。
metadata:
  author: sunny-next
  version: '3.0'
---

# aicoding-skills-bootstrap：批量导入 Skills

读取 `sources.md` 清单，浅克隆目标仓库后对每个技能目录（含 `SKILL.md` 及附带 `scripts/`、`agents/`、`references/`、`skeleton/`）打 zip 并执行 `multica skill import --file <zip>`（同名覆盖更新）。单个失败只记待办不中断批处理。
