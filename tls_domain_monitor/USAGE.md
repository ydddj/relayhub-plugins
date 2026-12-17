# `tls_domain_monitor` 使用指南 (`v2.3.0`)

## 1. 配置项说明

在 RelayHub 管理面板的插件配置页中可配置以下字段：

| 字段 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `enabled` | `switch` | `true` | 是否启用定时巡检 |
| `route_id` | `route_select` | `""` | 告警/恢复通知投递的目标 RelayHub 路由 ID |
| `targets` | `textarea` / `array` | `""` | 监控目标列表（支持完整 JSON 数组或每行一条简化格式） |
| `warn_days` | `number` | `30` | 剩余天数 `<= warn_days` 时触发 `WARNING`（范围 `1-365`） |
| `critical_days` | `number` | `7` | 剩余天数 `<= critical_days` 时触发 `CRITICAL`（范围 `0-warn_days`） |
| `renotify_hours` | `number` | `24` | 同级别异常重复提醒冷却时间（范围 `1-720` 小时） |
| `notify_on_recovery` | `switch` | `true` | 证书续签或域名续费恢复正常后是否发送 `OK(恢复)` 通知 |
| `default_timeout_secs` | `number` | `10` | 单目标探测默认超时秒数（范围 `3-30` 秒） |
| `rdap_base_url` | `text` | `""` | 可选自定义 RDAP 查询模板（留空默认 `https://rdap.org/domain/{domain}`） |
| `enable_whois_fallback` | `switch` | `true` | RDAP 失败时是否自动回退至 WHOIS TCP(43) |
| `whois_server` | `text` | `""` | 可选 WHOIS 服务器覆盖（`host` 或 `host:port`） |

## 2. `targets` 目标配置示例

### 方式 A：完整 JSON 数组（推荐）

```json
[
  {
    "name": "主站 HTTPS",
    "host": "www.example.com",
    "port": 443,
    "sni": "www.example.com",
    "check_tls": true,
    "check_domain": true,
    "whois_domain": "example.com",
    "timeout_secs": 10,
    "insecure_skip_verify": false
  },
  {
    "name": "内网自签网关",
    "host": "10.0.0.10",
    "port": 8443,
    "sni": "gateway.internal",
    "check_tls": true,
    "check_domain": false,
    "insecure_skip_verify": true
  }
]
```

### 方式 B：按行简化配置

```text
# 支持 # 注释；格式：host[:port] 或 名称|host[:port][|domain]
主站|www.example.com:443|domain
API 网关|api.example.com:8443
blog.example.org
```

## 3. CLI / 协议动作说明

插件遵循 RelayHub API v2 stdin/stdout JSON 协议：

- **定时巡检**：
  ```json
  {"action": "schedule_tick", "schedule_id": "check_tls_domain", "config": { ... }}
  ```
- **手动立即体检**（支持可选 `"target": "主站"` 过滤与 `"notify": false` 仅查看不发通知）：
  ```json
  {"action": "check_now", "config": { ... }, "target": "主站", "notify": true}
  ```
- **查看当前健康快照**（只读 `state.json`，不发起网络探测）：
  ```json
  {"action": "status"}
  ```
- **健康检查与清单**：
  ```json
  {"action": "health"}
  {"action": "manifest"}
  ```

## 4. 安全与持久化说明

- 持久化状态位于 `${RELAYHUB_PLUGIN_DATA_DIR}/state.json`，使用跨进程 POSIX `flock` + `O_NOFOLLOW` + `0600` 原子写入保护，防止并发巡检覆写；
- 宿主回推仅使用 `X-RelayHub-Plugin-Token` 请求头，任何报错输出均自动脱敏，绝不泄露 Token 或敏感凭据。
