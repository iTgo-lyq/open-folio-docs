# 技术设计：开发机常驻服务托管与工作台共享读取性能优化

## 1. 整体架构与模块边界

本次改动围绕「单实例共享缓存 + 双仓采集解耦 + 增量流式历史 + 开发机生产托管」展开，保持单进程无数据库架构与按用户 Token 校验权限的安全边界不变。

职责边界划分：
- **`GitReader`（纯 Git 原语层）**：只负责隔离环境下的 Git 操作（`fetchBranch`、`readWorkflow`、`scanTree`、`readTrailHistory`、`isAncestor`），不感知快照目录、磁盘 `blobs/` 或多用户降级策略。
- **`SnapshotStore`（共享仓库实例与编排层）**：负责单仓库共享目录管理、双仓独立缓存复用判断、磁盘 `blobs/` 校验与按需补读、低权限刷新保护、并发刷新隔离（避免跨用户错误/低权限 Promise 串扰）、`trail-history.json` 持久化与热快照内存缓存。
- **`Repositories` & `BackgroundRefresher`**：统一以共享 `sourceKey` 定位仓库实例；后台刷新按 `(repoKey, integrationBranch)` 去重并依据显式 `RefreshOutcome.docStatus` 完成多绑定故障切换。
- **`scripts/service.mjs`**：管理开发机生产模式常驻进程、双槽零中断构建与双栈探活。

```mermaid
flowchart LR
  UserA["用户 A (代码+文档权限)"] -->|"GET /workbench, /documents"| Auth["RepositoryPermissions\n(按调用方 workspaceId 校验)"]
  UserB["用户 B (仅代码权限)"] -->|"POST /refresh"| Auth
  BG["BackgroundRefresher\n(按 repoKey+branch 去重\n按 RefreshOutcome.docStatus 故障切换)"] --> Store

  Auth -->|"读取: authorizedSnapshot 剥离"| Store["SnapshotStore\nrepositories-v3/<sourceKey>/\n(单仓库共享实例 + 编排 + 热快照缓存)"]

  Store -->|"1. shallow --depth=1\n仅 codeCommit/specsPath 变时 scanTree"| CodeGit["GitReader (repo.git)"]
  Store -->|"2. full/incremental\n仅 docCommit/docRepo 变时 scanTree"| DocGit["GitReader (docs.git)"]
  DocGit -->|"3. 流式 git log (Buffer 0x1e 切分)\nlastDocCommit..docCommit"| Hist["trail-history.json\n(beforePublish 后原子写入)"]

  CodeGit -->|"codeDocs + newBlobs"| Index["内存合并建索引\nindexSpecs + indexTrails"]
  DocGit -->|"docDocs + 磁盘 blobs/ 补读"| Index
  Hist --> Index
  Index -->|"原子发布 snapshots/<id>.json\n& current.json"| Store
```

## 2. 核心契约与数据模型

### 2.1 共享仓库缓存目录（`repositories-v3/<sourceKey>/`）

- 根目录由 `OPENFOLIO_DATA_DIR/repositories-v2` 切换为 `OPENFOLIO_DATA_DIR/repositories-v3`（与旧 `<workspaceId>/<sourceKey>` 物理隔离，无迁移兼容层；`personal/state.json` 与 `discovery/` 保持原路径零破坏）。
- `sourceKey = hash(JSON.stringify([repositoryKey, integrationBranch]))`，`SnapshotStore.cacheIdentity = sourceKey`。
- `Repositories` 内提取单一 `createRepositoryReader(directory, lease, repository, sourceKey, docOptions)` 复用于普通读路径与 `ownerStore` 共享刷新路径，统一将文档仓 bare 目录指向 `OPENFOLIO_DATA_DIR/repositories-v3/<sourceKey>/docs.git`（彻底移除 `workspaceId` 层级）。
- 目录结构：
  - `OPENFOLIO_DATA_DIR/repositories-v3/writer.lock`（单进程 PID 锁）
  - `OPENFOLIO_DATA_DIR/repositories-v3/<sourceKey>/`
    - `repo.git/`（代码仓 bare，仅 `--depth=1` 浅拉取）
    - `docs.git/`（文档仓 bare，保留提交图用于增量 `git log`）
    - `blobs/<sha>`（内容寻址去重 blob）
    - `snapshots/<id>.json`（保留最新 3 份）
    - `current.json`（`{ "id": "<uuid>" }`）
    - `trail-history.json`（文档仓增量历史缓存）

