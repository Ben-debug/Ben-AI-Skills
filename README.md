# Ben-AI-Skills

OpenClaw AI 助手的配置文件和技能模板。

## 文件说明

| 文件 | 说明 |
|------|------|
| `SOUL.md` | AI 助手人格定义 |
| `IDENTITY.md` | AI 助手身份设定 |
| `AGENTS.md` | 工作规范与行为指南 |
| `USER.md` | 用户偏好模板（已脱敏） |
| `TOOLS.md` | 本地工具笔记模板 |
| `HEARTBEAT.md` | 心跳任务配置 |
| `skills/notion-expense/SKILL.md` | Notion 记账技能模板（ID 已替换为占位符） |

## 使用方法

1. Clone 本仓库
2. 将文件复制到你的 OpenClaw workspace 目录
3. 替换 `<YOUR_XXX>` 占位符为你自己的实际值
4. 在 `USER.md` 中填写你的偏好信息

## ⚠️ 注意

- 所有个人隐私信息（API Key、数据库 ID、个人记忆等）已从此仓库中移除
- 请勿将包含真实凭证的文件推送到公开仓库
- `.notion_key`、`MEMORY.md`、`memory/` 等文件已在 `.gitignore` 中排除
