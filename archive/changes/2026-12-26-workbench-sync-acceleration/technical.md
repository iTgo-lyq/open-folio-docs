# 技术设计：工作台同步全链路提速与 CLI 推送主动刷新

## 1. 端到端架构与核心数据流

本设计沿两个互补方向消除同步延迟：**（1）将单次同步本身压到 1-RTT + 毫秒级本地增量**；**（2）通过 CLI 推送主动唤醒后台，把同步时机前置到用户打开工作台之前**。

```mermaid
sequenceDiagram
    participant CLI as SpecTrail CLI
    participant Web as OpenFolio Server (Next.js)
    participant GH as GitHub (Keep-Alive fetch)
    participant Git as Local Bare Repos (repo.git / docs.git)
    participant UI as Workbench UI (React)

    Note over CLI,Web: 路径 A：CLI 推送后静默唤醒后台（把同步前置）
    CLI->>GH: git push docs repo (释放 docLock 后通知)
    CLI->>Web: POST /api/sync/notify { repository, integrationBranch } (1.5s timeout)
    Web-->>CLI: 202 Accepted (1 QPS 限流/未追踪均静默 202)
    Web->>Web: RepositoryRefresher.triggerNow() (异步去重)
    Web->>GH: Promise.all: code 304 + docs compare(If-None-Match) + known PRs
    GH-->>Web: 1 RTT 返回 commits + files[].patch + sha (或 304)
    Web->>Web: applyUnifiedPatch + SHA-1 校验 + O(changed) 增量索引 (~1-3ms)
    Web->>Git: 独立 credentialLease + docsGitLock 合并异步补齐 docs.git

    Note over UI,Web: 路径 B：用户进入工作台 / 手动刷新（零额外 RTT）
    UI->>Web: GET /workbench (命中内存热快照 <10ms)
    UI->>Web: POST /refresh?sinceSnapshot=<id>&activeDocIds=<ids>
    Web->>GH: (若已有变化/未热) 1-RTT 并发 Compare + 增量索引
    Web->>Web: diffSnapshots(base, next) + 内联活跃变更正文
    Web-->>UI: { snapshotId, delta (~1.5KB), inlineDocuments }
    UI->>UI: applySnapshotDelta() + 写入 ReadingCache (<1ms)
```

> **关键运行态前提**：`Repositories.readLease()` 每次 HTTP 请求都会新建 `SnapshotStore` 实例，因此所有跨请求的每 `storeKey` 运行态（`docsGitLock`、`docsGitSyncedCommit`、`docsGitPendingTarget`、`allDocBlobPaths`、ETag 缓存、`lastGcAt`、LRU=8 快照缓存）**必须全部保存在 `storeGlobals`（`globalThis`）中**，绝不放在实例字段。

---

## 2. 模块设计与核心契约

### 2.1 结构化同步日志（`apps/web/src/server/sync-log.ts`）

- 新增轻量日志模块，供 `SnapshotStore`、`RepositoryRefresher`、`sync-notify` 与 `GitReader` 共用：
  ```ts
  export type SyncTrigger = "manual" | "auto" | "background" | "notify" | "share";
  export type SyncMode = "compare-fast" | "git-incremental" | "git-full" | "unchanged" | "failed";

  export interface SyncLogEvent {
    trigger: SyncTrigger;
    repo: string;          // owner/name
    branch: string;
    mode: SyncMode;
    docStatus?: DocRefreshStatus;
    totalMs: number;
    stages: {
      permMs?: number;
      codeNetMs?: number;
      docNetMs?: number;
      scanMs?: number;
      historyMs?: number;
      prMs?: number;
      indexMs?: number;
      diskMs?: number;
    };
    changedFiles?: number;
    errorCode?: string;
    detail?: string;       // 已脱敏 stderr / 原因摘要，上限 200 字符
  }
  ```
- **脱敏硬约束**：`sanitizeLogDetail(raw: string)` 剔除任何 `Authorization:`、`Basic ...`、`Bearer ...`、`https://user:pass@`、`gh[pousr]_[A-Za-z0-9_]+` 及换行控制字符，仅保留首条有效诊断信息；绝不输出环境变量、Cookie 或反代域名。
- `GitReader.run()` 与 `runStream()` 失败时将脱敏后的 `stderr` 首行附挂到 `AppError` 的非公开服务端字段（`causeDetail`，绝不进入 `publicError()` JSON 响应），仅供服务端日志输出。

