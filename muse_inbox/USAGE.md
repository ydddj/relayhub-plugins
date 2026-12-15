# `muse_inbox` 使用指南

`muse_inbox`（版本 `2.1.0`，兼容 RelayHub `>= 2.0.0`）用于接收企业微信自建应用中的用户回复消息，解密去重后写入收件箱 `inbox.jsonl` 供 Muse 读取，并支持可选的自动回执。

---

## 一、安装与启用

1. 打开 RelayHub Web 控制台，进入 **插件中心 → 插件商店**（或本地上传插件压缩包）。
2. 找到 **Muse 收件箱 (`muse_inbox`)**，点击 **安装** 并 **启用**。
3. 在插件配置页填写企业微信回调参数并点击 **保存**。

---

## 二、配置项说明

### 1. 企业微信回调验签

| 配置项 (`key`) | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| **企业 ID** (`corpid`) | 文本 | 是 | 企业微信 CorpID，用于回调解密后的 `ReceiveId` 强校验与回执发信。 |
| **回调 Token** (`token`) | 密码（脱敏） | 是 | 与企业微信应用「接收消息」里填写的 Token 保持一致。 |
| **回调 EncodingAESKey** (`encoding_aes_key`) | 密码（脱敏） | 是 | 与企业微信应用「接收消息」里填写的 43 位 EncodingAESKey 保持一致（同时兼容历史配置键 `encodingAesKey`）。 |

### 2. 自动回执与接口设置

| 配置项 (`key`) | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| **收到后回执** (`ack`) | 开关 | 开启 (`true`) | 开启后，收到新消息会自动通过应用向发送者回复「收到，已转发给 Muse。」。 |
| **应用 AgentId** (`agentid`) | 文本 | 空 | 自动回执使用的自建应用 AgentId。 |
| **应用 Secret** (`corpsecret`) | 密码（脱敏） | 空 | 自动回执使用的自建应用 Secret。 |
| **企业微信 API 基础地址** (`qywx_base_url`) | 文本 | `https://qyapi.weixin.qq.com` | 可选，可覆写为私有企业微信 API 反代地址。 |

---

## 三、配置企业微信回调地址

1. 登录企业微信管理后台，进入 **应用管理 → 自建应用 → 接收消息 → 设置 API 接收**。
2. 先将后台生成的 **Token**、**EncodingAESKey** 与 **CorpID** 填入 RelayHub `muse_inbox` 插件配置并 **保存**。
3. 在企业微信后台填入以下回调 URL（公开路径，无需携带 RelayHub API Token）：
   ```text
   https://<relayhub-host>/api/plugins/muse_inbox/callback
   ```
4. 在企业微信后台点击 **保存** 完成 URL 验证（`GET /api/plugins/muse_inbox/callback`）。

---

## 四、读取收件箱消息

### 方式 1：通过受保护的 HTTP API（需携带宿主 API Token）

- 查询插件配置状态与已存消息条数：
  ```bash
  curl -H "Authorization: Bearer <RELAYHUB_API_TOKEN>" \
    "https://<relayhub-host>/api/plugins/muse_inbox/status"
  # 返回: {"configured": true, "stored": 12}
  ```
- 拉取最近收到的消息（默认 `limit=50`，上限 `500`，按收到时间顺序返回）：
  ```bash
  curl -H "Authorization: Bearer <RELAYHUB_API_TOKEN>" \
    "https://<relayhub-host>/api/plugins/muse_inbox/messages?limit=50"
  # 返回: {"items": [...], "total": 12}
  ```

### 方式 2：直接读取持久化文件

插件数据位于宿主 `{data_dir}/plugin-data/muse_inbox/`：
- `inbox.jsonl`：每行一条 JSON 记录，字段与原版完全一致：
  ```json
  {
    "msgid": "1234567890",
    "from": "zhangsan",
    "type": "text",
    "content": "消息正文",
    "pic_url": "",
    "media_id": "",
    "recognition": "",
    "create_time": 1700000000,
    "received_at": "2026-12-15T11:10:01.123456+00:00"
  }
  ```
- `seen.json`：按换行分隔的最近 500 条已处理 `msgid` 文本列表，可直接沿用旧版迁移文件。

---

## 五、常见排障

1. **企微后台验证 URL 失败（HTTP 400）**：
   - 请确认已在 RelayHub 保存 `corpid`、`token`、`encoding_aes_key`（严格 43 位字符），且与企业微信后台完全一致。
2. **消息已收到并落盘，但未收到自动回执**：
   - 检查 `ack` 开关是否开启、`agentid` 与 `corpsecret` 是否配置正确；
   - 确认 RelayHub 出口 IP 已加入企业微信应用的「企业可信 IP」白名单；
   - 查看宿主 `{data_dir}/plugin-logs/muse_inbox.log` 中的脱敏告警日志。回执失败不会影响消息落盘或企微 `200 success` 响应。
3. **重复收到企微推送但 `inbox.jsonl` 未重复写入**：
   - 插件基于 `seen.json` + POSIX `flock` 对 `msgid` 执行原子去重，属正常防重机制。
