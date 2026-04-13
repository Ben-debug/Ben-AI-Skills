---
name: notion-expense
description: |
  Notion 支出记账技能，直接通过 Notion API 写入支出记录。
  触发场景：用户提到记账、支出、花费、消费、花了、记一笔、expense 等。
  支持批量记账（一次提多条支出）。
  Keywords: 记账, 支出, 花费, 消费, expense, 日用, 餐饮, 房贷, 车贷, 保险.
---

# Notion 支出记账

> **使用前需替换：** 将下方所有 `<YOUR_XXX>` 占位符替换为你自己的 Notion 数据库 ID。

## 核心配置

```
API Key 文件:  <YOUR_WORKSPACE>/.notion_key
API Version:   2025-09-03
Base URL:      https://api.notion.com/v1
```

### 数据库 & Data Source ID

| 名称 | database_id | data_source_id |
|------|-------------|----------------|
| 支出/消费 | `<YOUR_EXPENSE_DB_ID>` | `<YOUR_EXPENSE_DS_ID>` |
| 支出类别 | `<YOUR_CATEGORY_DB_ID>` | `<YOUR_CATEGORY_DS_ID>` |
| 月度报表 | `<YOUR_MONTHLY_DB_ID>` | `<YOUR_MONTHLY_DS_ID>` |
| 年度报表 | `<YOUR_YEARLY_DB_ID>` | `<YOUR_YEARLY_DS_ID>` |

### 缓存文件（workspace 根目录）

| 文件 | 用途 |
|------|------|
| `.notion_expense_cache.json` | 月度/年度报表 page ID 缓存 |

## 支出数据库属性

支出数据库:

| 属性 | 类型 | 必填 | 说明 |
|------|------|------|------|
| 支出项目 | title | 是 | 描述 |
| 金额 | number | 是 | 数值 |
| 记账日期 | date | 是 | YYYY-MM-DD |
| 支出类别 | relation | 是 | 关联支出类别 |
| 月度报表 | relation | 是 | 关联月度报表 |
| 年度 | relation | 是 | 关联年度报表 |
| 说明 | rich_text | 否 | 备注 |

## 类别映射（示例，需替换为你自己的 ID）

```json
{
  "日用": "<YOUR_CATEGORY_PAGE_ID>",
  "日用百货": "<YOUR_CATEGORY_PAGE_ID>",
  "餐饮": "<YOUR_CATEGORY_PAGE_ID>",
  "餐饮美食": "<YOUR_CATEGORY_PAGE_ID>",
  "运动": "<YOUR_CATEGORY_PAGE_ID>",
  "运动健康": "<YOUR_CATEGORY_PAGE_ID>",
  "医疗": "<YOUR_CATEGORY_PAGE_ID>",
  "旅行": "<YOUR_CATEGORY_PAGE_ID>",
  "房贷": "<YOUR_CATEGORY_PAGE_ID>",
  "车贷": "<YOUR_CATEGORY_PAGE_ID>",
  "保险": "<YOUR_CATEGORY_PAGE_ID>",
  "人情": "<YOUR_CATEGORY_PAGE_ID>"
}
```

> 提示：用 Notion API 查询你的支出类别数据库，获取每个类别的 page_id，填入映射表。
> 支持别名映射（如"日用"和"日用百货"指向同一 ID）。

## 快速记账流程（3步）

### Step 1: 解析输入

从用户消息提取：项目名、金额、日期（默认今天）、说明（可选）。

匹配类别：遍历映射表的关键词，最长匹配优先（如"日用百货"优先于"日用"）。
未匹配到则用 `contains` 查询支出类别 data source，找到后追加到映射表。

### Step 2: 获取报表 ID（带缓存）

1. 读缓存文件 `.notion_expense_cache.json`，格式：
   ```json
   {"months":{"202604":"<MONTHLY_PAGE_ID>"},"years":{"2026":"<YEARLY_PAGE_ID>"}}
   ```
2. 命中当前月/年则直接使用
3. 未命中则查询：
   - 月度：filter `{"property":"标题","title":{"equals":"YYYYMM"}}`
   - 年度：filter `{"property":"年度","title":{"equals":"YYYY"}}`
4. 更新缓存文件

### Step 3: 创建记录

```powershell
$key = (Get-Content "<YOUR_WORKSPACE>/.notion_key" -Raw).Trim()
$utf8 = New-Object System.Text.UTF8Encoding($false)
$body = @{
    parent = @{database_id = "<YOUR_EXPENSE_DB_ID>"}
    properties = @{
        "支出项目" = @{title = @(@{text = @{content = "<项目>"}})}
        "金额" = @{number = <金额>}
        "记账日期" = @{date = @{start = "<YYYY-MM-DD>"}}
        "支出类别" = @{relation = @(@{id = "<类别ID>"})}
        "月度报表" = @{relation = @(@{id = "<月度报表ID>"})}
        "年度" = @{relation = @(@{id = "<年度ID>"})}
    }
} | ConvertTo-Json -Depth 5 -Compress

$tmp = "<YOUR_WORKSPACE>/_ne_tmp.json"
$out = "<YOUR_WORKSPACE>/_ne_out.json"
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

1. **只读记账所需的属性**：查询数据库时，仅请求和返回记账流程必需的字段，不得主动拉取或暴露无关字段
2. **禁止遍历数据库**：不得无差别 query 全部记录或翻页遍历所有页，查询必须有明确的 filter 条件
3. **禁止访问其他数据库**：只允许操作上方"数据库 & Data Source ID"表中列出的数据库，不得尝试 search 或 retrieve 其他未列出的 Notion 资源

### 写入限制

4. **只允许新建（POST /pages）**：本技能唯一允许的写操作是通过支出数据库创建新记录
5. **禁止修改**：不得调用 PATCH 更新任何既有 page 的属性，除非用户明确说"改一下"、"修改"等
6. **禁止删除**：不得调用 DELETE 或 archive 任何既有记录，即使用户要求也需二次确认
7. **禁止新建关联实体**：不得在支出类别、月度报表、年度报表数据库中创建新 page；找不到时提示用户手动在 Notion 中添加

### 凭据安全

8. **API Key 仅限记账 API 调用**：不得将 Key 用于非记账目的
9. **不得在对话中输出完整 API Key**：日志/回复中只显示调用结果，不泄露凭证

## 关键规则

1. **不新建**：类别、月度报表、年度报表仅查询已有记录，找不到时提示用户
2. **清理临时文件**：每次 curl 后删除 `_ne_tmp.json` / `_ne_out.json`
3. **PowerShell UTF-8**：必须用 `UTF8Encoding($false)` 写 JSON 临时文件，避免 BOM 导致 API 报错
4. **批量记账**：多条支出复用同一 exec 调用，共享 key 和缓存读取，顺序 POST
