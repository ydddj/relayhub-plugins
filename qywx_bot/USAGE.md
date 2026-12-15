# `qywx_bot` 使用指南

`qywx_bot`（版本 `2.1.0`，兼容 RelayHub `>= 2.0.0`）是 RelayHub 官方企业微信双向回调与交互运维机器人插件，采用纯 Rust 实现 `WXBizMsgCrypt` 验签加解密，支持企微回调 URL 验证、主动/被动加密回复、运维指令查询以及普通文本消息路由转发。

---

## 一、安装与启用

1. 打开 RelayHub Web 控制台，进入 **插件中心 → 插件商店**。
2. 找到 **企业微信双向回调 Bot (`qywx_bot`)**，点击 **安装** 并 **启用**。
3. 在插件配置页填写企业微信应用信息与回调验签参数并保存。
4. 在企业微信管理后台配置接收消息回调 URL 并完成验证。

---

## 二、核心配置项说明

### 1. 企业微信应用与回调验签

| 配置项 (`key`) | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| **企业 ID** (`corp_id`) | 文本 | 是 | 企业微信 CorpID，用于回调解密后的 `ReceiveId` 常量时间校验与主动发信。 |
| **应用 AgentId** (`agent_id`) | 数字 | 否 | 自建应用 AgentId；与 `corp_secret` 同时配置时启用主动消息回复。 |
| **应用 Secret** (`corp_secret`) | 密码（脱敏） | 否 | 自建应用 Secret，用于调用 `gettoken` 与 `message/send` 主动推送回复；未配置时自动降级为被动加密 XML 回复。 |
| **回调 Token** (`callback_token`) | 密码（脱敏） | 是 | 企业微信“接收消息 API”中配置的 Token，用于 SHA1 签名校验。 |
| **回调 EncodingAESKey** (`encoding_aes_key`) | 密码（脱敏） | 是 | 企业微信“接收消息 API”中配置的 43 位字母数字 AES-256 加密密钥。 |

### 2. 访问控制与路由转发

| 配置项 (`key`) | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| **允许交互的用户白名单** (`allowed_users`) | 文本 | 空 | 逗号分隔允许执行指令的企微 `FromUserName`（如 `zhangsan,lisi`）；留空则允许应用可见范围内的成员。 |
| **普通消息转发路由** (`forward_route`) | 路由选择 | 空 | 非指令普通文本消息将通过该路由入队转发通知。 |
| **消息回复模式** (`reply_mode`) | 下拉选择 | `auto` | `auto`（有 Secret/AgentId 时主动推送，否则被动加密 XML 回复）/ `active`（强制主动推送）/ `passive`（强制被动加密 XML 回复）。 |
| **企业微信 API 基础地址** (`qywx_api_base`) | 文本 | `https://qyapi.weixin.qq.com` | 可选，可覆写为私有反代地址。 |
| **回调时间戳重放窗口（秒）** (`max_clock_skew_secs`) | 数字 | `300` | 允许回调 `timestamp` 与服务器当前时间的最大偏差（范围 `30~3600` 秒），超出返回 `403` 防重放。 |

---

## 三、企业微信回调接入步骤

1. 登录企业微信管理后台，进入 **应用管理 → 自建应用 → 接收消息 → 设置 API 接收**。
2. 将后台生成的 **Token** 与 **EncodingAESKey** 填入 RelayHub `qywx_bot` 插件配置并先点击 **保存**。
3. 在企业微信“设置 API 接收”页面填写以下任一回调 URL（均已注册为公开回调路径，无需额外携带 RelayHub API Token）：
   - `https://<relayhub-host>/api/plugins/qywx_bot/callback`
   - 兼容历史路径：`https://<relayhub-host>/api/plugins/qywx_receive/verify` 或 `https://<relayhub-host>/api/plugins/chatbot/chat`
4. 点击企微后台的 **保存**，企微将发起 `GET` 回调验证，插件验签解密 `echostr` 并返回明文即验证通过。

---

## 四、内置交互指令

在企业微信自建应用对话框发送以下文本（自动去除首尾空白，大小写不敏感）：

| 指令 | 说明 |
| :--- | :--- |
| `/help` 或 `帮助` | 查看支持的运维交互指令列表 |
| `/status` 或 `状态` | 查询 RelayHub 待处理告警队列数量与活跃路由数 |
| `/queue` 或 `队列` | 列出最近待处理告警摘要 |
| `/routes` 或 `路由` | 列出可用通知路由名称、启用状态与绑定渠道 |
| 其他普通文本 | 若已配置 `forward_route`，自动经该路由入队转发通知 |

---

## 五、常见排障

1. **企业微信保存回调 URL 时提示验证失败 / 返回 `403`**：
   - 核对 RelayHub 插件配置是否已保存，且 `corp_id`、`callback_token`、`encoding_aes_key`（严格 43 位）与企微后台完全一致；
   - 检查服务器系统时间是否准确，若存在时钟漂移请校准 NTP（重放窗口默认 `±300` 秒）。
2. **发送指令无回复或提示权限不足**：
   - 检查 `allowed_users` 白名单是否包含当前企微成员的 `FromUserName`；
   - 若使用 `active` 主动推送模式，确认已正确配置 `agent_id`、`corp_secret`，且 RelayHub 所在机器的出口 IP 已加入企微应用的“企业可信 IP”白名单。
3. **重发同一条消息没有重复触发**：
   - 插件对 `POST` 回调内置原子去重机制，企微网络重试或重复投递会直接返回 `200 success` 且不重复执行指令或转发，属正常防重设计。
