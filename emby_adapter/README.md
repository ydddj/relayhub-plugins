# `emby_adapter` — RelayHub v2 官方 Emby 媒体通知适配器插件

`emby_adapter` 是面向 **RelayHub >= 2.0.0** 的独立官方插件（`api_version: 2`，`runtime: "command"`），用于接收 Emby Server Webhook（兼容标准 JSON、`multipart/form-data` 与 `application/x-www-form-urlencoded`），提取剧集季集（如 `S01E05`）、评分、画质/编码、播放进度、海报图与详情跳转链接，经宿主 MiniJinja 模板渲染并路由投递，同时上报 Emby 媒体服务监控状态。

## 能力与权限声明

- **插件 ID**：`emby_adapter`
- **版本**：`2.1.0`（要求 `min_relayhub_version: 2.0.0`）
- **运行时**：`command`（入口：`bin/emby-adapter`）
- **Capabilities**：`ingest`, `monitor`
- **Requested Scopes**：`deliveries:enqueue`, `templates:render`, `monitors:write`（`auto_grant_scopes: true`）
- **透明入站别名（`ingest_aliases`）**：
  - `POST /api/service/emby/notify/{route_id}`
  - `POST /api/service/emby/notify`（未指定路径 `route_id` 时使用配置项 `default_route`）
- **鉴权边界**：`public_paths: []`，由 RelayHub 宿主统一校验 API Token，本插件不自行校验宿主 Token，且在日志与错误响应中严格脱敏凭据。

## 配置项说明（`config_schema`）

| 字段 Key | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `emby_base_url` | `text` | `""` | Emby 公网访问地址，用于拼接无凭据海报图与详情链接（仅采信合法 `http(s)://`，自动剥离 `query`/`fragment`，拒绝内嵌凭据） |
| `emby_api_key` | `password` (`secret: true`) | `""` | 向后兼容保留字段（严格脱敏）；出于零密钥外泄原则，**绝不**拼入外发的 `push_img_url`、`push_link_url`、通知队列、日志或监控元数据 |
| `default_route` | `route_select` | `""` | 当请求路径未携带 `route_id` 时的兜底通知路由 |
| `ignore_events` | `text` | `""` | 逗号分隔的忽略事件列表（大小写不敏感），例如 `system.webhooktest,playback.progress` |
| `include_poster` | `switch` | `true` | 控制是否生成无凭据海报图 `push_img_url`（优先 `Item.SeriesId`，回退 `Item.Id`） |
| `include_link` | `switch` | `true` | 控制是否生成 Emby 详情跳转 `push_link_url` |
| `trust_payload_server_url` | `switch` | `false` | 默认关闭（推荐）。开启后仅当未配置 `emby_base_url` 时才回退使用 Webhook payload 中的 `Server.Url`（且同样绝不附带 `emby_api_key`） |

## 内置 4 套官方模板（`default_templates`）

安装或启用插件时自动同步到宿主 `templates` 表（若用户已在 Web 台编辑过则绝不覆盖）：

1. **`emby.library.new`**（新片入库）：包含媒体类型图标/片名、剧集/季集（`S01E05`）、年份、评分、分辨率/编码（如 `4K / HEVC / HDR`）、标签、服务器与简介，采用 `{{ [...] | select | join('\n') }}` 自动过滤空行。
2. **`emby.playback.start`**（开始播放）：包含用户、片名/季集、设备与客户端、播放方式与来源 IP。
3. **`emby.playback.stop`**（停止播放）：包含用户、片名/季集、设备、播放时长/百分比进度与是否已播完状态。
4. **`emby.system.event`**（系统/测试/登录/通用兜底）：覆盖 `system.webhooktest`、`user.authenticated`、`user.authenticationfailed`、`item.markplayed` 等通用 Emby 事件；认证失败事件同步上报 `status: "warn"` 的监控状态。

## 构建、测试与打包

在 `plugins/emby_adapter/` 目录执行（基于 Docker `rust:1.86-bookworm`，复用 `medifind-cargo-cache` 与独立 `relayhub-plugin-emby-target` 卷）：

```bash
make test      # 运行 cargo test --locked（含单元测试、模板契约测试与真实二进制 E2E）
make clippy    # 运行 cargo clippy --locked --all-targets -- -D warnings
make build     # 构建 release 二进制
make package   # 打包合规 dist/emby_adapter-2.1.0.tar.gz 及 .sha256
```

## Emby Webhook 配置示例

在 Emby 后台 **通知 / Webhooks** 中新增 Webhook URL：

- 指定路由：`https://<relayhub-host>/api/service/emby/notify/<route_id>`
- 使用插件默认路由：`https://<relayhub-host>/api/service/emby/notify`
- 请求头携带宿主 API Token：`Authorization: Bearer <RELAYHUB_API_TOKEN>`（或 `X-RelayHub-Token: <RELAYHUB_API_TOKEN>`）
