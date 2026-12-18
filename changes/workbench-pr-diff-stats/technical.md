# 技术方案：工作台展示 GitHub PR 代码变更增减行数

## 1. 端到端数据流

```text
SnapshotStore.refresh() (全量路径 & 无提交快路径)
  └─ GitHubProvider.resolvePullRequests(ctx, repo, prUrls)
       ├─ 按 repo.fullName 过滤同仓 PR，去重 number（跨仓/非法 URL 保持 state: "unknown"）
       ├─ 按 50 条/批发送 POST https://api.github.com/graphql
       │    variables: { owner, name }
       │    query: repository(owner: $owner, name: $name) { p0: pullRequest(number: N) { ... } }
       ├─ 逐别名 zod 校验 -> PullRequestInfo（含 additions / deletions / changedFiles）
       └─ SnapshotStore.prChanged 哈希比对自动落盘新 Snapshot
            ├─ TrailsDirectory -> PrPill -> Badge + PrDiffStats（关联视图 / Topic / 4 阶段看板 / 历史归档）
            └─ TrailDetail -> PullRequestCard & previousPrs -> PrDiffStats
```

## 2. 精确接口契约与模块设计

### 2.1 `apps/web/src/server/providers/github.ts`

1. **复用 `#request` 支持 GraphQL POST 与统一限流冷却**：
   - 为 `#request` 增加可选参数 `options?: { method?: "GET" | "POST"; body?: string }`：
     - 当 `options?.method === "POST"` 时传递 `method: "POST"`、`body: options.body`，并在 headers 中附加 `"Content-Type": "application/json"`。
     - 继续统一复用 `new URL(path, api)` 同源校验（`path = "/graphql"` -> `https://api.github.com/graphql`）、`#cooldown.check/reject`、20s `AbortSignal` 超时、8MB 响应流上限与 401/403/404 错误语义。
   - 在 `apps/web/src/server/providers/github-cooldown.ts` 抽出 `recordLimit(headers: Headers, identity?: ProviderIdentity): never` 供 `reject()` 与 GraphQL HTTP-200 `RATE_LIMITED` 共用，统一写入每身份冷却截止时间与 `ProviderError.retryAfter`。
2. **GraphQL Schema 与状态映射**：
   ```ts
   const graphqlPullSchema = z.object({
     number: z.number().int().positive().safe(),
     title: z.string().max(1000),
     url: z.string(),
     state: z.enum(["OPEN", "CLOSED", "MERGED"]),
     isDraft: z.boolean().optional(),
     baseRefName: z.string().min(1).max(255),
     headRefName: z.string().min(1).max(255),
     mergedAt: z.string().nullable().optional(),
     updatedAt: z.string().optional(),
     additions: z.number().int().nonnegative(),
     deletions: z.number().int().nonnegative(),
     changedFiles: z.number().int().nonnegative(),
   });

   const graphqlErrorSchema = z.object({
     type: z.string().optional(),
     message: z.string(),
     path: z.array(z.union([z.string(), z.number()])).optional(),
   });

   const graphqlResponseSchema = z.object({
     data: z
       .object({
         repository: z.record(z.string(), z.unknown()).nullable().optional(),
       })
       .nullable()
       .optional(),
     errors: z.array(graphqlErrorSchema).optional(),
   });
   ```
   - `toGraphqlPullRequestInfo(raw, originalUrl)`:
     - `state`: `raw.state === "MERGED" || Boolean(raw.mergedAt)` -> `"merged"`；`raw.state === "CLOSED"` -> `"closed"`；`raw.isDraft` -> `"draft"`；其余 -> `"open"`。
     - `url`: `raw.url || originalUrl`；`diffUrl`: `${url.replace(/\/+$/, "")}/files`；不返回 `embedUrl`（GitHub 禁 iframe）。
     - 完整映射 `number`、`title`、`baseBranch: raw.baseRefName`、`headBranch: raw.headRefName`、`mergedAt: raw.mergedAt ?? undefined`、`updatedAt: raw.updatedAt`、`additions`、`deletions`、`changedFiles`。
