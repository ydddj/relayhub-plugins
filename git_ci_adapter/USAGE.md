# git_ci_adapter 使用指南 (v2.3.0)

## 1. Webhook 接入地址

插件注册了以下入站路由别名（支持通过路径、查询参数或 Header 自动识别来源）：

- `POST /api/service/git-ci/notify/{source}/{route_id}`
- `POST /api/service/git-ci/notify/{route_id}`（自动按平台 Header / Payload 识别来源，或附加 `?source=github|gitlab|gitea|woodpecker|drone`）
- `POST /api/service/git-ci/notify`（使用插件配置中的 `target_route_id` 作为默认投递路由）

## 2. 配置项说明

### 入站验签密钥
- `default_secret`：通用回退密钥；某平台未单独配置密钥时自动使用该值。
- `github_secret`：GitHub Webhook Secret（校验 `X-Hub-Signature-256`）。
- `gitlab_secret`：GitLab Secret Token（校验 `X-Gitlab-Token`）。
- `gitea_secret`：Gitea / Forgejo Webhook Secret（校验 `X-Gitea-Signature` / `X-Forgejo-Signature` / `X-Hub-Signature-256`）。
- `woodpecker_secret`：Woodpecker CI Secret（校验 `X-Woodpecker-Secret`、`Authorization: Bearer` 或 `X-Hub-Signature-256`）。
- `drone_secret`：Drone CI Secret（校验 `X-Drone-Secret`、`Authorization: Bearer` 或 `X-Hub-Signature-256`）。

> 提示：一旦为当前平台配置了密钥（独立或回退），缺失签名或验签失败一律返回 `401`。

### 路由与降噪过滤
- `target_route_id`：默认通知路由 ID。
- `allowed_sources`：允许的来源平台（如 `github,gitlab`，留空放行全部 5 平台）。
- `allowed_events`：允许的事件类型（如 `push,pull_request,ci,release`，留空默认放行）。
- `branch_allowlist` / `branch_denylist`：分支白名单与黑名单，支持精确匹配与 `*` 通配符（如 `main,release/*`）。
- `only_failed_ci`：开启后 CI 事件仅在失败/超时/异常或失败恢复时通知，防止每次构建成功刷屏。
- `ignore_draft_pr`：默认开启，自动忽略 Draft / WIP 状态的 PR 与 MR。
- `ignore_bot_actors`：忽略的 Bot 触发者列表（如 `dependabot[bot],renovate[bot]`，支持 `*` 通配，大小写不敏感）。
- `max_summary_chars`：摘要最大截断字符数（80-1500，默认 300）。

## 3. 严重级别与去重指纹

- `error`：CI `failure` / `failed` / `error` / `timed_out` / `action_required`
- `warning`：CI `cancelled` / `killed` / `declined` 以及 Git `force-push`
- `info`：CI `success`、PR/MR、Issue、Release、普通 Push 与 `ping`
- 去重键格式：`git_ci:{provider}:{repo}:{event}:{branch_or_ref}`
