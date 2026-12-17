# `webhook_studio` 使用指南（v2.3.0）

## 1. 快速启用与鉴权配置

1. 在 RelayHub 管理后台「插件中心」启用 **多源 Webhook 接入与调试台（`webhook_studio`）**，或打开其独立 UI 页面。
2. 进入「鉴权与路由配置」：
   - **默认通知路由**：选择默认投递目标路由（也可按业务源分别指定专属路由）。
   - **通用共享接入密钥（`ingest_secret`）**：供 `alertmanager`、`grafana`、`uptime_kuma`、`generic` 使用（必填，否则返回 `403`）。
   - **GitHub Webhook Secret（`github_webhook_secret`）**：供 GitHub `X-Hub-Signature-256` 验签使用。
   - **GitLab Secret Token（`gitlab_webhook_token`）**：供 GitLab `X-Gitlab-Token` 校验使用（留空时若已配置 `ingest_secret` 将自动回退使用 `ingest_secret`）。
3. 如需在回调 URL 中直接指定路由（`/api/plugins/webhook_studio/{source}/{route_id}`），请显式开启 **允许 URL 路径 `{route_id}` 指定路由** 并配置非空有效的 **允许路径覆写的路由白名单**（留空或仅含无效路由时默认 Fail-Closed 返回 403）。

## 2. 路由分发优先级

1. URL 路径 `{route_id}`（仅当开启路径覆写且通过字符/白名单校验时生效）
2. 按业务源配置的专属路由（`route_alertmanager` / `route_grafana` / `route_uptime_kuma` / `route_github` / `route_gitlab` / `route_generic`）
3. `default_route_id` 默认路由

## 3. 各业务源接入方式

### Prometheus Alertmanager

```yaml
receivers:
  - name: relayhub
    webhook_configs:
      - url: "https://<YOUR_RELAYHUB_HOST>/api/plugins/webhook_studio/alertmanager"
        http_config:
          headers:
            X-Webhook-Secret: "<YOUR_INGEST_SECRET>"
```

### Grafana Unified Alerting

- Contact Point 类型：`Webhook`
- URL：`https://<YOUR_RELAYHUB_HOST>/api/plugins/webhook_studio/grafana`
- HTTP Method：`POST`
- Custom Header：`X-Webhook-Secret: <YOUR_INGEST_SECRET>`（或使用 `?secret=<YOUR_INGEST_SECRET>`）

### Uptime Kuma

- 通知类型：`Webhook`
- Post URL：`https://<YOUR_RELAYHUB_HOST>/api/plugins/webhook_studio/uptime_kuma`
- Request Body：`application/json`
- Additional Headers：`{"X-Webhook-Secret": "<YOUR_INGEST_SECRET>"}`

### GitHub Webhook

- Payload URL：`https://<YOUR_RELAYHUB_HOST>/api/plugins/webhook_studio/github`
- Content type：`application/json`
- Secret：填入与插件 `github_webhook_secret` 一致的密钥
- 说明：GitHub 初次验证发送的 `ping` 事件将返回 `200 OK` + `{"ok":true,"pong":true,"source":"github"}`，不会产生无效告警刷屏。

### GitLab Webhook

- URL：`https://<YOUR_RELAYHUB_HOST>/api/plugins/webhook_studio/gitlab`
- Secret token：填入与插件 `gitlab_webhook_token`（或 `ingest_secret`）一致的令牌

### Generic 通用 JSON

- URL：`https://<YOUR_RELAYHUB_HOST>/api/plugins/webhook_studio/generic`
- 请求头：`X-Webhook-Secret: <YOUR_INGEST_SECRET>`
- 默认自动探测 `title`/`subject`/`summary`、`content`/`message`/`body`、`level`/`severity`、`url`/`link`；也可在配置页指定点路径（如 `data.alert.title`）。

## 4. 交互式调试与监控状态

- 在插件 UI「接入与调试」页可切换 6 源内置示例模板，实时查看脱敏净化后的通知预览；输入本次演练密钥后可点击「通过真实 Webhook 入口演练发送」，直接调用 `POST /api/plugins/webhook_studio/{source}`（或带 `{route_id}`）执行真实鉴权与投递演练（GitHub 自动使用 Web Crypto 计算 HMAC-SHA256 签名，密钥仅内存临时使用绝不保存）。
- 在「监控中心」与插件「接入统计与指南」页可查看 `webhook_studio:summary` 实时聚合计数（入队 / 拒签 / 解析失败）与鉴权健康状态。
