# 一屏决策摘要：`status-update-check`

## 核心机制

- `cli status` 读取仓内 `version.json`，在 `~/.config/spectrail/update-check.json` 维护节流缓存（成功 **3 小时**、失败冷却 15 分钟、单次超时 1.5s），并与文档仓同步并发执行。
- 上游默认请求 `https://github.com/iTgo-lyq/open-folio/releases/latest`（`redirect: "manual"`），解析 `Location` 里的 `/releases/tag/v<semver>`；自定义 `updateCheckUrl` 同时兼容 `30x` 重定向与 `200` JSON（`version` / `tag_name`），拒绝预发布后缀。
- 发现更高稳定版时，纯文本仅输出一行 `- 更新：发现 SpecTrail 新版本 \`X.Y.Z\`（当前 \`A.B.C\`）`，不给升级命令、不写 `待办`；`--json` 增加结构化 `update` 字段。
- 关闭检查与忽略版本收敛在 `~/.config/spectrail/config.json` 的 `updateCheck` 字段，且 `cli plugin` 各写操作保留该字段不覆盖。
- `cli status` 新增 `--skip-update-check`，同时传入 `--skip-plugin-check` 时一并跳过更新检查，确保现有 `packages/plugin` 轮询无需改参即可兼容旧版 CLI 仓库。

## 关键取舍与不做

- **不改 `packages/plugin` 的 `CLI_STATUS_ARGS`**：避免本机插件升级后在旧版 CLI 仓库报未知参数。
- **不给升级命令、不自动改码**：保持提示极简，绝不修改业务仓 `.agents/skills/`。
- **不走 GitHub REST API、不加 ENV 开关**：规避共享 IP 限流与环境变量膨胀。

## 风险、不可逆影响与恢复

- **无不可逆写入**：仅在用户级 `~/.config/spectrail/` 读写缓存与偏好，不改业务仓或文档仓。
- **异常与超时**：1.5s 超时、16 KB 响应体上限、失败冷却 15 分钟，离线/异常/缓存损坏一律静默降级不报错。
- **下游误报**：非 `upstream` 且未声明 `updateCheckUrl` 时直接跳过（`unsupported-origin`）。
- **回退方式**：可在 `config.json` 设 `updateCheck.enabled: false` 或直接回退本 Change。

## 待确认决策 / 关键默认假设

- 已按用户反馈调整：成功检查间隔 **3 小时**、仅简洁提示新版本号（不含升级命令）；无阻断项，下一步执行独立设计评审后直接进入隔离 worktree 开发。
