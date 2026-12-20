---
name: aicoding-human-test-retro
description: 人工测试验证报告复盘归因（双模通用）：增量扫描 docs/human-test-reports/ 未归档报告，按四源证据链（报告 × MR diff × OpenSpec × Gate 证据）逐条归因，产出期报与零冲突教训碎片 docs/lessons/{YYYYMMDD}-{role}-{slug}.md，并将已读报告归档至 archive/。TRIGGER：「复盘人工测试报告」「复盘 human-test-reports」「测试复盘」。
metadata:
  author: sunny-next
  version: '3.0'
---

# aicoding-human-test-retro：人工测试报告复盘归因（双模）

**原则**：`docs/human-test-reports/` 原始报告由人类维护、Agent **绝对只读**（仅在归档时整文件 `git mv`）；只改 `docs/`，禁碰业务代码。

## 执行流程

1. **扫描未读报告**：列出 `docs/human-test-reports/*.md`（排除 `_template.md`、`index.md` 与 `archive/`、`retro/` 子目录）。若为空，静默收工（单机回复「暂无未读报告」）。
2. **Multica 停等检查**：若处于 Multica 模式且存在未合并的 `retro/*` 分支/MR，停止新建并提醒人工先合并上期复盘 MR。
3. **四源证据链归因（仅针对 `⚠️` 问题行）**：
   - 交叉比对：① 报告现象/处置/文件 ② 对应 MR/commit diff ③ `openspec/changes/{id}` 工件 ④ `fw gate check` / 单测覆盖情况；
   - 责任环节枚举：`需求澄清` / `OpenSpec设计` / `Developer实现` / `Gate0规则缺口` / `Reviewer漏审` / `环境配置`；证据不足直接标「证据不足」，**禁止猜测**。
4. **分拣产物（核心判据：「换个项目还会踩吗？」）**：
   - **项目级坑** → 生成零冲突教训碎片 `docs/lessons/{YYYYMMDD}-{role}-{slug}.md`（`role` 取 `architect`/`developer`/`reviewer`/`dockeeper`/`general`）；同类坑第 **2 次** 复发标「建议晋升宪法 / `fw gate check` 规则」；
   - **底座/模板共性缺陷** → 仅记入期报「根治点定位清单」（指出 `sunny-framework` / `sunny-base-web-framework` / `sunny-multica-skills-next` 目标位置），不在业务仓动手；
   - **一次性环境故障** → 仅计数，不沉淀教训。
5. **归档与双模交付**：
   - 写入期报 `docs/human-test-reports/retro/{YYYY-MM-DD}.md`；
   - 将本期已读报告 `git mv` 至 `docs/human-test-reports/archive/{YYYY-MM-DD}/`（目录即游标）；
   - **单机会话**：汇报期报摘要、新增教训碎片与待人工确认晋升项；
   - **Multica 托管**：提交 `retro/{yyyymmdd}` 分支 → push → 创建 MR（MR 描述 = 期报全文），交人审合并即决策。
