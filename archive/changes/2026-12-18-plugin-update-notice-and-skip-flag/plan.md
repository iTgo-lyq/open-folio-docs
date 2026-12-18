# 实施计划：优化插件自动更新提醒与程序化调用跳过检查机制

交付目标：落地 `cli status --skip-plugin-check`（移除 `SPECTRAIL_SKIP_PLUGIN_CHECK` 环境变量）、插件程序化调用全面切至显式参数、以及插件自动更新成功时 `cli status` 的 `actions` 强提醒，并同步构建产物、单测与 Specs。

## 任务列表

### T1：Core 自动更新提醒 + CLI `--skip-plugin-check` 参数、帮助同步与单测

- 修改 `packages/core/src/plugin-install.ts`：新增纯函数 `formatAutoUpdatedAction`（复用 `PLUGIN_NAME`），在 `reconcilePluginStatus` 的 `auto-updated` 分支向 `actions` 写入显式重载提醒（位于非致命 `warnings` 之前）。
- 修改 `packages/cli/src/commands/status.ts` 与 `packages/cli/src/help.ts`：新增 `--skip-plugin-check` 布尔参数并透传至全部 3 处 `runLocalPluginCheck`，移除 `SPECTRAIL_SKIP_PLUGIN_CHECK` 读取，补齐帮助文案。
- 同步更新 `docs/project/specs/spec-trail/cli-help.zh.md`（满足 `cli.test.mjs` 对 `--help` 的逐字节一致性校验）并运行 `pnpm build:skill` 重建 `.agents/skills/spec-trail/cli.mjs`。
- 更新 `packages/core/test/plugin-manager.test.mjs`、`packages/cli/test/cli.test.mjs`、`packages/cli/test/media.test.mjs`（移除 `media.test.mjs` 中的 `SPECTRAIL_SKIP_PLUGIN_CHECK`，全部 3 处 `status` 调用显式传 `--skip-plugin-check`），覆盖 `auto-updated` 的 `actions`（含/不含 `antigravity` 宿主）、`--skip-plugin-check`（含早退路径）及环境变量已失效验证。
- 验证：运行 `pnpm typecheck` 与 `@open-folio/core` / `@open-folio/cli` 测试通过。

### T2：内置插件程序化调用切换至 `--skip-plugin-check`、产物重建与 Specs 同步

- 修改 `packages/plugin/src/trails.ts` 与 `packages/plugin/src/hook.ts`：由 `trails.ts` 导出共享常量 `CLI_STATUS_ARGS = ["status", "--json", "--skip-plugin-check"] as const` 供两处复用，移除 `SPECTRAIL_SKIP_PLUGIN_CHECK: "1"` 环境变量注入。
- 更新 `packages/plugin/test/plugin.test.mjs`：更新 `runCliStatus` 断言并补充 `hook.mjs --prefetch` 执行测试（隔离 `PLUGIN_DATA`），验证两处均传 `["status", "--json", "--skip-plugin-check"]` 且不注入旧环境变量。
- 运行 `pnpm build:skill` 重新生成 `.agents/skills/spec-trail/plugin/{server,hook}.mjs`。
- 同步更新 `docs/project/specs/spec-trail/spec.md`、`docs/project/specs/spec-trail/plugin/spec.md`（及按需 `cli-io.zh.md`）中关于 `--skip-plugin-check` 与自动更新提醒的契约描述。
- 验证：运行 `pnpm typecheck`、`pnpm test` 及全仓 `git grep SPECTRAIL_SKIP_PLUGIN_CHECK` 确认零残留（历史归档文档除外）。
