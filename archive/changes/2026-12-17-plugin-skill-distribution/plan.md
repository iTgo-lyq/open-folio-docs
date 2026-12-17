# 实施计划：SpecTrail 插件零依赖重构、随 Skill 分发、Claude Code `@` 适配与 CLI 自动更新

参考文档：[requirement.md](./requirement.md)、[technical.md](./technical.md)。

## 交付目标

将 SpecTrail 插件重构为零 `zod`/`ajv` 依赖的统一多宿主运行时，随 `.agents/skills/spec-trail/` 未混淆一体化打包分发，补齐 Claude Code CLI `@` 资源选择，并在 Core + CLI 中落地 `~/.config/spectrail/config.json` 个人配置、多 CLI 优先级探测与 `cli status` 自动更新/上下游版本提醒状态机。

## 垂直切片任务

### T1：Core 通用目录锁、用户级配置、SemVer、多宿主安装器与升级状态机
- **目标**：
  - 在 `packages/core/src/lock.ts` 抽离通用 `withDirLock`；在 `types.ts` 新增 `CONFIG_ERROR`；
  - 新增 `packages/core/src/user-config.ts`（`~/.config/spectrail/config.json` 路径解析、fail-fast 校验与原子写入）与 `packages/core/src/plugin-install.ts`（SemVer 2.0 比较、`PluginMeta` 校验、Antigravity / Codex / Claude `~/.claude.json` 持锁安装器、`status` 升级与忽略状态机）。
- **验证**：新增 `packages/core/test/plugin-manager.test.mjs` 并跑通 `pnpm typecheck` 与 core 单测，覆盖配置校验/损坏报错、SemVer、三宿主安装（含 `~/.claude.json` 保留原字段与损坏拒绝、Codex `env_vars`、非致命 `codex` CLI 告警）及完整上下游自动更新/防降级/忽略/清空忽略状态机。

### T2：零依赖 MCP 协议层、三宿主统一运行时（含 Claude Code `--host claude`）与共享插件构建脚本
- **目标**：
  - 在 `packages/plugin` 依赖 `@open-folio/core`（复用 `user-config.ts`）、移除 `zod` 与 `@modelcontextprotocol/ext-apps`，将 `@modelcontextprotocol/sdk` 降为 `devDependencies`；
  - 实现 `mcp-stdio.ts`、`mcp-app-client.ts`、统一入口 `entry.ts --host antigravity|codex|claude`、新增 `claude.ts`、将 `client.ts` 改为运行期 `data-host` 复用单份未压缩 `ui.html`；
  - 在 `trails.ts` 与 `hook.ts` 接入 `resolveRepoCliPath`（多 CLI 优先级探测）并在调用 `cli status --json` 时注入 `SPECTRAIL_SKIP_PLUGIN_CHECK=1`；
  - 抽离 `scripts/lib/build-plugin-bundle.mjs` 并更新 `scripts/build-plugin.mjs`（支持 `--claude`，未混淆产出 `dist/meta.json` / `dist/ui.html`），确保本切片即可独立构建并跑通全部插件测试。
- **验证**：`packages/plugin/test/plugin.test.mjs` 全量通过（官方 SDK Client 兼容测试 + Claude Code `--host claude` + 多 CLI 优先级 + `SPECTRAIL_SKIP_PLUGIN_CHECK=1` + `mcp-app-client` 单元测试）。

### T3：Skill 一体化构建分发（`build-skill.mjs`）与 `cli plugin` / `cli status` 集成
- **目标**：
  - 升级 `scripts/build-skill.mjs` 调用 `build-plugin-bundle.mjs` 随 `.agents/skills/spec-trail/plugin/` 一并产出未混淆插件包与 `meta.json`（下游缺失或非法 `upstreamBaseVersion` 时构建即失败）；
  - 在 `packages/cli` 实现 `cli plugin status|install|disable|ignore-upstream` 与帮助文档更新，并在 `cli status`（统一覆盖 3 条返回路径）接入本地插件检查、偏好源自动更新与 `SPECTRAIL_SKIP_PLUGIN_CHECK=1` 跳过逻辑；
  - 更新 `packages/cli/test/cli.test.mjs` 夹具隔离 `SPECTRAIL_CONFIG` / `HOME`，并补充 `cli status` 与 `cli plugin` 全状态机端到端测试。
- **验证**：`pnpm build:skill` 验证 `.agents/skills/spec-trail/plugin/` 产物结构、零 `zod`/`ajv`、总大小 < 200 KB；`pnpm typecheck` 与 `packages/core`、`packages/cli`、`packages/plugin` 测试全部通过。

### T4：Skill 双语文档、业务仓 Specs 同步与全量回归验证
- **目标**：
  - 同步更新 `skills/spec-trail/SKILL.md` 与 `SKILL.zh.md`（精要加入插件首次询问原则与 `cli plugin` 命令），重建 `.agents/skills/` 并运行 `pnpm token-report` 记录精确 token 变化；
  - 同步更新 `docs/project/specs/spec-trail/plugin/spec.md`、`docs/project/specs/spec-trail/spec.md`、`cli-help.zh.md`、`cli-io.zh.md`；
  - 跑通全仓 `pnpm typecheck && pnpm test`，并完成独立代码评审与验收文档沉淀。
- **验证**：`pnpm typecheck && pnpm test && pnpm token-report` 全绿，文档与实现 100% 对齐。

### T5（验收回流调整，关联 T1/T2/T3/T4）：移除 Claude Code 宿主支持
- **背景**：实测 Claude Code CLI 后确认 `@` 与普通文件混排且独立交互面板需经过模型，用户明确决定放弃支持 Claude Code，仅保留 Antigravity 与 Codex 两宿主。
- **目标**：彻底清理 `packages/core`、`packages/plugin`、`packages/cli`、`scripts/`、`package.json`、业务仓 Specs 与单测中的全部 Claude Code 代码与配置，重建 `.agents/skills/spec-trail/` 并全量回归验证。
- **验证**：`pnpm build:skill && pnpm typecheck && pnpm test` 全绿，且仓库与本机均无 Claude Code 插件残留。

## 执行顺序

按 `T1 -> T2 -> T3 -> T4` 顺序串行推进，每个切片在独立 worktree 中完成实现、验证并提交可运行 commit。
