# 一屏决策摘要：`status-update-check`

## 核心机制

- `cli status` 读取当前仓库 `version.json`，复用现有 `compareSemver` 和 `~/.config/spectrail/` 用户级目录，新增带 TTL 的轻量更新检查。
- 上游默认请求 `https://github.com/iTgo-lyq/open-folio/releases/latest`（`redirect: "manual"`），仅解析 `Location` 响应头里的 `/releases/tag/v<semver>`，零第三方依赖且规避 GitHub REST API 限流。
- 发现更高稳定版时，在 `cli status` 纯文本与待办中给出当前版本、最新版本和升级命令，`--json` 增加结构化 `update` 字段；与现有本机插件自动更新形成闭环。
- 构建元信息（`package.json` `spectrail` → `version.json`）支持可选自定义检查 URL，用于下游 Fork 接入。
- 关闭检查与忽略版本统一收敛到 `~/.config/spectrail/config.json`；`cli status` 新增 `--skip-update-check` 供插件高频轮询和脚本场景显式跳过。

## 关键取舍与不做

- **不走 GitHub REST API**：公司共享出口 IP 容易撞未认证 60 次/小时限流，改用 `releases/latest` 重定向头更稳、更省流量。
- **只提示不自动改业务仓**：业务仓 `.agents/skills/` 属于 Git 追踪产物，禁止在 `status` 里自动跑 `npx skills add` 或直接覆盖文件。
- **不新加环境变量开关**：跳过/关闭/忽略统一走 `--skip-update-check` 与 `~/.config/spectrail/config.json`，不扩散临时 ENV。
- **不做后台守护进程**：不脱离 `cli status` 做独立定时轮询。

## 风险、不可逆影响与恢复

- **无不可逆写入**：仅在用户级目录 `~/.config/spectrail/` 维护缓存与偏好，不改动业务仓文件或文档仓历史。
- **网络与延迟风险**：请求设 1.5 秒超时，离线、超时、非预期响应或解析失败一律静默降级，绝不阻塞或导致 `cli status` 报错。
- **插件侧边栏性能风险**：IDE 插件高频轮询路径默认传 `--skip-update-check`，不拖慢任务卡片加载。
- **下游误报风险**：`origin !== "upstream"` 且未配置自定义检查源时默认跳过检查。
- **回退方式**：如需停用，可直接在 `~/.config/spectrail/config.json` 关闭或回退本 Change。

## 待确认决策 / 关键默认假设

请确认以下默认参数（如无调整即可进入技术设计与实现）：

- **缓存 TTL 与超时**：默认 **12 小时**最多联网检查一次，单次请求超时 **1.5 秒**。
- **上游检查源**：默认解析 `github.com/iTgo-lyq/open-folio/releases/latest` 的 `Location` 响应头。
- **配置入口**：关闭/忽略偏好收敛在 `~/.config/spectrail/config.json`（不新加环境变量开关）。
- **插件轮询策略**：IDE 插件刷新调用传 `--skip-update-check`，不触发联网检查。
- **下游 Fork 默认策略**：未配置自定义检查源时默认跳过，避免误报。
