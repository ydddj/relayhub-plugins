# `ai_triage_hook` 使用指南（v2.1.0）

## 1. 安装与启用

1. 在 RelayHub 插件商店安装或导入 **AI 告警初诊与一句话摘要（`ai_triage_hook`）**；
2. 启用插件后，在插件配置页填写：
   - **API Base URL / Endpoint**：例如 `https://api.openai.com/v1`、`https://api.deepseek.com/v1` 或完整 `/v1/chat/completions` 地址；
   - **API Key**：模型服务商提供的密钥（若对接无需鉴权的自建代理，可填写任意占位符或网关约定的 Key）；
   - **模型名称**：例如 `gpt-4o-mini`、`deepseek-chat`、`qwen2.5:7b`；
3. 若对接局域网或本机自建 Ollama / vLLM（如 `http://192.168.1.50:11434/v1`），请显式开启 **允许局域网/回环自建模型端点（`allow_private_endpoints`）**。

## 2. 配置项说明

| 配置项 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `enabled` | `switch` | `true` | 全局开关；关闭后所有通知直接原样放行 |
| `api_base_url` | `text` | `""` | OpenAI-compatible Base URL 或完整 `/v1/chat/completions` 端点 |
| `api_key` | `password` (`secret`) | `""` | Bearer 鉴权密钥，加密保存且零日志泄露 |
| `model` | `text` | `gpt-4o-mini` | 推理模型名称 |
| `timeout_ms` | `number` | `7000` | 单次请求超时（毫秒），硬上限 `10000` |
| `allow_private_endpoints` | `switch` | `false` | 是否允许访问局域网/回环地址（云元数据地址始终强制拦截） |
| `min_severity` | `select` | `warning` | 最低触发严重级别：`info` / `warning` / `error` / `critical` |
| `only_routes` | `textarea` | `""` | 限定路由白名单（逗号/换行分隔，支持 `*` 通配符） |
| `only_sources` | `textarea` | `""` | 限定来源白名单（逗号/换行分隔） |
| `skip_keywords` | `textarea` | `""` | 跳过关键词（命中标题或正文时跳过 AI 初诊） |
| `append_position` | `select` | `append` | 附加位置：`append`（正文末尾）或 `prepend`（正文开头） |
| `max_input_chars` | `number` | `2400` | 发送给 LLM 的最大字符预算（`200`–`8000`） |
| `max_output_tokens` | `number` | `256` | LLM 最大输出 Token 数（`64`–`1024`） |
| `redact_pii` | `switch` | `true` | 出站前是否额外脱敏邮箱、手机号、身份证号、银行卡号（密钥始终强制脱敏） |

## 3. 通知增强效果示例

原始告警正文：
```text
[ERROR] PostgreSQL connection pool exhausted
active=200/200 waiting=45
```

经 `ai_triage_hook` 处理后（`append_position = append`）：
```text
active=200/200 waiting=45

---
🤖 AI 告警初诊
• 一句话摘要：主库连接池耗尽导致请求排队超时
• 根因初诊：慢查询堆积或事务未及时提交占满活跃连接
• 排查建议：检查 pg_stat_activity 定位长事务并评估临时扩容连接池
```

## 4. 降级与安全保障

- **无阻塞降级**：当模型接口超时、返回 4xx/5xx、网络不可达、响应超过 64 KiB 或内容为空时，插件会在 `stderr` 记录脱敏后的简要诊断，并将原始通知**原样放行**（`ok: true, reject: false`），绝不影响核心告警送达。
- **防 SSRF 与防重定向**：默认禁止访问本机及内网 IP，并禁用 HTTP 3xx 重定向；开启 `allow_private_endpoints` 时仍强制拦截 `169.254.0.0/16`、`100.100.100.200` 及 `fe80::/10` 等高危地址。
