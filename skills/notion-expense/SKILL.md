---
name: notion-expense
description: |
  Notion 支出记账技能，直接通过 Notion API 写入支出记录，无需 QClaw 集成连接。
  触发场景：用户提到记账、支出、花费、消费、花了、记一笔、expense 等。
  支持批量记账（一次提多条支出）。
  Keywords: 记账, 支出, 花费, 消费, expense, 日用, 餐饮, 房贷, 车贷, 保险.
---

# Notion 支出记账

## 核心配置

```
API Key 文件:  C:\Users\huang\.qclaw\workspace\.notion_key
API Version:   2025-09-03
Base URL:      https://api.notion.com/v1
```

### 数据库 & Data Source ID

| 名称 | database_id | data_source_id |
|------|-------------|----------------|
| 支出/消费 | `f03d7545-3ac9-485c-9d08-7cf8ab9901e2` | `a8ea1ed0-3e69-4e17-8244-ca26213f90d7` |
| 支出类别 | `e5abc314-bb05-4d0f-ba94-96981791592c` | `34a08838-6f10-4d15-8d87-3512798b6938` |
| 月度报表 | `007793c4-0787-476d-8c93-b6899a0b5f75` | `ab579c13-1daf-4996-876d-131c4fe7b3c0` |
| 年度报表 | `a79bd2a8-3900-4b22-9723-6b4846b6d2d5` | `8d77fa94-a8f4-4fe2-ae5b-98e02220a9d0` |

### 缓存文件（workspace 根目录）

| 文件 | 用途 |
|------|------|
| `.notion_expense_cache.json` | 月度/年度报表 page ID 缓存 |

## 支出数据库属性

支出数据库 (`f03d7545`):

| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 支出项目 | title | 是 | 描述 |
| 金额 | number | 是 | 数值 |
| 记账日期 | date | 是 | YYYY-MM-DD |
| 支出类别 | relation | 是 | 关联支出类别 |
| 月度报表 | relation | 是 | 关联月度报表 |
| 年度 | relation | 是 | 关联年度报表 |
| 说明 | rich_text | 否 | 备注 |

## 类别映射（完整，硬编码）

```json
{
  "赡养老人": "99ac159a-c2d9-4d9f-8661-fe4f4462cee3",
  "老人": "99ac159a-c2d9-4d9f-8661-fe4f4462cee3",
  "商业保险": "bf66d0c4-f1fe-47f5-b1dd-adc2f2d9e44c",
  "保险": "bf66d0c4-f1fe-47f5-b1dd-adc2f2d9e44c",
  "旅行": "16d640a3-1980-4120-a977-d0058cb56240",
  "旅游": "16d640a3-1980-4120-a977-d0058cb56240",
  "五险一金": "5a6046d6-6d2c-4226-9510-cffb42fdfa59",
  "日用": "0562b826-af8d-469f-9d55-b5b2a23b3e18",
  "日用百货": "0562b826-af8d-469f-9d55-b5b2a23b3e18",
  "日用品": "0562b826-af8d-469f-9d55-b5b2a23b3e18",
  "汽车": "6616d69b-a1fd-4e48-91b2-437c109cb9c0",
  "车": "6616d69b-a1fd-4e48-91b2-437c109cb9c0",
  "加油": "6616d69b-a1fd-4e48-91b2-437c109cb9c0",
  "停车": "6616d69b-a1fd-4e48-91b2-437c109cb9c0",
  "房子": "5ff64b24-5a4f-4362-9a9f-6a0778c27fe2",
  "房贷": "5ff64b24-5a4f-4362-9a9f-6a0778c27fe2",
  "房租": "5ff64b24-5a4f-4362-9a9f-6a0778c27fe2",
  "物业": "5ff64b24-5a4f-4362-9a9f-6a0778c27fe2",
  "水电": "5ff64b24-5a4f-4362-9a9f-6a0778c27fe2",
  "孩子": "8f6ba3bf-832b-40cb-87e5-3906b792392a",
  "教育": "8f6ba3bf-832b-40cb-87e5-3906b792392a",
  "学费": "8f6ba3bf-832b-40cb-87e5-3906b792392a",
  "党费": "c163fec4-2216-4ad4-b2d3-a4f75ec2057c",
  "账单": "ae596377-78ad-4884-97ef-58092bb487cb",
  "话费": "ae596377-78ad-4884-97ef-58092bb487cb",
  "网费": "ae596377-78ad-4884-97ef-58092bb487cb",
  "餐饮": "3cfa51c6-6924-4c82-9aa1-839c9784b7b2",
  "餐饮美食": "3cfa51c6-6924-4c82-9aa1-839c9784b7b2",
  "吃饭": "3cfa51c6-6924-4c82-9aa1-839c9784b7b2",
  "外卖": "3cfa51c6-6924-4c82-9aa1-839c9784b7b2",
  "运动": "44162778-88e2-4f73-8950-9551e147602a",
  "运动健康": "44162778-88e2-4f73-8950-9551e147602a",
  "健身": "44162778-88e2-4f73-8950-9551e147602a",
  "医疗": "27eba6a0-968b-4b2c-aded-f5e1af89d556",
  "看病": "27eba6a0-968b-4b2c-aded-f5e1af89d556",
  "药": "27eba6a0-968b-4b2c-aded-f5e1af89d556",
  "人情": "c1e73a6f-a995-43d7-898c-370f551abf14",
  "人情往来": "c1e73a6f-a995-43d7-898c-370f551abf14",
  "红包": "c1e73a6f-a995-43d7-898c-370f551abf14",
  "礼金": "c1e73a6f-a995-43d7-898c-370f551abf14"
}
```