3. **分批查询与部分错误处理（`GRAPHQL_PR_BATCH_SIZE = 50`）**：
   - 将 `repo.fullName` 拆分为 `[owner, name]`（由前置 `fullName` 校验保证仅含单 `/`），对同仓 PR 按 `number` 去重后按 50 条分批查询（保留 `number -> { url, canonicalUrl }[]` 映射，避免不同 URL 写法指向同一 PR 时漏回填，同时所有降级 `diffUrl` 统一由 `canonicalUrl + "/files"` 构造，杜绝 `.../files/files`）。
   - 别名固定为 `p0..p{k-1}`（无外部输入拼接；`number` 已校验为正安全整数）。
   - 在批次 `try/catch` 内执行 `parsed(graphqlResponseSchema, value)` 严格校验响应结构；GraphQL 顶层 `errors` 处理：
     - 若任一 error `type === "RATE_LIMITED"`：调用 `this.#cooldown.recordLimit(headers, ctx.identity)`（统一写入冷却与 `retryAfter` 并抛出 `RATE_LIMITED`）。
     - 辅助判断 `isPermissionError(e)`：`e.type === "FORBIDDEN" || e.type === "INSUFFICIENT_SCOPES"`。
     - 若 `data?.repository` 为空且存在 `errors`：存在权限错误时标记本批 PR `state: "unknown"` + `error: "PR 信息不可读，请检查 Pull requests: read 权限。"`；否则标记 `error: "PR 状态暂时无法获取"`。
     - 若 `data?.repository` 存在：逐别名检查：
       - 命中有效对象且 `graphqlPullSchema.safeParse` 成功 → 写入 `toGraphqlPullRequestInfo`。
       - 若为 `null` 或校验失败 → 匹配 `path?.[0] === "repository" && path?.[1] === alias`（或无 `path` 的顶层权限错误）且命中 `isPermissionError` 时附权限提示；其余（如 `NOT_FOUND`）标记 `state: "unknown"`，**不影响同批其他有效 PR**。
   - 若 `#request("/graphql", ...)` 抛出 `ProviderError`：
     - `["TOKEN_INVALID", "RATE_LIMITED", "OPERATION_CANCELLED"]` 立即向上抛出（取消时中止后续批次）；
     - 其余错误降级为该批所有 PR `state: "unknown"` + `error: message`（与现有容错边界一致）。
   - 删除不再使用的 REST `pullSchema` 与 `toPullRequestInfo`，消除死代码。

### 2.2 前端共享展示组件：`apps/web/src/components/pr-diff-stats.tsx`

- 新增业务层共享组件 `PrDiffStats({ pr, showFiles, className })`（位于 `apps/web/src/components/`，不侵入 `packages/ui` 通用原语）：
  - **渲染条件**：分别计算 `hasFiles = Boolean(showFiles && pr.changedFiles !== undefined)`、`hasAdditions = pr.additions !== undefined`、`hasDeletions = pr.deletions !== undefined`；仅当三者全为 `false` 时返回 `null`，各段独立条件渲染，绝不输出 `+undefined` 或伪造 `+0 -0`。
  - **视觉语义**：
    - 容器：`inline-flex shrink-0 items-center gap-1 whitespace-nowrap`（默认 `text-[11px]`，详情卡可通过 `className` 适配 `gap-2.5 text-xs`）。
    - 可选 `showFiles`（用于详情页 PR 卡片）：保持正文无衬线字体 `<span className="tabular-nums">{pr.changedFiles} 个文件</span>`；
    - 新增行：`<span className="font-mono tabular-nums text-success">+{pr.additions}</span>`；
    - 删除行：`<span className="font-mono tabular-nums text-destructive">-{pr.deletions}</span>`；
    - 无障碍与悬浮提示：按实际存在字段构造 `title`（如 `变更 5 个文件，+120 / -35 行`）与 `aria-label`。