### 2.2 显式刷新结果契约与跨用户错误/并发隔离（`SnapshotStore`）

解决共享实例后跨用户错误串扰与低权限 Promise 复用问题：

```ts
export type DocRefreshStatus = "refreshed" | "preserved-denied" | "unavailable";

export type RefreshOutcome = {
  snapshot: Snapshot;
  docStatus: DocRefreshStatus;
};
```

- **调用方私有错误不写入共享 `errorMap`**：
  - 抽离统一判定函数 `isCallerScopedError(error)`（同时供 `SnapshotStore` 与 `BackgroundRefresher` 复用），覆盖全部调用方私有/限流错误码：`TOKEN_INVALID`、`IDENTITY_CHANGED`、`READ_DENIED`、`DISCOVERY_DENIED`、`REPOSITORY_MISMATCH`、`REPOSITORY_NOT_TRACKED`、`SESSION_REQUIRED`、`CONNECTION_NOT_FOUND`、`SESSION_CHANGED`、`TOKEN_REQUIRED`、`RATE_LIMITED`。
  - `SnapshotStore` 的 `errorMap` 仅记录**仓库级系统/解析错误**（如 `WORKFLOW_INVALID`、`GIT_READ_FAILED`、`LIMIT_EXCEEDED`），调用方私有错误绝不写入共享 `errorMap`。
- **并发刷新串行循环队列与安全合并**：
  - 同一 `sourceKey` 的写入通过 `while (true)` 串行循环围绕 `pendingMap` 协调，杜绝两个以上等待方同时唤醒并竞态写入同一 `repo.git` / `docs.git`：
    1. 若 `pendingMap` 已有在途 `inFlight`：等待其落定（吞掉其拒绝以便判断）；若成功且 `outcome.docStatus === "refreshed"`，直接返回该 `RefreshOutcome`；否则检查 `context.signal.aborted`（已中止则抛错）后进入下一轮循环并**重新检查 `pendingMap`**；
    2. 仅当 `pendingMap` 为空时由当前调用方占位执行 `doRefresh()` 并登记到 `pendingMap`，其余等待方继续排队合并，确保任何时刻每仓库最多 1 个在途 `doRefresh()`，且私有错误或低权限 `preserved-denied` 结果绝不透传给其他用户。

### 2.3 `GitReader` 纯原语与 `SnapshotStore.doRefresh` 双仓解耦编排

`GitReader` 提供以下独立原语：
- `fetchBranch(branch: string, options?: { shallow?: boolean; signal?: AbortSignal }): Promise<string>`：
  - 代码仓传入 `shallow: true`，执行 `git fetch --no-tags --prune --depth=1 origin +refs/heads/${branch}:refs/heads/${branch}`；
  - 文档仓传入 `shallow: false`（默认），拉取完整提交图。
- `readWorkflow(commit: string, integrationBranch: string, maxBytes: number, signal?: AbortSignal): Promise<WorkflowConfig>`：读取并校验 `.spectrail/workflow.json`（`schemaVersion: 2` 且分支一致）。
- `scanTree(source, branch, commit, prefixes, limits, signal?, budget?)`：扫描单仓指定前缀树并批量读取 blob。
- `isAncestor(ancestorCommit: string, headCommit: string, signal?: AbortSignal): Promise<boolean>`：
  - 使用独立退出码检查（`spawn`/低级执行）：退出码 `0` 返回 `true`；退出码 `1` 或缺失提交（`128` 且非 abort/timeout）返回 `false`；若是 `AbortSignal` 取消、超时或进程启动错误则**直接上抛异常**，不盲目吞错。
