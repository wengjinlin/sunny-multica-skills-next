---
name: aicoding-db-schema-export
description: 活库表结构文档导出（双模通用）：通过内置 scripts/dump_schema.py 连接开发/测试库导出表、列、主键、索引、外键与中文注释，生成或更新 docs/database/ 文档。唯一权威通道，禁止临时手写 SQL 导出。TRIGGER：「导出表结构」「生成数据库文档」「更新 docs/database」「db schema export」。
metadata:
  author: sunny-next
  version: '3.0'
---

# aicoding-db-schema-export：活库数据库表结构文档导出

**铁律**：`docs/database/` 只能通过本 skill 内置的 `scripts/dump_schema.py` 从真实库导出（支持 Oracle / MySQL / PostgreSQL），**禁止手工编造字段或临时手写导表脚本**；密码永不写入文档、命令行历史或评论。

## 执行流程

1. **收集连接参数（优先探测，缺项才问）**：
   - 检查 `backend/src/main/resources/application*.yml`（或根 `src/main/resources/`）与进程环境变量（`DB_TYPE` / `DB_HOST` / `DB_PORT` / `DB_USER` / `DB_SERVICE` / `DB_SCHEMA` / `DB_PASSWORD`）；
   - 若密码不在配置文件中且进程 env 未注入：单机会话直接提示用户当次设置环境变量运行；Multica 场景请用户在网页 env 注入 `DB_PASSWORD` 或由人工运行脚本回传 `schema_dump.json`。
2. **执行导出脚本**：
   ```bash
   python scripts/dump_schema.py --type <oracle|mysql|postgresql> --host <host> --port <port> --user <user> --service <service_or_db> --schema <schema> --out schema_dump.json
   ```
   （密码通过进程环境变量 `DB_PASSWORD` 传入，用完即清理临时 `schema_dump.json`）。
3. **按业务域格式化落盘**：
   - 对照 `docs/architecture/index.md` 的业务域 ↔ 表前缀映射，分域生成 `docs/database/tables/<domain>.md`（杂项进 `_unmapped.md`）；
   - 更新 `docs/database/index.md` 域清单、表数量与生成时间（绝不写入密码本体）。
