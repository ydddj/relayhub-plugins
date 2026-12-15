# `baiyun_traffic` — RelayHub v2 白菜云流量监控官方插件

本插件为 RelayHub `>= 2.0.0` 官方独立纯 Rust 插件（当前版本 `2.1.0`，`api_version: 2`，`runtime: "command"`），基于 `reqwest` (`rustls-tls`) 构建，零系统 OpenSSL 依赖，100% 兼容原版 `baiyun_traffic` 业务逻辑与历史 `state.json` 数据结构。

---

## 核心能力

1. **订阅流量采集与监控中心上报**（`schedule` + `monitor`）
   - 定时任务 `collect_task`（默认每 `1800` 秒运行一次，`default_enabled: true`）。
   - 仅读取订阅响应头中的 `Subscription-Userinfo`（`upload`、`download`、`total`、`expire`），不下载或解析订阅节点。
   - 自动检测账期重置、累计每日增量并保留最近 90 天统计（状态文件原子写入 `${RELAYHUB_PLUGIN_DATA_DIR}/state.json`）。
   - 上报监控实体 `baiyun_traffic:subscription`（名称：`白菜云订阅流量`，分类：`service`），健康状态展示已使用比例与剩余流量；失败时上报 `error`。

2. **每日自动流量报告（上海时区 UTC+8 幂等防重）**
   - `collect_task` 在上海时区（`Asia/Shanghai`）达到或超过配置小时 `report_hour`（默认 `9`，范围 `0~23`）且当天尚未发送日报时，自动触发发送一次每日流量报告。
   - 双重幂等校验：同时检查 `lastReportDate != today` 与历史 `lastReport.periodEnd` 转换至上海时区后的日期 `!= today`，确保从旧版迁移当天绝不重复补发。

3. **手动/计划立即发送流量报告**（`report_task`）
   - 定时任务 `report_task`（默认间隔 `86400` 秒，`default_enabled: false`，供手动点击立即执行或按需启用）。
   - 强制执行一次最新采集并立即发送一期报告，刷新 `reportBaseline`、`lastReport` 与 `lastReportDate`；采集或发送异常时上报 `error` 监控，并在已配置 `route_id` 时推送脱敏失败告警。

4. **只读脱敏状态查询接口**（`ingest`）
   - 支持 `GET /api/plugins/baiyun_traffic/status`（鉴权由 RelayHub 宿主统一托管）。
   - 返回 `configured`、`enabled`、`route_id`、`reset_day`、`report_hour`、`lastReportDate` 与 `lastUsage` 摘要，**严禁**返回 `subscription_token_url` 或任何凭据片段。

---

## 安全与持久化特性

- **零 OpenSSL 依赖**：纯 Rust + `rustls-tls`，支持 `linux/amd64` 与 `linux/arm64` 确定性交叉编译。
- **URL 严格校验与全链路脱敏**：仅允许 `http://` 与 `https://` 订阅/图片/链接地址；订阅地址及其查询参数（如 `token`）绝不会出现在 stdout 响应、stderr 日志、告警正文、监控元数据或 `state.json` 中。
- **历史 `state.json` 无缝迁移**：完整兼容 `account`、`daily`、`last`、`lastUsage`、`reportBaseline`、`lastReport` 字段，并新增可选字段 `lastReportDate`；写入采用 `.tmp` + 原子 `rename`。

---

## 构建、测试与打包

所有命令默认在 Docker `rust:1.86-bookworm` 中执行，复用 cargo 缓存卷与专属 target 卷：

```bash
cd baiyun_traffic
make test      # cargo test --locked
make clippy    # cargo clippy --locked --all-targets -- -D warnings
make build     # cargo build --locked --release
make package   # 生成 dist/baiyun_traffic-2.1.0.tar.gz（含 plugin.json + bin/baiyun_traffic）
```
