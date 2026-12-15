# RelayHub 官方插件：`qywx_bot`（企业微信双向回调与交互 Bot）

`qywx_bot` 是面向 **RelayHub >= 2.0.0（API Version 2，当前版本 `2.1.0`）** 的独立官方插件，提供纯 Rust 实现的企业微信 `WXBizMsgCrypt` 双向加密回调、运维交互指令查询及普通消息路由转发能力，**零 OpenSSL 依赖**。

## 核心特性

1. **完整兼容原版企微回调路径**（同时声明于 `ingest_aliases` 与 `public_paths`）：
   - `GET/POST /api/plugins/qywx_receive/verify`
   - `GET/POST /api/plugins/chatbot/chat`
   - `GET/POST /api/plugins/qywx_bot/callback`
2. **入口强验签与加密校验（`src/wxcrypt.rs`）**：
   - 严格校验 43 位 `EncodingAESKey`（Base64 解码必须精确为 32 字节 AES-256 密钥，`IV = aes_key[0..16]`）；
   - `SHA1(sort([callback_token, timestamp, nonce, msg_encrypt]))` 小写 hex + 常量时间比对（`subtle::ConstantTimeEq`）；
   - AES-256-CBC 解密 + 严格 32 字节块 PKCS#7 去填充 + `receive_id == corp_id` 常量时间校验；
   - 拒绝任意 `<!DOCTYPE` / `<!ENTITY`（防御 XXE）；验签、解密、`corp_id` 校验或时间戳重放窗口（默认 `±300s`，可配 `30..=3600s`）校验失败一律返回 `403`。
   - `POST` 回调在执行任何副作用前，基于 `RELAYHUB_PLUGIN_DATA_DIR/dedup/` 对 `MsgId`（无 `MsgId` 时使用 `SHA256(timestamp:nonce:encrypt)`）执行操作系统级 `O_CREAT | O_EXCL` 持久化原子去重，并发/重试命中直接返回 `200 success` 且不重复触发指令或转发。
   - `POST` 主动交互链路内置严格全局 18 秒总预算（单次 HTTP 上限 `min(5s, remaining)`，KV 上限 `min(2s, remaining)`，剩余不足 `500ms` 立即降级，外层 `tokio::time::timeout` 硬兜底），确保在 Core 30 秒命令上限内始终返回 `200 success`。
3. **内置运维交互指令**（去除首尾空白，大小写不敏感）：
   - `/help` 或 `帮助`：返回指令说明
   - `/status` 或 `状态`：调用宿主 `GET /api/plugin/queue` 与 `GET /api/plugin/routes`，汇总待处理告警数与活跃路由数
   - `/queue` 或 `队列`：列出最近待处理告警摘要
   - `/routes` 或 `路由`：列出可用通知路由名称、启用状态及绑定渠道
   - 其他普通文本：若配置 `forward_route`，经 `enqueued` 副作用自动转发通知
4. **双模式回复**：
   - **主动推送回复**：当配置了 `corp_secret` 与 `agent_id`（且 `reply_mode` 非 `passive`）时，调用 `{qywx_api_base}/cgi-bin/gettoken` + `/cgi-bin/message/send` 主动回复（支持通过宿主插件 KV 缓存 `access_token` 并在过期码 `40014`/`42001` 时自动刷新重试）；推送失败时自动脱敏记录 stderr 并返回 `200 success`，防止企微无限重试。
   - **被动加密 XML 回复**：未配置 `corp_secret`/`agent_id` 或选择 `passive` 模式时，直接加密构造 `<xml>` 被动回复，开箱即用。
5. **零密钥脱敏**：所有错误输出与 stderr 日志均自动剥离 `callback_token`、`encoding_aes_key`、`corp_secret`、`access_token`、`RELAYHUB_PLUGIN_TOKEN`。

## 配置字段（`plugin.json`）

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `corp_id` | `text` | 是 | 企业微信 CorpID |
| `agent_id` | `number` | 否 | 自建应用 AgentId（启用主动回复所需） |
| `corp_secret` | `password` (`secret`) | 否 | 自建应用 Secret（启用主动回复所需） |
| `callback_token` | `password` (`secret`) | 是 | 企微接收消息回调配置的 Token |
| `encoding_aes_key` | `password` (`secret`) | 是 | 企微接收消息回调配置的 43 位 EncodingAESKey |
| `allowed_users` | `text` | 否 | 逗号分隔的 `FromUserName` 白名单；留空允许应用可见成员 |
| `forward_route` | `route_select` | 否 | 非指令普通文本转发的目标通知路由 |
| `reply_mode` | `select` | 否 | `auto`（默认）/ `active` / `passive` |
| `qywx_api_base` | `text` | 否 | 企微 API 基址，默认 `https://qyapi.weixin.qq.com` |
| `max_clock_skew_secs` | `number` | 否 | 回调时间戳重放窗口秒数（`30..=3600`，默认 `300`） |

## 构建、测试与打包

在 `plugins/qywx_bot/` 目录下执行（复用 Docker `rust:1.86-bookworm`、共享 registry 缓存 `medifind-cargo-cache` 与独立构建缓存 `relayhub-plugin-qywx-target`）：

```bash
make test     # 运行单元测试与本地回环 Mock HTTP 测试
make clippy   # 零警告静态检查
make build    # 编译 release 二进制 bin/qywx-bot
make package  # 生成合规安装归档 dist/qywx_bot-2.1.0.tar.gz 并输出 SHA256
```
