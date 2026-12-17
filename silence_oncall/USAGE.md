# `silence_oncall` 使用指南（v2.3.0）

## 1. 安装与启用

1. 在 RelayHub 管理台进入 **插件中心**，从官方插件商店安装 **静默排班与值班分派（`silence_oncall` v2.3.0）**（或上传对应架构的 `.tar.gz` 并核对 64 位 SHA-256 校验值）。
2. 点击 **启用插件**。
3. 点击插件卡片上的 **排班与静默日历** 按钮，打开独立可视化管理页面（`/api/admin/plugins/silence_oncall/ui/`）。

## 2. 配置项说明

| 配置键 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `enabled` | `boolean` | `true` | 全局总开关；关闭后所有通知直接放行 |
| `timezone_offset_minutes` | `number` | `480` | 本地时区相对 UTC 的分钟偏移（`480` = UTC+8 上海时区，范围 `-720..=840`） |
| `bypass_keywords` | `string` / `string[]` | `"P0,CRITICAL,紧急,宕机"` | 紧急穿透关键词（逗号或换行分隔，大小写不敏感） |
| `mark_bypass_title` | `boolean` | `true` | 触发紧急穿透时是否在标题前标注 `[紧急穿透] ` |
| `quiet_rules` | `JSON Array` | `[]` | 周期性静默规则数组 |
| `maintenance_windows` | `JSON Array` | `[]` | 一次性维护窗口数组 |
| `oncall_enabled` | `boolean` | `true` | 放行通知时是否自动注入当前值班人信息 |
| `rotation_mode` | `"daily"` \| `"weekly"` | `"weekly"` | 值班轮换周期 |
| `rotation_start_date` | `string` | `"2026-01-01"` | 轮换起始日期（`YYYY-MM-DD`，按配置时区） |
| `oncall_title_template` | `string` | `"[值班: {name}] "` | 标题前缀模板，支持 `{name}`、`{contact}`、`{user_id}`、`{note}` |
| `oncall_content_template` | `string` | `"\n\n---\n当前值班：{name}（{contact}）"` | 正文追加模板，留空则不追加 |
| `oncall_members` | `JSON Array` | `[]` | 值班成员列表 |
| `oncall_overrides` | `JSON Array` | `[]` | 临时顶班覆盖列表（起止日期均包含） |

## 3. 规则配置示例

### 3.1 周期性跨午夜静默规则

```json
[
  {
    "id": "weekday-night",
    "name": "工作日夜间静默",
    "enabled": true,
    "days": [1, 2, 3, 4, 5],
    "start": "23:00",
    "end": "07:00",
    "route_patterns": ["ops-*", "nonprod-*"],
    "keyword_filters": []
  }
]
```

> 说明：`days` 使用 ISO 星期（`1` = 周一 … `7` = 周日）。跨午夜规则（`start > end`）在次日清晨段会自动匹配前一天的星期设置；边界为左闭右开 `[start, end)`，即 `07:00` 整点起立即恢复放行。

### 3.2 一次性维护窗口

```json
[
  {
    "id": "db-upgrade-20261220",
    "name": "主库例行维护",
    "enabled": true,
    "start_at": "2026-12-20 02:00",
    "end_at": "2026-12-20 04:00",
    "route_patterns": ["prod-db"],
    "reason": "PostgreSQL 小版本升级"
  }
]
```

### 3.3 值班轮换与临时顶班

```json
{
  "rotation_mode": "weekly",
  "rotation_start_date": "2026-12-14",
  "oncall_members": [
    { "name": "张三", "contact": "138****0001", "user_id": "zhangsan", "note": "基础设施" },
    { "name": "李四", "contact": "138****0002", "user_id": "lisi", "note": "应用运维" }
  ],
  "oncall_overrides": [
    {
      "id": "holiday-ov",
      "start_date": "2026-12-24",
      "end_date": "2026-12-26",
      "name": "王五",
      "contact": "138****0003",
      "user_id": "wangwu",
      "note": "节假日顶班"
    }
  ]
}
```

## 4. 容错与安全机制

- **Fail-Open 容错**：若手动编辑导致某段 JSON 规则格式错误，插件不会崩溃也不会误吞关键告警，而是自动跳过异常段落并通过监控项 `silence_oncall:status` 上报 `warning` 级别的配置告警。
- **零密钥落盘**：本地统计文件（`$RELAYHUB_PLUGIN_DATA_DIR/state.json`）采用排他文件锁 + 临时文件原子替换 + `0600` 权限 + 防符号链接保护，且对记录的标题摘要自动执行敏感凭据脱敏与截断。
