# `silence_oncall` — 静默排班与值班分派插件（v2.1.0）

RelayHub v2 官方插件，将复杂的**周期性静默规则（含跨午夜窗口）**、**一次性维护日历**、**紧急关键词穿透**与**值班轮换分派**能力解耦到独立插件中，保持 RelayHub Core 轻量、专注。

## 核心能力

- **周期性静默窗口（Quiet Rules）**：按星期（周一至周日）与 `HH:MM` 时间段屏蔽非紧急通知，原生支持跨午夜窗口（如 `23:00`–`07:00`），并支持按路由通配符（`prod-*`）与关键词精细过滤。
- **一次性维护窗口（Maintenance Windows）**：针对发版、数据库迁移、网络割接等场景设置起止时间（支持 RFC3339 或配置时区下的 `YYYY-MM-DD HH:MM`），到期自动恢复。
- **紧急穿透白名单（Bypass Keywords）**：标题或正文命中高危关键词（默认 `P0,CRITICAL,紧急,宕机`，大小写不敏感）时强制穿透静默与维护窗口，并可选在标题自动标注 `[紧急穿透]`。
- **值班轮换与临时顶班（On-Call Rotation）**：支持按天（`daily`）或按周（`weekly`）轮换，支持指定日期区间临时顶班覆盖；放行通知时按模板自动注入当前值班人信息。
- **监控中心巡检（`oncall_status_sync`）**：每 300 秒向 RelayHub 监控中心上报当前值班人、生效中的静默/维护窗口、未来 24 小时即将开始的维护计划以及今日/累计拦截与放行统计。
- **独立可视化管理界面（`/api/admin/plugins/silence_oncall/ui/`）**：100% 自托管、零外链，提供静默规则编辑器、维护日历、值班顺序调整、未来 14 天排班日历预览以及本地交互式规则模拟器（Dry-Run）。

## 插件元数据

- **插件 ID**：`silence_oncall`
- **版本**：`2.1.0`
- **最低宿主版本**：RelayHub `>= 2.0.0`（Plugin API v2）
- **运行时**：`command`（纯 Rust 静态逻辑，零 OpenSSL 依赖）
- **声明能力**：`notify_hook`、`schedule`、`monitor`、`ui`
- **申请权限**：`kv:read`、`kv:write`、`monitors:write`、`routes:read`

## 快速开始

详细配置说明、JSON 规则示例与排障指南请阅读 [USAGE.md](./USAGE.md)。
