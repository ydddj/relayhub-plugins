# `channels_ext` 使用指南

`channels_ext`（版本 `2.1.1`，兼容 RelayHub `>= 2.0.0`）是 RelayHub 官方扩展输出渠道插件，遵循最小权限原则（`capabilities: ["channel"]`，`requested_scopes: []`），提供 **飞书、钉钉、Discord、Email SMTP、PushDeer、Server酱³、Gotify、ntfy、Pushover** 共 9 种通知渠道。

---

## 一、安装与启用

1. 打开 RelayHub Web 控制台，进入 **插件中心 → 插件商店**。
2. 找到 **扩展通知渠道合集 (`channels_ext`)**，点击 **安装** 并 **启用**。
3. 启用后进入 **通知渠道 → 新增渠道**，即可在渠道类型下拉列表中看到这 9 种扩展渠道，按需创建并绑定到通知路由即可。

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

### 7. Gotify (`gotify`)

- `server_url`（必填）：Gotify 服务地址（`http://` 或 `https://`，自动去除尾部斜杠并向 `{server_url}/message` 发送 JSON 请求）
- `app_token`（必填）：Gotify Application Token（密文存储；严格通过 `X-Gotify-Key` Header 传参，绝不拼入 URL Query）
- `priority`（可选）：消息优先级整数，范围 `0..=10`，默认 `5`

### 8. ntfy (`ntfy`)

采用 ntfy 官方 JSON publish 接口 `POST {server_url}` 发送，原生安全支持任意 UTF-8 中文标题与正文：

- `server_url`（可选）：服务地址，默认 `https://ntfy.sh`（支持自建实例）
- `topic`（必填）：目标主题名称（不可为空，禁止包含空白或路径穿越字符）
- `token`（可选）：Bearer 访问令牌（密文存储，与 `username` + `password` 二选一）
- `username` / `password`（可选）：Basic Auth 凭据（需成对填写，`password` 密文存储）
- `priority`（可选）：优先级，支持 `1..=5` 或标准名称（`min`/`low`/`default`/`high`/`max`/`urgent`）
- `tags`（可选）：逗号分隔的标签字符串（如 `warning,server`）或 JSON 字符串数组
- `click_url`（可选）：点击通知跳转的 `http://`/`https://` 地址

### 9. Pushover (`pushover`)

基于 Pushover Messages API v1 发送并校验返回体 `status == 1`：

- `app_token`（必填）：Pushover Application API Token（密文存储）
- `user_key`（必填）：Pushover User / Group Key（密文存储）
- `device`（可选）：目标设备名称；留空则推送到全部设备
- `priority`（可选）：`-2..=2`（当 `priority == 2` 时自动校验并附带 `retry >= 30` 默认 `60`、`expire <= 10800` 默认 `3600`）
- `retry` / `expire`（可选）：紧急通知重试间隔与过期秒数（仅 `priority == 2` 生效）
- `sound`（可选）：自定义提示音名称
- `url` / `url_title`（可选）：附加 `http://`/`https://` 链接与链接标题
- `endpoint`（可选）：默认 `https://api.pushover.net/1/messages.json`（支持代理或本地 Mock 地址覆写）

---

## 三、常见排障

1. **超时限制**：
   - 所有 HTTP 渠道强制 `15s` 超时，Email SMTP 会话强制 `20s` 超时；若目标接口响应缓慢，请检查网络连通性或代理配置。
2. **SMTP 发信认证失败**：
   - 确认端口与 `tls_mode` 匹配（`465` 对应 `implicit`，`587` 对应 `starttls`）；多数邮箱服务商要求使用“应用专用授权码”而非登录密码。
3. **钉钉 / 飞书群机器人提示签名或关键词校验失败**：
   - 若群机器人开启了“加签”，请完整填写 `secret`；若仅开启了“自定义关键词”，请确保通知标题或模板正文包含该关键词。
4. **Gotify / ntfy / Pushover 参数校验失败**：
   - Gotify `server_url` 仅支持 `http://` 或 `https://` 且不可携带查询串，`priority` 范围 `0..=10`。
   - ntfy `topic` 不允许空白、`/`、`\`、`..` 等路径字符，`token` 与 `username`+`password` 不可同时配置。
   - Pushover 当 `priority == 2`（紧急）时，`retry` 须 `>= 30`、`expire` 须在 `1..=10800` 之间。
5. **错误日志中的密钥显示为脱敏占位符**：
   - 所有失败响应与日志均经过凭据脱敏处理，不会泄露 `app_token`、`user_key`、`token`、`X-Gotify-Key`、`Authorization` 头、Webhook 查询串、密码或 Secret。