### 2.2 `RepositoryProvider` 可选增量契约与 GitHub 适配

在 `apps/web/src/server/providers/types.ts` 中为 `RepositoryProvider` 增加**可选方法**（保持其他平台适配器零破坏）：

```ts
export type BranchHeadResult =
  | { status: "not-modified"; etag?: string }
  | { status: "ok"; commit: string; etag?: string };

export type CompareCommitInfo = {
  sha: string;
  isMerge: boolean;
  authorName: string;
  authorEmail: string;
  authorDate: string;
};

export type CompareFileEntry = {
  filename: string;
  previousFilename?: string;
  status: "added" | "modified" | "removed" | "renamed" | "copied" | "changed";
  sha: string;
  patch?: string;
};

export type BranchCompareResult =
  | { status: "identical"; commit: string; etag?: string }
  | {
      status: "ahead";
      commit: string;
      truncated: boolean;
      commits: CompareCommitInfo[];
      files: CompareFileEntry[];
    }
  | { status: "fallback"; reason: "diverged" | "behind" | "not-found" | "unsupported" };

// RepositoryProvider 新增可选成员：
checkBranchHead?(
  context: ProviderContext,
  repo: RepositoryIdentity,
  branch: string,
  ifNoneMatch?: string,
): Promise<BranchHeadResult>;

compareBranch?(
  context: ProviderContext,
  repo: RepositoryIdentity,
  baseCommit: string,
  branch: string,
  ifNoneMatch?: string,
): Promise<BranchCompareResult>;
```

#### GitHub 适配器实现（`apps/web/src/server/providers/github.ts`）
- **统一复用 `this.#fetch`（Node 24 `undici` Keep-Alive 连接池）**：不引入第二套手写 `node:http2` 传输栈，复用既有 8 MiB 流控、重定向拒绝、限流冷却与代理处理，确保测试注入 `customFetcher` 与生产路径一致。
- 扩展 `#request` 支持可选 `accept`、`ifNoneMatch` 与 `responseMode: "json" | "text"`，并显式处理 `304 Not Modified`（空响应体不触发 `JSON.parse`，返回 `{ notModified: true, headers }`）。
- **`checkBranchHead`**：`GET /repos/{fullName}/commits/{branch}`，携带 `Accept: application/vnd.github.sha` 与可选 `If-None-Match`；`304` 返回 `{ status: "not-modified", etag }`（0 Rate Limit 消耗）；`200` 校验 40 位 hex commit SHA 并返回 `etag`。
- **`compareBranch`**：`GET /repos/{fullName}/compare/{baseCommit}...{branch}`，仅在调用方持有对应 `(baseCommit, branch)` 的 `identical` ETag 时携带 `If-None-Match`：
  - `304` -> 直接返回 `{ status: "identical", commit: baseCommit, etag }`（**0 Rate Limit 消耗**）；
  - `404`（可能是 `baseCommit` 被 force-push 清理，也可能是私仓失权）-> 返回 `{ status: "fallback", reason: "not-found" }`，由回退流程中的 `openDocuments -> resolveDocRepo -> checkWorkspace` 准确区分失权（`404 /repos/{docRepo}` -> `READ_DENIED` -> `permissions.reject`）与缺失 commit；
  - `403` -> 走既有 `READ_DENIED` / `RATE_LIMITED` 异常；
  - `200` -> 仅当 `status === "identical"` 时返回并缓存 `etag`（**绝不缓存 `ahead` 响应的 ETag**，避免回退未推进 `baseCommit` 时下次 `304` 误判为 `identical`）；`status !== "ahead"` 返回 `{ status: "fallback", reason }`；`status === "ahead"` 解析 `commits`（从 `parents.length > 1` 标记 `isMerge`，取 Git `commit.author.{name,email,date}` 对齐 `%aN/%aE/%aI`）与 `files`，并在 `files.length >= 250 || commits.length >= 250 || total_commits !== commits.length` 时标记 `truncated: true`。
- **ETag 缓存键规范**：`storeGlobals` 中按 `${storeKey}:code:${codeCommit}:${integrationBranch}` 与 `${storeKey}:doc:${docCommit}:${docBranch}` 精确键控，任何 commit 变化或 Git 回退绝不复用陈旧 ETag。