- `readTrailHistory(commit: string, previous?: { repository: string; branch: string; commit: string; entries: Record<string, TrailHistoryInfo> } | null, options?: { repository: string; branch: string; signal?: AbortSignal }): Promise<TrailHistoryCache>`：见 2.4。

`SnapshotStore.doRefresh` 负责双仓复用与低权限保护编排：

1. 加载 `previous = await this.loadSnapshot()` 及已有 `previousHistory = await this.loadTrailHistoryCache()`。
2. `codeReader.fetchBranch(integrationBranch, { shallow: true })` -> `codeCommit`，调用 `codeReader.readWorkflow(...)` -> `workflow`。
3. 判定代码仓是否可复用 `codeUnchanged`：
   - 条件：`previous` 存在、`previous.scanFingerprint === fp`、`previous.codeCommit === codeCommit`、`previous.specsPath === workflow.specsPath`，且 `previous` 中所有 `source === "code" && doc.readable` 的 blob 文件均存在于 `blobs/`（注意：**不检查 `readable: false` 如 `FILE_TOO_LARGE` 的文件**，因其本来就不写盘）。
4. 打开并抓取文档仓：
   - 尝试 `openDocuments(workflow.documentRepo)` + `docReader.fetchBranch(workflow.documentRepo.branch, { shallow: false })` -> `docCommit`。
   - 若失败且错误码为 `TOKEN_INVALID` / `IDENTITY_CHANGED`：直接抛出。
   - 若因权限/暂不可达失败（其他 `AppError` 或读取失败）：
     - 检查 `previous` 是否已有匹配同一 `(workflow.documentRepo.repository, workflow.documentRepo.branch)` 的有效文档仓数据（`previous.documentStorage.commit && !previous.documentStorage.message`），且 `previous` 中所有 `source === "documents" && doc.readable` 的 blob 文件均存在于 `blobs/` 且 `previousHistory` 匹配该 `commit`：
       - **满足**：置 `docStatus = "preserved-denied"`，保留 `previous` 的文档仓快照、文档列表与 `previousHistory`，**跳过本次 PR 重查**（复用 `previous` 已有 PR 信息，避免低权限 Token 消耗配额或覆写 PR 状态）；
       - **不满足**：置 `docStatus = "unavailable"`，记录 `DOCUMENT_STORAGE` warning 诊断。
5. 判定文档仓是否可复用 `docUnchanged`：
   - 当 `docStatus === "preserved-denied"` 时视为复用；
   - 或当 `docStatus === "refreshed"` 且 `previous` 存在、未降级、`scanFingerprint === fp`、`documentStorage.(repository, branch, commit)` 与当前一致、`previousHistory?.commit === docCommit`、且所有 `source === "documents" && doc.readable` 的 blob 文件均存在于 `blobs/` 时为 `true`。
6. 全未变快速路径：
   - 若 `codeUnchanged && docUnchanged`：
     - 若 `docStatus === "preserved-denied"`：无需重写快照（共享文档数据与 `codeCommit` 均未变），直接返回 `{ snapshot: previous, docStatus }`；
     - 若 `docStatus === "refreshed"`：按既有逻辑重查已登记 PR 状态（PR 有变化则发布新快照，无变化则更新 `checkedAt` 并同步更新热快照缓存），返回 `{ snapshot, docStatus: "refreshed" }`。
