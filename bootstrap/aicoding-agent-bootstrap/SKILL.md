---
name: aicoding-agent-bootstrap
description: 按 agents/ 配置文件批量创建或幂等对齐 Multica 精简 4 角色（Architect-PM / Developer / Reviewer / DocKeeper），遵循中文 @文件 传参铁律防 GBK 乱码。TRIGGER：「创建角色 agent」「同步 4 角色」「aicoding-agent-bootstrap」。
metadata:
  author: sunny-next
  version: '3.0'
---

# aicoding-agent-bootstrap：批量创建/对齐精简 4 角色 Agent

读取 `agents/*.md`（`Architect-PM.md`、`Developer.md`、`Reviewer.md`、`DocKeeper.md`），逐个创建或幂等同步指令、Skill 与 MCP。

## 中文传参铁律（防 Windows/GBK 乱码）
凡含中文的 CLI 参数（`--instructions` / `--description`），一律写入 UTF-8 临时文件并经 `multica_call.py` 以 `@文件` 传参，用完即删：
```python
import subprocess, sys
args = [open(a[1:], 'rb').read().decode('utf-8') if a.startswith('@') else a for a in sys.argv[1:]]
r = subprocess.run(['multica'] + args, capture_output=True, text=True, encoding='utf-8')
print(r.returncode); print((r.stdout or '')[:2000])
if r.returncode: print((r.stderr or '')[-800:])
```

## 执行步骤
1. `multica runtime list --output json` 取可用 `runtime-id`；`multica agent list --output json` 取 `Mika` UUID（替换 `{{MIKA_ID}}`）与现有 agent 名单。
2. 逐个解析 `agents/*.md`：
   - **已存在**：更新 `--instructions @instr.tmp`、`skills set` 对齐技能清单、更新 `--mcp-config-file`；其余字段（model/env 等）保持现状；
   - **不存在**：执行 `agent create` + `skills add` + `--mcp-config-file`；
   - 单个缺失 skill 只记入待办不中断批处理；`## 自定义 env` 整理为人类网页配置清单（agent 永不代写 env）。
3. 输出 4 角色 UUID 汇总表、缺失 skill 清单与人类 env 配置清单。
