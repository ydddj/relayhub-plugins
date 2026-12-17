# TLS 证书与域名到期监控 (`tls_domain_monitor`)

RelayHub v2 官方定时巡检监控插件（`v2.3.0`），基于纯 Rust TLS 栈（`rustls` + `webpki-roots` + `x509-parser`，零 OpenSSL/C 依赖）与标准 RDAP/WHOIS 协议，持续守护多目标 HTTPS 服务的证书健康与域名到期状态。

## 核心能力

- **真实 TLS 握手与证书链校验**：
  - 支持同时监控多个目标（自定义 `host`、`port`、`sni`、`timeout_secs`、`insecure_skip_verify`）；
  - 校验证书链有效性、主机名（SAN/CN）匹配、未生效（`not_before > now`）、已过期（`not_after <= now`）及剩余天数；
  - 提取 Subject CN、Issuer、SAN 列表、生效/过期时间（UTC RFC3339）与 SHA-256 指纹摘要；
  - 即使证书链校验失败或自签名，仍能捕获叶证书元数据并产出结构化告警。
- **域名到期分级预警（RDAP 优先 + WHOIS 回退）**：
  - 优先采用 IANA/注册局标准 **RDAP HTTPS JSON** 协议查询到期日与注册商；
  - 支持自定义 `rdap_base_url` 与可选 **WHOIS TCP(43)** 多格式文本解析回退（支持 Verisign、CNNIC、Nominet、NIC.RU 等主流格式）；
  - 内置常见二级公共后缀（`.co.uk`、`.com.cn`、`.com.hk`、`.co.jp` 等）可注册根域名自动提取。
- **分级阈值、冷却去重与恢复通知**：
  - 支持自定义 `warn_days`（默认 30 天）、`critical_days`（默认 7 天）、`renotify_hours`（默认 24 小时冷却防刷屏）与 `notify_on_recovery`（默认开启，续签/续费后自动发送 `OK(恢复)` 通知）；
  - 状态文件通过 `relayhub-plugin-sdk::state_lock`（POSIX `flock` + `O_NOFOLLOW` + `0600` 原子写入）持久化至 `${RELAYHUB_PLUGIN_DATA_DIR}/state.json`。
- **手动触发与健康快照**：
  - 支持 `schedule_tick` 定时巡检、`check_now` 手动立即体检、`status` 只读健康快照查询、`health`、`manifest` 与 `config_schema`。

## 权限与能力声明

- **版本**：`2.3.0`（要求 RelayHub `>= 2.0.0`）
- **能力（Capabilities）**：`schedule`、`monitor`
- **申请权限（Scopes）**：`deliveries:enqueue`、`monitors:write`
- **定时任务**：`check_tls_domain`（默认每 3600 秒执行一次）

详细配置示例与排错说明请参见 [USAGE.md](USAGE.md)。
