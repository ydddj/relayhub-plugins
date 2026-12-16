# RelayHub 官方插件：`webhook_studio`（多源 Webhook 接入与调试台）

- **插件 ID**：`webhook_studio`
- **当前版本**：`2.1.0`
- **最低宿主版本**：RelayHub `>= 2.0.0`
- **运行模式**：`command`（纯 Rust + 零 OpenSSL）
- **能力声明**：`ingest`、`ui`、`monitor`

## 核心特性

1. **6 大高频业务源一站式适配**：
   - `alertmanager`：Prometheus Alertmanager v4 Webhook（支持告警折叠与严重级别映射）
   - `grafana`：Grafana Unified Alerting Webhook（支持 `alerts[]` 与规则摘要）
   - `uptime_kuma`：Uptime Kuma 探活通知（DOWN / UP / PENDING / MAINTENANCE 状态与延迟）
   - `github`：GitHub Webhook（`release`、`push`、`workflow_run`、`issues`、`pull_request`，`ping` 自动回 `200 pong` 不刷屏）
   - `gitlab`：GitLab Webhook（`push`、`tag_push`、`pipeline`、`merge_request`、`issue`）
   - `generic`：通用 JSON Webhook（支持可配置点路径映射与常见字段自动探测）
2. **Fail-Closed 强鉴权安全模型**：
   - 外部公开入口 `/api/plugins/webhook_studio/{source}` 与 `/api/plugins/webhook_studio/{source}/{route_id}` 均内置强验签守卫，未配置密钥直接返回 `403`；
   - GitHub 使用原始请求体执行 `HMAC-SHA256` + `subtle::ConstantTimeEq` 恒定时间验签；
   - GitLab（`X-Gitlab-Token`）与通用源（`X-Webhook-Secret` / `?secret=`）均采用恒定时间校验。
3. **零密钥泄露与外链净化**：
   - 自动剥离或拒绝带账号密码的外链（`https://user:pass@host`）与敏感查询参数（`token`/`secret`/`key` 等），仅允许 `http://` 与 `https://`；
   - 本地统计状态文件仅记录脱敏聚合计数与时间戳，采用 `flock(LOCK_EX)` + `O_NOFOLLOW` + `0600` 原子替换落盘，绝不落盘原始 Payload 或密钥。
4. **自托管交互式调试台 UI**：
   - 100% 离线自托管（零外部 CDN、零内联脚本、零 `innerHTML`），实时生成接入地址与脱敏 `curl` 命令、内置 6 源标准示例与通知卡片预览，并支持通过目标路由发起真实投递演练。

详细配置与各业务源接入示例请参阅 [USAGE.md](./USAGE.md)。
