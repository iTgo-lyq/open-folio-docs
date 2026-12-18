# 验收记录：插件点击 Trail 通过 share link 跳转 OpenFolio 详情页

- **Change**: `plugin-trail-share-link`
- **PR**: https://github.com/iTgo-lyq/open-folio/pull/20（Draft，目标分支 `develop`）
- **开发工作树**: `../open-folio-worktrees/change-plugin-trail-share-link`（分支 `change/plugin-trail-share-link`）

## 实际交付范围

1. **服务端按需解析（`packages/plugin/src/trails.ts`、`antigravity.ts`、`codex.ts`）**：
   - `TrailItem` 新增 `trailRef`（目录名，区分活跃 `<id>` 与归档 `YYYY-MM-DD-<id>`），并将 `key` 改为 `${group}:${kind}:${trailRef}` 修复同名多日期归档项冲突。
   - 新增 `runCliShareLink`，按目标仓库 `cliPriority` 探测并离线运行 `node <cli> share link --id <trailRef> --kind <kind> --json`，前置校验 `kind`/`trailRef` 并通过 `isValidHttpUrlNoCredentials` 严格拦截非法协议或含凭据 URL。
   - Antigravity 与 Codex 均注册 app-only 工具 `resolve_trail_share_link`：Antigravity 只读解析工作区（不覆写会话绑定，对失效显式 `workspacePath` fail-closed）；Codex 仅接受 `key` 并通过新增 O(1) `loadLocalSnapshotItem` 在受信项目范围内核验（支持多项目预览态与 `MERGED_LOCAL` 归档项）。
2. **前端宿主打开与交互（`packages/plugin/src/mcp-app-client.ts`、`client.ts`、`template.html`）**：
   - `McpAppClient` 新增 `openLinks` 能力识别、`openLink`（`ui/open-link`）与 4 秒短超时 `toggleAuxPane`（`com.google.antigravity/toggle-aux-pane`，`tabType: "browserView"`）。
   - 全视图（Antigravity 侧边面板、内联卡片、Codex 线程面板）行主体区改为原生 `<button class="row-main is-clickable">`，与右侧 `@ 附加` / `确认现状 / 检查合入` 按钮结构隔离；Antigravity 优先 `browserView` 新标签打开，返回 `isError`/超时/抛错自动降级 `ui/open-link`，若均不可用则在顶部错误栏展示纯文本可复制 `<code>` 链接。
3. **分发产物与文档同步**：
   - 更新 `docs/project/specs/spec-trail/plugin/spec.md`、`packages/plugin/README.md`、`packages/plugin/CODEX.md`，并通过 `pnpm build:skill` 重建 `.agents/skills/spec-trail/plugin/`。

## 自动化验证证据

| 检查项 | 命令 | 结果 |
| --- | --- | --- |
| 技能与统一插件产物构建 | `pnpm build:skill` | 通过（`plugin/` 164.5 KB） |
| 全仓 TypeScript 严格类型检查 | `pnpm typecheck` | 通过（core / cli / plugin / ui / web 均无报错） |
| 全仓自动化测试 | `pnpm test` | 通过（core/cli/plugin 49 项 + web 17 项，含新增 3 组客户端/服务端契约与安全边界测试） |

## 独立白盒代码审查结论

- **初审（`No-Go`）**：发现 4 项问题——`CR-001`（P1，Codex 解析 `key` 触发全量归档目录扫描）、`CR-002`（P2，Antigravity 失效显式 `workspacePath` 回退到其他仓库）、`CR-003`（P2，Codex 同项目缺失/取消/路径穿越断言未覆盖）、`CR-004`（P3，客户端 `res.content` 与 CLI `stdout`/`stderr` 错误提取健壮性）。
- **复核（`Go`）**：全部 4 项修复均已通过独立无上下文复核，确认无回归且 `.agents/skills/spec-trail/plugin/` 已同步重建。

## 人工真机验收重点（需在宿主内实测）

由于当前环境无法直接驱动 Antigravity / Codex 宿主渲染 MCP App 侧边面板与 `browserView`，以下项目需你在本地安装并重载插件后实测确认：

1. **安装并重载本地插件**：
   - Antigravity：`cd /home/tiger/workspace/open-folio-worktrees/change-plugin-trail-share-link && pnpm install:plugin`（如需同步测 Codex 可运行 `pnpm install:plugin:codex`），随后在 Antigravity 插件管理重载 `[SpecTrail](customization://spectrail-trails)`。
2. **Antigravity 侧边面板与内联卡片点击跳转**：
   - 点击活跃 Change / Topic / Spike 行主体区：确认是否通过内置浏览器新 Tab 正常渲染 OpenFolio `/share` 详情页（特别观察 OpenFolio `/share` 的 `X-Frame-Options: DENY` 与本地 `http://127.0.0.1:11117` 是否正常加载，或是否自动降级至外部浏览器）。
   - 点击待合入（归档）Change 行主体区：确认打开的 URL 携带精确 `trail=YYYY-MM-DD-<id>`。
3. **按钮隔离与异常反馈**：
   - 点击 `@ 附加` 与 `确认现状 / 检查合入` 按钮，确认不误触详情跳转。
   - 快速连点同一行确认不会打开多个重复 Tab。
