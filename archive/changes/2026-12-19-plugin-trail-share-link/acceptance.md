# 验收记录：插件点击 Trail 通过 share link 跳转 OpenFolio 详情页

- **Change**: `plugin-trail-share-link`
- **PR**: https://github.com/iTgo-lyq/open-folio/pull/20（Draft，目标分支 `develop`）
- **开发工作树**: `../open-folio-worktrees/change-plugin-trail-share-link`（分支 `change/plugin-trail-share-link`）

## 实际交付范围

1. **插件服务端按需解析（`packages/plugin/src/trails.ts`、`antigravity.ts`、`codex.ts`）**：
   - `TrailItem` 新增 `trailRef`（目录名，区分活跃 `<id>` 与归档 `YYYY-MM-DD-<id>`），并将 `key` 改为 `${group}:${kind}:${trailRef}` 修复同名多日期归档项冲突。
   - 新增 `runCliShareLink`，按目标仓库 `cliPriority` 探测并离线运行 `node <cli> share link --id <trailRef> --kind <kind> --json`，前置校验 `kind`/`trailRef` 并通过 `isValidHttpUrlNoCredentials` 严格拦截非法协议或含凭据 URL。
   - Antigravity 与 Codex 均注册 app-only 工具 `resolve_trail_share_link`：Antigravity 只读解析工作区（不覆写会话绑定，对失效显式 `workspacePath` fail-closed）；Codex 仅接受 `key` 并通过新增 O(1) `loadLocalSnapshotItem` 在受信项目范围内核验（支持多项目预览态与 `MERGED_LOCAL` 归档项）。
2. **插件前端宿主打开与交互（`packages/plugin/src/mcp-app-client.ts`、`client.ts`、`template.html`）**：
   - `McpAppClient` 新增 `openLinks` 能力识别、`openLink`（`ui/open-link`）与 4 秒短超时 `toggleAuxPane`（`com.google.antigravity/toggle-aux-pane`，`tabType: "browserView"`）。
   - 全视图（Antigravity 侧边面板、内联卡片、Codex 线程面板）行主体区改为原生 `<button class="row-main is-clickable">`，与右侧 `@ 附加` / `确认现状 / 检查合入` 按钮结构隔离；Antigravity 优先 `browserView` 新标签打开，返回 `isError`/超时/抛错自动降级 `ui/open-link`，若均不可用则在顶部错误栏展示纯文本可复制 `<code>` 链接。
3. **CLI `OPENFOLIO_URL` `.env` 覆盖与主工作区复用（`packages/core/src/storage/env.ts`、`packages/core/src/share.ts`、`packages/cli/src/commands/share.ts`、`packages/core/src/plugin-install.ts`）**：
   - 新增 `loadWorkspaceEnv(repoRoot, primaryRoot, processEnv)`（仅合并非空值，空白占位行不覆盖低优先级配置），并让 `loadPrimaryWorkspaceEnv` 复用同一非空合并规则。
   - 新增 `resolveEffectiveOpenfolioUrl` 统一服务 `cli share link` 与 `tryBuildRepoShareLinks`，优先级为 `process.env > 当前 worktree .env.local/.env > 主工作区 .env.local/.env > workflow.json.openfolioUrl`；`OPENFOLIO_URL` 非法时 fail-fast 返回 `CONFIG_ERROR`（不回显原始 URL 凭据），`status` 等附带提示优雅降级。
   - Codex `DEFAULT_CODEX_ENV_VARS` 新增透传 `OPENFOLIO_URL`；同步更新 `.env.example`、CLI 帮助与 Specs。
4. **分发产物与文档同步**：
   - 更新 `docs/project/specs/spec-trail/plugin/spec.md`、`docs/project/specs/spec-trail/spec.md`、`docs/project/specs/spec-trail/cli-help.zh.md`、`docs/project/specs/spec-trail/cli-io.zh.md`、`packages/plugin/README.md`、`packages/plugin/CODEX.md`，并通过 `pnpm build:skill` 重建 `.agents/skills/spec-trail/cli.mjs` 与 `.agents/skills/spec-trail/plugin/`。

## 自动化验证证据

| 检查项 | 命令 | 结果 |
| --- | --- | --- |
| 技能、CLI 与统一插件产物构建 | `pnpm build:skill` | 通过（`cli.mjs` 405.7 KB、`plugin/` 164.5 KB） |
| 全仓 TypeScript 严格类型检查 | `pnpm typecheck` | 通过（core / cli / plugin / ui / web 均无报错） |
| 核心/插件/媒体/分享自动化测试 | `pnpm test` 及复核回归 | 通过（覆盖插件 19 项、`OPENFOLIO_URL` 五层优先级/空白不覆盖/凭据脱敏/`status` 降级与全仓回归） |

## 独立白盒代码审查结论

- **插件实现审查**：初审 `No-Go`（`CR-001`~`CR-004`），修复后复核 **`Go`**。
- **`OPENFOLIO_URL` `.env` 覆盖审查**：初审 `No-Go`（`CR-001` 统一 `loadPrimaryWorkspaceEnv` 非空合并、`CR-002` 报错不回显内嵌凭据、`CR-003` Codex `DEFAULT_CODEX_ENV_VARS` 透传、`CR-004` `.env.local` 测试与 `.env.example` 区分说明、`CR-005` `cli-io.zh.md` 同步），修复后复核 **`Go`**。

## 人工真机验收重点（需在宿主内实测）

1. **配置本机 `.env` 并重载插件**：
   - 在主工作区 `/home/tiger/workspace/open-folio/.env` 中写入 `OPENFOLIO_URL=<你的 OpenFolio 地址>`（如 Merlin 代理 URL，严禁入库）。
   - 插件已安装至本机 Antigravity 与 Codex，在 Antigravity 插件管理页面重载 [SpecTrail](customization://spectrail-trails)。
   - **合并前验证提示**：主工作区当前在 `develop`，尚未包含新版 `cli.mjs`；若在合并 PR #20 前要测试 `OPENFOLIO_URL` 覆盖，请在侧边面板绑定到 `/home/tiger/workspace/open-folio-worktrees/change-plugin-trail-share-link`（新版 `cli.mjs` 会自动复用主工作区 `.env`）。
2. **Antigravity 侧边面板与内联卡片点击跳转**：
   - 点击活跃 Change / Topic / Spike 及待合入归档 Change 行主体区，确认是否按 `.env` 里的 `OPENFOLIO_URL` 在内置浏览器新 Tab 正常打开详情页（或触发降级）。
   - 点击 `@ 附加` 与 `确认现状 / 检查合入` 按钮，确认不误触跳转；连点同一行确认不会重复开多个 Tab。