7. 增量采集与内存建索引：
   - **预算守恒**：复用一侧文档时，将该侧 `docs.length` 计入 `budget.count`，并将该侧去重后的 `readable` 文档 `bytes` 计入 `budget.totalBytes`（与 `scanTree` 统计口径完全一致），若超限则抛 `LIMIT_EXCEEDED`。
   - **代码仓**：`codeUnchanged` 则复用 `previous` 的 `codeDocuments`（0 `ls-tree` / 0 `cat-file`）；否则调用 `codeReader.scanTree("code", ...)`。
   - **文档仓**：
     - `docUnchanged` 则复用 `previous` 的 `docDocuments` 与 `previousHistory`（0 `ls-tree` / 0 `cat-file` / 0 `git log`）；
     - 若 `docStatus === "refreshed"` 且文档仓变化：调用 `docReader.scanTree("documents", ...)` 与 `docReader.readTrailHistory(docCommit, previousHistory, ...)`。
   - 仅将本次新扫描得到的 `newBlobs` 写入 `blobs/<sha>`。
   - 若 `docUnchanged`（且有文档仓数据）但 `codeCommit` 变化：仅从 `blobs/<sha>` 补读文档仓 `readable && (kind === "markdown" || kind === "json")` 的文本内容（跳过图片 blob），供 `collectRegisteredPrUrls` 与 `indexTrails` 结合最新 `specs` 重算 `specRefs` / `specRelatedTrails`。
   - PR 解析：当 `docStatus === "preserved-denied"` 时不调用 `context.resolvePullRequests`，而是从 `previous.topics[].prs`、`previous.changes[].pr`、`previous.changes[].previousPrs` 还原 `previousPullRequests: Map<string, PullRequestInfo>` 传入 `indexTrails(...)`（避免 `codeCommit` 变化重建索引时把已有 PR 状态重置为 `"unknown"`）；否则调用 `context.resolvePullRequests`。
   - 调用 `await context.beforePublish()` 校验通过后，**先原子写入 `trail-history.json`（仅当 `docStatus === "refreshed"` 且有新历史时），再原子发布 `snapshots/<id>.json` 与 `current.json`**，保证中止或未授权的刷新绝不会提前推进 `trail-history.json`。
   - 清理旧接口：删除已不再使用的 `GitReader.collect` / `CollectedSnapshotData`；在 `Repositories.readLease` 中删除闲置的 `folioStoresV2`，并把 `provider.gitTransport(...)` 延迟到实际刷新路径（`ownerStore`）内调用，避免高频热读路径做无用的 transport 构造。

### 2.4 增量流式 `readTrailHistory` 与 `trail-history.json`

持久化 Schema（权限 `0600`）：

```ts
export type TrailHistoryCache = {
  schemaVersion: 1;
  repository: string;
  branch: string;
  commit: string;
  entries: Record<string, TrailHistoryInfo>;
};
```

- **共享隔离执行器**：在 `GitReader` 抽离 `prepareGitInvocation(args)` 供 `run()`（`execFile`）与 `runStream()`（`spawn`）复用同一套隔离 env 与安全参数。
- **原始 `Buffer` 按 `0x1e` 流式切分**：
  - `runStream` 对每个 `data: Buffer` chunk 直接在字节层用 `buf.indexOf(0x1e, offset)` 切分记录，拼接跨 chunk 剩余字节 `carry: Buffer`，**切出完整记录后再执行 `.toString("utf8")`**（彻底避免中文作者名或路径的多字节 UTF-8 字符被 chunk 边界截断乱码）；进程 `close` 时 flush 最后一条尾部记录。
- **增量合并语义**：
  - `previous` 匹配同一 `(repository, branch)` 且 `isAncestor(previous.commit, commit)` 为 `true`：仅流式跑 `git log --no-merges --format=%x1e%aI%x1f%aN%x1f%aE%x1f --name-only -z ${previous.commit}..${commit}`。
  - 合并规则：以 `previous.entries` 为底表克隆；本次增量范围若触及底表已有 bucket，保持原 `creator` / `createdAt` 不变并去重并入新协作者（保持 `creator` 置首）；若触及底表尚不存在的新 bucket，取增量范围中最早触及它的提交作为 `creator` / `createdAt`。
  - `isAncestor` 返回 `false`（如 force-push）或 `previous` 缺失/损坏：自动回退全量流式扫描 `commit`。
- **显式失败**：移除 `.catch(() => Buffer.alloc(0))`；若 `git log` 非零退出、超时或被取消，直接抛出 `AppError("GIT_READ_FAILED", ...)`，阻断发布残缺快照。

### 2.5 热快照内存缓存（`SnapshotStore`）

