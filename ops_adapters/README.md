# `ops_adapters` — RelayHub v2 运维三合一官方插件

本插件为 RelayHub >= 2.0.0 官方独立 Rust 插件（当前版本 `2.1.0`，`api_version: 2`，`runtime: "command"`），采用纯 `rustls-tls` 零 OpenSSL 依赖构建，聚合以下四大运维能力：

1. **Proxmox VE / Gotify 入站适配**（`ingest` + `monitor`）
   - 入站别名：
     - `POST /api/service/pve/notify/{route_id}`
     - `POST /api/service/pve/notify/{route_id}/message`（兼容 Gotify `/message` 客户端）
   - 支持 Proxmox VE Webhook JSON、Gotify JSON、`application/x-www-form-urlencoded` 及纯文本回退。
   - 自动识别备份事件（`pve.backup`）、高优告警（`pve.alert`）与普通通知（`pve.general`），经宿主 MiniJinja 模板渲染投递，并上报监控实体 `pve:<node_or_host>`（`category: "infra"`）。

2. **Watchtower 容器更新入站适配**（`ingest` + `monitor`）
   - 入站别名：`POST /api/service/watchtower/notify/{route_id}`
   - 支持 Shoutrrr/Watchtower JSON（`title` / `message` / `entries` / `report`）与多行纯文本日志（解析 `Scanned` / `Updated` / `Failed` / `Skipped` 计数及容器名列表）。
   - 自动选择 `watchtower.failed` / `watchtower.updated` / `watchtower.summary` 模板入队，并上报 `watchtower:host`（`category: "container"`）。

3. **哪吒监控通知增强钩子**（`notify_hook` + `monitor`）
   - 挂载于 `/api/service/notify`，严格分离**来源判定**与**状态分类**：
     - 仅在 `enable_nezha_hook` 为 `true`（默认开启）且命中 `nezha_routes`（可选专用路由白名单）或 `nezha_keywords`（默认仅含显式哪吒来源标识 `哪吒,nezha,[哪吒],[nezha],nezha-dashboard`）时触发；
     - 确认来源后再按离线/掉线/宕机/告警/高负载/恢复/上线分类标题状态前缀图标（`🔴` / `🟢` / `🟠`，已有图标不重复追加），提取节点名称并上报 `nezha:<node_name>`（`category: "server"`）；
     - 普通业务告警（即使含「告警」「恢复」「CPU」等词）与关闭开关时一律原样透传、不产生任何监控记录。

4. **HTTP 服务定时健康巡检**（`schedule` + `monitor`）
   - 定时任务：`http_probe`（默认每 300 秒，`default_enabled: false`）。
   - 解析 `probe_targets`（每行 `名称|https://url|期望状态码(默认200)`），仅允许 `http://` / `https://`，超时限幅 `1..=20s`；期望状态码为 `3xx`（`300..=399`）时自动禁用重定向跟随，直接校验原始 3xx 状态码。
   - 上报每个目标到 `probe:<slug>`（`category: "http"`），异常目标经 `probe_alert_route`（或 `default_route`）告警；所有输出 URL 严格剔除 `userinfo`、`query` 与 `fragment`。

---

## 官方默认模板（6 套）

安装/启用时自动同步至宿主 `templates` 表（兼容无参 `| select` 过滤器，用户修改后升级不覆盖）：

| 模板 ID | 名称 | 说明 |
| :--- | :--- | :--- |
| `pve.backup` | PVE 备份通知 | 节点、状态、摘要、任务详情 |
| `pve.alert` | PVE 节点/集群告警 | 级别、节点/来源、标题、正文 |
| `pve.general` | PVE / Gotify 通用运维通知 | 节点/来源、优先级、正文 |
| `watchtower.updated` | Watchtower 容器更新完成 | 更新/失败/跳过/扫描计数、更新容器清单、摘要 |
| `watchtower.failed` | Watchtower 更新失败告警 | 失败/更新/跳过计数、失败与已更新清单、摘要 |
| `watchtower.summary` | Watchtower 巡检/扫描摘要 | 扫描/更新/失败/跳过计数、摘要 |

---

## 构建、测试与打包

所有命令默认在 Docker `rust:1.86-bookworm` 中执行，复用 `-v medifind-cargo-cache:/usr/local/cargo/registry` 与专属目标卷 `-v relayhub-plugin-ops-target:/work/target`：

```bash
cd plugins/ops_adapters
make test      # cargo test --locked
make clippy    # cargo clippy --locked --all-targets -- -D warnings
make build     # cargo build --locked --release
make package   # 生成 dist/ops_adapters-2.1.0.tar.gz（含 plugin.json + bin/ops-adapters）
```
