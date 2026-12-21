---
name: aicoding-workspace-setup
description: Vue 3 + Java 21（AI Harness v3.0）新 Multica 工作区一键安装：断点续传串联技能入库 → 精简 4 角色创建 → 项目绑仓 → 编排层 → 仓库 Multica Harness 叠加（复用 sf-cli 内核零冲突）。TRIGGER：「安装工作区」「一键安装」「workspace setup」。
metadata:
  author: sunny-next
  version: '3.0'
---

# aicoding-workspace-setup：一键安装工作区（v3.0 精简版）

**执行者**：Mika（全程在当前会话直接执行，不开子 issue；支持断点续传，幂等跳过已完成阶段）。

## 8 阶段时序
```text
① 一轮问答 ─→ ② 自动拉技能 ─→ ③ 自动建 4 角色 ─→ ④ 唯一人工网页窗口（GitLab + env）
                                                          │ 用户回复「完成」
                                                          ↓
⑧ 人审 MR ←─ ⑦ 叠加 Multica Harness + 建 MR ←─ ⑥ 编排层 ←─ ⑤ 建项目绑仓
```

### 各阶段要点
- **① 一轮问答**：收集项目名、仓库 URL、MR 目标分支、是否需要首次活库导表（默认只问缺项）。
- **② 拉技能**：按 [`references/pull-repo-skills.md`](references/pull-repo-skills.md) 拉取 `sunny-multica-skills-next` + `obra/superpowers`（`test-driven-development`），并给 Mika 补挂 5 个 bootstrap skill + `aicoding-db-schema-export`。
- **③ 建 4 角色**：调用 `aicoding-agent-bootstrap` 创建 `Architect-PM`、`Developer`、`Reviewer`、`DocKeeper`。
- **④ 人工窗口**：渲染 [`references/human-checklist.md`](references/human-checklist.md) 等用户回复「完成」，以 `multica repo add/checkout` 幂等验通。
- **⑤ 建项目**：调用 `aicoding-project-init`。
- **⑥ 编排层**：调用 `aicoding-orchestration-bootstrap`（配好 Mika `< 80` 行快速通道 + 3 个 Autopilot）。
- **⑦ 叠加 Harness**：调用 `aicoding-harness-bootstrap`（识别 `.sunny-harness.json` → `fw harness sync` → 若 `stranglerMode: true` 且配置 `legacyRefs` 则 `fw legacy mount` → 叠加 `docs/multica-collab.md` → `fw gate check` → push 建 MR）。
- **⑧ 人审收尾**：汇报全部 UUID、缺失待办与 MR 链接，人审合并即上线。
