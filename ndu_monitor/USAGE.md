# 更新监控（`ndu_monitor`）使用指南

**更新监控**（插件 ID `ndu_monitor`，版本 `2.5.0`，兼容 RelayHub `>= 2.0.0`）用于监控 DockerHub / GHCR（`ghcr.io`）镜像 digest 变化与 GitHub 仓库新 Release 发布，并在检测到真实更新后经 RelayHub 通知路由发送卡片消息。

---

## 一、安装与启用

1. 打开 RelayHub Web 控制台，进入 **插件中心 → 插件商店**。
2. 找到 **更新监控 (`ndu_monitor`)**，点击 **安装** 并 **启用**。
3. 在插件配置页选择 **通知路由**，填写要监控的 **Docker 镜像** 与 **GitHub 仓库**，保存配置即可生效。
4. 定时任务 `poll_registries`（默认每 3600 秒执行一次）将在启用后自动注册到 **计划任务** 页面，也可随时点击「立即执行」手动触发一次检查。

---

## 二、配置项说明

| 配置项 (`key`) | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| **启用轮询** (`enabled`) | 开关 | 开启 (`true`) | 关闭后定时任务直接返回成功并跳过检查。 |
| **通知路由** (`route_id`) | 路由选择 | 空 | 接收更新通知的 RelayHub 路由 ID；留空时仅更新本地基线，不发送通知。 |
| **容器镜像** (`images`) | 多行文本 | 空 | 每行一个（亦支持逗号分隔），支持 DockerHub（如 `linuxserver/plex:latest`、`nginx`）与 GHCR（如 `ghcr.io/ydddj/relayhub:latest`、`ghcr.io/owner/sub/app:v1.0`），不写 tag 默认按 `latest` 监控；支持以 `#` 开头的注释行（含行尾注释）及空行/纯分隔线。 |
| **GitHub 仓库** (`github_repos`) | 多行文本 | 空 | 每行一个（亦支持逗号分隔），格式为 `owner/repo`；支持以 `#` 开头的注释行（含行尾注释）及空行/纯分隔线。 |
| **GitHub Token** (`github_token`) | 密码（加密/脱敏） | 空 | 可选 Personal Access Token，用于提升 GitHub API 访问限额并自动作为私有 GHCR（`ghcr.io`）镜像拉取认证凭据（需 `read:packages` 权限）；保存后自动脱敏展示。 |
| **Docker 更新卡片图** (`docker_picurl`) | 文本 | 空 | 可选，Docker 镜像更新通知附带的卡片配图 URL。 |
| **GitHub 更新卡片图** (`github_picurl`) | 文本 | 空 | 可选，GitHub Release 更新通知附带的卡片配图 URL。 |

---

## 三、运行机制与旧数据兼容

1. **首次运行不补发历史更新**：
   - 当 `${RELAYHUB_PLUGIN_DATA_DIR}/state.json` 不存在或 `releases` 与 `images` 均为空时，首次执行仅记录当前最新 Release ID 与镜像 digest 作为基线，不发送历史更新通知。
2. **无缝兼容旧版 `state.json`**：
   - 支持直接沿用原版 Python 插件生成的 `state.json`（`{"releases": {...}, "images": {...}, "updated_at": ...}`），迁移升级后无需重建基线、不会误报旧版本。
3. **有界并发与超时防误报保护**：
   - 每次巡检以默认 `8` 并发执行上游探测，并施加 `20` 秒整轮总时限预算（单请求超时默认 `8` 秒并按剩余预算动态收紧），预留充足余量确保在 RelayHub `30` 秒命令超时上限内完成原子落盘与结果返回。
   - 当某个仓库或镜像接口临时不可达、限流、返回非 2xx 或因上游过慢触达整轮时限时，插件会记录脱敏错误日志并跳过该项，同时**保留该条目原有的基线记录**，避免网络恢复后产生误报；同轮其余已完成探测的条目仍正常更新 `state.json` 并推送通知。
   - 若所有监控目标均失败，监控实体 `ndu_monitor:registry` 将上报为 `error`；至少 1 项成功时上报为 `healthy` 并展示成功/失败/超时计数摘要。

---

## 四、状态查询接口

插件提供只读状态查询接口（需携带 RelayHub 宿主 API Token）：

```bash
curl -H "Authorization: Bearer <RELAYHUB_API_TOKEN>" \
  "https://<relayhub-host>/api/plugins/ndu_monitor/status"
```

返回示例：

```json
{
  "enabled": true,
  "configured": true,
  "repos": 2,
  "images": 3,
  "known_releases": 2,
  "known_images": 3
}
```

---

## 五、通知内容示例

- **GitHub 仓库发布新版本**：
  - 标题：`仓库 owner/repo 发布了新版本`
  - 正文：包含仓库名、版本号、发布时间及最多 420 字的更新日志摘要，点击跳转至对应 Release 页面。
- **DockerHub / GHCR 镜像更新**：
  - 标题：`镜像 linuxserver/plex:latest 更新了` 或 `镜像 ghcr.io/ydddj/relayhub:latest 更新了`
  - 正文：包含镜像与标签、更新时间与支持平台列表（DockerHub 如 `linux/amd64 | linux/arm64`，GHCR 如 `linux/amd64, linux/arm64`）。
  - 跳转链接：DockerHub 镜像跳转至 `https://hub.docker.com/...`，GHCR 镜像跳转至 `https://ghcr.io/<owner>/<repo>`。

### GHCR 配置示例

```text
# 公开 GHCR 镜像（无需配置 github_token）
ghcr.io/ydddj/relayhub:latest
ghcr.io/ydddj/relayhub:v2.5.0

# 私有 GHCR 镜像（需在「GitHub Token」填写具有 read:packages 权限的 PAT）
ghcr.io/my-org/private-app:prod
ghcr.io/my-org/nested/service:v1.2.3
```

---

## 六、常见排障

1. **首次执行后没有收到通知**：
   - 属预期行为，首次执行仅建立基线；待后续版本或镜像 digest 发生变化后即会推送通知。
2. **GitHub 仓库频繁检查失败**：
   - 匿名访问 GitHub API 有每小时 60 次限额，建议配置只读权限的 **GitHub Token** 提升限额。
3. **检查日志看不到 Token**：
   - 插件对 `github_token` 及 `Bearer` 凭据执行强制脱敏，不会出现在任何日志、错误信息或监控摘要中。
