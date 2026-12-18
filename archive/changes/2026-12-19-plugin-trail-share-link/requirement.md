# 插件点击 Trail 通过 share link 跳转 OpenFolio 详情页

## 目标与背景

当前 SpecTrail 插件（Antigravity 与 Codex 共用的统一零依赖 MCP App）仅支持浏览进行中/待合入 Trail 列表、单选 `@ 附加` 与向对话发送「确认现状 / 检查合入」指令，点击 Trail 行本身无响应。

用户希望点击 Trail 后直接跳转到对应的 OpenFolio 详情页，且插件自身不做文档解析与渲染，优先复用后台 OpenFolio 服务的分享详情页，并通过目标仓库的 `cli share link` 生成跳转链接。

## 范围、行为变更与 Non-Goals

### 行为变更（现状 -> 目标）

- **Trail 行点击跳转（全视图覆盖）**：
  - 现状：Antigravity 侧边面板（`open_trails_pane`）、Antigravity 内联卡片（`show_active_trails`）与 Codex 线程面板中，Trail 行仅右侧操作按钮可点，主体区域不可点击。
  - 目标：在宿主具备 `serverTools` 能力时，三类视图的 Trail 主信息区（标题、状态与元信息，不含右侧 `@ 附加` 与 `确认现状 / 检查合入` 按钮）均支持点击跳转（含 hover 可点反馈与键盘回车/空格可达），不影响原有按钮操作。
- **链接生成方式**：
  - 现状：插件不调用 `cli share link`；`cli share link` 仅读取 `.spectrail/workflow.json` 的 `openfolioUrl`，无法在不污染公开代码仓的前提下用本机私有地址（如开发机代理链接）覆盖。
  - 目标：点击 Trail 时按需调用新增的 app-only MCP 工具（如 `resolve_trail_share_link`），由服务端解析当前可信工作区并执行目标仓库探测到的 CLI `node <cli> share link --id <trailRef> --kind <kind> --json` 离线生成 `webUrl`。
  - 同时扩展 CLI 分享链接解析支持 `OPENFOLIO_URL` 覆盖（优先级 `process.env > 当前 worktree .env.local/.env > 主工作区 .env.local/.env > workflow.json.openfolioUrl`，空值占位行不覆盖低优先级配置），使独立 worktree 未单独配置 `.env` 时自动复用主工作区 `.env`，且覆盖范围统一作用于 `cli share link` 与各命令附带分享链接提示。
  - `<trailRef>` 取自 Trail 真实目录名（活跃项为 `<id>`，待合入归档项为 `YYYY-MM-DD-<id>`），确保与归档项精确匹配；服务端强制校验返回的 `webUrl` 为合法 `http://` 或 `https://` URL，拒绝其他协议。
- **宿主打开策略（内置浏览器新 Tab 优先 + 自动降级）**：
  - 现状：`McpAppClient` 仅封装 `callServerTool`、`updateModelContext`、`sendMessage`，不支持打开链接或侧栏浏览器。
  - 目标：
    - **Antigravity（侧边面板与内联卡片）**：优先调用 `com.google.antigravity/toggle-aux-pane`（`{ tabType: "browserView", uri: webUrl }`）在 IDE 内置浏览器新 Tab 中打开；若宿主返回 `{ isError: true }` 或抛出方法不支持/调用异常，且宿主支持 `openLinks`，自动降级调用标准 `ui/open-link` 在系统外部浏览器打开。
    - **Codex（线程面板，含多项目本地快照预览态）**：直接按目标项所属可信项目生成 `webUrl`，宿主支持 `openLinks` 时调用 `ui/open-link` 打开；保持 Codex 原有工作区安全边界（服务端不接受客户端覆盖任意 `workspacePath`，仅按 `workspace` 或受信 `mentionProjects()` 范围内的项目标识反查）。
    - **打开/生成失败反馈**：CLI 缺失、老版本不支持 `share link`、缺少有效 `origin`、`openfolioUrl` 配置异常、或宿主不支持打开链接且降级失败时，在面板顶部内联错误栏清晰展示原因（若链接已生成但宿主无法自动打开，一并展示该链接便于用户手动打开），不阻断列表刷新、`@ 附加` 与 `确认现状`。
- **防重复触发**：单个 Trail 正在解析/打开链接期间，阻止重复触发并发 CLI 调用，并给出轻量的加载态反馈。
- **Specs 与说明同步**：更新 `docs/project/specs/spec-trail/plugin/spec.md`、`packages/plugin/CODEX.md` 与 `packages/plugin/README.md`（若涉及能力描述），并重新运行 `pnpm build:skill` 更新 `.agents/skills/spec-trail/plugin/` 分发产物。

### Explicit Non-Goals