- 在 `globalThis` 维护进程内有界热缓存：
  - `folioSnapshotCacheV3: Map<string, Map<string, Snapshot>>`（按 `storeKey -> Map<snapshotId, Snapshot>`，随 `pruneSnapshots` 同步删除淘汰 ID，且在 `loadSnapshot` 每次写入缓存时强制执行每仓库上限 3 份的 FIFO/LRU 淘汰，防止显式 `snapshotId` 读盘撑大内存）；
  - `folioCurrentSnapshotIdV3: Map<string, string>`（按 `storeKey -> currentId`，在 `publishSnapshot` 更新，若 `loadSnapshot` 读盘遇 `ENOENT` 时自动清除并回退读盘）。
- `checkedAt` 原地写盘更新后同步更新 `folioSnapshotCacheV3` 中对应快照对象。
- 不可变约束：`authorizedSnapshot()` 对无文档仓权限的调用方返回浅拷贝新对象，不修改缓存引用。

### 2.6 去重后台刷新与故障切换（`BackgroundRefresher`）

- `noteRepositoryActivity(root, repositoryKey, branch)` 与 `targetKey` 改为 `JSON.stringify([repositoryKey, branch])`（移除 `workspaceId`）。
- 聚合所有工作台的已追踪仓库为按 `targetKey` 去重的 `SharedTarget { id, candidates: Array<{ binding, repository }> }`（每条候选保留各自发现的 `repository` 元信息）；清理过期键时同步清理 `completed`、`activity` 与 `preferredWorkspace`。
- 维护 `preferredWorkspace: Map<string, string>`（`targetKey -> workspaceId`）：
  - 每次刷新将 `preferredWorkspace.get(id)` 排在候选 `candidates` 首位。
  - 遍历候选执行 `readShared(...)` 获取 `RefreshOutcome`：
    - 若 `outcome.docStatus === "refreshed"`：记录 `preferredWorkspace.set(id, binding.workspaceId)` 并结束本目标本轮刷新；
    - 若 `outcome.docStatus !== "refreshed"`：若当前为首选绑定则先 `preferredWorkspace.delete(id)`，若有其他候选则继续尝试下一候选；
    - 若抛出 `isCallerScopedError(error)`：若当前为首选绑定则先 `preferredWorkspace.delete(id)`，记录错误并自动尝试下一候选。

### 2.7 开发机生产常驻托管与 Merlin 反向代理适配

- **集中配置（`scripts/lib/service-config.mjs`）**：
  - 仅暴露 3 个部署级环境变量并做 fail-fast 校验：
    - `OPENFOLIO_HOST`（默认 `"::"`）
    - `OPENFOLIO_PORT`（默认 `11117`，正整数 `1..65535`）
    - `OPENFOLIO_DATA_DIR`（默认 `~/.local/share/open-folio-v2`）
- **双槽构建不污染 Git 工作区**：
  - 在 `apps/web/tsconfig.json` 的 `exclude` 中加入 `.next-service-a` 与 `.next-service-b`，并在根 `.gitignore` 忽略 `.next-service-*/` 与 `tsconfig.service-*.json`。
  - 在 `apps/web/next.config.ts` 中，**仅当** `OPENFOLIO_BUILD_DIR` 匹配受管服务槽位 `/^\.next-service-(a|b)$/` 时，才将 `typescript.tsconfigPath` 指向 `./tsconfig.service-<slot>.json`（避免影响 `.next-e2e` 等其他自定义目录）。由 `service.mjs` 在构建前生成的 `tsconfig.service-<slot>.json` 继承 `./tsconfig.json` 并显式覆写 `"include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next-service-<slot>/types/**/*.ts"]`，彻底隔离陈旧 `.next/types` 冲突且绝不改写 git 跟踪的 `apps/web/tsconfig.json`。
