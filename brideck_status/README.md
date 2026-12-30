# brideck_status — BriDeck 状态监控（v1.0.0）

RelayHub v2 官方只读监控插件：定时单向轮询 BriDeck `GET /api/v1/readonly/summary`，聚合展示容器健康、Macvlan 账本、Shim 状态、审计清理与 BriDeck 插件摘要，在状态降级、采集异常或恢复时按路由发送脱敏通知，并同步上报 RelayHub Monitor 状态。

## 核心特性与安全边界

- **严格单向只读**：仅调用 `GET <brideck_base_url>/api/v1/readonly/summary`，绝不包含任何写操作或反向控制接口；所有运维变更均引导至 BriDeck 管理页执行。
- **Header-only 鉴权与零泄露**：仅通过 `Authorization: Bearer <readonly_token>` 请求头鉴权，严禁 Token 进入 URL 查询参数、错误回显、状态文件或告警正文。
- **深度 SSRF 防护（含防 DNS Rebinding）**：
  - 仅允许 `http`/`https` 根地址，拒绝 URL 凭据与路径拼接绕过；
  - 永久拦截云元数据（`169.254.169.254`、`100.100.100.200`、`fd00:ec2::254`）、链路本地、未指定/组播/保留地址及 IPv4-mapped IPv6；
  - 默认阻断回环与 RFC1918/CGNAT/ULA 私网地址，内网部署可显式开启 `allow_private_network`；
  - 绑定预解析 `SocketAddr` 列表并强制禁用 HTTP 3xx 自动重定向、限制响应体 `<= 1 MiB`。
- **原子持久化与去重告警**：状态文件采用 `0600` 原子写入与跨进程 `flock`；首次建基线若为 `ok` 静默记录，仅在状态跃迁或新增异常项时推送告警，恢复正常时发送恢复通知。

## 权限与能力

- **Capabilities**：`schedule`, `monitor`, `ui`
- **Requested Scopes**：`deliveries:enqueue`, `monitors:write`
- **Schedule**：`poll_brideck_status`（默认每 300 秒执行一次）
