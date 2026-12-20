# cli status 自动检查 SpecTrail 新版本

## 背景与目标

当前 `spec-trail` 已具备本机 IDE 插件自动更新能力（`~/.config/spectrail/config.json` + `reconcilePluginStatus`），但业务代码仓内的 `.agents/skills/spec-trail/`（含 `cli.mjs` 与 Skill 文档）升级后没有主动发现机制。

本 Change 的目标是让 `cli status` 在日常运行时能够轻量、低干扰地检查是否有新版本发布，并给出清晰的升级指引，与现有本机插件自动更新形成闭环。

## 核心需求与用户可见行为

1. **轻量检查与节流缓存**
   - `cli status` 读取当前仓库 `version.json`（含 `version`、`origin`、`upstreamBaseVersion`），在用户级目录 `~/.config/spectrail/` 维护检查缓存（默认 TTL 12 小时，单次请求超时 1.5s）。
   - 缓存未过期时直接复用缓存结果，不发起联网请求；到期时发起一次轻量版本检查。
   - 离线、超时、网络错误、非 2xx/3xx 响应或响应格式异常时静默降级，不报错、不阻塞或显著拖慢 `status`。

2. **低限流版本源**
   - 上游（`origin === "upstream"`）默认通过 `GET https://github.com/iTgo-lyq/open-folio/releases/latest`（`redirect: "manual"`，解析 `Location` 响应头中的 `/releases/tag/v<semver>`）获取最新稳定版本。
   - 不依赖 GitHub REST API，彻底规避未认证 60 次/小时的 IP 限流问题。

3. **只提示不改码**
   - 检测到远端存在严格更高的 SemVer 版本（复用现有 `compareSemver`）时，在 `cli status` 纯文本输出及待办中展示当前版本、最新版本与标准升级命令（`npx skills add iTgo-lyq/open-folio ...`），在 `--json` 中输出结构化 `update` 字段。
   - 绝不自动执行升级命令或修改业务代码仓 `.agents/skills/` 目录。

4. **跳过与静默控制**
   - 新增 `cli status --skip-update-check` 参数，供程序化或离线场景显式跳过联网检查。
   - IDE 插件高频轮询路径（`packages/plugin/src/trails.ts` 调用 `cli status --json`）默认跳过更新检查（传入 `--skip-update-check`），避免拖慢侧边栏刷新。
   - 在用户级偏好 `~/.config/spectrail/config.json` 中支持配置关闭更新检查或忽略特定版本（如 `updateCheck` 字段），不新增零散环境变量开关。

5. **下游 Fork 兼容**
   - 构建元信息（根 `package.json` 的 `spectrail` 配置 → `version.json`）预留可选自定义更新检查 URL。
   - 下游 Fork（`origin !== "upstream"`）未配置自定义检查源时默认跳过远端版本检查，避免把上游发版误报为下游可安装版本；若配置了自定义源，则按该源拉取并校验、比较版本。

## 明确不做（Non-Goals）

- 不在 `cli status` 中自动运行 `npx skills add` 或覆盖业务代码仓 `.agents/skills/` 文件。
- 不新增细粒度或临时环境变量开关（遵循配置集中化偏好）。
- 不引入后台守护进程或脱离 `cli status` 的定时轮询任务。
- 不引入任何第三方运行时依赖（仅使用 Node.js 20+ 内置 `fetch` 与 `AbortSignal.timeout`）。

## 验收标准

- 远端存在更高稳定版时，`cli status` 纯文本与 `--json` 准确提示当前版本、最新版本与升级命令，且不修改业务代码仓任何文件。
- 缓存 TTL（默认 12 小时）内重复调用 `cli status` 复用缓存，不重复发起网络请求。
- 远端超时、离线或返回非法 `Location` / 非法版本号时，`cli status` 正常完成且不报错。
- 传入 `--skip-update-check` 或通过 IDE 插件轮询调用时不发起联网请求。
- 用户在 `~/.config/spectrail/config.json` 中关闭更新检查或忽略指定版本后，对应版本不再触发升级提示。
- `origin !== "upstream"` 且未配置自定义检查源时静默跳过；配置了自定义检查源时按该源校验并比较版本。