## 快速记账流程（3步）

### Step 1: 解析输入

从用户消息提取：项目名、金额、日期（默认今天）、说明（可选）。

匹配类别：遍历上方映射表的关键词，最长匹配优先（如"日用百货"优先于"日用"）。
未匹配到则用 `contains` 查询支出类别 data source（`34a08838`），找到后追加到映射表。

### Step 2: 获取报表 ID（带缓存）

1. 读缓存文件 `.notion_expense_cache.json`，格式：
   ```json
   {"months":{"202604":"33456268-399e-814e-81a1-e81d7b269820"},"years":{"2026":"2da56268-399e-81a1-ad51-c3caff114335"}}
   ```
2. 命中当前月/年则直接使用
3. 未命中则查询：
   - 月度：filter `{"property":"标题","title":{"equals":"YYYYMM"}}`，data_source `ab579c13`
   - 年度：filter `{"property":"年度","title":{"equals":"YYYY"}}`，data_source `8d77fa94`
4. 更新缓存文件

### Step 3: 创建记录

```powershell
$key = (Get-Content "C:\Users\huang\.qclaw\workspace\.notion_key" -Raw).Trim()
$utf8 = New-Object System.Text.UTF8Encoding($false)
$body = @{
    parent = @{database_id = "f03d7545-3ac9-485c-9d08-7cf8ab9901e2"}
    properties = @{
        "支出项目" = @{title = @(@{text = @{content = "<项目>"}})}
        "金额" = @{number = <金额>}
        "记账日期" = @{date = @{start = "<YYYY-MM-DD>"}}
        "支出类别" = @{relation = @(@{id = "<类别ID>"})}
        "月度报表" = @{relation = @(@{id = "<月度报表ID>"})}
        "年度" = @{relation = @(@{id = "<年度ID>"})}
    }
} | ConvertTo-Json -Depth 5 -Compress

$tmp = "C:\Users\huang\.qclaw\workspace\_ne_tmp.json"
$out = "C:\Users\huang\.qclaw\workspace\_ne_out.json"
[System.IO.File]::WriteAllText($tmp, $body, $utf8)
& curl.exe -s -X POST "https://api.notion.com/v1/pages" `
  -H "Authorization: Bearer $key" `
  -H "Notion-Version: 2025-09-03" `
  -H "Content-Type: application/json" `
  -d "@$tmp" -o $out
Get-Content $out -Raw
Remove-Item $tmp, $out -Force -ErrorAction SilentlyContinue
```

成功返回 `"object":"page"` + page id。

## 安全与隐私规则（强制，不可绕过）

### 数据访问最小化

1. **只读记账所需的属性**：查询数据库时，仅请求和返回记账流程必需的字段（项目、金额、日期、类别名、报表标题），不得主动拉取或暴露无关字段
2. **禁止遍历数据库**：不得无差别 query 全部记录或翻页遍历所有页，查询必须有明确的 filter 条件（按类别名 contains、按标题 equals）
3. **禁止访问其他数据库**：只允许操作上方"数据库 & Data Source ID"表中列出的 4 个数据库，不得尝试 search 或 retrieve 其他未列出的 Notion 资源

### 写入限制

4. **只允许新建（POST /pages）**：本技能唯一允许的写操作是通过支出数据库创建新记录
5. **禁止修改**：不得调用 PATCH 更新任何既有 page 的属性，除非用户明确说"改一下"、"修改"、"编辑"等并指明具体哪条记录
6. **禁止删除**：不得调用 DELETE 或 archive 任何既有记录，即使用户要求也需二次确认并告知操作不可逆
7. **禁止新建关联实体**：不得在支出类别、月度报表、年度报表数据库中创建新 page；找不到时提示用户手动在 Notion 中添加

### 凭据安全

8. **API Key 仅限记账 API 调用**：不得将 Key 用于非记账目的（如访问其他 workspace、读取与财务无关的页面）
9. **不得在对话中输出完整 API Key**：日志/回复中只显示调用结果，不泄露凭证

## 关键规则

1. **不新建**：类别、月度报表、年度报表仅查询已有记录，找不到时提示用户
2. **清理临时文件**：每次 curl 后删除 `_ne_tmp.json` / `_ne_out.json`
3. **PowerShell UTF-8**：必须用 `UTF8Encoding($false)` 写 JSON 临时文件，避免 BOM 导致 API 报错
4. **批量记账**：多条支出复用同一 exec 调用，共享 key 和缓存读取，顺序 POST
