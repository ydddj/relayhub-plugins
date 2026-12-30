# BriDeck 状态监控 使用指南（v1.0.0）

## 快速配置

1. 在 BriDeck 管理端创建一个仅具备 `readonly_summary` 权限的只读 Scoped Token（格式通常为 `bd_tok_...`）。
2. 在 RelayHub Web 控制台进入 **插件中心 → BriDeck 状态监控**。
3. 填写 **BriDeck 服务基础地址（`brideck_base_url`）**，例如 `https://brideck.example.com` 或内网 `http://10.0.0.210:8090`（无需填写路径，插件自动拼接 `/api/v1/readonly/summary`）。
4. 填写 **BriDeck 只读 Token（`readonly_token`）**。
5. 若 BriDeck 部署在内网/局域网，请开启 **允许访问私网/局域网地址（`allow_private_network`）**（即使开启，云元数据与链路本地地址仍会被永久拦截）。
6. 按需选择 **通知路由（`route_id`）**，保存配置后定时任务 `poll_brideck_status` 将按周期（默认 300 秒）自动采集。

## 配置项说明

| 配置键 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `enabled` | `switch` | `true` | 启用定时轮询，关闭后直接跳过采集 |
| `brideck_base_url` | `text` | `""` | BriDeck 根地址（仅支持 `http`/`https`，不允许含凭据或路径） |
| `readonly_token` | `password` (`secret`) | `""` | BriDeck `readonly_summary` 只读 Token，仅经 `Authorization` 头发送 |
| `allow_private_network` | `switch` | `false` | 显式放行内网/局域网私网地址（云元数据与链路本地始终拦截） |
| `timeout_secs` | `number` | `10` | 单次请求超时秒数（范围 `3`–`30`） |
| `route_id` | `route_select` | `""` | 异常/恢复通知路由（留空则仅采集展示不推送） |
| `notify_on_degraded` | `switch` | `true` | 状态降级/采集异常或新增异常项时发送通知 |
| `notify_on_recovery` | `switch` | `true` | 异常恢复为 `ok` 时发送恢复通知 |

## 健康判定与告警约定

- **`ok`（Monitor: `up`）**：采集成功且无不健康容器、无 Macvlan/Shim 漂移、无清理高危项、无待收口审计、无插件异常。
- **`degraded`（Monitor: `degraded`）**：存在任一上述异常项。
- **`error`（Monitor: `down`）**：配置缺失、SSRF 拦截、网络超时、HTTP 401/403/5xx、3xx 重定向或响应超限（> 1 MiB）/ JSON 非法。
- **单向只读边界**：插件面板与通知仅展示脱敏只读状态，并在 UI 与告警中提供 BriDeck 管理页外链引导人工处置。
