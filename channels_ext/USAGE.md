# `channels_ext` 使用指南

`channels_ext`（版本 `2.1.0`，兼容 RelayHub `>= 2.0.0`）是 RelayHub 官方扩展输出渠道插件，遵循最小权限原则（`capabilities: ["channel"]`，`requested_scopes: []`），提供 **飞书、钉钉、Discord、Email SMTP、PushDeer、Server酱³** 共 6 种通知渠道。

---

## 一、安装与启用

1. 打开 RelayHub Web 控制台，进入 **插件中心 → 插件商店**。
2. 找到 **扩展通知渠道合集 (`channels_ext`)**，点击 **安装** 并 **启用**。
3. 启用后进入 **通知渠道 → 新增渠道**，即可在渠道类型下拉列表中看到这 6 种扩展渠道，按需创建并绑定到通知路由即可。

---

## 二、各渠道配置项与接入说明

### 1. 飞书机器人 / 自建应用 (`feishu`)

支持两种模式（填写 `app_id` 时优先走自建应用模式，否则走群机器人 Webhook 模式）：

- **自建应用模式**：
  - `app_id`：飞书自建应用 App ID（如 `cli_xxxxxxxxxxxx`）
  - `app_secret`：应用 App Secret（密文存储）
  - `receive_id`：目标接收者 ID（如 `ou_xxx` / `oc_xxx`）
  - `receive_id_type`：接收对象类型（`open_id` / `chat_id` / `user_id` / `email` / `union_id`，默认 `open_id`）
- **群机器人模式**：
  - `webhook_url`：飞书自定义群机器人 Webhook 地址（密文存储）
  - `secret`：可选，开启签名校验时填写 HMAC-SHA256 签名密钥
- **通用可选**：
  - `api_base`：开放平台基址，默认 `https://open.feishu.cn`（Lark 国际版可改为 `https://open.larksuite.com`）

### 2. 钉钉群机器人 (`dingtalk`)

- `webhook_url`：完整钉钉群机器人 Webhook 地址（与 `access_token` 二选一）
- `access_token`：仅填写 `access_token` 参数值（自动拼接 `{api_base}/robot/send?access_token=...`）
- `secret`：可选，开启“加签”安全设置时填写 `SEC...` 密钥；留空则兼容无加签模式
- `api_base`：可选，默认 `https://oapi.dingtalk.com`（仅 Access Token 模式生效）

### 3. Discord Webhook (`discord`)

- `webhook_url`（必填）：Discord 频道 Webhook 地址（密文存储）
- `username`（可选）：自定义发送者名称
- `avatar_url`（可选）：自定义头像 URL
- 自动以富文本 Embed 卡片发送，并附加消息链接与缩略图。

### 4. Email SMTP 邮件 (`email`)

采用纯 Rust TLS SMTP 客户端发送 UTF-8 通知邮件：

- `smtp_host`（必填）：SMTP 服务器域名或地址（如 `smtp.example.com`）
- `smtp_port`（可选）：端口，默认 `465`（隐式 TLS）；STARTTLS 常用 `587`
- `tls_mode`（可选）：`implicit`（465 隐式 TLS，默认）/ `starttls`（587 STARTTLS）/ `none`（明文，仅限本地测试）
- `username`（可选）：SMTP 登录用户名；留空且填写密码时默认使用 `from_email`
- `password`（可选）：SMTP 密码或应用专用授权码（密文存储）
- `from_email`（必填）：发件人邮箱地址
- `to_email`（必填）：收件人邮箱，支持英文逗号分隔多个地址（如 `ops@example.com, admin@example.com`）

### 5. PushDeer (`pushdeer`)

- `pushkey`（必填）：PushDeer 推送密钥（密文存储）
- `endpoint`（可选）：接口地址，默认 `https://api2.pushdeer.com/message/push`（支持自建服务）

### 6. Server酱³ (`serverchan3`)

- `sendkey`（必填）：Server酱³ SendKey（如 `sctp12345txxxxxxxxxx`，密文存储）
- `uid`（可选）：留空时自动从 `sctp<uid>t...` 提取，也可手动指定
- `endpoint`（可选）：自定义完整发送 URL（用于代理或本地测试覆写）

---

## 三、常见排障

1. **超时限制**：
   - 所有 HTTP 渠道强制 `15s` 超时，Email SMTP 会话强制 `20s` 超时；若目标接口响应缓慢，请检查网络连通性或代理配置。
2. **SMTP 发信认证失败**：
   - 确认端口与 `tls_mode` 匹配（`465` 对应 `implicit`，`587` 对应 `starttls`）；多数邮箱服务商要求使用“应用专用授权码”而非登录密码。
3. **钉钉 / 飞书群机器人提示签名或关键词校验失败**：
   - 若群机器人开启了“加签”，请完整填写 `secret`；若仅开启了“自定义关键词”，请确保通知标题或模板正文包含该关键词。
4. **错误日志中的密钥显示为脱敏占位符**：
   - 所有失败响应与日志均经过凭据脱敏处理，不会泄露 Token、Webhook 查询串、密码或 Secret。
