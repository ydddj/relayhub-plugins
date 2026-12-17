# `ndu_monitor` — RelayHub v2 NDU 更新监控官方插件

本插件为 RelayHub `>= 2.0.0` 官方独立 Rust 插件（当前版本 `2.3.0`，`api_version: 2`，`runtime: "command"`），采用纯 `rustls-tls` 零 OpenSSL 系统库依赖构建，用于周期性检查 DockerHub 镜像与 GitHub Releases 更新并通过 RelayHub 路由推送通知。

## 核心能力

1. **定时巡检（`schedule` + `monitor`）**
   - 定时任务：`poll_registries`（默认间隔 `3600` 秒，`default_enabled: true`，`category: "monitor"`）。
   - 采用**有界并发**（默认并发度 `8`）检查配置的 GitHub 仓库（`GET /repos/{owner}/{repo}/releases?per_page=1`）和 DockerHub 镜像（`GET /v2/repositories/{ns}/{repo}/tags/{tag}`），并强制执行**整轮总时限预算**（默认 `20s`，单次请求超时默认 `8s` 且按剩余预算动态收紧），确保在宿主 `30s` 命令超时上限内稳定完成状态落盘与通知输出。
   - **首次运行静默建基线**：无历史状态或 `releases` / `images` 均为空时仅原子落盘基线，不补发历史更新。
   - **完全兼容旧版 `state.json`**：直接读取 `${RELAYHUB_PLUGIN_DATA_DIR}/state.json`（格式 `{"releases": {...}, "images": {...}, "updated_at": ...}`），写入采用同目录临时文件 + `rename` 原子替换。
   - **单条失败/超时防误报**：单个仓库或镜像查询失败或触达整轮时限时记录脱敏日志并跳过，**保留该条目原有基线值**；同轮已完成探测的条目照常更新 `state.json` 并产生通知；全部失败时监控状态上报 `error`，至少 1 项成功时上报 `healthy` 并附清晰失败/超时计数摘要。
   - **监控实体**：上报至 `entity_key: "ndu_monitor:registry"`（`name: "NDU 镜像与仓库更新"`，`category: "container"`）。

2. **状态查询入站接口（`ingest`）**
   - `GET /api/plugins/ndu_monitor/status`（亦支持 `/status`）：返回 JSON：
     ```json
     {
       "enabled": true,
       "configured": true,
       "repos": 2,
       "images": 3,
       "known_releases": 2,
       "known_images": 3
     }
     ```

3. **零泄露凭据保护**
   - `github_token` 在清单中标记为 `password` + `secret: true`，仅用于发送 GitHub API `Authorization: Bearer` 请求头。
   - 所有 stderr 日志、错误消息、监控摘要及状态文件均强制脱敏，严禁输出或落盘 `github_token`。

## 构建、测试与打包

所有命令默认在 Docker `rust:1.86-bookworm` 环境中执行：

```bash
cd ndu_monitor
make test      # cargo test --locked
make clippy    # cargo clippy --locked --all-targets -- -D warnings
make build     # cargo build --locked --release
make package   # 生成确定性归档 dist/ndu_monitor-2.3.0.tar.gz
```
