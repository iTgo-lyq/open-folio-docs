# 验收总结：workbench-sync-acceleration

- **Change**: `workbench-sync-acceleration`（工作台同步全链路提速与 CLI 推送主动刷新）
- **分支 / PR**: `change/workbench-sync-acceleration` -> `develop`（Draft PR [#51](https://github.com/iTgo-lyq/open-folio/pull/51)）
- **最新验收提交**: `0f1e0b7`
- **关联探索**: `workbench-sync-speed-limit`
- **交互式黑盒验收报告**: [acceptance.html](./acceptance.html)

---

## 1. 交付范围（与实际改动对齐）

1. **同步可观测性与脱敏日志 (`apps/web/src/server/sync-log.ts`, `errors.ts`, `git.ts`, `store.ts`)**
   - 统一输出单行结构化 `[openfolio-sync]` 日志，涵盖 `trigger`（`manual` / `auto` / `background` / `notify` / `share`）、`mode`（`compare-fast` / `git-incremental` / `git-full` / `unchanged` / `failed`）、`docStatus`、`totalMs`、各阶段耗时与 `changedFiles`。
   - 严格脱敏凭据、URL userinfo、`Authorization` 头及受限代理信息，仅将内部 `causeDetail` 输出至服务端日志，不暴露给客户端。
2. **本地与协议层全链路提速 (`apps/web/src/lib/markdown.ts`, `apps/web/src/server/{git,trails,incremental,store,store-refresh,repositories,repository-permissions}.ts`, `providers/github.ts`)**
   - `fastInspectMarkdown` 单遍扫描替代双次 `unified/remark` AST 解析（实测真实语料 170/170 标题与 heading id 零漂移）。
   - 1-RTT GitHub Compare 快速路径 + `If-None-Match` 304 零配额检查 + Git blob SHA-1 校验 + 安全回退（`git-incremental` `diff-tree` / `git-full`）。
   - 权限检查融合（30 分钟身份窗 + 严格多工作区隔离 + 并发 waiter `executedByWorkspaceId` 校验 + 404 回退强制复验私有文档仓权限）。
   - 后台 `docs.git` 合并追平、`readTrailFile` 竞态兜底（等待后台同步/按需 fetch + 历史快照防降级）与无凭据 `runBareAutoGc`。
3. **无状态紧凑 Delta 刷新协议 (`apps/web/src/lib/snapshot-delta.ts`, `apps/web/src/server/repository-api.ts`, `apps/web/src/lib/reading-cache.ts`, `apps/web/src/components/context.tsx`)**
   - `POST /api/repositories/[key]/refresh?sinceSnapshot=...&activeDocIds=...` 返回 `unchanged` / `delta`（含活跃文档正文内联水合）/ `full`，前端原地合并并保持 `DocumentRef.commit` 一致性。
4. **无鉴权主动刷新入口与 CLI 推送钩子 (`apps/web/src/server/{sync-notify,background-refresh}.ts`, `apps/web/src/app/api/sync/notify/route.ts`, `packages/core/src/{notify,publish}.ts`, `packages/cli/src/commands/*`)**
   - 新增 `POST /api/sync/notify`，严格校验 `Content-Type` / body 体积 / 合法 HTTPS URL，仅匹配已追踪仓库，单目标 1 QPS（+ 全局上限）静默限流，命中限流或未追踪仓库一律静默返回 `202 {"ok":true}`。
   - SpecTrail CLI 在所有文档仓推送路径成功后读取 `openfolioUrl` / `OPENFOLIO_URL` 静默发送 1.5s fail-open 通知，并同步重建 `.agents/skills/spec-trail/cli.mjs` 与对应 Specs。

---

## 2. 自动化门禁结果（Commit `0f1e0b7`）

| 检查项 | 命令 | 结果 |
| --- | --- | --- |
| 全仓类型检查 | `pnpm typecheck` | 通过（0 errors） |
| Skill 与 CLI 构建 | `pnpm build:skill` | 通过（`cli.mjs` 579.1 KB，工作树无漂移） |
| 核心 / CLI / 插件 / Web 测试 | `pnpm test` | 全部通过（含 `@open-folio/web` 26/26，`packages/core/test/notify.test.mjs`） |
| Web 生产构建 | `pnpm build:web` | 通过 |

---

## 3. 白盒代码审查结论

- **Round 1**：`No-Go`（发现 3 P0 / 4 P1 / 1 P2：`CR-001`..`CR-008`），已在 `0f1e0b7` 全部修复并补齐跨模块回归测试：
  - `CR-001`：Compare 404 回退传递 `{ forceAuth: true }` 穿透 5 分钟权限缓存，`preserved-denied` 强制返回 `delta: { type: "full" }`。
  - `CR-002`：新增纯只读 `hasBareCommit` / `listBareBlobPaths`（零 `docs.git/config` 改写、禁止吞错返回空 Set）。
  - `CR-003`：提取 `extractPrUrlsFromStateJson` / `collectSnapshotPrUrls` 并拆分 `store-refresh.ts`，消除三处重复。
  - `CR-004`：修复 `checkBranchHead` 无 `etag` 头的 200 响应误复用旧 ETag，并将 `folioEtagCacheV3` 收敛为按 `repo+branch` 原地更新的有界缓存。
  - `CR-005`：后台合并队列保存 `{ commit, runner }`、`readTrailFile` 防止历史快照降级 `syncedDocsCommit`、`runBareAutoGc` 脱离 `SecretHandle`。
  - `CR-006`：`doRefreshInner` 改为单次 `readdir(blobsDir)` 集合查询替代重复串行 `access()`。
  - `CR-007`：`share-api.ts` 补齐 `trigger: "share"`，`git-incremental` 通过 `extraTouchedTrailKeys` 同步多提交空 diff 协作者变更，新增 `Repositories` + `repositoryResponse` 集成测试。
  - `CR-008`：未命中 `fastCompare` 前置条件时经 `ensureCodeAuth` 补齐代码仓鉴权。
- **Round 2 复核**：**`Verdict: Go`**（CR-001..CR-008 全部确认关闭，无回归）。

---

## 4. 独立黑盒验收结论

- **结论**：**有条件通过（Conditionally Accepted）** — 4 项通过（`AC-1`, `AC-3`, `AC-4`, `AC-5`），2 项受环境/合入时机约束降级（`AC-2`, `AC-6`），0 项失败。详见 [acceptance.html](./acceptance.html)。
- **关键实测证据（未修改的 `next start` + 外部 HTTPS CONNECT 代理桩 + 真实 `git-http-backend` + 真实 `cli.mjs` + Playwright Chromium）**：
  - **结构化日志与脱敏 (`AC-1`)**：实测全部 5 种 `mode` 与 4 种 `trigger`，注入含凭据 URL 与 `Authorization: Bearer` 的 Git 500 报错后日志脱敏率为 100%（0 泄漏）。
  - **1-RTT Compare + 304 零配额 + Stateless Delta (`AC-2`)**：
    - 无变更 304：`total=19.2 ms`，0 REST 配额，0 `git fetch`，响应体仅 `200 B`（`unchanged`）。
    - 单提交文档编辑：`mode=compare-fast`（`total=60.5 ms`，本地 `scan+index+disk = 5.0 ms < 20 ms`），刷新载荷由 `42,506 B` 降至 `5,043 B`（**-88.1%**）。
    - 真实 Chromium 点击顶部刷新仅发出 1 个 `POST /refresh`（`4,122 B`，0 个冗余 `/workbench` 与 `/documents/:id`），正文/目录/Commit SHA 原地刷新且 0 控制台报错。
  - **异常回退、权限隔离与 `trail-files` 竞态兜底 (`AC-3`)**：注入 400 ms 延迟后立即可通过 `trail-files` 渲染新增 HTML 原型（`200 text/html`）；SHA 篡改/二进制无 patch/多提交/force-push/过期 `sinceSnapshot` 全部正确回退；低权限 403/404 隔离且不污染高权限共享缓存。
  - **无鉴权 `POST /api/sync/notify` 与 1 QPS 静默限流 (`AC-4`)**：拒绝非法 Content-Type（415）、非法 URL（400）、超限请求体（413）；未追踪仓库静默 `202 {"ok":true}` 且零外部请求；1 秒内 3 连发并发突发（混用大小写/`.git`）全部静默 `202` 且仅触发 1 次 `trigger=notify`。
  - **SpecTrail CLI 实时推送通知 (`AC-5`)**：真实 `cli.mjs doc publish` 与 `change stage` 自动触发服务端 `trigger=notify mode=compare-fast`（~42 ms）；不可达/挂起超时（~1.8s）/500/限流均静默容错退出码 0、stderr 为空。
- **降级说明与合入后待办**：
  - `AC-2`：因本验收在隔离环境内通过外部 HTTPS 代理桩模拟 GitHub API，未直接消费真实公网 GitHub 账号配额；合入发布后可在开发机常驻服务上结合真实仓库操作观察 `[openfolio-sync]` 日志确认真实 RTT。
  - `AC-6`：按仓库运维规约，开发机常驻服务（`:11117`）在未合入 `develop` 前保持不动；待人工确认合入 PR #51 并快进主工作区 `develop` 后，需在主工作区执行 `pnpm service:restart` 并验证双栈探活。

---

## 5. 待人工确认项

1. 确认是否接受本次 Change 交付，并推进归档与 PR #51 合入 `develop`（合入后将在主工作区快进 `develop` 并执行 `pnpm service:restart`）。
2. 确认关联探索 Spike `workbench-sync-speed-limit`（目前保留于独立工作树 `../open-folio-worktrees/spike-workbench-sync-speed-limit`）是否随本次 Change 一并收口清理。
