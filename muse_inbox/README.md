# RelayHub 官方插件：`muse_inbox`（Muse 企微加密回调收件箱）

`muse_inbox` 是面向 **RelayHub >= 2.0.0（API Version 2，当前版本 `2.1.0`）** 的独立纯 Rust 插件，100% 兼容原版 `muse_inbox` 的企业微信加密回调 URL、`inbox.jsonl` 与 `seen.json` 数据格式，采用纯 Rust + `rustls` 实现，**零 OpenSSL 依赖**。

## 核心特性

1. **100% 兼容原版企业微信回调路径与数据格式**：
   - 回调入口：`GET/POST /api/plugins/muse_inbox/callback`（公开路径，绕过宿主 API Token，由插件自行执行 `WXBizMsgCrypt` 验签与 AES-256-CBC 解密）；
   - 状态接口：`GET /api/plugins/muse_inbox/status`（受宿主 API Token 保护），返回 `{"configured": bool, "stored": usize}`；
   - 读取接口：`GET /api/plugins/muse_inbox/messages?limit=50`（受宿主 API Token 保护，上限 500），按时间顺序返回最近 `limit` 条消息与总条数 `{"items": [...], "total": usize}`；
   - 落盘路径：`${RELAYHUB_PLUGIN_DATA_DIR}/inbox.jsonl` 与 `${RELAYHUB_PLUGIN_DATA_DIR}/seen.json`；
   - 兼容历史配置键 `encodingAesKey`（与规范字段 `encoding_aes_key` 同时支持）。
2. **并发安全与去重**：
   - 使用 POSIX `flock` 跨进程排他文件锁保护并发读写；
   - 完整兼容旧版空白/换行分隔的 `seen.json`，对非空 `msgid` 自动去重并原子更新保留最近 500 条；
   - 自动忽略 `MsgType == "event"` 的事件推送并直接返回 `200 success`。
3. **可选自动回执与防重试风暴**：
   - 新消息落盘且开启 `ack` 并配置完整 `corpid` / `corpsecret` / `agentid` 时，通过 `{qywx_base_url}/cgi-bin/gettoken` 与 `/cgi-bin/message/send` 向发送者回复 `收到，已转发给 Muse。`；
   - 回执失败仅记录脱敏告警日志至 stderr，始终向企业微信返回 HTTP `200 success`，避免企微回调重试风暴。
4. **监控上报与零密钥脱敏**：
   - 自动向宿主上报监控实体 `muse_inbox:callback`（`Muse 企微收件箱`、`category: "bot"`、`status: "healthy"`、`summary: "已收消息 N 条"`）；
   - 严格防御 XXE（拒绝 `<!DOCTYPE` / `<!ENTITY`），且绝不在 stderr、错误响应或监控摘要中泄露 `token`、`encoding_aes_key`、`corpsecret`、`access_token` 或用户消息明文。

## 配置字段（`plugin.json`）

| 字段 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `corpid` | `text` | 是 | 空 | 企业微信 CorpID |
| `token` | `password` (`secret`) | 是 | 空 | 企微接收消息回调 Token |
| `encoding_aes_key` | `password` (`secret`) | 是 | 空 | 企微接收消息回调 43 位 EncodingAESKey（兼容 `encodingAesKey`） |
| `ack` | `switch` | 否 | `true` | 收到新消息后是否发送自动回执 |
| `agentid` | `text` | 否 | 空 | 发送自动回执使用的自建应用 AgentId |
| `corpsecret` | `password` (`secret`) | 否 | 空 | 发送自动回执使用的自建应用 Secret |
| `qywx_base_url` | `text` | 否 | `https://qyapi.weixin.qq.com` | 企业微信 API 基础地址，可覆写为私有反代 |

## 构建、测试与打包

在 `muse_inbox/` 目录下执行：

```bash
make test     # 运行单元测试与二进制端到端测试
make clippy   # 零警告静态检查
make build    # 编译 release 二进制 bin/muse_inbox
make package  # 生成确定性安装归档 dist/muse_inbox-2.1.0.tar.gz 并输出 SHA256
```