- **运维脚本（`scripts/service.mjs`）与命令**：
  - 根 `package.json`：`service:start`、`service:stop`、`service:restart`、`service:status`、`service:logs`。
  - **直接拉起 `next` 进程（不经 `pnpm exec` 包装）**：使用 `process.execPath` 直接 `spawn` `apps/web/node_modules/next/dist/bin/next`（参数 `["start", "--hostname", host, "--port", String(port)]`，`cwd: apps/web`，`detached: true`，`env` 显式传入 `NODE_ENV: "production"`、`OPENFOLIO_BUILD_DIR: ".next-service-<slot>"`、`OPENFOLIO_DATA_DIR`，stdout/stderr 重定向至 `OPENFOLIO_DATA_DIR/service/service.log`），记录真实进程 PID 与当前槽位（`a` / `b`）至 `OPENFOLIO_DATA_DIR/service/service.json`（权限 `0600`）。
  - **停止与信号**：`stop` 向进程组 `-pid`（回退 `pid`）发送 `SIGTERM`，最多等待 10s，超时发 `SIGKILL` 后**继续轮询直至进程真实退出（`ESRCH`）**才返回（防止重启时偶发 `EADDRINUSE` 或 `writer.lock` 冲突），并清理 `service.json`。
  - **幂等与 `--no-build` 语义**：
    - `service:start`：若已有活跃健康 PID 运行中，直接输出当前状态并退出 `0`（不重复起进程）；默认构建至目标槽位（若带 `--no-build` 则校验槽位已存在后直接启动）。
    - `service:restart`：默认先向**非活跃槽位**执行 `OPENFOLIO_BUILD_DIR=.next-service-<next> pnpm build:web`（构建失败直接非零退出、旧服务 0 中断），构建通过后再停旧启新；若传入 `--no-build`，**继续沿用当前活跃槽位**（绝不切向陈旧/未构建槽位）并直接重启。
  - **双栈探活与早退快败**：启动后轮询 `GET /api/session`（超时 30s）；每次轮询先检查子进程是否已提前退出（退出即刻失败并打印最后 40 行日志）；当 `host === "::"` 时同时校验 `http://[::1]:<port>/api/session` 与 `http://127.0.0.1:<port>/api/session` 均返回 `200`。
- **反向代理头部兼容（`apps/web/src/server/personal-http.ts`）**：
  - 抽离 `isSecureRequest(request)` 统一处理 `url.protocol === "https:" || firstHeaderToken(request, "x-forwarded-proto") === "https"`（消除 `requestOrigin` 与 `cookieHeader` 重复逻辑）。
  - 在 T3 实机通过 Merlin 代理验收时实测 `Host` / `X-Forwarded-Host` / `X-Forwarded-Proto` 实际行为，如有必要补充代理主机头处理并加单测锁定。
- **运维提示词（`AGENTS.md`）**：
  - 明确约定合入 `develop` 后在主工作区执行 `pnpm service:restart` 重建并重启开发机常驻服务，且严禁将 Merlin 公开代理 URL 写入代码、文档或日志。

## 3. 验证策略

- **自动化集成测试（`apps/web/test/`）**：
  - 基于真实本地临时 Git 裸仓构建端到端测试，覆盖：
    1. 双仓解耦（仅代码仓提交跳过文档仓 `scanTree` + `git log`；仅文档仓提交跳过代码仓 `scanTree`；含 `FILE_TOO_LARGE` 不可读文件时仍可正常命中复用）；
    2. 代码仓 `--depth=1` 浅拉取验证；
    3. 流式增量 `readTrailHistory`（含多字节 UTF-8 中文作者名/路径跨 chunk、连续追加提交结果与全量一致、force-push 回退全量、`git log` 失败显式抛错不清空旧历史）；
    4. 多用户共享 `repositories-v3/<sourceKey>` 实例：低权限刷新不覆盖共享文档仓数据、读取时按调用方剥离、跨用户调用方错误不污染共享 `errorMap` 且并发刷新不透传私有错误或低权限跳过结果；
    5. 后台刷新按 `(repoKey, branch)` 去重与基于 `RefreshOutcome.docStatus` 的多绑定故障切换；
    6. 热快照内存缓存（`checkedAt` 更新同步可见、发布新快照自动切换）与多级代理 `x-forwarded-proto` 解析。
- **实机黑盒验收**：
  - 验证 `pnpm service:start` / `status` / `restart`（含构建失败保护旧进程与 `git status` 保持干净）/ `logs` / `stop`，确认 `[::1]:11117`、`127.0.0.1:11117` 与真实 Merlin 代理链路均可正常打开工作台并完成登录写操作，且仓库与日志无公开 URL 泄露。
