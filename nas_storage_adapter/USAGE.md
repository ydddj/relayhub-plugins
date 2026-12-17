# nas_storage_adapter 使用指南 (v2.3.0)

## 1. 入站地址格式
在 RelayHub 启用 `nas_storage_adapter` 后，可使用以下入站地址（优先推荐带 `{source}` 显式隔离）：

- 显式平台 + 路由：`POST https://<relayhub>/api/service/nas-storage/notify/{source}/{route_id}`
- 自动识别平台 + 指定路由：`POST https://<relayhub>/api/service/nas-storage/notify/{route_id}`
- 使用插件默认路由：`POST https://<relayhub>/api/service/nas-storage/notify?source={source}`

其中 `{source}` 支持：`synology`（别名 `dsm`）、`truenas`、`unraid`、`pve`（别名 `proxmox`）、`omv`（别名 `openmediavault`）。

## 2. 鉴权配置（Fail-Closed）
为防止未授权告警伪造，**必须**在插件配置中设置对应平台的独立 Token（如 `truenas_token`）或通用回退 `default_token`（支持 `env:MY_TOKEN` 从环境变量读取）。未配置 Token 时所有入站请求将返回 `403`。

各平台支持的鉴权 Header（不区分大小写）：
- 通用 Header：`Authorization: Bearer <token>`、`X-RelayHub-Token: <token>`、`X-Webhook-Token: <token>`
- Synology DSM：`X-Synology-Token` / `X-DSM-Token`
- TrueNAS：`X-TrueNAS-Token`
- Unraid：`X-Unraid-Token`
- Proxmox VE：`X-PVE-Token` / `X-Proxmox-Token`
- OpenMediaVault：`X-OMV-Token`

## 3. 各平台快速接入示例

### Synology DSM
在「控制面板 → 通知设置 → Webhook」新增自定义 Webhook，请求头添加 `X-Synology-Token: <token>`，Body 使用 JSON（推荐）或 Form/纯文本：
```json
{
  "hostname": "DS920-Main",
  "title": "Storage Pool 1 degraded",
  "text": "Storage Pool 1 on DS920-Main has entered degraded mode.",
  "level": "warning",
  "storage_pool": "Storage Pool 1"
}
```

### TrueNAS (CORE / SCALE)
在「System Settings → Alert Services」新增 Webhook，配置 URL 为 `/api/service/nas-storage/notify/truenas/{route_id}` 并附带 `Authorization: Bearer <token>`。插件自动解析 `klass`、`level`、`formatted`、`node`、`dismissed` 与 `args`。

### Unraid
在「Settings → Notification Settings → Notification Agents」配置自定义 Webhook，附带 `X-Unraid-Token: <token>`，支持标准 `event` / `subject` / `description` / `importance` 字段。

### Proxmox VE (PVE 8.1+)
在「Datacenter → Notifications → Notification Targets」新建 Webhook Target，配置 Header `X-PVE-Token: <token>`，Body 使用 PVE 标准 JSON（含 `title`、`message`、`severity`、`fields`）。

### OpenMediaVault (OMV)
通过 Monit / mdadm / smartd 告警转发脚本 POST JSON 至 `/api/service/nas-storage/notify/omv/{route_id}`，附带 `X-OMV-Token: <token>`，字段包含 `host`、`service`、`event`、`description`、`level`。

## 4. 过滤、容量阈值与恢复闭环
- **容量水位升级**：当检测到容量类告警并提取到使用率百分比时，若达到 `capacity_warn_percent`（默认 80%）自动升级为 `warning`，达到 `capacity_crit_percent`（默认 90%）自动升级为 `critical`。
- **最低严重级别**：通过 `min_severity`（`info` / `warning` / `critical`）过滤低级别非恢复告警；`resolved` 恢复通知由 `notify_on_recovery` 独立控制（默认开启），不会被 `min_severity` 误拦截。
- **稳定指纹**：所有告警与对应恢复事件均生成相同的 `dedup_key`（格式 `nas_storage:<source>:<host>:<category>:<target>`）与 16 位 `fingerprint`，便于 RelayHub 宿主聚合与自动恢复。