### 2.3 权限校验融合与严格隔离边界（`repositories.ts` + `repository-permissions.ts`）

- 现状痛点：`PERMISSION_CHECK_MS = 5 分钟` 过期后，`readLease` 与 `openDocuments` 串行触发 4 次 REST（`resolveRepository` + `assertRead` × 2，耗 2.24 秒）。
- 优化与安全硬约束：
  1. `RepositoryPermissions` 区分两级时效：
     - `PERMISSION_CHECK_MS = 5 * 60_000`（读权时效）；
     - `IDENTITY_CHECK_MS = 30 * 60_000`（`resolveRepository` 校验 `repositoryId` 与 `archived` 的完整校验窗口）。
  2. 新增 `markReadVerified(lease, key, repository)`：仅当某 `workspaceId` **自己的 `owner.context.secret`** 从 GitHub 实际收到 `200`/`304` 时，才续期该 `workspaceId` 的 `checkedAt`（不更新 `identityCheckedAt`，绝不给 `pendingMap` 合并等待方背书）。
  3. **前置 `checkWorkspace` 仅在安全前提全满足时跳过**：
     - 仅当调用为 `refresh`、`provider.checkBranchHead && provider.compareBranch` 可用、`previous !== null`、且当前 `workspaceId` 在 `IDENTITY_CHECK_MS`（30 分钟）内已有缓存的 `codeIdentity` 与 `docIdentity` 时，允许跳过前置 `checkWorkspace`，直接进入 `refresh` 并发发起 `checkBranchHead`（代码仓）与 `compareBranch`（文档仓）；
     - 其余情况（非 GitHub Provider、冷启动 `previous === null`、超过 30 分钟或尚无缓存 `docIdentity`）仍按原路径走 `checkWorkspace` / `resolveDocRepo`；
     - `checkBranchHead` / `compareBranch` 返回 `200`/`304` 后立即分别对 `codeKey` 与 `docKey` 调用 `markReadVerified`，使后续 `beforePublish()` 与 `POST /refresh` 内的 `authorizeDocuments()` 直接命中内存，0 额外 REST RTT；
     - 若任一请求返回 `TOKEN_INVALID` / `IDENTITY_CHANGED` / `READ_DENIED`，立即 `permissions.reject(...)` 并按既有逻辑报错或对文档仓进入 `preserved-denied`；若 `compareBranch` 返回 `fallback: "not-found"`，回退路径无条件执行 `openDocuments -> resolveDocRepo -> checkWorkspace`，准确区分私仓无权与缺失 commit。
  4. **并发合并隔离守卫**：
     - `RefreshOutcome` 记录 `executedByWorkspaceId`（实际向远端发请求的工作台 ID）。若调用方经 `pendingMap` 合并复用了**其他工作台**的刷新结果，调用方**必须**回补执行自身 `assertRead()`，并在构造任何文档 Delta / `unchanged` 响应前执行自身 `authorizeDocuments()`。

### 2.4 单遍轻量 Markdown 解析与本地 O(变更文件) 增量引擎

#### A. 单遍轻量 Markdown 元数据提取（`apps/web/src/lib/markdown.ts`）
- 新增 `fastInspectMarkdown(body: string): { title?: string; headings: Heading[]; links: { url: string; line: number }[] }`：
  - 复用 `markdownWithoutFrontMatter` 与 `headingId`。
  - 线性扫描处理 fenced code blocks（`` ``` `` / `~~~`）、大小写不敏感引用链接定义 `[id]: url`、ATX 标题（`#{1,6}`）与 Setext 标题（`===` / `---`），**严格剥离标题内的行内 Markdown 语法**（`**bold**`、`__bold__`、`*em*`、`` `code` ``、`[text](url)`、`![alt](url)`、反斜杠转义 `\*`），保证产出的 `heading.text` 与 `heading.id` 与前端 `remarkHeadings` 锚点完全一致，并在测试中对真实文档语料做全量 `heading.id` 逐条校验。
  - 服务端索引（`git.ts` / `trails.ts` / `incremental.ts`）统一使用 `fastInspectMarkdown`，扫描阶段提取的 `links` 直接传入 `extractSpecLinks`，彻底消除 `indexTrails` 的二次解析。

