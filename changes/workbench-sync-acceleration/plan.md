# 实施计划：工作台同步全链路提速与 CLI 推送主动刷新

> 对应需求：[requirement.md](./requirement.md) · 技术设计：[technical.md](./technical.md)

## 交付目标

1. 补齐 OpenFolio 同步全链路结构化耗时与脱敏错误日志；
2. 落地本地 O(变更文件) 增量索引、单遍 `fastInspectMarkdown`、GitHub Keep-Alive 1-RTT 并发 Compare（含 `If-None-Match 304` 零配额、SHA-1 守卫与受管合并后台 `docs.git` 补齐）、安全权限融合与无状态 Delta 增量协议；
3. 落地免鉴权 `POST /api/sync/notify`（1 QPS 静默限流）与 SpecTrail CLI 文档仓推送后自动唤醒联动。

---

## 垂直切片任务

### T1：结构化同步日志、单遍轻量 Markdown 解析与本地 `git diff-tree` 增量索引
- **范围与产出**：
  - 新增 `apps/web/src/server/sync-log.ts`（单行结构化耗时/错误日志与凭据脱敏）并在 `GitReader` 捕获脱敏 `stderr` 摘要；
  - 在 `apps/web/src/lib/markdown.ts` 实现 `fastInspectMarkdown`（含标题内行内 Markdown 语法剥离与大小写不敏感引用链接解析），改造 `git.ts` / `trails.ts` 消除二次 AST 解析；
  - 新增 `apps/web/src/server/incremental.ts` 的本地增量文档/Trail/Prototype 索引（含存活文档 `commit` 对齐、`specs` 变更时全量重算 `specRefs`、资源限额校验）与 `SnapshotStore`（`storeGlobals` 托管 `docsGitLock` / `lastGcAt`）的 `git diff-tree` 增量扫描、仅写新增 blob、异步 `pruneSnapshots` 及低频 `docs.git` `git gc --auto`。
- **独立验证**：
  - 验证 `fastInspectMarkdown` 在真实语料上与 `inspectMarkdown` 的 `title` / `heading.id` / `links` 一致性，验证增量索引与全量扫描快照等价性及日志脱敏；`pnpm --filter @open-folio/web test` 通过。

### T2：GitHub 1-RTT Compare + `304` 零配额同步、权限融合与受管后台 `docs.git` 补齐
- **范围与产出**：
  - 扩展 `RepositoryProvider` 可选方法 `checkBranchHead?` / `compareBranch?`（支持 `ifNoneMatch` 与仅 `identical` 缓存 `etag`）；
  - 在 `apps/web/src/server/providers/github.ts` 复用 `this.#fetch` 实现 `checkBranchHead`（`text/plain` + `304`）与 `compareBranch`（`304` + `isMerge` + `total_commits`/`250` 截断检测 + `404` 交由回退区分失权与缺失 commit）；
  - 在 `apps/web/src/server/incremental.ts` 补全 `applyUnifiedPatch` + Git blob SHA-1 密码学校验、严格单非 merge 提交 `trailHistory` 守卫与 `allDocBlobPaths` 懒加载；
  - 在 `RepositoryPermissions` / `Repositories` / `SnapshotStore`（全部运行态放 `storeGlobals`）落地：1-RTT 并发拉取（code 304 + docs compare + 并行已知 PR 且重抛 `TOKEN_INVALID`/`OPERATION_CANCELLED`）、30 分钟 `identityCheckedAt` + 仅对实际发请求工作台 `markReadVerified` + 合并等待方回补校验与 `preserved-denied` 隔离、独立 `credentialLease` + 合并型后台 `docs.git` 补齐（1 运行 + 1 待办）与 `readTrailFile` 基于 `docsGitSyncedCommit` 的按需等待/补齐守卫。
- **独立验证**：
  - 核心跨模块测试覆盖：1-RTT Compare + SHA-1 校验、`304` 零配额与 ETag 防陈旧、二进制/SHA 失配/多提交/merge/force-push/404 失权回退、多用户并发合并权限隔离与 `preserved-denied`、`readTrailFile` 竞态补齐；`pnpm --filter @open-folio/web test` 通过。

