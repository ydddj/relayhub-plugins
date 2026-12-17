# `rss_release_watcher` 使用指南（v2.3.0）

## 1. 快速配置

在 RelayHub 插件配置页启用 `rss_release_watcher` 后：

1. 选择目标 **通知路由**（`route_id`）；
2. 在 **订阅源列表**（`sources`）中填写订阅源，支持两种格式：

### 简化按行格式

```text
RelayHub Releases|https://github.com/ydddj/relayhub/releases.atom
安全公告|https://example.com/security/rss.xml
```

### 结构化 JSON 数组格式（支持单源精细过滤与独立鉴权）

```json
[
  {
    "name": "RelayHub Releases",
    "url": "https://github.com/ydddj/relayhub/releases.atom",
    "ignore_prerelease": true,
    "include_regex": "^v\\d+\\.\\d+\\.\\d+",
    "max_items_per_poll": 5
  },
  {
    "name": "私有 RSS 源",
    "url": "https://feeds.example.com/private.xml",
    "bearer_token": "your-bearer-token",
    "headers": {
      "X-API-Key": "your-api-key"
    },
    "include_keywords": ["security", "cve"],
    "exclude_keywords": ["draft"]
  }
]
```

## 2. 首次订阅防刷屏说明

- 默认 `notify_on_first_run = false`：新增订阅源首次轮询时仅将当前条目写入本地已读基线（`initialized = true`），**不会推送历史旧条目**；
- 后续定时轮询（默认每 900 秒，计划任务 ID：`poll_feeds`）仅推送未在 `seen_ids` 中出现且通过过滤规则的新条目；
- 若单次轮询单个源新增超过 `max_items_per_poll`（默认 5 条，范围 1–50），将自动合并为一条汇总通知。

## 3. 支持的调用动作（stdin JSON）

- `manifest` / `config_schema` / `health`
- `schedule_tick`（`schedule_id: "poll_feeds"`）
- `check_now`（可选 `target` 按源名称/URL 过滤，可选 `notify: false` 仅巡检不推送）
- `status`（查看所有订阅源已持久化基线与最近拉取状态）

## 4. 安全边界

- 生产环境默认拒绝任何指向环回、私网（RFC 1918）、云元数据（`169.254.169.254`）、CGNAT 或本地域名的订阅源及 3xx 重定向目标；
- 跨源重定向自动剥离 `Authorization` 与自定义鉴权 Header；
- 单次响应体超过 2 MiB 时立即中止读取并返回错误。