#### B. 增量同步与回退路径（`apps/web/src/server/incremental.ts` + `store.ts`）
- **Compare 1-RTT 快速路径**（前置条件：`previous` 存在、`previousHistory` 与 `scanFingerprint` 匹配、复用 blobs 可读、provider 实现 `checkBranchHead` & `compareBranch`、且当前工作台持有有效缓存 `docIdentity`）：
  1. **单次 `Promise.all` 并发网络阶段**（全部位于 `pendingMap` 内，无游离异步快照写任务）：
     - 流 1：`provider.checkBranchHead(codeRepo, integrationBranch, prevCodeEtag)`；
     - 流 2：`provider.compareBranch(docRepo, prevDocCommit, docBranch, prevDocIdenticalEtag)`；
     - 流 3（可选）：若 `previous` 中存在非 `merged` 状态的已知 PR URL，同批并发执行 `resolvePullRequestsIncremental`（无未合入 PR 时 0 请求；失败时**必须重抛 `TOKEN_INVALID` / `OPERATION_CANCELLED`**，仅其他瞬时失败降级保留旧 PR 信息）。
  2. **命中无变更（`(code.status === "not-modified" || code.commit === previous.codeCommit) && doc.status === "identical"`）**：
     - 两个远端请求在热 ETag 下均返回 `304`（0 Rate Limit 消耗）；若并行 PR 状态有变化则发布新快照，否则仅更新 `checkedAt`。
  3. **命中文档增量（`(code.status === "not-modified" || code.commit === previous.codeCommit) && doc.status === "ahead"`）**：
     - **History 严格守卫**：仅当 `commits.length === 1 && !commits[0].isMerge` 时，才直接由 `compare.commits[0]` 增量更新 `trailHistory`；多提交或 merge 提交一律回退 Git 增量路径（`git diff-tree` + 既有 `git log prev..head`），杜绝多提交撤销/跨桶导致的 `trail-history.json` 失真。
     - **文件重建、限额与 SHA-1 密码学守卫**：
       - 若 `compare.truncated` 为真，直接回退 Git 增量路径；
       - 遍历 `compare.files`：
         - `removed`：从文档集合与 `allDocBlobPaths` 移除；
         - `renamed` 且无 `patch`：要求旧文档存在、可读且 `oldDoc.blob === file.sha`（否则回退），复用旧字节流；
         - `added` / `modified` / `renamed`（带 `patch`）：若旧文档曾为 `readable: false`（磁盘无 blob）或无 `patch`、或 `applyUnifiedPatch` 失败、或 `sha1("blob " + buf.length + "\0" + buf) !== file.sha`，**一律直接回退 Git 增量路径**（涵盖 `html`/`image`/`unsupported`，绝不伪造文件 `bytes`）；
         - 严格校验 `limits.documents`、`limits.totalBytes` 与按类型单文件大小上限（与 `scanTree` 一致）。
     - **`DocumentRef.commit` 全量对齐**：为保证前端相对图片与内部链接断言（`d.commit === document.commit`，见 `document.tsx:289, 407`）与全量扫描 100% 等价，所有存活的 `source === "documents"` 文档做一次 O(N) 浅拷贝将 `commit` 推进至 `nextDocCommit`（~0.05 ms）。
     - **`prototypes.json` 与 `allDocBlobPaths` 一致性**：
       - `storeGlobals` 按 `storeKey` 缓存 `allDocBlobPaths`；冷启动后若 `previous.prototypes` 存在且内存为空，从本地 `docs.git` 懒加载一次 `git ls-tree -r --name-only <prevDocCommit>`（~5 ms，若 `docs.git` 缺该 commit 则回退 Git 路径）；
       - 按 `compare.files` 增量增删 `allDocBlobPaths`，只要 `prototypes.json` 存在且有文档/Trail 变动就重跑 `indexPrototypes`（~4 ms）。
     - **O(受影响 Trail 数) 增量索引**：仅重建 `touchedTrailKeys` 的 `TopicRecord`/`ChangeRecord`/`SpikeRecord` 与受影响文档的 `specRefs`，其余 Trail 复用原引用；若新提交引入此前未知的新 PR URL，同批内对该新增 URL 补拉一次 PR 状态。
     - **最小化同步落盘**：仅将本次新增的 1–N 个 blob 写入 `blobs/<sha>`，原子写入 `trail-history.json`、`snapshots/<id>.json`、`current.json`（~2–3 ms）；`pruneSnapshots` 异步执行。
  4. **后台 `docs.git` 合并同步与串行锁（`storeGlobals` 托管）**：
     - 通过每 `storeKey` 的 `docsGitLock` 串行化全部 `docs.git` 写操作（前台回退 `fetchBranch`、后台补齐 `fetchBranch`、以及 24h 低频 `git gc --auto` — `repo.git` 为浅仓 `--depth=1`，无需后台 GC 避免锁竞争）。
     - 后台 `docs.git` 补齐按 `storeKey` **合并为最多「1 个运行中 + 1 个最新待补齐目标 commit」**（连续快速推送不堆积多条任务与多条 lease），且若 `docsGitSyncedCommit === targetCommit` 直接跳过；每次执行申请一条独立受管的 `credentialLease(accountId, workspaceId)` 并在 `finally` 释放（Token 撤销时 `stopWorkspace()` 立即中止）。
     - `SnapshotStore.readTrailFile()` 读取 `docs.git` 前先检查内存 `docsGitSyncedCommit === raw.documentStorage.commit`（热路径 **0 额外 git 进程**）；仅当未对齐或 `readBareBlob` 返回 `NOT_FOUND` 时，才等待 `docsGitLock` 上正在运行的后台同步，若仍缺失则调用 `Repositories` 注入的 `ensureDocsCommit(commit, signal)` 使用当前调用方 `lease` 按需同步一次再重读。

