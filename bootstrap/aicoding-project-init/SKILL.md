---
name: aicoding-project-init
description: 初始化 Multica 项目并绑定代码仓库（GitLab/GitHub 集成验证 + multica repo add/checkout + 建项目绑仓）。TRIGGER：「初始化 Multica 项目」「绑定项目仓库」「aicoding-project-init」。
metadata:
  author: sunny-next
  version: '3.0'
---

# aicoding-project-init：初始化 Multica 项目并绑定仓库

1. 确认项目名与仓库 URL（若已由 `aicoding-workspace-setup` 收集则直接复用）；
2. 幂等验证仓库可达：`multica repo add <REPO_URL>` + `multica repo checkout <REPO_URL>`；
3. 检查 `multica project list --output json`，同名项目不存在则按 `project.md` 模板创建并绑定仓库资源，返回 `project UUID`。
