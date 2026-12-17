# nas_storage_adapter (v2.3.0)

RelayHub 官方 NAS、虚拟化与存储 Webhook 告警适配器插件（API v2），统一接入 **Synology DSM**、**TrueNAS (CORE/SCALE)**、**Unraid**、**Proxmox VE (PVE)** 与 **OpenMediaVault (OMV)** 5 大平台告警并标准化为高可读 RelayHub 事件。

## 核心能力
- **5 大平台统一接入与路由隔离**：支持通过路径 `/api/service/nas-storage/notify/{source}/{route_id}`、查询参数 `?source=...` 或 Header `X-RelayHub-NAS-Source` 显式指定来源，也支持未指定时的安全特征自动识别；兼容 JSON、Form-Urlencoded 与纯文本（DSM）格式。
- **存储域智能分级**：自动识别 `smart`（S.M.A.R.T. 坏道/健康）、`zfs`（ZFS Pool/Scrub/Resilver）、`raid`（mdadm/SHR/Parity）、`capacity`（磁盘/存储池容量水位与可配置警告/严重百分比阈值）、`backup`（快照/备份/复制任务）、`power_temp`（UPS/温度/风扇）与 `system` 7 大类别，并统一归一化为 `critical` / `warning` / `info` / `resolved`。
- **告警恢复自动闭环**：准确识别各平台恢复态（如 TrueNAS `dismissed: true` / `ONLINE`、Unraid `normal` + `returned to normal`/`healthy`、PVE/OMV/DSM 恢复事件），输出与原告警完全一致的稳定指纹（`dedup_key` 与 16-hex `fingerprint`，基于 `source + host + category + target` 计算）。
- **Fail-Closed 强鉴权与安全防护**：
  - 支持各平台独立 Token 及通用回退 Token（`default_token`），Header 查找不区分大小写，全程常量时间比对（SHA-256 + `subtle::ConstantTimeEq`）；
  - 未配置密钥或空密钥默认拒绝（HTTP 403），错签/缺签返回 HTTP 401；
  - 严格限制单次请求体 ≤ 1 MiB（超限返回 HTTP 413），所有展示字段按 Unicode 字符边界安全截断，外链自动过滤危险协议并剥离凭据/敏感查询参数，全程零密钥泄露。

## 版本信息
- 插件 ID：`nas_storage_adapter`
- 当前版本：`2.3.0`
- 最低 RelayHub 版本：`2.0.0`
- 可执行入口：`bin/nas_storage_adapter`

## 本地开发与验证
```bash
cargo test -p nas_storage_adapter --locked --lib --bins --tests
cargo clippy -p nas_storage_adapter --all-targets --locked -- -D warnings
```
