# `baiyun_traffic` 使用指南

`baiyun_traffic`（版本 `2.3.0`，兼容 RelayHub `>= 2.0.0`）是 RelayHub 官方白菜云订阅流量监控插件，支持定时采集订阅用量、监控中心状态展示、每日上海时区自动流量报告、立即手动发报以及脱敏状态查询。

---

## 一、安装与启用

1. 打开 RelayHub Web 控制台，进入 **插件中心 → 插件商店**。
2. 找到 **白菜云流量监控 (`baiyun_traffic`)**，点击 **安装** 并 **启用**。
3. 在插件配置页填写 **白菜云订阅地址** 与 **通知路由**，保存后即可生效。
4. 如需从旧版迁移历史统计，可将旧版 `state.json` 直接放入 `{data_dir}/plugin-data/baiyun_traffic/state.json`，插件会自动继承历史用量与基线，并防止迁移当天重复发送日报。

---

## 二、配置项说明

| 配置项 (`key`) | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| **启用监控与日报** (`enabled`) | 开关 (`switch`) | 开启 (`true`) | 关闭后 `collect_task` 将直接跳过，不发起网络请求。 |
| **白菜云订阅地址** (`subscription_token_url`) | 密文 (`password`, `secret: true`) | 空 | 填写完整的白菜云订阅 URL（仅允许 `http://` 或 `https://`）；界面自动脱敏隐藏，请勿分享。 |
| **通知路由** (`route_id`) | 路由选择 (`route_select`) | 空 | 用于推送每日流量报告与异常告警的通知路由。 |
| **每月重置日** (`reset_day`) | 数字 (`number`) | `11` | 仅用于报告文本展示，范围 `1~31`。 |
| **每日报告触发小时（UTC+8）** (`report_hour`) | 数字 (`number`) | `9` | 上海时区每天达到或超过该小时后的首次采集将自动发送日报，范围 `0~23`（默认 `9` 点）。 |
| **通知图片 URL** (`image_url`) | 文本 (`text`) | 默认外部图标 URL | 通知卡片展示的外部图床地址（仅支持 `http://` / `https://`）；留空时发送无图通知。 |
| **通知点击链接** (`link_url`) | 文本 (`text`) | 空 | 点击通知卡片跳转的地址（仅支持 `http://` / `https://`）；留空时自动回退使用 `image_url`。 |

---

## 三、定时任务说明

| 任务 ID | 名称 | 默认周期 | 默认启用 | 行为说明 |
| :--- | :--- | :--- | :--- | :--- |
| `collect_task` | 白菜云流量采集与每日报告 | 每 1800 秒（30 分钟） | 是 | 采集订阅用量、更新 `state.json` 与监控状态；若上海时区当前小时 `>= report_hour` 且当天未发过日报，则同步推送每日流量报告。 |
| `report_task` | 白菜云立即发送流量报告 | 每 86400 秒（24 小时） | 否 | 强制执行一次采集并立即发送一期报告（不受当日已发送标记限制）；失败时上报监控异常并在配置 `route_id` 时推送脱敏失败告警。 |

> 说明：首次发送流量报告用于建立基线，标题显示 `白菜云｜本期使用 待下次报告`、统计周期显示 `等待下个完整周期`；从下一个完整周期起自动计算并展示本期增量。若检测到账期重置（当前已用流量小于上次基线），标题将显示 `白菜云｜本期使用 无法完整计算` 并自动重置基线。

---

## 四、状态查询接口

插件提供受宿主 API Token 保护的只读状态查询接口：

- **请求方法与路径**：`GET https://<relayhub-host>/api/plugins/baiyun_traffic/status`
- **认证请求头**：`Authorization: Bearer <RELAYHUB_API_TOKEN>`（或 `X-RelayHub-Token: <RELAYHUB_API_TOKEN>`）
- **返回示例**：

```json
{
  "ok": true,
  "plugin_id": "baiyun_traffic",
  "configured": true,
  "enabled": true,
  "route_id": "ops_notify",
  "reset_day": 11,
  "report_hour": 9,
  "lastReportDate": "2026-04-15",
  "lastUsage": {
    "account": "白菜机场",
    "upload": 3221225472,
    "download": 9663676416,
    "used": 12884901888,
    "total": 107374182400,
    "remaining": 94489280512,
    "percent": 12.0,
    "expire": 1798761600,
    "updatedAt": "2026-04-15T09:00:00+08:00",
    "date": "2026-04-15",
    "todayUsed": 2147483648,
    "reset": false,
    "daily": {
      "2026-04-15": 2147483648
    }
  }
}
```

> 出于安全保护，接口**绝不返回** `subscription_token_url` 及其 Token 信息。

---

## 五、常见排障

1. **监控状态显示 `最近一次流量采集失败`**：
   - 检查 `subscription_token_url` 是否为完整的 `http://` 或 `https://` 地址且未失效。
   - 确认订阅接口返回 HTTP `2xx` 且响应头包含完整的 `Subscription-Userinfo`（含 `upload`、`download`、`total`、`expire` 四个字段）。
2. **到达每日报告时间但未收到通知**：
   - 确认 `enabled` 已开启且已选择有效的 `route_id`。
   - 检查 `GET /api/plugins/baiyun_traffic/status` 中的 `lastReportDate` 是否已记录为当天日期；若当天已发送过（含从旧版迁移当天），自动日报不会重复补发，可手动触发 `report_task` 立即补发一期。
3. **为何告警或日志中看不到完整订阅 URL？**
   - 为避免订阅令牌泄露，插件在所有错误、日志、监控摘要与失败通知中均强制脱敏，属预期安全行为。