- **Git 增量回退路径**（适用于非 GitHub 平台、Compare 触发回退、代码仓变更、冷启动）：
  - 若 `previous` 存在且 `isAncestor(prevDocCommit, nextDocCommit)`，通过 `git diff-tree -r --raw -z prevDocCommit nextDocCommit` 仅读取并解析变更 blob，复用增量索引逻辑（**注意**：当本次 `codeRepo` 变更导致 `specs` 路径集合变化时，全量重算 Trail `specRefs` 以捕获新 Spec 反向引用）；仅冷启动或 force-push 走全量 `scanTree`（同样使用 `fastInspectMarkdown`）。

### 2.5 前后端无状态 Delta 增量协议（`repository-api.ts` + `context.tsx`）

- **纯函数按需计算 Delta（无状态环）**：
  - `SnapshotStore` 内存快照 LRU 上限由 3 提升至 8（保存在 `storeGlobals`）。
  - `POST /api/repositories/[key]/refresh` 支持可选查询参数：
    - `sinceSnapshot=<uuid>`：客户端当前持有的快照 ID（非法 UUID 或 `loadSnapshot` 抛出 `SNAPSHOT_EXPIRED` 一律优雅降级为 `delta: { type: "full" }`，绝不返回 410/400）；
    - `activeDocIds=<id1,id2>`：最多接收 16 个合法 32 位 hex 文档 ID，内联正文总上限 `512 KiB`（超出部分省略，由前端 `cache.prepare` 按需补拉）。
  - 纯函数 `diffSnapshots(base, next, activeDocIds)`（~0.2 ms，天然支持 `S0 -> S2` 跨多跳、Compare、Git 增量、仅 PR 更新）：
    - 若 `base` 缺失，或 `codeCommit` / `documentStorage`（`repository`/`branch`/`message`）/ `specsPath` / `releaseBranch` / `openfolioUrl` 任一变化，或当前调用方 `authorizeDocuments` 失败（含 `base.id === next.id` 但刚失去文档权），强制返回 `delta: { type: "full" }`；
    - 否则若 `base.id === next.id` -> 返回 `delta: { type: "unchanged", checkedAt: next.checkedAt }`；
    - 否则计算 `upsertedDocuments` / `removedDocumentIds`（**忽略仅 `commit` 字段推进导致的差异**，由前端 `applySnapshotDelta` 统一将 `delta.docCommit` 盖章到所有存活 `source === "documents"` 文档，确保载荷 <10 KB 且相对图片/链接 100% 兼容）、变更/删除的 `topics`/`changes`/`spikes`、变动时的 `specRelatedTrails`/`prototypes`/`diagnostics`，以及 `inlineDocuments`。
