# RelayHub Official Plugin Store

本仓库为 RelayHub 官方插件商店公开分发仓（当前 Release：`plugins-v2.5.0`），仅托管商店索引 `catalog.json`、多架构预编译 GitHub Release 产物（`linux-amd64` / `linux-arm64` + `SHA256SUMS`）与各插件用户使用文档。

## 在线商店订阅地址

```text
https://raw.githubusercontent.com/ydddj/relayhub-plugins/main/catalog.json
```

RelayHub `v2.1.0+` 默认内置该订阅地址，打开 Web 控制台 **插件中心 → 插件商店** 即可一键安装或在线热更新。

## 官方插件清单

| 插件 ID | 名称 | 版本 | 分类 | 文档 |
| :--- | :--- | :--- | :--- | :--- |
| `ai_triage_hook` | AI 告警初诊与一句话摘要 | `2.1.0` | `ops` | [README](ai_triage_hook/README.md) · [USAGE](ai_triage_hook/USAGE.md) |
| `analytics_dashboard` | 多维统计大盘与告警报表 | `2.3.1` | `monitor` | [README](analytics_dashboard/README.md) · [USAGE](analytics_dashboard/USAGE.md) |
| `baiyun_traffic` | 白菜云流量监控 | `2.3.1` | `monitor` | [README](baiyun_traffic/README.md) · [USAGE](baiyun_traffic/USAGE.md) |
| `brideck_status` | BriDeck 状态监控 | `1.0.0` | `monitor` | [README](brideck_status/README.md) · [USAGE](brideck_status/USAGE.md) |
| `channels_ext` | 扩展通知渠道合集 | `2.1.1` | `channel` | [README](channels_ext/README.md) · [USAGE](channels_ext/USAGE.md) |
| `emby_adapter` | Emby 媒体通知适配器 | `2.1.1` | `media` | [README](emby_adapter/README.md) · [USAGE](emby_adapter/USAGE.md) |
| `git_ci_adapter` | Git 与 CI/CD 入站适配器 | `2.3.0` | `ops` | [README](git_ci_adapter/README.md) · [USAGE](git_ci_adapter/USAGE.md) |
| `media_arr_adapter` | 统一影音与 *arr 入站适配器 | `2.1.0` | `media` | [README](media_arr_adapter/README.md) · [USAGE](media_arr_adapter/USAGE.md) |
| `muse_inbox` | Muse 收件箱 | `2.1.0` | `bot` | [README](muse_inbox/README.md) · [USAGE](muse_inbox/USAGE.md) |
| `nas_storage_adapter` | NAS 与存储告警适配器 | `2.3.0` | `ops` | [README](nas_storage_adapter/README.md) · [USAGE](nas_storage_adapter/USAGE.md) |
| `ndu_monitor` | 更新监控 | `2.5.0` | `monitor` | [README](ndu_monitor/README.md) · [USAGE](ndu_monitor/USAGE.md) |
| `ops_adapters` | 运维三合一适配器（PVE / Watchtower / 哪吒） | `2.1.1` | `ops` | [README](ops_adapters/README.md) · [USAGE](ops_adapters/USAGE.md) |
| `public_ip_monitor` | 公网 IP 变更监控 | `2.3.1` | `monitor` | [README](public_ip_monitor/README.md) · [USAGE](public_ip_monitor/USAGE.md) |
| `qywx_bot` | 企业微信双向回调 Bot | `2.1.0` | `bot` | [README](qywx_bot/README.md) · [USAGE](qywx_bot/USAGE.md) |
| `rss_release_watcher` | RSS / Atom / GitHub Release 订阅监控 | `2.3.0` | `monitor` | [README](rss_release_watcher/README.md) · [USAGE](rss_release_watcher/USAGE.md) |
| `silence_oncall` | 静默排班与值班分派 | `2.3.1` | `ops` | [README](silence_oncall/README.md) · [USAGE](silence_oncall/USAGE.md) |
| `tls_domain_monitor` | TLS 证书与域名到期监控 | `2.3.1` | `monitor` | [README](tls_domain_monitor/README.md) · [USAGE](tls_domain_monitor/USAGE.md) |
| `webhook_studio` | 多源 Webhook 接入与调试台 | `2.3.1` | `ops` | [README](webhook_studio/README.md) · [USAGE](webhook_studio/USAGE.md) |
