# 验收记录：`workbench-share-and-prototypes`

- **验收结论**：通过（独立白盒审查 `Go` + 独立前端审查 `Go` + 独立黑盒实机验收 `5/5 AC Passed` & 复验 `5/5 Passed`）
- **交互式可视化验收报告**：[acceptance.html](./acceptance.html)（含 13 张 R2 托管实机截图与全流程证据）
- **代码分支与 Draft PR**：`change/workbench-share-and-prototypes`（Commit `54f7b4f`，基于最新 `origin/develop` `6827208`） / [PR #11](https://github.com/iTgo-lyq/open-folio/pull/11)
- **已登记系统原型**：`.spectrail/docs/prototypes.json`（5 组 10 节点，含 34 张 R2 托管 PC/Mobile × Light/Dark 截图 + 1 份全幅 HTML 验收报告样例）

## 自动化验证

- `pnpm typecheck`：全仓 5 包严格类型检查通过
- `pnpm test`：54 / 54 通过（`core` + `cli` + `plugin` 42/42；`@open-folio/web` 12/12，含冷启动 doc-less 快照 failover、匿名 HTML/SVG/XML 沙箱 CSP 与损坏短链 404 回归测试）
- `pnpm --filter @open-folio/web build`：生产构建通过，全部 6 个新路由就绪
- `pnpm build:skill` & `pnpm token-report`：v1.4.0 分发产物同步完成，`skills-src/spec-trail/SKILL.md` `+8` tokens（`2569 -> 2577`）、`SKILL.zh.md` `+9` tokens（`3179 -> 3188`）

## 独立审查与黑盒复验闭环

1. **白盒审查 & 复审（Go）**：
   - 修复匿名 `trail-files` 沙箱隔离（HTML 使用 `sandbox allow-scripts allow-forms allow-popups; frame-ancestors 'self'` + 无凭据 `ACAO: *`，其余非 HTML 文件如 `.svg`/`.xml` 默认严格 `default-src 'none'; ... sandbox`，分享态 `<iframe>` 同步启用 `sandbox`）。
   - 修复冷启动多工作台 doc-less `current.json` 阻塞 failover 与 `POST /api/share-links` 问题。
   - 修复 `cli share link --doc acceptance.html` 对 `agentUrl` 过滤非文本后缀，仅在 `.md`/`.markdown`/`.json` 时附带 `document` 参数。
   - 变基对齐 `origin/develop` 的 `skills/` -> `skills-src/` 目录重命名；映射 `SNAPSHOT_EXPIRED`/`BLOB_MISSING` 到 `409 SHARE_VERSION_CHANGED`；`ShareLinks.read` 捕获损坏 JSON 降级为 `404`。
2. **前端审查 & 复审（Go）**：
   - 修复 `SharedProvider` 初始加载并发锁与首屏重复刷新，按 `reqKey` 统一 `ShareManager` 异步状态，修复短链概览回退（`tdoc=__overview__`）与冗余 `pushState`，修复错误横幅双倍 `--bar-h` 间距、重试按钮 loading 态与桌面弹层 `400px` 宽度约束。
3. **黑盒实机验收 & 定向复验（5/5 PASS）**：
   - 验证 `ShareManager` 弹层、零 Cookie 匿名访问 `/s/<id>` & `/share?...`（含全幅 HTML 沙箱隔离与登录态下 `window.origin === "null"` / `/api/session` 阻断）、`/s/<id>/agent` & `/share/agent?...`、`cli share link` 及创建/状态默认提示、以及工作台「原型」页 4 槽导航与明暗主题自动切换。
