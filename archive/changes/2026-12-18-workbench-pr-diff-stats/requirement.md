# 工作台展示 GitHub PR 代码变更增减行数

## 目标与背景

OpenFolio 工作台（`apps/web`）的数据模型 `PullRequestInfo` 与 Trail 详情页 PR 卡片虽然已预留 `additions`、`deletions`、`changedFiles` 字段与渲染代码，但 GitHub 适配层（`GitHubProvider.resolvePullRequests`）优先调用 REST 列表接口 `GET /repos/{owner}/{repo}/pulls`，而该接口不返回代码增减行数与变更文件数，导致所有近期 PR 在控制台均无法看到代码变更体量；同时 Trails 关联视图列表与 4 阶段看板卡片上的 PR 徽标也未展示增减行数。本需求旨在修复 GitHub PR 统计数据源，并在工作台控制台的列表、看板与详情页统一直观呈现 PR 代码增减行数。

## 范围、行为变化与不做项

### 行为变化

1. **GitHub PR 批量查询补齐增减行数与文件数**：
   - **当前行为**：`GitHubProvider.resolvePullRequests` 先调 REST 列表接口获取最近 100 条 PR（缺少 `additions`、`deletions`、`changed_files`），仅对未命中的旧 PR 逐个调单 PR REST 接口。
   - **目标行为**：`GitHubProvider.resolvePullRequests` 改用 GitHub GraphQL（`POST https://api.github.com/graphql`）按 PR 号分批（每批最多 50 个）一次查询全部登记 PR 的状态与代码变更统计（`number`、`title`、`url`、`state`、`isDraft`、`baseRefName`、`headRefName`、`mergedAt`、`updatedAt`、`additions`、`deletions`、`changedFiles`），消除 N+1 并稳定返回增减行数。
   - **单条缺失与权限失败语义**：批次内单条 PR 不存在时仅该条降级为 `state: "unknown"`，不影响同批其余有效 PR；遇到 `401`（Token 失效）或限流仍按既有逻辑抛出 `TOKEN_INVALID` / `RATE_LIMITED`；遇到权限不足时为受影响 PR 写入明确错误提示而不阻断整个快照刷新。

2. **OpenFolio 工作台控制台统一展示 PR 增减行数**：
   - **关联视图列表、Topic 批次 PR、4 阶段看板卡片与历史归档列表**（`trails-directory.tsx` 的 `PrPill`）：在 PR 状态徽标旁以紧凑等宽语义色展示 `+additions -deletions`（遵循 `DESIGN.md` 的 `text-success` / `text-destructive` 语义色，悬停 `title` 附带变更文件数与增减行数，窄列下自动换行不溢出）。
   - **Trail 详情页**（`trail-detail.tsx`）：`PullRequestCard` 因数据源补齐自动呈现 `{changedFiles} 个文件 +additions -deletions`；历史 PR（`previousPrs`）行同步补充紧凑 `+additions -deletions` 展示。
   - **空值边界**：当 PR 统计字段为 `undefined`（如未知/跨仓库/非 GitHub 或接口失败）时不渲染伪造的 `+0 -0`；当 GitHub 真实返回 `0` 行变更时如实显示 `+0 -0`。

### 明确不做项（Non-Goals）

- 不改动终端 `cli status` 输出（保持 CLI 轻量，不引入代码行数统计）；
- 不自研代码 Diff 内容渲染或按文件明细展开；
- 不保留旧 REST 列表接口双路径回退（已认证 GitHub 连接统一走 GraphQL）；
- 不归属已归档 Topic，作为独立 Change 推进。

## 技术要点与实现思路

- 在 `apps/web/src/server/providers/github.ts` 扩展 `#request` 支持可选 `method: "POST"` 与 `body`，复用同一套 Origin 校验、限流冷却、20s 超时、8MB 响应上限与错误分类逻辑；重构 `resolvePullRequests` 使用分批 GraphQL 查询与 `zod` 严格校验。
- 在 `apps/web/src/components/` 新增轻量共享展示组件 `PrDiffStats` 供 `trails-directory.tsx`（`PrPill`）与 `trail-detail.tsx`（`PullRequestCard` / `previousPrs`）复用，严格使用 `DESIGN.md` 语义色 `text-success` / `text-destructive` 与 `font-mono tabular-nums`，不覆写共享 `Badge` 内部语义。
- 快照层 `store.ts` 快路径的 `prChanged` 已对 `topics` / `changes` 做整包哈希比对，新增 `additions`/`deletions`/`changedFiles` 后首次刷新自动落盘生效，无需改写快照结构。

## 用户澄清结果

- **Q1（展示范围）**：选择 **选项 A（OpenFolio Web 控制台全覆盖）**——补齐 GitHub PR 增减行数数据源，在详情页 PR 卡、关联视图列表行与 4 阶段看板卡片统一展示紧凑 `+X -Y`，终端 `cli status` 不加行数。
- **Q2（推进顺序）**：选择 **选项 A**——先归档 PR #15（`plugin-update-notice-and-skip-flag`），再另开新 Change 独立推进本需求（经查 `openfolio-service` Topic 已归档，按独立 Change 推进）。

## 验收标准

1. **GraphQL 批量取数与字段完整**：`GitHubProvider.resolvePullRequests` 通过 `POST /graphql` 分批查询登记 PR（50 条以内 1 次请求，超 50 条自动分批），正确映射 `OPEN`/`CLOSED`/`MERGED` 与 `isDraft` 到 `open`/`draft`/`closed`/`merged`，并返回精确的 `additions`、`deletions`、`changedFiles`。
2. **部分失败与错误隔离**：同批 PR 中部分编号不存在（`null` + `NOT_FOUND`）时，其余有效 PR 仍完整返回含行数统计；`401` 与限流仍抛出 `TOKEN_INVALID` / `RATE_LIMITED`；权限拒绝/网络异常降级为 `state: "unknown"` 且附可读 `error` 不崩溃。
3. **控制台全视图展示（明暗主题与窄列）**：在 OpenFolio 工作台的关联视图列表、4 阶段看板卡片、历史归档列表、Trail 详情页 PR 卡与历史 PR 列表均正确展示 `+additions -deletions`（绿色 `text-success` / 红色 `text-destructive`）；无统计字段的 PR 不显示占位数字；窄视口与看板列无横向溢出或文字重叠。
4. **快照快路径刷新生效**：既有快照缺少 `additions`/`deletions` 时，在代码与文档提交均未变化的情况下刷新，能检测到 PR 统计变化并自动更新快照。
5. **构建、测试与 Specs 同步**：`pnpm typecheck`、`pnpm test`、`pnpm build:web` 全部通过；同步更新 `docs/project/specs/workbench/trails-tracking/spec.md`。
