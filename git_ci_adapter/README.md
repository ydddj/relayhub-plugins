# git_ci_adapter (v2.3.0)

RelayHub 官方 Git 托管与 CI/CD Webhook 入站适配插件（`category: ops`），基于 `relayhub-plugin-sdk` 构建，统一接收 **GitHub**、**GitLab**、**Gitea / Forgejo**、**Woodpecker CI** 与 **Drone CI** 的 Webhook 事件，提供按源独立常量时间验签、分支/Bot/失败 CI 降噪过滤、安全外链清洗、规范化严重级别与去重指纹投递。

## 支持平台与事件

| 平台 | 识别方式 | 验签方式（常量时间） | 支持事件 |
| :--- | :--- | :--- | :--- |
| **GitHub** | `X-GitHub-Event` 或 `?source=github` | `X-Hub-Signature-256`（`sha256=<hex>` HMAC-SHA256） | `push`、`pull_request`、`issues`、`release`、`workflow_run`、`ping` |
| **GitLab** | `X-Gitlab-Event` 或 `?source=gitlab` | `X-Gitlab-Token` | `Push Hook`、`Tag Push Hook`、`Merge Request Hook`、`Issue Hook`、`Pipeline Hook`、`Release Hook` |
| **Gitea / Forgejo** | `X-Gitea-Event` / `X-Forgejo-Event` 或 `?source=gitea` | `X-Gitea-Signature` / `X-Forgejo-Signature` / `X-Hub-Signature-256`（兼容裸 hex 与 `sha256=<hex>`） | `push`、`pull_request`、`issues`、`release`、`workflow_run` |
| **Woodpecker CI** | `?source=woodpecker` 或 `repo` + `pipeline` 字段 | `X-Woodpecker-Secret` / `Authorization: Bearer` / `X-Hub-Signature-256` | Pipeline 状态（`success` / `failure` / `error` / `killed` / `declined` / `running`） |
| **Drone CI** | `?source=drone` 或 `repo` + `build` + `event` 字段 | `X-Drone-Secret` / `Authorization: Bearer` / `X-Hub-Signature-256` | Build 状态（`push` / `pull_request` / `tag` / `promote`） |

## 核心安全与降噪特性

- **零凭据泄露**：全链路使用常量时间验签，鉴权失败返回规范 JSON 401，绝不回显或记录任何 Secret/Token/签名。
- **请求体大小保护**：单请求体上限 `1 MiB`，超限直接返回 `413`。
- **外链安全清洗**：仅保留 `http://` / `https://` 链接，拒绝 `javascript:` / `data:` 等危险协议，并自动剥离 `user:pass@host` 凭据与敏感查询参数。
- **降噪过滤**：支持 `allowed_sources`、`allowed_events`、`branch_allowlist` / `branch_denylist`（含 `*` 通配）、`only_failed_ci`（支持失败恢复告警）、`ignore_draft_pr` 与 `ignore_bot_actors`。
- **规范化指纹与严重级别**：自动生成 `git_ci:{provider}:{repo}:{event}:{branch_or_ref}` 去重键，并映射 `error` / `warning` / `info` 级别。

## 开发与测试

```bash
cargo test -p git_ci_adapter --locked
cargo clippy -p git_ci_adapter --all-targets --locked -- -D warnings
```
