# 实施计划：`status-update-check`

依据已确认的 [requirement.md](./requirement.md) 与 [technical.md](./technical.md)，按 2 个可独立验证的垂直切片推进。

## T1：核心更新检查引擎、配置持久化与构建元信息

- **目标**：实现零依赖、带 3h/15m TTL 缓存与下游 Fork 兼容的更新检查核心能力，扩展 `UserConfig.updateCheck` 与构建期 `spectrail.updateCheckUrl` 校验，并确保 `plugin-install.ts` 所有写路径保留 `updateCheck`。
- **主要改动**：
  - `packages/core/src/user-config.ts`：新增 `UserUpdateCheckConfig` 校验（修复 `plugin === undefined` 早退路径保留 `updateCheck`）与 `getUpdateCheckCachePath`。
  - `packages/core/src/plugin-install.ts`：4 处 `writeUserConfig` 调用点保留现有 `updateCheck`。
  - `packages/core/src/update-check.ts`（并从 `packages/core/src/index.ts` 导出）：实现 `readRepoVersionMeta`（含运行时 URL 校验）与 `checkForUpdates`（同步读配置、`cfgRes.error` fail-closed、`pathname` 解析与响应体释放）。
  - `scripts/lib/build-plugin-bundle.mjs`、`scripts/build-skill.mjs`：支持可选 `spectrail.updateCheckUrl` 校验与透传至 `version.json`（不写入 `plugin/meta.json`）。
  - `packages/core/test/update-check.test.mjs` 与 `packages/core/test/plugin-manager.test.mjs`：通过本地 `node:http` stub 服务验证核心语义、缓存与配置，并在 `plugin-manager.test.mjs` 验证 `plugin-install.ts` 保留 `updateCheck`。
- **验证**：`pnpm typecheck && node --test packages/core/test/update-check.test.mjs packages/core/test/plugin-manager.test.mjs`。

## T2：CLI `status` 集成、产物重建与端到端验证

- **目标**：在 `cli status` 中并发接入更新检查，输出简洁版本提示与 JSON `update` 字段，支持 `--skip-update-check` 并复用 `--skip-plugin-check` 保持插件零破坏兼容。
- **前置**：T1。
- **主要改动**：
  - `packages/cli/src/commands/plugin.ts`：提取共享 helper `resolveRepoSkillAsset(repoRoot, relPath)`。
  - `packages/cli/src/commands/status.ts`：解析 `--skip-update-check`、复用 `resolveRepoSkillAsset` 定位 `version.json` 并并发调用 `checkForUpdates`。
  - `packages/cli/src/commands/status-render.ts`：3 个渲染入口支持 `update`（纯文本仅在 `update-available` 输出一行简洁提示，不输出升级命令、不写入 `待办`；JSON 输出 `update`）。
  - `packages/cli/src/help.ts`：更新 `cli status --help`。
  - 运行 `pnpm build:skill` 更新 `.agents/skills/spec-trail/`。
  - `packages/cli/test/cli.test.mjs`：新增本地 HTTP stub 端到端用例，验证简洁提示、缓存命中、`--skip-update-check`/`--skip-plugin-check` 跳过与异常降级。
- **验证**：`pnpm typecheck && pnpm build:skill && pnpm test`。
