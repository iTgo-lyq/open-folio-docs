# cli status 自动检查 SpecTrail 新版本

## 背景与目标

当前 `spec-trail` 已具备本机 IDE 插件自动更新能力（`~/.config/spectrail/config.json` + `reconcilePluginStatus`），但业务代码仓内的 `.agents/skills/spec-trail/`（含 `cli.mjs` 与 Skill 文档）升级后没有主动发现机制。

本 Change 的目标是让 `cli status` 在日常运行时能够轻量、低干扰地检查是否有新版本发布，并简洁告知发现的新版本号，与现有本机插件自动更新形成闭环。

## 核心需求与用户可见行为

1. **轻量检查与节流缓存**
   - `cli status` 读取当前仓库 `version.json`（含 `version`、`origin`、`upstreamBaseVersion` 与可选 `updateCheckUrl`），在用户级目录 `~/.config/spectrail/` 维护检查缓存（`update-check.json`，成功默认 TTL **3 小时**，失败冷却 15 分钟，单次请求超时 1.5s）。
   - 缓存未过期时直接复用缓存结果，不发起联网请求；到期时发起一次轻量版本检查。
   - 离线、超时、网络错误、非 2xx/3xx 响应或格式异常时静默降级，不报错、不阻塞或显著拖慢 `status`。

2. **低限流版本源**
   - 上游（`origin === "upstream"`）默认通过 `GET https://github.com/iTgo-lyq/open-folio/releases/latest`（`redirect: "manual"`，解析 `Location` 响应头中的 `/releases/tag/v<semver>`）获取最新稳定版本。
   - 不依赖 GitHub REST API，彻底规避未认证 60 次/小时的 IP 限流问题。

3. **简洁提示，不给升级命令、不改码**
   - 检测到远端存在严格更高的稳定 SemVer 版本（复用现有 `compareSemver`）时，仅在 `cli status` 纯文本状态中追加一行简洁提示：`- 更新：发现 SpecTrail 新版本 \`1.13.0\`（当前 \`1.12.0\`）`（**不输出升级命令，不写入 `待办` 列表**），并在 `--json` 中输出结构化 `update` 字段。
   - 绝不自动执行升级命令或修改业务代码仓 `.agents/skills/` 目录。

4. **跳过与静默控制（保持插件向后兼容）**
   - 新增 `cli status --skip-update-check` 参数，供程序化或离线场景显式跳过联网检查。
   - `packages/plugin` 的高频轮询路径保持 `CLI_STATUS_ARGS = ["status", "--json", "--skip-plugin-check"]` 不变（避免在旧版 CLI 仓库报错）；`cli status` 在传入 `--skip-update-check` 或 `--skip-plugin-check` 任一参数时均跳过远端更新检查。
   - 在用户级偏好 `~/.config/spectrail/config.json` 中支持配置关闭更新检查或忽略特定版本（`updateCheck: { enabled?, ignoredVersion? }`），不新增零散环境变量开关。

5. **下游 Fork 兼容**
   - 构建元信息（根 `package.json` 的 `spectrail.updateCheckUrl` → `version.json`）预留可选自定义更新检查 URL。
   - 下游 Fork（`origin !== "upstream"`）未配置自定义检查源时默认跳过远端版本检查，避免把上游发版误报为下游可安装版本；若配置了自定义源，则按该源拉取并校验、比较版本。

## 明确不做（Non-Goals）

- 不在 `cli status` 提示中附带升级命令，也不写入 `actions` 待办。
- 不在 `cli status` 中自动运行升级或覆盖业务代码仓 `.agents/skills/` 文件。
- 不修改 `packages/plugin` 的 `CLI_STATUS_ARGS`，避免破坏仍停留在旧版 `cli.mjs` 的仓库。
- 不新增细粒度或临时环境变量开关（遵循配置集中化偏好）。
- 不引入后台守护进程或脱离 `cli status` 的定时轮询任务。
- 不引入任何第三方运行时依赖（仅使用 Node.js 20+ 内置 `fetch` 与 `AbortSignal.timeout`）。

## 验收标准

- 远端存在更高稳定版时，`cli status` 纯文本仅输出简洁版本发现提示（不含升级命令、不写入 `待办`），`--json` 输出 `update.state === "update-available"`，且不修改业务代码仓任何文件。
- 缓存 TTL（成功 3 小时 / 失败 15 分钟）内重复调用 `cli status` 复用缓存，不重复发起网络请求。
- 远端超时、离线或返回非法 `Location` / 非法版本号 / 预发布版本号时，`cli status` 正常完成且不报错。
- 传入 `--skip-update-check` 或 `--skip-plugin-check` 时不发起联网请求（`update: null`）。
- 用户在 `~/.config/spectrail/config.json` 中关闭更新检查（`updateCheck.enabled: false`）或忽略指定版本（`updateCheck.ignoredVersion`）后，不再触发对应提示；且 `cli plugin` 各写操作不会覆盖 `updateCheck` 字段。
- `origin !== "upstream"` 且未配置 `updateCheckUrl` 时静默跳过（`unsupported-origin`）；配置了自定义源时支持 `302` 重定向与 `200` JSON（`version` / `tag_name`）解析并比较版本。
