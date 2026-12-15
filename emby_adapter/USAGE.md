# `emby_adapter` 使用指南

`emby_adapter`（版本 `2.1.0`，兼容 RelayHub `>= 2.0.0`）是 RelayHub 官方 Emby 媒体事件适配器插件，支持接收 Emby Server Webhook（标准 JSON、`multipart/form-data`、`application/x-www-form-urlencoded`），自动提取剧集季集（如 `S01E05`）、评分、画质与编码规格、播放进度、无凭据海报图与详情跳转链接，经 RelayHub 模板引擎渲染并路由投递，同时上报 Emby 服务监控状态。

---

## 一、安装与启用

1. 打开 RelayHub Web 控制台，进入 **插件中心 → 插件商店**。
2. 找到 **Emby 媒体通知适配器 (`emby_adapter`)**，点击 **安装**（已安装旧版时可一键 **更新**）。
3. 安装完成后点击 **启用**，并在插件配置页填写服务器地址与默认路由，保存即可生效。
4. 插件启用时会自动同步 4 套官方默认模板（`emby.library.new`、`emby.playback.start`、`emby.playback.stop`、`emby.system.event`）；若您此前在模板管理中自定义过同名模板，插件升级绝不会覆盖您的修改。

---

## 二、核心配置项说明

| 配置项 (`key`) | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| **Emby 公网地址** (`emby_base_url`) | 文本 | 空 | 用于拼接详情链接（`push_link_url`）与海报图 URL（`push_img_url`）。仅采信合法 `http://` / `https://` 地址，自动剥离 query/fragment，拒绝内嵌账号密码。 |
| **Emby API Key** (`emby_api_key`) | 密码（脱敏） | 空 | 向后兼容保留字段。出于零密钥外泄安全策略，**绝不会**拼接到外发的海报图 URL、详情链接、日志或监控元数据中。 |
| **默认通知路由** (`default_route`) | 路由选择 | 空 | 当 Webhook 请求路径未显式指定 `{route_id}`（即调用 `/api/service/emby/notify`）时使用的兜底通知路由。 |
| **忽略事件列表** (`ignore_events`) | 文本 | 空 | 逗号分隔需要忽略的 Emby Event 名称（大小写不敏感），例如：`system.webhooktest,playback.progress`。 |
| **附带海报图片** (`include_poster`) | 开关 | 开启 (`true`) | 开启后在存在有效 Emby 地址时自动生成无凭据海报图 URL（剧集优先使用 `SeriesId`，回退 `Item.Id`）。 |
| **附带详情链接** (`include_link`) | 开关 | 开启 (`true`) | 开启后在存在有效 Emby 地址时自动生成指向 Emby 详情页的跳转链接。 |
| **允许回退使用 Payload Server.Url** (`trust_payload_server_url`) | 开关 | 关闭 (`false`) | 默认关闭（推荐）。开启后仅当未配置 `emby_base_url` 时回退使用 Webhook 负载中的 `Server.Url`（同样绝不附带 API Key）。 |

---

## 三、Emby Webhook 接入示例

1. 登录 Emby Server 管理后台，进入 **通知（Notifications）→ 添加通知 → Webhooks**。
2. 填写 **Webhook URL**（二选一）：
   - 指定路由投递：`https://<relayhub-host>/api/service/emby/notify/<route_id>`
   - 使用插件默认路由：`https://<relayhub-host>/api/service/emby/notify`
3. 在 **请求头（Request Headers）** 中添加 RelayHub API Token：
   - `Authorization: Bearer <RELAYHUB_API_TOKEN>`（或 `X-RelayHub-Token: <RELAYHUB_API_TOKEN>`）
4. 勾选需要推送的事件（如新媒体入库、开始播放、停止播放、登录失败等），点击 **发送测试通知** 验证。

### `curl` 模拟测试示例

```bash
curl -X POST "https://<relayhub-host>/api/service/emby/notify/<route_id>" \
  -H "Authorization: Bearer <RELAYHUB_API_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "Event": "library.new",
    "Title": "示例影片入库",
    "Server": { "Name": "MyEmby" },
    "Item": { "Id": "10001", "Type": "Movie", "Name": "示例影片", "ProductionYear": 2026 }
  }'
```

---

## 四、常见排障

1. **Emby 测试请求返回 `401 Unauthorized`**：
   - 检查 Webhook 请求头是否正确携带 `Authorization: Bearer <RELAYHUB_API_TOKEN>` 或 `X-RelayHub-Token`，且 Token 与 RelayHub 宿主配置一致。
2. **收到 Webhook 但未推送通知**：
   - 确认请求路径中填写了有效的 `<route_id>`，或在插件配置中设置了 **默认通知路由** (`default_route`)；
   - 检查事件名是否被加入了 **忽略事件列表** (`ignore_events`)。
3. **通知卡片未显示海报图或详情链接**：
   - 确认已填写合法的 `https://...` **Emby 公网地址** (`emby_base_url`)，且开启了 `include_poster` / `include_link`；
   - 若仅在内网使用且 Emby 负载中自带有效 `Server.Url`，可按需开启 `trust_payload_server_url`。
4. **认证失败事件监控告警**：
   - 当 Emby 上报 `user.authenticationfailed` 事件时，插件会自动向宿主监控页写入 `warn` 状态，便于及时发现异常登录尝试。
