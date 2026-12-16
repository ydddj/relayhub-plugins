# `analytics_dashboard` 使用指南（v2.1.0）

## 1. 安装与启用
1. 在 RelayHub 控制台「插件中心」安装并启用「多维统计大盘与告警报表（`analytics_dashboard`）」。
2. 启用后，插件会自动挂载：
   - `notify_hook` 只读采样钩子（对业务通知零阻断、零改写）；
   - `analytics_report_sync` 定时任务（默认每 5 分钟同步一次监控大盘数据，并检查日报/周报推送计划）；
   - 独立可视化大盘页面：`/api/admin/plugins/analytics_dashboard/ui/`（需管理员登录鉴权）。

## 2. 配置项说明
| 配置键 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `enabled` | `switch` | `true` | 是否开启只读统计采样 |
| `timezone_offset_minutes` | `number` | `480` | 本地时区偏移分钟（`480` = UTC+8） |
| `retention_days` | `number` | `30` | 按天聚合统计滚动保留天数（1-90） |
| `retention_hours` | `number` | `48` | 按小时聚合统计滚动保留小时数（6-168） |
| `report_route_id` | `route_select` | `""` | 日报/周报推送目标路由；留空则仅更新大盘不推送 |
| `daily_report_enabled` | `switch` | `false` | 是否启用每日告警日报 |
| `daily_report_time` | `text` | `"09:00"` | 日报触发时间（本地 `HH:MM`） |
| `weekly_report_enabled` | `switch` | `false` | 是否启用每周告警周报 |
| `weekly_report_weekday` | `select` | `"1"` | 周报触发星期（`1`=周一 .. `7`=周日） |
| `weekly_report_time` | `text` | `"09:30"` | 周报触发时间（本地 `HH:MM`） |
| `critical_keywords` | `textarea` | `P0,CRITICAL,...` | 严重/高危级别匹配词典 |
| `warning_keywords` | `textarea` | `P1,WARN,...` | 警告级别匹配词典 |
| `recovery_keywords` | `textarea` | `RESOLVED,恢复,...` | 恢复级别匹配词典（最高优先级） |
| `category_keywords` | `textarea` | `数据库,磁盘,...` | 业务分类标签统计词典 |

## 3. 大盘功能与报表导出
- **KPI 概览与多维纯 SVG 图表**：支持切换 `近 24 小时` / `近 7 天` / `近 30 天` 趋势视图，悬停柱体查看该时段各级别明细；内置 Top 路由堆叠条形图与告警级别环形图。
- **演示数据预览**：首次安装尚无历史采样时，可点击顶栏「演示数据」预览完整图表效果（纯内存演示，不写入宿主状态）。
- **CSV / JSON 导出**：
  - 点击「导出 CSV」下载含 24h 小时桶、30d 天桶、Top 路由与业务分类的结构化报表；所有单元格均经过防电子表格公式注入转义（`=`, `+`, `-`, `@`, `\t`, `\r` 前缀自动加单引号并按 RFC 4180 引号转义）。
  - 点击「导出 JSON」下载完整结构化 JSON 快照，便于二次分析或归档。

## 4. 安全与隐私承诺
- 插件**绝不持久化**原始通知正文、原始标题、图片/跳转链接、Webhook URL 或任何密钥凭据；
- 即使路由标识意外包含 URL 或令牌，也会在入库前通过 `[REDACTED_URL]` 与 `[REDACTED]` 彻底脱敏；
- `state.json` 严格以 `0600` 权限落盘并拒绝符号链接。