### T3：无状态 Delta 增量协议与前端合并（含活跃文档正文内联）
- **范围与产出**：
  - 在 `apps/web/src/server/incremental.ts` 实现纯函数 `diffSnapshots(base, next, activeDocIds)`（忽略仅 `commit` 推进的文档差异、支持多跳 `S0->S2`、workflow/code 变化与失权强制 `full`、限制 `activeDocIds` 最多 16 个且内联正文 ≤ 512 KiB）；将 `SnapshotStore` 内存快照 LRU 上限提升至 8；
  - 扩展 `POST /api/repositories/[key]/refresh` 支持 `sinceSnapshot`（捕获 `SNAPSHOT_EXPIRED` / 非法 UUID 降级 `full`）与 `activeDocIds`，向后兼容无参调用；
  - 在 `apps/web/src/lib/` 共享 `applySnapshotDelta`（统一将 `delta.docCommit` 盖章至存活 `documents`），更新 `ReadingCache`（`watchedIds` / `seedDocument`）与 `WorkspaceProvider`（维护 `dataRef`、降级态不传 `sinceSnapshot`、正常态增量合并并清空 `error`/`errorCode`）。
- **独立验证**：
  - 跨模块测试覆盖：`unchanged`、`delta`（含跨多跳、`DocumentRef.commit` 对齐、活跃正文内联）、`SNAPSHOT_EXPIRED` 降级 `full` 及失权/复权切换；`pnpm --filter @open-folio/web test` 与 `pnpm build:web` 通过。

### T4：免鉴权唤醒接口（`POST /api/sync/notify`）与 1 QPS 静默限流
- **范围与产出**：
  - 在 `RepositoryRefresher` 抽离共享 `refreshTarget` 并新增 `triggerNow(repoKey, branch, preloadedCandidates?)`（复用 `pendingMap` 去重、`preferredWorkspace` 故障切换与 `.catch` 兜底）；
  - 新增 `apps/web/src/server/sync-notify.ts`（复用 `readPersonalBody(request, 4096)` 强制 JSON 防跨站表单、规范化仓库 URL、单次遍历匹配已追踪仓库与候选列表、单目标 1 QPS + 匹配后全局 10 QPS + 1024 有界 Map、可注入 trigger）与路由 `apps/web/src/app/api/sync/notify/route.ts`（命中限流与未追踪均静默 `202`）。
- **独立验证**：
  - 核心跨模块测试覆盖：1 QPS 静默 `202` 且仅触发 1 次刷新、全局上限、未追踪静默 `202` 零远端请求、省略分支多分支触发、非 JSON `Content-Type` / 非法入参拦截。

### T5：SpecTrail CLI 文档仓推送自动唤醒联动与产物重编
- **范围与产出**：
  - 新增 `packages/core/src/notify.ts`（`notifyOpenfolioSync`，复用 `resolveEffectiveOpenfolioUrl` 与 `normalizeCodeRepoWebUrl`，跳过示例域名与本地 remote，1.5s 短超时全错误静默）；
  - 在 `packages/core/src/publish.ts`（`withDocLock` 释放之后触发）与 `packages/cli` 文档仓推送入口（`doc publish`、`change stage/update/archive/rename/cancel`、`spike start`）接入显式 `notifyContext`；`cli status` 在自动合入循环结束后统一通知 1 次；
  - 运行 `pnpm build:skill` 重编 `.agents/skills/spec-trail/cli.mjs` 并同步 CLI 帮助/文档。
- **独立验证**：
  - 本地 stub HTTP server 集成测试覆盖 `cli doc publish`、`cli change stage` 与 `cli status` 自动合入推送后触发 `POST /api/sync/notify`，以及超时/500/本地 remote 静默容错；全仓 `pnpm typecheck && pnpm test` 通过。

### T6：Specs 同步、真实环境压测对比与黑盒验收
- **范围与产出**：
  - 同步更新 `docs/project/specs/workbench/spec.md` 与 `docs/project/specs/spec-trail/spec.md`；
  - 运行全仓 `pnpm typecheck && pnpm test && pnpm build:web`；
  - 独立 Code Review、实测真实 GitHub 同步耗时前后对比与 `service.log` 脱敏日志核查、CLI 推送唤醒端到端闭环验收。

---

## 执行顺序

默认按 `T1 -> T2 -> T3 -> T4 -> T5 -> T6` 顺序执行，每个切片完成后均保证全仓可编译、测试通过并提交独立 runnable commit。