- **前端 `WorkspaceProvider` 与 `ReadingCache`**：
  - `ReadingCache` 增加 `watchedIds(readUrl)` 与 `seedDocument(doc, readUrl, body)`。
  - `WorkspaceProvider` 维护 `dataRef`（在 `resetWorkbench` 清空）。当 `dataRef.current` 存在且 `!dataRef.current.documentStorage.message` 时，`POST /refresh` 附带 `sinceSnapshot` 与 `activeDocIds`（降级态不传 `sinceSnapshot`，确保复权后拉全量）：
    - `unchanged`：更新 `checkedAt`，**清空 `error` 与 `errorCode`**，0 次额外请求；
    - `delta`：回填 `inlineDocuments` 至 `ReadingCache`，`applySnapshotDelta(prev, delta)` 合并并 `setData`（同时清空 `error` 与 `errorCode`），若存在未内联的活跃变动文档再按需 `cache.prepare`；
    - `full`：回退既有 `GET /workbench`。

### 2.6 免鉴权唤醒接口与 CLI 推送联动

#### A. 服务端 `POST /api/sync/notify`（`apps/web/src/app/api/sync/notify/route.ts` + `apps/web/src/server/sync-notify.ts`）
- **请求校验与 CSRF 防护**：
  - 直接复用 `readPersonalBody(request, 4 * 1024)`（已强制校验 `Content-Type: application/json`、4 KiB 上限与 JSON 解析，防跨站表单简单请求；不调用 `requirePersonalOrigin`）；
  - Zod strict 校验 `{ repository: string, integrationBranch?: string }`：`repository` 经 `validateShareRepository` 校验无凭据 HTTPS URL，`integrationBranch` 经 `validBranchName` 校验；仅格式错误返回 `400`。
- **先规范化与匹配、再限流，且全场景静默 `202`**：
  1. 经 `repos.sessions.registry.parseRepositoryUrl(url.href)` 规范化仓库标识（合并大小写与 `.git`）；若返回空列表（不支持的托管平台地址）直接静默返回 `202`；
  2. 单次遍历 `sessions.repositoryBindings()` + `discoveries.knownRepositories()` 收集已绑定且未归档未停追的匹配目标及候选工作台列表（省略 `integrationBranch` 时匹配该仓库全部已追踪集成分支），并将候选列表直接传给 `triggerNow`（避免重复读盘）；**绝不对未追踪仓库发起外部探测**；
  3. 对每个匹配目标按 `targetKey = ${repoKey}\0${branch}` 走 **1 QPS 限流（1000 ms 冷却，有界 Map 上限 1024 条）**，并对实际放行触发的刷新叠加 **全局 10 req/s 滑动窗口上限**；
  4. 无论「成功入队」「正在刷新去重」「命中 1 QPS/全局限流」还是「仓库未追踪」，**统一静默返回 `202 Accepted` `{ ok: true }`**（附 `Cache-Control: no-store`、`X-Content-Type-Options: nosniff`、`X-Frame-Options: DENY`），不在接口返回任何限流提醒或仓库存在性信息。
- **复用 `RepositoryRefresher` 与依赖注入**：
  - 在 `RepositoryRefresher` 中抽离共享 `refreshTarget(id, candidates, limits, trigger)` 供 `collect()` 与 `triggerNow(repoKey, branch, preloadedCandidates?)` 共用，fire-and-forget 调用强制挂 `.catch((e) => this.report(e))` 杜绝未捕获 Rejection；
  - `syncNotifyResponse(request, options)` 接受注入 `repos` 与 `triggerRefresh`（生产默认委托 `startBackgroundRefresh().triggerNow`），避免测试中启动 60 秒后台定时器。

#### B. CLI 推送后自动通知（`packages/core/src/notify.ts` + `packages/core/src/publish.ts` + `packages/cli`）
- 新增 `packages/core/src/notify.ts` 的 `notifyOpenfolioSync(options: NotifyOpenfolioOptions): Promise<void>`：
  - 接收显式 `{ repoRoot, workflowOpenfolioUrl, integrationBranch, timeoutMs = 1500 }`；
  - 经 `resolveEffectiveOpenfolioUrl` 与 `git remote get-url origin` + `normalizeCodeRepoWebUrl` 解析目标与规范仓库地址；
  - 静默跳过条件：无有效 URL、含凭据或 query/hash、RFC 2606 保留示例域（`example.com`/`example.org`/`example.net`/`.invalid`）、或 `origin` 非标准 HTTPS 托管仓库；
  - 发送 `POST <basePath>/api/sync/notify`（`Content-Type: application/json`，`AbortSignal.timeout(1500)`）；收到响应即取消 body 返回；所有网络错误、超时、非 2xx 均完全静默吞掉，绝不抛错、不写 stderr、不污染 `--json`。
