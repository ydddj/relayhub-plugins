# `rss_release_watcher` — RelayHub RSS / Atom / GitHub Release 订阅监控插件

- **插件 ID**：`rss_release_watcher`
- **版本**：`2.3.0`
- **插件 API**：`v2`（`runtime: command`，`entrypoint: bin/rss_release_watcher`）
- **能力与权限**：`capabilities: ["schedule", "monitor"]`，`requested_scopes: ["deliveries:enqueue", "monitors:write"]`

## 核心特性

1. **多格式订阅兼容**：
   - 原生轻量零 Panic 解析 **RSS 2.0**、**Atom 1.0** 与 **GitHub Releases Atom**（如 `https://github.com/<owner>/<repo>/releases.atom`）；
   - 自动识别 GitHub 仓库名、发布版本 Tag、预发布版本（`-alpha`/`-beta`/`-rc`/`-dev`/`-nightly` 等），并生成高可读发布通知模板。
2. **条件请求与有界去重**：
   - 自动持久化并附带 `If-None-Match`（`ETag`）与 `If-Modified-Since`（`Last-Modified`），服务端返回 `304 Not Modified` 时零解析直接跳过；
   - 按订阅源维护有界 LRU/FIFO 已读窗口（每源上限 1000 条），跨进程 POSIX `flock` + 原子写盘（`0600`）防并发覆写。
3. **防刷屏与精细过滤**：
   - **首次订阅默认静默建基线**（`notify_on_first_run = false`），不推送历史旧条目；
   - 单次轮询单源超出 `max_items_per_poll`（默认 5 条）时自动合并为一条汇总通知；
   - 支持全局与单源关键词白名单/黑名单、正则表达式白名单/黑名单（上限 256 字符）与忽略 Prerelease 开关。
4. **纵深安全防护**：
   - 严格 SSRF 与 DNS Rebinding 防护：仅允许 `http://` / `https://`、拒绝内联凭据 URL、拒绝环回/私网/链路本地/云元数据/CGNAT/IPv4-mapped IPv6 地址，并在每次请求及最多 3 次 3xx 跳转后重做完整校验并绑定已校验的 `SocketAddr`；
   - 响应体硬上限 2 MiB、单源请求超时可配置（2–30 秒）；
   - 所有鉴权 Token / 自定义 Header 密钥严格脱敏，绝不写入日志、状态文件或告警回显。

## 本地构建与校验

```bash
cd /data/code/relayhub-plugins
cargo test -p rss_release_watcher --locked --lib --bins --tests
cargo clippy -p rss_release_watcher --all-targets --locked -- -D warnings
```
