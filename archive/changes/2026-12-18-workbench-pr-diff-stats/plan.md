# 实施计划：工作台展示 GitHub PR 代码变更增减行数

交付目标：将 `GitHubProvider.resolvePullRequests` 升级为 GraphQL 分批查询以稳定获取 PR 代码增减行数与变更文件数，并在 OpenFolio 工作台的关联视图、4 阶段看板、历史归档与 Trail 详情页统一展示。

## 任务列表

### T1：GitHubProvider GraphQL 批量 PR 统计取数与服务端测试

- 修改 `apps/web/src/server/providers/github-cooldown.ts` 与 `apps/web/src/server/providers/github.ts`：抽出 `GitHubCooldown.recordLimit` 统一处理 REST 与 GraphQL 限流冷却；扩展 `#request` 支持可选 `POST` + JSON body；将 `resolvePullRequests` 切换为按 50 条/批的 GraphQL `repository.pullRequest` 别名查询，完整映射 `state`/`isDraft`/`additions`/`deletions`/`changedFiles`，正确隔离单条缺失、权限不足、畸形响应、取消、401 与限流错误；移除废弃 REST PR 列表解析死代码。
- 更新 `apps/web/test/sessions-provider.test.ts`：覆盖 GraphQL 正常取数、四态映射、>50 条分批、单条 `NOT_FOUND` 不影响同批其他 PR、以及权限/限流错误处理。
- 在 `apps/web/test/shared-store-perf.test.ts` 验证既有快照快路径在补齐 PR 行数后能检测到 `prChanged` 并更新快照。
- 验证：`pnpm typecheck` 与 `pnpm --filter @open-folio/web test` 全量通过。

### T2：工作台控制台 PR 增减行数 UI 展示、构建与 Specs 同步

- 新增 `apps/web/src/components/pr-diff-stats.tsx`：实现业务层共享组件 `PrDiffStats`（严格复用 `DESIGN.md` 的 `text-success` / `text-destructive` 语义色与 `font-mono tabular-nums`，缺字段时不渲染占位，附带含文件数的 `title` 与 `aria-label`）。
- 修改 `apps/web/src/components/trails-directory.tsx`：在 `PrPill` 徽标旁组合 `<PrDiffStats pr={pr} />`（覆盖关联视图、Topic 批次 PR、4 阶段看板卡片与历史归档），并同步放开看板底栏及两处归档列表右侧容器的 `max-w-full flex-wrap` 防止窄视口溢出。
- 修改 `apps/web/src/components/trail-detail.tsx`：`PullRequestCard` 与 `previousPrs` 列表统一复用 `PrDiffStats`。
- 同步更新 `docs/project/specs/workbench/trails-tracking/spec.md` 中关于 GitHub PR 批量查询与控制台增减行数展示的契约描述。
- 验证：`pnpm typecheck`、`pnpm test`、`pnpm build:web` 全量通过。
