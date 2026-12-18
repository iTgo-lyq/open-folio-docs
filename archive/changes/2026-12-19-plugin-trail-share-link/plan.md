# 实施计划：插件点击 Trail 通过 share link 跳转 OpenFolio 详情页

## 交付目标

在不于插件内自行渲染文档的前提下，为 SpecTrail 统一插件（Antigravity 侧边面板/内联卡片、Codex 线程面板）增加点击 Trail 行主体区按需调用目标仓库 `cli share link` 并跳转 OpenFolio 详情页的能力（Antigravity 优先内置浏览器新 Tab `browserView`，失败/超时自动降级外部浏览器 `ui/open-link`；Codex 走 `ui/open-link`），并同步自动化测试、分发产物与 Specs。

## 垂直切片任务

### T1：后端按需解析 Trail share link（CLI 封装 + 防重名 key 修复 + Antigravity/Codex MCP 工具 + 契约测试）

- **目标**：打通服务端从 Trail 项解析目标仓库离线 `cli share link` 并安全返回 `webUrl` 的完整链路（覆盖活跃项、待合入归档项、同名多日期归档项与 Codex 多项目受信预览态）。
- **核心改动**：
  - `packages/plugin/src/trails.ts`：`TrailItem` 增加 `trailRef` 并修复 `key` 为 `${group}:${kind}:${trailRef}`；新增 `runCliShareLink`（参数合法性校验 + `resolveRepoCliPath` + `isValidHttpUrlNoCredentials` 校验，仅返回 `webUrl`）。
  - `packages/plugin/src/antigravity.ts`：`resolveWorkspace` 支持 `persistSession: false` 只读解析；注册 app-only 工具 `resolve_trail_share_link`。
  - `packages/plugin/src/codex.ts`：抽取 `resolveMentionTarget` 共用安全解析与受信范围核验，注册 app-only 只读工具 `resolve_trail_share_link`（仅接受 `key`，兼容 `MERGED_LOCAL` 归档项，拒绝路径覆盖）。
  - `packages/plugin/test/plugin.test.mjs`：补充 Antigravity 与 Codex 的 `resolve_trail_share_link` 正常、同名归档项、只读不覆写会话、多项目预览态与安全/失败路径测试。
- **验证**：构建插件并运行 `node --test packages/plugin/test/plugin.test.mjs` 全部通过。

### T2：前端 MCP App 打开能力、原生按钮交互、短超时降级与客户端测试

- **目标**：为插件前端补充宿主打开链接能力（4s 短超时 `browserView` 优先 + `ui/open-link` 降级 + 纯文本链接兜底）及语义化原生按钮点击交互。
- **核心改动**：
  - `packages/plugin/src/mcp-app-client.ts`：识别 `openLinks` 能力，支持按调用覆盖 `timeoutMs`，新增 `openLink` 与 `toggleAuxPane`（仅 `browserView`，默认短超时）。
  - `packages/plugin/src/client.ts` & `packages/plugin/src/template.html`：将可点击 `.row-main` 改为原生 `<button type="button">`、统一 `inlineError: { text, url? } | null` 状态、补齐 `openingKey` 互斥与两端并发刷新保护、实现 Antigravity `browserView -> openLink` 降级（传 `state.payload?.workspacePath ?? explicitWorkspacePath`）与 Codex `openLink` 跳转（传 `key`），确保右侧 `@ 附加` 与 `确认现状 / 检查合入` 按钮完全隔离。
  - `packages/plugin/test/mcp-app-client.test.mjs`：补充 `openLink`、`toggleAuxPane` 正常、`isError`、短超时与 RPC 错误单元测试。
- **验证**：`node --test packages/plugin/test/mcp-app-client.test.mjs` 与 `pnpm test` 通过。

### T3：重建统一插件分发产物、同步 Specs 与文档并完成独立代码审查

- **目标**：更新 `.agents/skills/spec-trail/plugin/` 分发产物与对应 Specs/插件说明，完成全仓门禁校验与独立白盒代码审查。
- **核心改动**：
  - 更新 `docs/project/specs/spec-trail/plugin/spec.md`、`packages/plugin/README.md`、`packages/plugin/CODEX.md`。
  - 运行 `pnpm build:skill`、`pnpm typecheck`、`pnpm test` 确认产物与测试全绿。
  - 派发独立无上下文 subagent 执行白盒代码审查（`code-review`），修复发现项并整理 `acceptance.md`。

### T4（增补）：支持 `OPENFOLIO_URL` `.env` 覆盖与 worktree 自动复用主工作区 `.env`

- **目标**：允许用户在本地 `.env` / `.env.local` 或环境变量中配置 `OPENFOLIO_URL` 覆盖 `workflow.json.openfolioUrl`（无需将私有/代理地址写入公开代码仓），并在独立 worktree 未配置 `.env` 时自动复用主工作区 `.env`。
- **核心改动**：
  - `packages/core/src/storage/env.ts`：新增 `loadWorkspaceEnv(repoRoot, primaryRoot, processEnv)`（按 `primary/.env -> primary/.env.local -> worktree/.env -> worktree/.env.local -> process.env` 合并非空值）。
  - `packages/core/src/share.ts` & `packages/cli/src/commands/share.ts`：新增 `resolveEffectiveOpenfolioUrl` 统一接入 `cli share link` 与 `tryBuildRepoShareLinks`，`buildShareLinks` 按来源精准提示错误。
  - `.env.example`、`packages/cli/src/help.ts`、`docs/project/specs/spec-trail/spec.md`、`docs/project/specs/spec-trail/cli-help.zh.md` 与 `packages/cli/test/cli.test.mjs` 同步更新并重建 `.agents/skills/`。
- **验证**：`pnpm build:skill`、`pnpm typecheck`、`pnpm test` 全部通过，并通过针对增补 diff 的独立代码审查。

## 端到端验收闭环

1. 自动化门禁：`pnpm typecheck`、`pnpm build:skill`、`pnpm test` 全部通过。
2. 人工真机验收：推送 Draft PR 并提供本地安装/重载指令，由用户在 Antigravity 侧边面板与内联卡片中点击活跃/待合入 Trail 实测内置浏览器新 Tab 打开与降级表现。
