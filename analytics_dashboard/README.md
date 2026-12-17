# RelayHub 官方插件：`analytics_dashboard`（v2.3.0）

**多维统计大盘与告警报表** — 为 RelayHub 提供只读无侵入的全站告警流量观测、纯 SVG 自托管多维可视化大盘、定时日报/周报摘要推送与防公式注入 CSV/JSON 报表导出。

## 核心能力
- **只读观测采样（`notify_hook`）**：严格 fail-open，绝不阻断或篡改任何业务告警；仅按小时/天时间桶、脱敏路由 ID、告警级别与预置业务标签词典做计数聚合，**零原始正文/标题/Webhook URL/密钥落盘**。
- **并发与存储安全**：`state.json` 写入持有 POSIX `flock(LOCK_EX)` 排他锁、`O_NOFOLLOW | O_NONBLOCK` 防符号链接、普通文件校验、`0600` 临时文件 `sync_all` + 原子替换；内置 48 小时 / 30 天滚动窗口与路由/分类容量上限，防止状态文件膨胀。
- **定时日报/周报与监控上报（`schedule` + `monitor`）**：支持配置每日/每周固定时刻推送告警摘要至指定路由，按 `YYYY-MM-DD` / `YYYY-Www` 自动去重防重复发送；同步上报 `analytics_dashboard:summary` 监控实体。
- **100% 自托管纯 SVG 大盘 UI（`ui/`）**：严格遵循 `UI_STANDARD.md`（零外部 CDN/字体/图表库、零 `innerHTML`、全鉴权 `public_paths: []`、三套主题自动同步、Liquid Glass Portal 自定义下拉框与自定义数字微调器），支持 24h/7d/30d 趋势图、Top 路由排行、级别环形图、即时报表预览与防公式注入 CSV/JSON 一键导出。

## 权限声明（最小权限）
- `deliveries:enqueue`：用于定时日报/周报摘要入队投递至目标路由。
- `monitors:write`：用于上报 `analytics_dashboard:summary` 统计监控与大盘数据源。
- `routes:read`：用于配置界面下拉选择目标通知路由。

## 构建与本地测试
```bash
# 在 Rust 1.86+ 环境（推荐定向 CARGO_TARGET_DIR 至 /tmp）
CARGO_TARGET_DIR=/tmp/relayhub-analytics-dashboard-target cargo test --locked
CARGO_TARGET_DIR=/tmp/relayhub-analytics-dashboard-target cargo clippy --locked --all-targets -- -D warnings

# 前端语法与 UI 静态门禁
node --check ui/app.js
node tests/check_ui_gate.mjs
```
