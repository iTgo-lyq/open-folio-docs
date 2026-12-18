# 验收结论：工作台展示 GitHub PR 代码变更增减行数

- **总体结论**：**通过（有条件通过 / Go）** — 0 失败项，AC-3/4/5 全部实测通过，AC-1/2 在 HTTP 传输边界桩下 9/9 用例全过（因沙箱隔离未直连真实公网 GitHub GraphQL，合入并重启常驻服务后点击工作台刷新即可复核真实 GitHub 数据）；独立通用白盒与独立前端 Code Review 均为 `Go`（全部 P2 建议已吸收并复验）。
- **详细黑盒验收报告**：[acceptance.html](./acceptance.html)
- **PR**：[#17](https://github.com/iTgo-lyq/open-folio/pull/17)（`change/workbench-pr-diff-stats` → `develop`，提交 `988f7d7`、`5d3c109`、`55e2aeb`）

## 实际改动范围

- **GitHub GraphQL 批量取数与统一冷却（`apps/web/src/server/providers/github.ts`、`github-cooldown.ts`）**：
  - 抽出 `GitHubCooldown.recordLimit` 统一处理 REST 403/429 与 GraphQL HTTP-200 `RATE_LIMITED` 冷却和 `retryAfter`。
  - `#request` 支持可选 `POST` + JSON body；`resolvePullRequests` 改用按 50 条/批的 GraphQL `repository.pullRequest` 别名查询，拉齐 `state`/`isDraft`/`additions`/`deletions`/`changedFiles`，隔离单条 `NOT_FOUND`/权限拒绝，限制 PR 编号在 32 位有符号整数范围内防脏 URL 拖垮整批，并清理原 REST 列表解析死代码。
- **控制台全视图 PR 增减行数 UI（`apps/web/src/components/pr-diff-stats.tsx`、`trails-directory.tsx`、`trail-detail.tsx`）**：
  - 新增业务层共享组件 `PrDiffStats`（严格复用 `DESIGN.md` 的 `text-success` / `text-destructive` 语义色与 `font-mono tabular-nums`，从 `@open-folio/ui/lib/utils` 子路径导入 `cn`，缺字段不渲染占位，悬停提示含变更文件数）。
  - 在 `PrPill`（覆盖关联视图行、Topic 批次 PR、Topic 展开已结束 Change、4 阶段看板卡片底栏、历史归档列表）以及 Trail 详情页 `PullRequestCard` 与 `previousPrs` 行统一展示 `+X -Y`，并对列表左栏设置 `min-w-[min(100%,15rem)]`、看板无 PR 卡片 ID 设置 `min-w-0 flex-1 truncate` 保证窄视口不挤压、不重叠、不溢出。
- **测试与 Specs**：更新 `sessions-provider.test.ts`、`shared-store-perf.test.ts` 与 `docs/project/specs/workbench/trails-tracking/spec.md`。

## 独立自检汇总

### 1. 独立黑盒验收（首轮 `5d3c109` 拦截 1 项窄视口挤压缺陷 → 修复后 `55e2aeb` 复验通过）

- 完整实测记录与 13 张明暗/窄屏/看板截图见 [acceptance.html](./acceptance.html)（所有图片已上传对象存储，文档仓零二进制图片）。
- **窄视口与全视图复验（AC-3 通过）**：在临时生产 Next.js 实例（端口 `18118`，未碰 `11117`）下使用真实 Playwright Chromium 验证 `375px`、`520px`、`1024px` 看板与 `1440px` 亮/暗主题，全部列表行完整换行（`overlapArea=0`、`rowOverflow=0`、`docOverflow=0`），语义色与 `DESIGN.md` 完全一致，0 控制台/页面错误。
- **GraphQL 批量与隔离（AC-1 / AC-2 降级通过，9/9 用例）**：覆盖 ≤50 单请求、103 条分批 `[50,50,3]`、`0/0/0` 真实零变更、单条 `NOT_FOUND` 与超 32 位编号隔离、HTTP 401/429/403 与 GraphQL `RATE_LIMITED`/`FORBIDDEN` 处理。
- **快照快路径与门禁（AC-4 / AC-5 通过）**：真实双裸仓 `SnapshotStore` 快路径检测到新增行数并落盘；`pnpm typecheck`、`pnpm test`（63/63）与 `pnpm build:web` 全量通过，`cli status` 保持未改动。

### 2. 独立白盒 Code Review + 独立前端 Code Review（均 `Go`，0 P0/P1）

- **通用白盒评审**：`Go`；提出的 2 项 P2（`CR-001` 32 位 PR 编号上限保护 + 复用 `PR_READ_DENIED_MESSAGE`、`CR-002` 补齐 `OPEN`/401/`repository: null + FORBIDDEN` 断言）均已在 `55e2aeb` 收口。
- **独立前端评审**：`Go`；提出的 P2（`FCR-001` 将 `cn` 改为从 `@open-folio/ui/lib/utils` 子路径导入避免拉取 barrel）及无 PR 看板底栏截断优化均已在 `55e2aeb` 收口。

## 遗留项与提示

- **合入后运维**：本 Change 涉及 `apps/web`，合入 `develop` 并快进主工作区后须按 `AGENTS.md` 执行 `pnpm service:restart` 重启本机常驻 OpenFolio 服务，届时在控制台点击刷新即可直接验证真实 GitHub GraphQL 数据。
- **无阻断项**：可进入人工验收与归档。
