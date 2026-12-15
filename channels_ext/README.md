# RelayHub 官方扩展输出渠道插件 (`channels_ext`)

面向 RelayHub >= 2.0.0（插件宿主 API Version 2，当前版本 `2.1.0`）的官方扩展输出渠道插件，提供 6 个独立通知渠道，采用纯 Rust 实现（`reqwest` + `rustls-tls` 与纯 `tokio-rustls` 异步 SMTP，**零 OpenSSL 依赖**），遵循最小权限原则（`capabilities: ["channel"]`，`requested_scopes: []`）。

## 支持渠道

| 渠道类型 (`channel_type`) | 说明 | 支持模式 / 字段别名 |
| :--- | :--- | :--- |
| `feishu` | 飞书自建应用 / 群机器人 | 应用模式（`app_id` + `app_secret` + `receive_id` + `receive_id_type` + 可选 `api_base`）；群机器人模式（`webhook_url`/`url` + 可选 `secret` HMAC-SHA256 签名） |
| `dingtalk` | 钉钉群机器人 | `webhook_url`/`url` 或 `access_token`/`token`（配合 `api_base`）；可选 `secret` 加签（未填时 100% 兼容无加签）；Markdown 正文附带图片与链接 |
| `discord` | Discord Webhook | `webhook_url`/`url`、可选 `username` 与 `avatar_url`；Embed 卡片（自动附加 `url` 与 `thumbnail`） |
| `email` | Email SMTP 邮件 | `from_email`/`sender`、`to_email`/`receiver`（逗号分隔多收件人）、`smtp_host`/`host`、`smtp_port`/`port`（默认 `465`）、`username`/`smtp_user`、`password`/`smtp_password`、`tls_mode`（`implicit` / `starttls` / `none`） |
| `pushdeer` | PushDeer | `pushkey`/`key`、`endpoint`/`api_url`（默认 `https://api2.pushdeer.com/message/push`）；表单 Markdown 推送 |
| `serverchan3` | Server酱³ | `sendkey`/`key`、可选 `uid`（支持从 `sctp<uid>t...` 自动提取）、可选 `endpoint`/`api_url` 覆写 |

## 安全与脱敏边界

- 所有 HTTP 请求强制 `15s` 超时，Email SMTP 会话强制 `20s` 超时。
- `plugin.json` 中所有密钥、令牌、密码及带鉴权 Webhook 均声明 `"type": "password"` 且 `"secret": true`。
- 任何失败响应 `{"ok": false, "error": "..."}` 均经过动态凭据与通用模式双重脱敏，不泄露 `access_token`、`tenant_access_token`、`secret`、`password`、`pushkey`、`sendkey`、`webhook_url` 查询串或 `Authorization` 头。

## 构建与打包（Docker `rust:1.86-bookworm`）

```bash
cd plugins/channels_ext
make test      # cargo test --locked
make clippy    # cargo clippy --locked --all-targets -- -D warnings
make build     # cargo build --release --locked
make package   # 生成合规 dist/channels_ext-2.1.0.tar.gz（含 plugin.json 与 bin/channels-ext）
```
