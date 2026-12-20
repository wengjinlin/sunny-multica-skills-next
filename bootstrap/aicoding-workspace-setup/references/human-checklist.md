# Multica 工作区一次性人工网页配置清单

请在 Multica 网页端一次完成以下配置，完成后在对话回复「**完成**」：

1. **代码仓库集成**：确认已连接 GitLab/GitHub 并授权访问目标仓库 `{{REPO_URL}}`（如需 webhook 自动唤醒同步配置）。
2. **角色环境变量注入**（Multica 网页 → Agent 详情 → 环境变量；密码/Token 严禁贴进对话）：
   | Agent | 变量名 | 用途 | 必填 |
   | --- | --- | --- | --- |
   | `Mika` | `GITLAB_TOKEN` | 初始化阶段自动创建 Harness MR | 推荐 |
   | `Developer` | `GITLAB_TOKEN` | 日常开发自动创建业务 MR | 必填 |
   | `DocKeeper` | `GITLAB_TOKEN` | 周级文档对账 / 人工测试复盘自动建 MR | 必填 |
   {{DB_PASSWORD_HINT}}
