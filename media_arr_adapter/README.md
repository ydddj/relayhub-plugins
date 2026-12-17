# 统一影音与 *arr 入站适配器（`media_arr_adapter`）

- **插件 ID**：`media_arr_adapter`
- **当前版本**：`2.1.0`
- **适用宿主**：RelayHub `>= 2.0.0`
- **能力声明**：`ingest`、`monitor`
- **入口命令**：`bin/media_arr_adapter`

## 功能特性

只需安装这一个官方插件，即可统一接入主流 NAS / HomeLab 影音与下载自动化生态的 8 类 Webhook：

1. **Jellyfin**：支持 Webhook Plugin 的 JSON / form 负载（入库、播放开始/停止、字幕/认证异常与测试事件）；
2. **Plex**：原生兼容 `multipart/form-data`（自动解析 `payload` JSON 并安全跳过二进制 JPEG 缩略图附件防内存放大）与纯 JSON 负载；
3. **Sonarr**：支持 `Grab` / `Download` / `Upgrade` / `Rename` / `EpisodeFileDelete` / `Health` / `Test`，自动拼接单集 `S01E05` 或多集区间 `S01E01-E03` 与画质升级标识；
4. **Radarr**：支持 `Grab` / `Download` / `Upgrade` / `MovieAdded` / `MovieDelete` / `Health` / `Test`，自动提取画质、体积、发布组与 TMDB/IMDb 海报与资料页链接；
5. **Prowlarr**：支持 `Grab` / `Health` / `HealthRestored` / `ApplicationUpdate` / `Test`，异常告警自动同步至监控中心；
6. **qBittorrent**：兼容 JSON 与 `application/x-www-form-urlencoded` 完成脚本回调，提取片名、分类、标签、体积、分享率与保存路径；
7. **Transmission**：兼容 `TR_TORRENT_*` 环境变量脚本回调及 RPC 风格 JSON/form 负载；
8. **MoviePilot**：兼容 v1/v2 Webhook JSON（入库整理、下载、订阅、站点签到等），自动解析 `data.mediainfo` 与 `data.meta`。

## 内置 MiniJinja 默认模板

- `media_arr.library.new`：新片入库 / 整理完成
- `media_arr.download.complete`：下载完成 / 导入升级
- `media_arr.grab`：资源抓取 / 订阅命中
- `media_arr.playback`：播放事件
- `media_arr.health`：健康告警 / 系统事件

## 安全设计

- **可选入站共享密钥鉴权**：配置 `webhook_secret` 后，入站请求须携带 `X-Webhook-Secret`、`X-Media-Secret` 或 `Authorization: Bearer <secret>`（恒定时间校验，绝不回显或落盘日志）；
- **海报与详情外链防 SSRF / 零凭据泄露**：仅放行 `http(s)://`，严禁 `javascript:` / `data:` / `file:` 及 `user:pass@host`，自动剥离 `api_key` / `token` / `X-Plex-Token` 等敏感查询参数；默认 `trust_payload_urls = false` 时仅采信显式配置的服务基础地址及白名单公开海报/资料库域名；
- **请求体上限防护**：Raw 请求体上限 2 MiB、JSON 段上限 512 KiB，超限优雅返回 HTTP 413。

详细配置与 8 类服务接入示例见 [USAGE.md](USAGE.md)。