### 2.3 视图集成

1. **`apps/web/src/components/trails-directory.tsx` (`PrPill`)**：
   - 将原单一 `<Badge>` 改为外层轻量组合容器：
     ```tsx
     <span className="inline-flex max-w-full flex-wrap items-center gap-1.5">
       <Badge variant={variant} className="font-mono" render={...}>...</Badge>
       <PrDiffStats pr={pr} />
     </span>
     ```
   - 一次改动自然覆盖 5 处控制台位置：关联视图 `ChangeRow`、Topic 头部批次 PR、Topic 展开的已结束 Change、4 阶段看板卡片底栏、历史归档 Tab 列表行。
   - **全视图窄列换行保护**：除看板卡片底栏（`L1096` 改为 `flex flex-wrap items-center justify-between gap-1.5`）外，同步将 `TopicGroup` 展开已结束 Change 右侧区（`L517`）与历史归档 Tab 右侧区（`L1259`）统一改为 `flex max-w-full shrink-0 flex-wrap items-center gap-x-3 gap-y-1.5`（与 `ChangeRow` `L304` 对齐），确保窄视口下不横向溢出。
   - **对比度保证**：`+X -Y` 位于 `<Badge>` 外侧的干净卡片/列表表面上，彻底避免绿/红字叠在彩色 Badge 背景上造成低对比度或色彩冲突。
2. **`apps/web/src/components/trail-detail.tsx`**：
   - `PullRequestCard`（`L172-180`）复用 `<PrDiffStats pr={pr} showFiles className="gap-2.5 text-xs" />`，统一语义与悬浮提示。
   - `change.previousPrs` 列表行（`L1184-1201`）在状态 `<Badge>` 左侧新增 `<PrDiffStats pr={pr} />`（外层右侧区 `inline-flex shrink-0 items-center gap-2`）。

## 3. 风险与边界

- **GraphQL 权限差异**：GitHub Fine-grained PAT 需已开启 `Pull requests: Read`（OpenFolio 的 `describeConnection().tokenUrl` 已默认勾选 `pull_requests=read`）；若旧 Token 缺该权限，GraphQL 返回 `FORBIDDEN`，错误提示与原 REST 保持一致。
- **匿名分享页**：`/share` 投影直接透传 `ChangeRecord.pr` / `previousPrs` / `TopicRecord.prs` 与 `TrailDetail` 组件，自动获得增减行数展示且不暴露任何 Token 或敏感字段。
- **常驻服务重启**：合入 `develop` 后按 `AGENTS.md` 要求在主工作区执行 `pnpm service:restart` 使线上开发机工作台生效（当前 Change 阶段先在独立 worktree 验证）。

## 4. 验证策略

- **单元测试（`apps/web/test/sessions-provider.test.ts`）**：更新并扩展 `GitHubProvider v2` 测试，覆盖 GraphQL 正常批量取数（含 `OPEN`/`DRAFT`/`MERGED`/`CLOSED` + `additions`/`deletions`/`changedFiles`）、超过 50 条分批、单条 `NOT_FOUND` 部分失败隔离、401/限流抛错及 `FORBIDDEN` 降级提示。
- **快照测试（`apps/web/test/shared-store-perf.test.ts` 或 `trails-index.test.ts`）**：验证无提交快路径在 PR 增减行数补齐后触发 `prChanged` 更新快照。
- **编译与全量测试**：`pnpm typecheck`、`pnpm --filter @open-folio/web test`、`pnpm build:web`。
- **独立双评审 + 真实浏览器黑盒验收**：派发通用白盒 Code Review + `frontend-development` 独立前端 Code Review + 独立黑盒验收 subagent（使用真实浏览器检查关联视图、4 阶段看板、历史归档、Trail 详情页在亮/暗主题与窄视口下的视觉与交互表现并截图沉淀至 `acceptance.html`）。