- **锁外触发 & 批量合并**：
  - 在 `packages/core/src/publish.ts` 的 `publishDocScopes` 中，在 **`withDocLock(docDir, ...)` 释放之后**，若本次实际推送成功（`result.pushed === true`）且传入 `notifyContext`，再 `await notifyOpenfolioSync(notifyContext)`；`autoCommitAndPush` / `moveAndPublishTrail` / `deleteAndPublishTrail` 透传 `notifyContext`；
  - `cli status` 的自动合入循环（`commitAndPushSingleArchiveMerge`）在**循环结束后统一通知一次**（当 `autoMerged.length > 0`），避免多条归档合入时连续等待多次超时并触发 1 QPS 限流。

---

## 3. 故障路径、并发与恢复

| 风险场景 | 处理策略 |
|---|---|
| Compare API 遇大文件/二进制无 `patch`、SHA-1 失配、多提交、merge 提交、force-push、截断或旧文档 `readable: false` | 自动回退 Git fetch + `git diff-tree` 增量扫描（含既有增量 `git log`），日志记录模式与原因 |
| Compare `404`（私仓无权 vs force-push 缺失 commit） | 统一走回退 `openDocuments -> resolveDocRepo -> checkWorkspace`，准确区分 `READ_DENIED` 与缺失 commit |
| 1-RTT 完成后 1 秒内访问新 HTML 原型（`docs.git` 未补齐） | `readTrailFile` 先比对 `storeGlobals.docsGitSyncedCommit`（热路径零 git 开销）；仅未对齐或 `NOT_FOUND` 时等待 `docsGitLock` 或走注入的 `ensureDocsCommit` 按需同步 |
| 后台 `docs.git` 同步进行中用户撤销 Token | 后台任务持有独立 `credentialLease` 且合并为「1 运行 + 1 待办」，`stopWorkspace()` 触发 `AbortSignal` 立即中止 |
| 多用户并发合并刷新（高权与低权交替） | `markReadVerified` 仅记账实际发请求工作台；合并等待方回补 `assertRead()` + `authorizeDocuments()`；无文档权或降级恢复强制走 `delta: { type: "full" }` |
| `POST /api/sync/notify` 跨站表单、并发刷屏或随机仓库探测 | `readPersonalBody` 强制 JSON + 规范化单目标 1 QPS + 匹配后全局 10 QPS + 1024 有界 Map + 全场景静默 `202` |
| CLI 推送时 OpenFolio 不可达或超时 | 释放 `docLock` 后以 1.5s 短超时异步唤醒并静默吞错（`status` 自动合入循环后合并通知 1 次） |

---

## 4. 验证策略

聚焦跨模块核心不变量与端到端实测（避免为内部工具函数堆积琐碎测试）：
1. **核心跨模块自动化测试**：
   - `apps/web/test/`：`fastInspectMarkdown` 真实语料 `heading.id` 逐条等价性；Compare 1-RTT + SHA-1 校验与回退（二进制/SHA 失配/多提交/merge/force-push/404 失权区分）；`304 Not Modified` 零配额与 ETag 防陈旧；并发合并权限隔离与 `preserved-denied`；`readTrailFile` 竞态补齐；无状态 Delta（含多跳 `S0->S2`、`DocumentRef.commit` 对齐、`SNAPSHOT_EXPIRED` 降级 `full`、活跃正文内联与失权/复权切换）；`POST /api/sync/notify`（1 QPS 静默 `202`、全局上限、未追踪静默 `202`、非 JSON 拒绝、省略分支多分支触发）。
   - `packages/cli/test/`：本地 stub HTTP server 验证 `cli doc publish`、`cli change stage` 与 `cli status` 自动合入推送后触发 `POST /api/sync/notify`，以及超时/500/本地 remote 静默容错。
2. **全仓门禁与真实环境验收**：
   - `pnpm typecheck`、`pnpm build:skill`、`pnpm test`、`pnpm build:web`；
   - 真实 GitHub 同步耗时前后对比、`service.log` 脱敏日志核查、CLI 推送主动唤醒端到端闭环实测。
