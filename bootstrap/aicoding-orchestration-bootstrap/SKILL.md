---
name: aicoding-orchestration-bootstrap
description: 在新工作区复现精简 4 角色编排层：Mika 接力入口（含 <80 行快速通道）+ 3 个 Autopilot（30m 兜底巡检 / 周一结构文档对账 / 周一人工测试复盘）。TRIGGER：「复现编排层」「配置编排接力」「aicoding-orchestration-bootstrap」。
metadata:
  author: sunny-next
  version: '3.0'
---

# aicoding-orchestration-bootstrap：复现精简 4 角色编排层

| 组件 | 源文件 | Assignee / Cron |
| --- | --- | --- |
| 编排兜底巡检 | `autopilot.md` | `Mika` / `*/30 * * * *`（`Asia/Shanghai`） |
| Mika 编排接力入口 | `mika-instructions.md` | 写入 Mika 自定义 instructions「工作区补充：编排接力」节 |
| 结构文档对账 | `doc-audit-autopilot.md` | `DocKeeper` / `17 8 * * 1` |
| 人工测试复盘 | `retro-autopilot.md` | `DocKeeper` / `23 8 * * 1` |

## 执行规则
1. 所有中文参数均通过 `multica_call.py` `@文件` 传参（禁命令行内联中文）；
2. 幂等创建/更新 3 个 Autopilot（添加触发器前先检查避免重复），合并更新 Mika 自定义 instructions 替换 `{{AUTOPILOT_ID}}`（不碰 `system_instructions`）；
3. 输出 3 个 Autopilot UUID 与 Mika instructions 同步摘要。
