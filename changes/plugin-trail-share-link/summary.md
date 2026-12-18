# 决策摘要：插件点击 Trail 通过 share link 跳转 OpenFolio 详情页

## Core Mechanism

- **按需复用仓库 CLI 生成链接**：点击 Trail 行主信息区时，通过新增的 app-only MCP 工具调用目标仓库探测到的 `node <cli> share link --id <trailRef> --kind <kind> --json` 离线生成 `webUrl`（活跃项传 `<id>`，待合入归档项传 `YYYY-MM-DD-<id>`），严格校验为 `http(s)` URL 后返回前端。
- **内置浏览器新 Tab 优先 + 外部浏览器降级**：在零依赖 `McpAppClient` 中新增 `toggleAuxPane`（Antigravity `com.google.antigravity/toggle-aux-pane`，`tabType: "browserView"`）与标准 `openLink`（`ui/open-link`）；Antigravity 侧边面板与内联卡片优先在内置浏览器新 Tab 打开，失败或不支持时自动降级到 `ui/open-link`，Codex 直接走 `ui/open-link`。
- **全视图统一交互与安全边界**：Antigravity 侧边面板、内联卡片与 Codex 线程面板共用同一行点击交互（避开右侧 `@ 附加` / `确认现状` 按钮）；Codex 端服务端严格按当前工作区或受信项目清单反查项目，不接受客户端覆盖路径。

## Key Trade-offs & Non-Goals

- **不在插件内渲染或 `<iframe>` 嵌套详情页**：OpenFolio `/share` 强制 `X-Frame-Options: DENY` 且插件不做重复渲染，全部交由宿主打开 OpenFolio 后台页面。
- **点击时按需调用 CLI，而非列表加载时批量预生成**：避免面板首帧与刷新时拉起多个子进程拖慢展示，同时完整兼容下游 fork 自定义的 `cliPriority` 与 share 规则。
- **直接点击 Trail 主体区跳转，不额外堆砌行内按钮**：保持窄侧栏简洁；不改动 OpenFolio Web 服务任何路由或安全响应头。

## Risks, Irreversible Impact & Recovery

- **Antigravity `browserView` 对本地/受限 URL 的兼容风险**：尚未在当前 Antigravity 运行时实测 `browserView` 打开本地 `http://127.0.0.1` 或带 `X-Frame-Options: DENY` 页面的表现；已设计 `isError`/异常自动降级到外部浏览器 `ui/open-link`，并在验收阶段实测确认；无数据模型变更，回滚仅需撤销插件改动并重装插件。
- **老版本仓库 CLI 或宿主不支持 `openLinks`**：在面板顶部内联展示明确报错，若链接已生成但宿主无法自动打开则一并展示 `webUrl` 供手动打开，不影响原有按钮能力。

## Decisions Needed / Key Assumptions

- 请确认以上需求理解与边界是否一致；确认后我将进入技术设计（`technical.md` / `plan.md`）并切换到独立 worktree 实现与验证。
- 关联文档：[`requirement.md`](http://127.0.0.1:11117/share?repository=https%3A%2F%2Fgithub.com%2FiTgo-lyq%2Fopen-folio&kind=change&trail=plugin-trail-share-link&integrationBranch=develop&tdoc=requirement.md)
