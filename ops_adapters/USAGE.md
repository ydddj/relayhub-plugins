# `ops_adapters` 使用指南

`ops_adapters`（版本 `2.1.0`，兼容 RelayHub `>= 2.0.0`）是 RelayHub 官方运维三合一适配器插件，聚合 **Proxmox VE / Gotify 入站**、**Watchtower 容器更新解析**、**哪吒监控通知增强钩子** 与 **HTTP 服务定时健康巡检** 四大能力。

---

## 一、安装与启用

1. 打开 RelayHub Web 控制台，进入 **插件中心 → 插件商店**。
2. 找到 **运维三合一适配器（PVE / Watchtower / 哪吒）(`ops_adapters`)**，点击 **安装** 并 **启用**。
3. 在插件配置页配置 **默认通知路由**、哪吒监控规则与 HTTP 巡检目标，保存后即刻生效。
4. 插件启用时会自动同步 6 套默认模板（`pve.backup`、`pve.alert`、`pve.general`、`watchtower.updated`、`watchtower.failed`、`watchtower.summary`），不会覆盖您已编辑的自定义模板。

---

## 二、核心配置项说明

### 1. 通用与哪吒监控钩子

| 配置项 (`key`) | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| **默认通知路由** (`default_route`) | 路由选择 | 空 | 当入站路径或 HTTP 巡检任务未指定路由时使用的兜底通知路由。 |
| **启用哪吒监控钩子** (`enable_nezha_hook`) | 开关 | 开启 (`true`) | 仅在命中哪吒专用路由或显式来源标识时规范化标题状态图标（`🔴` / `🟢` / `🟠`）并上报 `nezha:<node>` 监控实体。 |
| **哪吒监控专用路由** (`nezha_routes`) | 文本 | 空 | 可选，逗号分隔的路由 ID 白名单（如 `nezha,server_monitor`）；命中这些路由的通知将被识别为哪吒来源。 |
| **哪吒监控来源标识** (`nezha_keywords`) | 文本 | `哪吒,nezha,[哪吒],[nezha],nezha-dashboard` | 逗号分隔的显式来源标识，命中标题或正文时触发钩子；普通业务告警不会误触发。 |

### 2. HTTP 服务定时健康巡检（`http_probe`）

> 定时任务 `http_probe` 默认间隔 `300` 秒、默认处于关闭状态（`default_enabled: false`），如需使用请在配置好巡检目标后，到 **计划任务** 页面开启。

| 配置项 (`key`) | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| **巡检目标列表** (`probe_targets`) | 多行文本 | 空 | 每行一条，格式：`名称|https://example.com/health|期望状态码(默认200)`。仅支持 `http://` 与 `https://`；若期望状态码为 `3xx`，将自动关闭重定向跟随以校验原始状态码。 |
| **单次探测超时（秒）** (`probe_timeout_secs`) | 数字 | `8` | 单个目标 HTTP GET 超时时间，自动限幅在 `1~20` 秒。 |
| **巡检异常告警路由** (`probe_alert_route`) | 路由选择 | 空 | 探测异常时推送告警的路由；留空则回退使用 `default_route`。所有告警与监控输出会自动剥离 URL 中的 `userinfo`、`query` 与 `fragment`。 |

---

## 三、接入示例

### 1. Proxmox VE（Webhook / Gotify 兼容）

- **Webhook 地址**：
  - `https://<relayhub-host>/api/service/pve/notify/<route_id>`
  - 或 Gotify 兼容路径：`https://<relayhub-host>/api/service/pve/notify/<route_id>/message`
- **认证请求头**：`Authorization: Bearer <RELAYHUB_API_TOKEN>`（或 `X-RelayHub-Token: <RELAYHUB_API_TOKEN>`）。
- 自动按备份（`pve.backup`）、高优告警（`pve.alert`）与通用通知（`pve.general`）分类渲染，并上报监控实体 `pve:<node>`。

### 2. Watchtower 容器更新通知

- **Webhook 地址**：`https://<relayhub-host>/api/service/watchtower/notify/<route_id>`
- **认证请求头**：`Authorization: Bearer <RELAYHUB_API_TOKEN>`
- 支持 Shoutrrr/Watchtower JSON（`title` / `message` / `entries` / `report`）与纯文本日志，自动统计 `Scanned / Updated / Failed / Skipped` 并上报监控实体 `watchtower:host`。

### 3. 哪吒监控通知增强

- 哪吒面板继续向 RelayHub 通用入站接口 `POST https://<relayhub-host>/api/service/notify` 推送通知；
- 只要请求命中 `nezha_routes` 或标题/正文包含 `nezha_keywords` 中的来源标识，插件会自动补齐状态图标并同步更新监控大盘中的节点状态。

---

## 四、常见排障

1. **普通业务通知被误识别或未被哪吒钩子处理**：
   - 检查 `nezha_routes` 与 `nezha_keywords` 配置；插件严格分离“来源判定”与“状态分类”，仅命中显式来源标识或专用路由才会触发钩子。
2. **HTTP 巡检任务没有执行**：
   - 确认已在 RelayHub **计划任务** 页面启用 `http_probe` 任务，且 `probe_targets` 每行格式符合 `名称|https://url|状态码`。
3. **巡检报错提示协议不支持**：
   - 出于安全约束，`probe_targets` 仅允许 `http://` 与 `https://` 协议；超时时间会自动限制在 `1~20` 秒范围内。
4. **告警中看不到 URL 查询参数**：
   - 为避免监控 URL 中误带 Token 泄露，插件强制脱敏并剥离输出 URL 的 `userinfo`、`query` 与 `fragment`，属预期安全行为。