- **不在插件内自行解析、渲染或内嵌 `<iframe>` 加载 Trail 文档**：严格复用 OpenFolio 后台服务 `/share` 页面。
- **不修改 OpenFolio Web 服务安全头（`X-Frame-Options: DENY`）或新增 Web 路由**：沿用现有 `/share` 无状态长链能力。
- **不在列表加载或刷新时为所有 Trail 批量预生成 share link**：保持首屏与刷新零额外子进程开销，仅点击时按需生成。
- **不新增单独的「复制链接」或「打开」按钮挤占行内操作区**：保持简洁，直接点击 Trail 主体区触发。

## 技术可行性与实现思路

- **CLI 复用与下游兼容性**：沿用 `packages/plugin/src/trails.ts` 现有的 `resolveRepoCliPath(workspacePath)` 探测目标仓库 CLI，运行纯离线 `cli share link --id <trailRef> --kind <kind> --json`（实测直接返回含 `webUrl` 的 JSON，无网络请求，耗时约数十毫秒），自动兼容下游 fork 的 `cliPriority` 与自定义仓库/分享链接规则。
- **MCP App 客户端扩展**：在零依赖 `packages/plugin/src/mcp-app-client.ts` 中补充 `openLink({ url })`（标准 SEP-1865 `ui/open-link`）与 `toggleAuxPane({ tabType: "browserView", uri })`（Antigravity 扩展 `com.google.antigravity/toggle-aux-pane`），并在 `McpAppHostCapabilities` 中识别 `openLinks`。
- **未实测前提说明**：Antigravity `toggle-aux-pane`（`browserView`）对本地 `http://127.0.0.1` 地址及 `X-Frame-Options: DENY` 的实际表现依赖 Antigravity 宿主运行期实现；方案已内置 `isError`/异常自动降级到 `ui/open-link`，交付前将在真实 Antigravity 环境中实测验证。

## 澄清决策记录

1. **Q1 - 详情页打开方式**：用户选择优先使用 IDE 内置浏览器打开新 Tab；采用 Antigravity 优先 `toggle-aux-pane`（`browserView`），不支持或失败时自动降级标准 `ui/open-link` 外部浏览器的策略。
2. **Q2 - 生效视图范围**：用户希望尽可能覆盖所有视图，至少保证侧边面板；采用全视图统一交互（Antigravity 侧边面板、Antigravity 内联卡片、Codex 线程面板共享同一行点击逻辑，侧边面板优先保证内置浏览器打开，内联卡片与 Codex 按宿主能力自动适配/降级）。

## 验收标准

1. **Antigravity 侧边面板点击活跃 Change / Topic / Spike**：
   - 前置：工作区已绑定、存在活跃 Trail 且仓库 CLI 支持 `share link`。
   - 操作：点击 Trail 行主体区（标题/元信息区）。
   - 预期：调用目标仓库 `cli share link --id <id> --kind <kind> --json` 获取 `webUrl`，优先调用 `com.google.antigravity/toggle-aux-pane`（`tabType: "browserView"`）在新 Tab 打开 OpenFolio 详情页；若宿主返回 `isError` 或不支持，则自动降级调用 `ui/open-link`。
2. **待合入（归档）Change 精确跳转**：
   - 前置：存在 `pending_merge` 状态的归档 Change（目录为 `.spectrail/docs/archive/changes/YYYY-MM-DD-<id>`）。
   - 操作：点击该行主体区。
   - 预期：传入 `YYYY-MM-DD-<id>` 调用 `cli share link`，生成的 `webUrl` 含精确归档 `trail=YYYY-MM-DD-<id>` 并成功触发打开。
3. **Antigravity 内联卡片与 Codex 线程面板（含多项目预览态）**：
   - 前置：在 Antigravity 内联卡片或 Codex 线程面板（单项目及多项目本地快照预览态）展示 Trail 列表。
   - 操作：点击任意 Trail 行主体区。
   - 预期：Antigravity 内联卡片按同样策略优先 `browserView` 并可降级 `ui/open-link`；Codex 按该项所属受信项目（不接受客户端任意路径覆盖）调用对应项目 CLI 生成 `webUrl` 并通过 `ui/open-link` 打开（无 `openLinks` 时在面板展示可复制链接）。
4. **操作隔离与防重入**：
   - 操作：点击右侧 `@ 附加` 或 `确认现状 / 检查合入` 按钮，或在链接解析期间连续双击同一行。
   - 预期：按钮仅执行各自原动作，不误触跳转；解析期间不并发触发多次 CLI 调用。
5. **失败与安全负向约束**：
   - 仓库 CLI 缺失、不支持 `share link`、缺少 `origin` 或 `openfolioUrl` 非法时，顶部内联错误栏给出清晰提示且不影响其他功能。
   - CLI 返回非 `http:`/`https:` 协议（如 `javascript:`、`file://`）时，服务端拒绝透传，客户端不向宿主发送打开请求。
   - 插件 UI 自身不渲染任何 Trail 文档正文，也不通过 `<iframe>` 嵌套 OpenFolio 页面。
