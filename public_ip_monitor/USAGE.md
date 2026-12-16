# 公网 IP 变更监控 使用指南（v2.1.0）

## 快速配置

1. 在 RelayHub Web 控制台进入 **插件中心 → 公网 IP 变更监控**。
2. 选择 **通知路由（`route_id`）**，例如绑定公网变更通知路由（如 `route_yv1q`）。
3. 按需填写 **线路标识名称（`custom_label`）**，默认 `家庭宽带`（通知标题格式：`[公网IP变更] 家庭宽带 IPv4 已变化`）。
4. 确认启用 **监控公网 IPv4**（默认开启）或按需开启 **监控公网 IPv6**（默认关闭）。
5. 保存配置后，定时任务 `check_public_ip` 将按设定周期（默认 300 秒）自动探测。

## 配置项说明

| 配置键 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `enabled` | `switch` | `true` | 全局开关，关闭后跳过定时探测 |
| `route_id` | `route_select` | `""` | 变更通知推送目标路由 |
| `custom_label` | `text` | `家庭宽带` | 线路名称标识，展示在通知标题与监控项名称中 |
| `notify_on_initial` | `switch` | `false` | 首次建立基线时是否发送通知（默认静默建基线） |
| `ipv4_enabled` | `switch` | `true` | 是否监控公网 IPv4（`public_ip_monitor:ipv4`） |
| `ipv4_sources` | `textarea` | `api.ipify.org` 等 4 源 | 每行一个 `http`/`https` 探测源，按顺序降级 |
| `ipv6_enabled` | `switch` | `false` | 是否监控公网 IPv6（`public_ip_monitor:ipv6`） |
| `ipv6_sources` | `textarea` | `api64.ipify.org` 等 2 源 | 每行一个 `http`/`https` 探测源，按顺序降级 |
| `timeout_secs` | `number` | `8` | 单源超时秒数（范围 `2`–`30`） |

## 行为约定

- **首次运行**：记录基线 IP 并上报 Monitor `up`；仅在开启 `notify_on_initial` 且已选择 `route_id` 时发送首条基线通知。
- **IP 未变化**：不发送重复通知，持续上报 Monitor `up`。
- **IP 变更**：原子更新 `state.json`（保留最近 20 条历史），推送变更通知（含旧 IP、新 IP、命中探测源与变更时间）并上报 Monitor `up`。
- **全源探测失败**：绝不覆盖已有基线 IP，上报 Monitor `down` 与脱敏后的简洁失败摘要。
