# public_ip_monitor — 公网 IP 变更监控（v2.1.0）

RelayHub v2 官方插件：定时通过多源探测本机出口公网 IPv4 / IPv6，发生变更时通过指定 RelayHub 路由发送通知，并同步上报 Monitor 健康状态。

## 核心能力

- **多源顺序降级探测**：按配置顺序依次请求公网 IP 查询源，自动跳过超时、HTTP 错误、重定向（默认禁用重定向防 SSRF）或超过 4KB 的异常响应体。
- **严格公网 IP 校验**：使用 `std::net::Ipv4Addr` / `std::net::Ipv6Addr` 严格解析并拒绝回环、私网、链路本地、文档地址及 HTML 错误页。
- **Monitor 状态联动**：
  - 探测成功上报 `status: "up"`（`entity_key`: `public_ip_monitor:ipv4` / `public_ip_monitor:ipv6`）；
  - 全部探测源失败时保留原基线 IP，上报 `status: "down"`，自然衔接 RelayHub Monitor 告警联动。
- **原子持久化与零泄露**：状态文件 `state.json` 采用临时文件 + `fsync` + `rename` 原子写入，保留最近 20 条变更历史；所有 URL 凭据与查询参数自动脱敏。

## 权限与能力

- **Capabilities**：`schedule`, `monitor`
- **Requested Scopes**：`deliveries:enqueue`, `monitors:write`
- **Schedule**：`check_public_ip`（默认每 300 秒执行一次）
