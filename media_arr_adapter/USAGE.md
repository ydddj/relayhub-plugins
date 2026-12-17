# `media_arr_adapter` 使用与接入指南（v2.1.0）

## 1. 入站地址规则

插件向 RelayHub 宿主注册以下入站别名（均支持 `POST`，兼容 `application/json`、`multipart/form-data`、`application/x-www-form-urlencoded`）：

- 指定来源与路由：`/api/service/media-arr/notify/{source}/{route_id}`
- 自动识别来源并指定路由：`/api/service/media-arr/notify/{route_id}`
- 自动识别来源并使用插件默认路由：`/api/service/media-arr/notify`

可选来源指定方式（优先级从高到低）：
1. 路径参数 `{source}`（取值：`jellyfin` / `plex` / `sonarr` / `radarr` / `prowlarr` / `qbittorrent` / `transmission` / `moviepilot`）
2. 查询参数 `?source=sonarr`
3. 请求头 `X-Media-Source: sonarr`
4. 省略时由插件根据 Payload 结构自动识别

## 2. 安全建议（强烈推荐）

1. **公网暴露请务必配置 `webhook_secret`**：
   - 未配置时保持开放兼容，便于局域网快速联调；
   - 配置后所有入站请求必须携带以下任一请求头，否则返回 `401 Unauthorized`：
     - `X-Webhook-Secret: <你的密钥>`
     - `X-Media-Secret: <你的密钥>`
     - `Authorization: Bearer <你的密钥>`
2. **保持 `trust_payload_urls = false`（默认）**：
   - 仅在插件配置中填写可信的 `jellyfin_base_url` / `plex_base_url` / `moviepilot_base_url`；
   - 插件会自动放行公开 HTTPS 海报与资料库域名（`image.tmdb.org`、`artworks.thetvdb.com`、`www.themoviedb.org`、`www.imdb.com`），并强制剥离 URL 中的 `api_key`、`X-Plex-Token`、`token` 等查询参数。

## 3. 8 类服务 Webhook 接入示例

假设你的 RelayHub 地址为 `https://relay.example.com`，目标通知路由为 `media`。

### 3.1 Jellyfin（Webhook Plugin）
- **Webhook Url**：`https://relay.example.com/api/service/media-arr/notify/jellyfin/media`
- **Request Header**：`X-Webhook-Secret: <密钥>`（如已启用）
- **Send All Properties**：建议勾选（或使用默认 JSON 模板，包含 `NotificationType`、`ItemType`、`Name`、`SeriesName`、`SeasonNumber`、`EpisodeNumber`、`ItemId` 等字段）。

### 3.2 Plex
- 在 Plex Web **设置 → Webhooks → 添加 Webhook**：
  - URL：`https://relay.example.com/api/service/media-arr/notify/plex/media`
- Plex 默认发送 `multipart/form-data`（包含 `payload` JSON 与 JPEG 缩略图），插件原生兼容并自动跳过二进制缩略图附件。
- 注意：Plex 原生 Webhook 不支持自定义 Header；若需公网鉴权，建议在反代层限制来源或仅内网访问。

### 3.3 Sonarr
- **Settings → Connect → + → Webhook**：
  - URL：`https://relay.example.com/api/service/media-arr/notify/sonarr/media`
  - Method：`POST`
  - 勾选：`On Grab`、`On Import Complete`、`On Upgrade`、`On Health Issue`、`On Health Restored`
  - 可在 `ignore_events` 中添加 `Test` 屏蔽测试事件。

### 3.4 Radarr
- **Settings → Connect → + → Webhook**：
  - URL：`https://relay.example.com/api/service/media-arr/notify/radarr/media`
  - Method：`POST`
  - 勾选：`On Grab`、`On Import Complete`、`On Upgrade`、`On Movie Added`、`On Health Issue`。

### 3.5 Prowlarr
- **Settings → Connect → + → Webhook**：
  - URL：`https://relay.example.com/api/service/media-arr/notify/prowlarr/media`
  - Method：`POST`
  - 勾选：`On Grab`、`On Health Issue`、`On Health Restored`、`On Application Update`。

### 3.6 qBittorrent（下载完成外部程序脚本）
在 qBittorrent **设置 → 下载 → Torrent 完成时运行外部程序** 中配置：

```bash
curl -sS -X POST "https://relay.example.com/api/service/media-arr/notify/qbittorrent/media" \
  -H "X-Webhook-Secret: <你的密钥>" \
  --data-urlencode "event=completed" \
  --data-urlencode "name=%N" \
  --data-urlencode "category=%L" \
  --data-urlencode "tags=%G" \
  --data-urlencode "size=%Z" \
  --data-urlencode "content_path=%F" \
  --data-urlencode "hash=%I"
```

### 3.7 Transmission（`script-torrent-done-filename` 脚本）
在 Transmission 完成回调脚本中添加：

```bash
#!/bin/sh
curl -sS -X POST "https://relay.example.com/api/service/media-arr/notify/transmission/media" \
  -H "X-Webhook-Secret: <你的密钥>" \
  --data-urlencode "event=completed" \
  --data-urlencode "TR_TORRENT_NAME=${TR_TORRENT_NAME}" \
  --data-urlencode "TR_TORRENT_DIR=${TR_TORRENT_DIR}" \
  --data-urlencode "TR_TORRENT_HASH=${TR_TORRENT_HASH}" \
  --data-urlencode "TR_TORRENT_LABELS=${TR_TORRENT_LABELS}"
```

### 3.8 MoviePilot（v1 / v2 Webhook 通知渠道）
- **Webhook URL**：`https://relay.example.com/api/service/media-arr/notify/moviepilot/media`
- **请求方式**：`POST`（JSON）
- **请求头**：`X-Webhook-Secret: <你的密钥>`（如已启用）
- 在插件配置中填写 `moviepilot_base_url` 后，相对路径详情链接将自动补全为安全完整 URL。

## 4. 监控中心状态上报

每次成功接收并解析事件后，插件会自动向 RelayHub 监控中心上报对应来源的监控实体（`entity_key` 为 `media_arr:<source>`，分类 `media`），记录最近收到事件的时间戳（`last_event_at`）、原始事件名与脱敏摘要；当收到 `Health` 告警或下载错误时自动将状态置为 `warn` / `error`。
