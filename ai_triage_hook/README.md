# AI 告警初诊与一句话摘要（`ai_triage_hook`）

- **插件 ID**：`ai_triage_hook`
- **版本**：`2.1.0`
- **适用宿主**：RelayHub `>= 2.0.0`（Plugin API v2）
- **能力声明**：`notify_hook`

## 核心特性

1. **OpenAI-compatible 告警初诊**：
   - 兼容 OpenAI、DeepSeek、通义千问、OpenRouter 以及局域网自建 Ollama / vLLM 等 OpenAI-compatible `/v1/chat/completions` 接口；
   - 在通知投递前自动生成 **一句话摘要**、**根因初诊** 与 **排查建议**，支持按 `append`（正文末尾）或 `prepend`（正文开头）附加，并同时返回结构化 `triage` 字段。
2. **精细化触发过滤（省 Token）**：
   - 支持按最低严重级别（`min_severity`：`info` / `warning` / `error` / `critical`，未显式传入时自动依据标题/正文关键词推断）、路由白名单（`only_routes`，支持 `*` 通配符）、来源白名单（`only_sources`）与跳过关键词（`skip_keywords`）精准过滤。
3. **出站强脱敏（零凭据泄露 + 可选 PII 脱敏）**：
   - 在构造出站 Prompt 前，强制脱敏 Bearer/Basic 鉴权头、Cookie/Session、JWT、PEM 私钥、`sk-` / `ghp_` / `AKIA` 等常见密钥、带鉴权 URL、敏感查询参数与 `password`/`token`/`secret` 键值对；
   - 默认开启 `redact_pii`，自动脱敏邮箱、手机号、18 位身份证号与通过 Luhn 校验的银行卡号；
   - `api_key` 标记为 `secret: true`，绝不写入日志、错误回显或通知正文。
4. **全路径无阻塞降级放行（Fail-Open）**：
   - 未配置完整、插件关闭、过滤跳过、请求超时（默认 7000ms，硬上限 10000ms）、网络失败、非 2xx、响应体超 64 KiB、畸形 JSON 或空输出时，均原样放行原始通知，绝不阻断或丢失告警投递。
5. **SSRF 与网络安全护栏**：
   - 仅允许 `http://` / `https://`，拒绝内嵌 userinfo 与控制字符，禁用 HTTP 自动重定向；
   - DNS 解析后逐一校验 IP 并固定解析结果（防 DNS Rebinding）；默认拦截回环与内网地址，显式开启 `allow_private_endpoints` 后可访问自建局域网/本机模型，但始终强制拦截云元数据（`169.254.0.0/16`、`100.100.100.200`）与链路本地地址。
