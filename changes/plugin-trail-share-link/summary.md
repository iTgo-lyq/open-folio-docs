# 决策摘要：插件点击 Trail 通过 share link 跳转 OpenFolio 详情页

## Core Mechanism

- **按需复用仓库 CLI 生成链接**：点击 Trail 主体按钮（原生 `<button class="row-main">`）时，调用新增 app-only MCP 工具 `resolve_trail_share_link`，执行目标仓库探测到的 `node <cli> share link --id <trailRef> --kind <kind> --json` 离线生成并校验 `http(s)` `webUrl`；同时将 `TrailItem.key` 改为 `${group}:${kind}:${trailRef}` 消除同名多日期归档项冲突，Antigravity 只读解析工作区不覆写会话绑定，Codex 仅按 `key` 核验受信项目范围。
- **内置浏览器新 Tab 优先 + 短超时外部浏览器降级**：在零依赖 `McpAppClient` 中新增 `toggleAuxPane`（Antigravity `browserView`，4 秒短超时防宿主静默丢弃卡死）与标准 `openLink`（`ui/open-link`）；Antigravity 侧边面板与内联卡片优先在内置浏览器新 Tab 打开，返回 `isError`/超时/抛错时自动降级 `ui/open-link`，Codex 直接走 `ui/open-link`。
- **全视图统一交互与兜底**：Antigravity 侧边面板、内联卡片与 Codex 线程面板共用同一行交互，右侧 `@ 附加` 与 `确认现状 / 检查合入` 按钮结构隔离；若宿主不支持自动打开，在顶部统一错误栏以纯文本 `<code>` 展示 `webUrl` 供手动复制。

## Key Trade-offs & Non-Goals

- **不在插件内渲染或 `<iframe>` 嵌套详情页**：完全复用 OpenFolio 后台 `/share` 页面，不弱化 `/share` 的 `X-Frame-Options: DENY` 安全头。
- **点击时按需调用仓库 CLI，仅返回 `webUrl`**：零首帧/刷新额外子进程开销，完整兼容下游 fork `cliPriority` 与自定义 share 规则，不透传未使用的 `agentUrl`。
- **直接点击 Trail 主体区跳转，不额外堆砌行内按钮**：保持窄侧栏简洁；不改动 OpenFolio Web 服务路由或配置项。

## Risks, Irreversible Impact & Recovery

- **Antigravity `browserView` 运行期表现待真机确认**：若 `browserView` 为原生/webview 标签则正常加载；若宿主不支持或超时则在 4 秒内自动降级外部浏览器；若 `browserView` 为受限 iframe 且被 `X-Frame-Options: DENY` 静默拦截，需在用户真机验收时确认后再决定是否调整。无持久化数据变更，撤销插件改动并重装即可回滚。

## Decisions Needed / Key Assumptions

- 独立设计评审已通过（无需阻塞人工审批），即将切换独立 worktree 开始实施与自动化验证；最终宿主真机验收交由用户在 Antigravity 中实测。
- 关联文档：[`requirement.md`](http://127.0.0.1:11117/share?repository=https%3A%2F%2Fgithub.com%2FiTgo-lyq%2Fopen-folio&kind=change&trail=plugin-trail-share-link&integrationBranch=develop&tdoc=requirement.md) · [`technical.md`](http://127.0.0.1:11117/share?repository=https%3A%2F%2Fgithub.com%2FiTgo-lyq%2Fopen-folio&kind=change&trail=plugin-trail-share-link&integrationBranch=develop&tdoc=technical.md) · [`plan.md`](http://127.0.0.1:11117/share?repository=https%3A%2F%2Fgithub.com%2FiTgo-lyq%2Fopen-folio&kind=change&trail=plugin-trail-share-link&integrationBranch=develop&tdoc=plan.md)
