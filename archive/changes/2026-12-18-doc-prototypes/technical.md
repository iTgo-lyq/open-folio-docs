# Technical Design: doc-prototypes

## 1. 背景与目标

基于已完成的代码重构基线（`change/service-hosting-and-read-perf` 的单仓共享 bare Git 存储 `repositories-v3/<sourceKey>/docs.git` 与按需读取模型），本变更交付三项联动能力：

1. **文档仓原型配置与 CLI 同步**：在文档仓根目录支持 `prototypes.json`（`schemaVersion: 2`）递归树（聚合分组节点 + 叶子原型节点，支持图片、多文件 HTML、外链与 `pc`/`ipad`/`mobile` 视口配置）；在 `workflow.json` 支持可选 `maxTrailSizeMb`（默认 20 MB）；扩展 `cli doc publish --scope prototypes` 校验与发布，并在 Change/Spike 归档、解归档、取消时自动同步或阻断 `prototypes.json` 引用。
2. **Trail 第一层资料约定与 HTML 渲染**：明确 Trail 仅第一层文件作为主资料展示、子目录仅作引用附件；在 `skills/spec-trail/` 补充简短提示；升级 OpenFolio Trail 详情页列出全部第一层文件，并支持 HTML 文档及其子目录相对路径资源直接渲染。
3. **OpenFolio 原型预览工作台与统一静态文件代理**：基于 `docs.git` 实现无工作区检出的路径鉴权静态文件代理（同时服务原型 HTML/图片与 Trail HTML/相对附件）；当文档仓存在 `prototypes.json` 时条件展示第四个主导航位「原型」，提供左侧递归树、分组多状态缩略图总览网格（HTML 采用前端 CSS 缩放 mini `<iframe>`，不做服务端截图）以及单原型多视口预览与来源 Trail 双向跳转。

## 2. 总体架构

```mermaid
flowchart LR
  subgraph DocRepo["文档仓 (.spectrail/docs)"]
    PJ["prototypes.json"]
    T1["changes/&lt;id&gt;/ (第一层文档 + proto/ assets/)"]
    T2["spikes/&lt;id&gt;/ (第一层文档 + proto/ assets/)"]
    TA["archive/{changes,spikes}/YYYY-MM-DD-&lt;id&gt;/"]
  end

  subgraph CLI["SpecTrail Core & CLI"]
    VAL["Schema + 文件存在性 + Trail 体积校验"]
    PUB["cli doc publish --scope prototypes"]
    HOOK["archive / unarchive / cancel 引用同步与删前阻断"]
  end

  subgraph Server["OpenFolio Server (apps/web/src/server)"]
    BARE["repositories-v3/&lt;sourceKey&gt;/docs.git"]
    SCAN["scanTree (第一层全量索引 + allBlobPaths)"]
    IDX["indexTrails + indexPrototypes"]
    PROXY["GET /api/repositories/[key]/trail-files/[ctx]/[snapshot]/[trailScope]/[...filePath]"]
  end

  subgraph Web["OpenFolio Web (apps/web/src/components)"]
    SHELL["Shell (条件第 4 导航位: 原型)"]
    PROTO["Prototypes 页面 (树 + 分组 CSS 缩放 iframe 网格 + 单原型多视口)"]
    TD["TrailDetail (第一层全量资料 + HTML iframe + 关联原型入口)"]
  end

  CLI --> DocRepo
  DocRepo --> BARE
  BARE --> SCAN --> IDX --> SHELL
  IDX --> PROTO
  IDX --> TD
  BARE --> PROXY
  PROXY --> PROTO
  PROXY --> TD
```

## 3. 数据契约设计

### 3.1 `prototypes.json` Schema（`schemaVersion: 2`）

位于文档仓根目录 `.spectrail/docs/prototypes.json`（可选文件）。`packages/core` 与 `apps/web/src/server/schema.ts` 保持严格同构校验（禁止未知字段）：

```ts
export type PrototypeViewportKey = "pc" | "ipad" | "mobile";

export type PrototypeSource =
  | { kind: "change"; id: string } // 活跃 <id> 或归档 YYYY-MM-DD-<id>
  | { kind: "spike"; id: string }  // 活跃 <id> 或归档 YYYY-MM-DD-<id>
  | { kind: "url" };

export interface PrototypeGroupNode {
  id: string;              // 小写 kebab-case，全树全局唯一
  title: string;           // 非空
  description?: string;
  children: PrototypeNode[];
}

export interface PrototypeLeafNode {
  id: string;              // 小写 kebab-case，全树全局唯一
  title: string;           // 非空
  description?: string;
  type: "image" | "html";
  source: PrototypeSource;
  viewports: Partial<Record<PrototypeViewportKey, string>>; // 至少配置一个
}

export type PrototypeNode = PrototypeGroupNode | PrototypeLeafNode;

export interface PrototypesConfig {
  schemaVersion: 2;
  nodes: PrototypeNode[];
}
```

**核心不变量**：
- **节点互斥与递归上限**：每个节点必须严格二选一——分组节点仅含 `children`（禁止 `type`/`source`/`viewports`），叶子节点必含 `type`/`source`/`viewports`（禁止 `children`）。限制最大树深度 `<= 16`、总节点数 `<= 500`，防止极端嵌套导致栈溢出或 UI 卡死。
- **ID 全局唯一**：树中所有分组与叶子节点共享同一 `id` 命名空间，供前端 `?m=prototypes&p=<id>` 唯一寻址。
- **路径与外链约束**：
  - `source.kind === "url"`：禁止 `source.id`；所有已配置视口值必须为合法 `http://` 或 `https://` URL，且禁止包含嵌入凭据（`!u.username && !u.password`，两端校验完全对齐）。
  - `source.kind === "change" | "spike"`：`source.id` 必须为合法 `<id>` 或 `YYYY-MM-DD-<id>`；所有已配置视口值必须满足 `isSafeRelativePath`（无前导 `/`、无 `..`/`.`、无反斜杠、无尾部 `/`），且必须指向具体普通文件（禁止目录与符号链接）。
- **Trail 路径解析规则（CLI 与 OpenFolio 一致）**：
  - 若 `source.id` 符合 `YYYY-MM-DD-<rawId>`：直接定位 `archive/${plural}/${source.id}`。
  - 否则（简写 `<id>`）：优先匹配活跃目录 `${plural}/${id}`；若不存在则查找归档目录 `archive/${plural}/*-${id}`——唯一匹配时解析到该归档目录，多个历史归档同名时报错要求改写为完整 `YYYY-MM-DD-<id>`，零匹配时报 Trail 不存在。

### 3.2 `workflow.json` 扩展

- 新增可选字段 `maxTrailSizeMb?: number`（有限正数，范围 `(0, 500]`，默认 `20`）。
- 同步更新 `packages/core/src/types.ts`、`packages/core/src/schema.ts`、`apps/web/src/lib/model.ts`、`apps/web/src/server/schema.ts`（其 `workflowV2Schema` 使用 `.strict()`，两端边界完全一致）。

## 4. Core、CLI 与 Skill 设计（Slice 1）

### 4.1 `packages/core` 扩展

1. **新增 `packages/core/src/prototypes.ts`**：
   - `validatePrototypesConfig(value: unknown): string[]`：严格结构校验、递归深度/节点数上限、无凭据 URL 校验与全树 ID 唯一性检查。
   - `resolvePrototypeTrailDir(docDir, source)`: 按上述解析规则定位本地 Trail 目录（区分缺失与多归档歧义）。
   - `validatePrototypesFiles(docDir, config): string[]`：逐条校验非 URL 视口路径在本地 `.spectrail/docs` 中存在且 `lstatSync().isFile()`（拒绝目录与符号链接）。
   - `findPrototypeReferencesByRelDir(docDir, kind, targetRelDir)`: 先严格解析并校验 `prototypes.json`（畸形则抛 `GATE_FAILED`），按每个非 URL 叶子节点解析出的实际 `relDir`（或直接匹配对应活跃/归档目录）精确查找引用 `targetRelDir` 的全部叶子节点（用于 `cancel --mode delete` 精确阻断，避免同名历史归档误匹配）。
   - `planPrototypeIdRewrite(docDir, kind, fromId, toId)`: 畸形 `prototypes.json` 直接抛 `GATE_FAILED`；否则计算将 `source.id` 从 `fromId` 改写为 `toId` 的新 JSON 文本及受影响条数（无匹配时返回 `changed: false`）。
   - `checkTrailSizeLimit(docDir, trailRelDir, maxTrailSizeMb)`: 递归统计目录内普通文件总字节数（不跟随符号链接），超限时返回按体积降序排列的前 5 大文件清单与总大小。
2. **扩展 `packages/core/src/scope.ts`**：
   - `ScopeKind = EntityKind | "prototypes"`，`parseScope("prototypes")` 与 `docPathToScope("prototypes.json")` 均映射到 `{ kind: "prototypes", target: "prototypes", id: "prototypes", explicitArchive: false, raw: "prototypes" }`。
   - 统一内部规范节点键助手 `scopeCanonicalKey(s)`（`prototypes` 为 `"prototypes"`，实体为 `${s.kind}/${s.id}`），并在 `scopeMatchesPath` 中对 `scope.kind === "prototypes"` 单独短路返回 `relPath === "prototypes.json"`（避免误查 `KIND_TO_PLURAL`）。
   - `findRelatedDirtyScopes` 关系图补充：先分别从 `HEAD:prototypes.json` 与工作区 `prototypes.json` 按规范实体键（`parseArchiveDirName` 剥离日期前缀后的 `change/<id>` / `spike/<id>`）收集**原始引用签名集合**（含 `leaf.id`、原始 `source.id` 与完整 `viewports` 映射），**比对原始签名集合后再投影**：仅对原始签名确实发生变化（新增、删除、改写归档 ID 或调整视口路径）的实体建立 `"prototypes"` ↔ `change/<id>` / `spike/<id>` 边，既防止 `prototypes.json` 成为全局 BFS 枢纽，也杜绝漏检 ID 归档改写或视口路径修改。
3. **扩展 `packages/core/src/publish.ts`**：
   - `PublishDocOptions` 与 `autoCommitAndPush`、`moveAndPublishTrail` 均新增可选 `maxTrailSizeMb?: number`（默认 `20`），确保 `doc publish`、`change archive` 与解归档回流使用同一仓库配置上限。
   - `validateDocJsonFile` 识别根路径 `prototypes.json`，执行 `validatePrototypesConfig` + `validatePrototypesFiles`。
   - 当 `"prototypes.json"` 属于本次 `matchedPaths` 时校验工作区 `prototypes.json`；当 `"prototypes.json"` **不属于** `matchedPaths` 但本次发布（或 `rebaseOntoRemote` 变基后的 `touched` 路径集合）涉及 `changes/`、`spikes/`、`archive/` 变更时，仅读取 **`HEAD:prototypes.json`**（已提交基线）针对当前工作区校验 `validatePrototypesFiles`，避免无关本地半成品 `prototypes.json` 误阻断其他 Trail 发布。
   - 发布前（以及 `rebaseOntoRemote` 变基后针对 `touched` 命中的现存 Trail）对每个现存 Trail 目录执行 `checkTrailSizeLimit`，超限以 `GATE_FAILED` 拦截并列出最大文件。
   - `moveAndPublishTrail` 新增可选 `extraFileRewrites?: Array<{ relPath: string; originalContent: string; nextContent: string }>`：在移动 Trail 前统一校验目标文件无预先未提交脏改，将所有改写路径加入 `explicitPrefixes`（并在 `scopes` 中补充对应 `prototypes` scope），在同一 doc-repo commit 中原子提交；回滚阶段按 `getDirtyEntries(docDir)` 逐项判断，仅回滚尚未提交的目录移动与附加文件改写（包括移动前写入失败的回滚，且绝不误回滚已 commit 但 `push` 失败的本地提交）。

### 4.2 `packages/cli` 同步钩子

- **畸形 `prototypes.json` 诚实失败**：凡存在 `.spectrail/docs/prototypes.json` 但 JSON 或 Schema 非法时，`findPrototypeReferencesByRelDir` / `planPrototypeIdRewrite` 均直接抛出 `GATE_FAILED` 阻断操作，绝不静默当成「无引用」放行。
- **`cli doc publish`**：透传 `ctx.workflow.maxTrailSizeMb`；`--scope` 文档与校验支持 `prototypes`（支持逗号组合如 `change/foo,prototypes`）。不新增 `cli prototype` 命令组。
- **`cli change archive`**：若 `prototypes.json` 存在匹配活跃 `{ kind: "change", id }` 的引用，先校验 `prototypes.json` 合法且本地无未提交脏改，再通过 `moveAndPublishTrail`（透传 `ctx.workflow.maxTrailSizeMb` 与 `extraFileRewrites`）在同一次归档 commit 中自动改写为 `YYYY-MM-DD-<id>`。
- **`cli change stage`（解归档回流）**：**在调用远端 `runtime.platform.setPrDraft(prUrl, true)` 之前**，先完成 `prototypes.json` 合法性/脏改检查、`validatePrototypesFiles`（针对即将恢复的目录状态）与目标 Trail `checkTrailSizeLimit` 门禁校验，避免任何前置门禁失败导致 PR 已被提前切回草稿；随后通过 `moveAndPublishTrail`（透传 `ctx.workflow.maxTrailSizeMb` 与 `extraFileRewrites`）在同一次解归档 commit 中自动将 `rec.dirName` 改写回 `<id>`。
- **`cli spike archive` 与 `cli change cancel --mode keep`**：沿用现有 CLI 约定（本地落盘、交由后续 `cli doc publish` 统一发布）：移动目录前先校验 `prototypes.json` 合法性；若活跃目录移动至 `archive/.../<archiveDirName>` 且存在匹配活跃引用，本地同步改写为归档全名 `YYYY-MM-DD-<id>`（若 `cancel --mode keep` 处理已归档项，仅当 `resolvePrototypeTrailDir` 确实解析到 `rec.relDir` 时才将简写 `<id>` 规范为 `rec.dirName`），并在输出提示发布时附带 `--scope ...,prototypes`（同时 `findRelatedDirtyScopes` 的签名差异边会自动拦防漏提）。
- **`cli change cancel --mode delete`**：在触发远端 `getPrState()` 检查前，先离线调用 `findPrototypeReferencesByRelDir(docDir, "change", rec.relDir)`，若仍存在引用则立即以 `GATE_FAILED` 阻断并列出关联原型 ID。

### 4.3 `skills/spec-trail/` 更新

- 在 `skills/spec-trail/SKILL.md` 的 `## Trail Material Conventions` 与 `skills/spec-trail/SKILL.zh.md` 的 `## Trail 资料约定` 中各补充 1 句精炼约束：仅 Trail 第一层文件会被作为主资料展示，子目录（如 `assets/`、`proto/`）仅用于引用附件与静态资源，避免将关键阅读文档藏入深层目录。
- 不向通用 `SKILL.md` 写入 OpenFolio 原型配置细节；修改后运行 `pnpm build:skill` 与 `pnpm token-report` 记录精确 `o200k_base` token 变化。

## 5. OpenFolio 服务端设计（Slice 2）

### 5.1 统一路径鉴权静态文件代理（Bare Git 直读）

**路由形态**（复用现有 catch-all 路由 `apps/web/src/app/api/repositories/[key]/[...segments]/route.ts`）：

```
GET|HEAD /api/repositories/[key]/trail-files/[ctx]/[snapshot]/[trailScope]/[...filePath]
```

- **`[ctx]`**：UTF-8 安全 `base64url` 编码（严格校验 `/^[A-Za-z0-9_-]+$/`）的紧凑 JSON `{ c: connectionId, b?: integrationBranch, r?: repositoryId, f?: fullName }`（总长度上限 `1024` 字节，单字段严格沿用现有校验：`c` UUID、`b` `validBranchName`、`r` ≤128、`f` ≤256，且 `r` 与 `f` 必须成对出现否则返回 `400 INVALID_PARAMETER`；前端使用 `TextEncoder` 编码，避免非 ASCII 仓库名导致 `btoa` 异常）。把连接与仓库上下文放进 URL 路径段而非 query string，确保 HTML 内部所有相对路径请求（`<script type="module" src="./app.js">`、`<link href="./style.css">`、`<img src="../assets/logo.png">`、`fetch("./data.json")`）天然继承鉴权与快照上下文，零 HTML 重写。
- **`[snapshot]`**：UUID 格式快照 ID，锁定读取的 `documentStorage.commit`。
- **`[trailScope]`**：显式编码 Trail 目录根（避免 `%2F` 代理歧义，并将可访问范围严格收敛在合法 Trail 目录命名空间内，阻断对文档仓根目录 `prototypes.json`、`.git` 等非 Trail 路径的探测）：
  - 活跃 Trail：`^(topics|changes|spikes)~([a-z0-9]+(?:-[a-z0-9]+)*)$` → `${kindDir}/${id}`
  - 归档 Trail：`^archive~(topics|changes|spikes)~(\d{4}-\d{2}-\d{2}-[a-z0-9]+(?:-[a-z0-9]+)*)$` → `archive/${kindDir}/${dirName}`
  - 任意非法 `[trailScope]` 或含 `..`/`.`/空段的路径均返回 `400 INVALID_PARAMETER`。
- **`[...filePath]`**：非空相对路径段，逐段严格拒绝空串、`.`、`..`、`/`（防范 Next.js 对 `%2F` URL 解码后的单段穿越如 `..%2F..%2Fprototypes.json`）、反斜杠与控制字符。
- **鉴权与纯只读 Bare Git 读取链路**：
  1. `repositoryResponse` 在分支首部识别 `segments[0] === "trail-files"`，仅允许 `GET`/`HEAD`，解码 `[ctx]` 后调用 `service.read(...)` 完成设备会话、连接与代码仓读权限校验。
  2. 调用 `store.readTrailFile(snapshotId, fullDocPath, signal)`：加载 `snapshot`（不存在或已过期按现有 `loadSnapshot` 行为抛出 `410 SNAPSHOT_EXPIRED`）→ **严格调用 `authorizeDocuments(snapshot.documentStorage)`**（无文档仓权限时直接返回 `403`/`404`，不走 `withoutDocuments` 降级）→ 校验 `documentStorage.commit` 合法（不可用返回 `404`）→ 调用 `apps/web/src/server/git.ts` 新增的纯只读函数 **`readBareBlob(join(this.directory(), "docs.git"), commit, fullDocPath, MAX_TRAIL_FILE_BYTES, signal)`**（`HEAD` 请求仅执行元数据存在性检查，跳过 `cat-file` 内容读取）。
  3. **`readBareBlob` 实现约束**：绝不复用 `new GitReader(..., "file://local")`（避免 `prepareGitInvocation` 覆写 `docs.git/config` 引发与 `fetchBranch` 并发损坏），也不为本地只读请求创建 `mkdtemp` 临时目录；校验 `commit` 符合 `/^[a-f0-9]{40,64}$/` 后，在最小隔离只读环境中（`GIT_CONFIG_NOSYSTEM=1`、`GIT_CONFIG_SYSTEM=/dev/null`、`GIT_CONFIG_GLOBAL=/dev/null`、`GIT_NO_REPLACE_OBJECTS=1`、`GIT_ATTR_NOSYSTEM=1`、`GIT_TERMINAL_PROMPT=0`，附带 `-c protocol.allow=never -c core.hooksPath=/dev/null -c gc.auto=0 -c maintenance.auto=false --literal-pathspecs`）运行 `git -C <gitDir> ls-tree -l -z <commit> -- <path>`（校验 `entry.type === "blob"`、`mode` 为 `100644`/`100755`；若 `size > MAX_TRAIL_FILE_BYTES` = `25 MB` 保留抛出 `422 LIMIT_EXCEEDED`），再通过 `spawn` 流式执行 `git -C <gitDir> cat-file blob <sha>` 收集字节（带严格上限计数，避开 Node `execFile` 默认 1 MB `maxBuffer` 限制）；缺失仓库/提交/对象统一映射为 `404 NOT_FOUND`（而非 `503`）。
  4. 依据扩展名返回准确 `Content-Type`（覆盖 `.html/.htm`、`.js/.mjs`、`.css`、`.json/.map`、`.svg`、`.png/.jpg/.jpeg/.gif/.webp/.avif/.ico`、`.woff/.woff2/.ttf/.otf`、`.txt/.md/.xml`，其余降级 `application/octet-stream`）。
  5. 由 `repository-api.ts` 统一作为单一响应头设置点，返回 `...privateHeaders`（`Cache-Control: private, no-store`、`X-Content-Type-Options: nosniff`）、`X-Frame-Options: SAMEORIGIN`、`Content-Security-Policy: frame-ancestors 'self'`（按需求不对可信 HTML 施加 `sandbox` 或脚本限制）。
- **`apps/web/next.config.ts`**：仅将全局 `X-Frame-Options: DENY` 的排除正则更新为 `/((?!diagram-renderer$|api/repositories/[^/]+/trail-files/).*)`，不在 `next.config.ts` 中重复配置 `SAMEORIGIN`（由 `repository-api.ts` 单一设置，避免重复响应头冲突；在 Task 2 的 `next build` 与测试中验证无冲突 `DENY`）。

### 5.2 Trail 第一层全量索引与 `prototypes.json` 索引

- **升级 `scanFingerprint`**：由 `"spectrail-v2-scan-1"` 升至 `"spectrail-v2-scan-2"`，确保已有缓存自动重扫并产出新结构。
- **扩展 `DocumentRef["kind"]`**：`"markdown" | "json" | "image" | "html" | "unsupported"`。
- **抽离共享路径解析工具**：在 `apps/web/src/lib/model.ts` 抽离纯函数 `parseTrailDocPath(docPath)`，供 `git.ts`、`trails.ts`、`prototypes.ts` 与 `reading-document.tsx` 共用，杜绝四处路径切分漂移，并排除 `changes/README.md` 等非 Trail 根文件被误判。
- **扩展 `GitReader.scanTree`**：
  - 返回 `allBlobPaths: Set<string>`（单次 `ls-tree -r` 扫描到的全部常规 blob 路径，零额外 Git 子进程，供 `indexPrototypes` 做 $O(1)$ 文件存在性校验）。
  - 在 `store.ts` 调用 `docReader.scanTree` 时将前缀扩展为 `["topics", "changes", "spikes", "archive", "prototypes.json"]`。
  - 当 `source === "documents"`：
    - 根目录 `prototypes.json` 按 `json` 读入 `blobs`。
    - Trail **第一层文件**（由 `parseTrailDocPath` 解析且 `!relPath.includes("/")`）：`.md` / `.json` / 图片按原有规则读入 `blobs`；`.html`/`.htm` 记为 `kind: "html"`, `mime: "text/html; charset=utf-8"`（**不进入 `blobSizes`/`tracker.totalBytes`、不落盘 `blobs/`**，由 `trail-files` 从 `docs.git` 直读；仅当 `entry.size <= MAX_TRAIL_FILE_BYTES` 时记 `readable: true`，超限时记 `readable: false` 并附 `FILE_TOO_LARGE` 诊断）；其他任意扩展名记为 `kind: "unsupported"`, `readable: false`（仅元数据，不读 blob）。在 `DocumentRef` 组装循环中，`html` 与 `unsupported` 均在 `blobs.get(entry.sha)` 判断之前完成构造。
    - Trail **子目录文件**（`relPath.includes("/")`）：仅图片继续索引为 `kind: "image"` 供原有「截图与资源」画廊使用；子目录 `.js`/`.css`/`.html`/字体等不进入 `documents` 与 `blobs/`，仅记录于 `allBlobPaths` 并由 `trail-files` 按需读取。
  - `hasReadableBlobs` 与 `accountReusedBudget` 仅对落盘到 `blobs/` 的类型（`markdown` / `json` / `image`）检查磁盘文件与计入缓存字节预算（`tracker.count` 保持一致计数），保证 `docUnchanged` 快路径持续生效。
  - `SnapshotStore.document(docId, snapshotId)` 在读取 `blobs/<sha>` 前先校验 `document.kind`：若为 `"html"` 或 `"unsupported"` 直接抛出 `400 DOCUMENT_UNREADABLE`（避免无落盘 blob 触发误导性的 `410 BLOB_MISSING`）。
- **扩展 `indexTrails`（`apps/web/src/server/trails.ts`）**：
  - `trail.documents` **严格仅收录第一层文件**（`!relPath.includes("/")`，排除 `change.json`/`topic.json`/`spike.json`），包括 `.md`、`.html`/`.htm`、`.json`、**第一层图片**（与 `trail.assets` 并行收录而非互斥）与 `unsupported` 文件。
  - `DOC_PRIORITY.change` 更新为 `["summary.md", "requirement.md", "technical.md", "plan.md", "acceptance.md", "acceptance.html", "execution.md", "review.md", "research.md"]`；`spike` 更新为 `["summary.md", "notes.md"]`。
  - `trail.assets` 继续收录 Trail 下全部可读图片（含子目录）以兼容「截图与资源」画廊。
- **新增 `indexPrototypes`（`apps/web/src/server/prototypes.ts`）**：
  - 在 `store.ts` `doRefresh` 中执行（当 `docUnchanged` 且存在 `previous` 时直接复用 `previous.prototypes`，零额外开销；在 `withoutDocuments` 中置 `prototypes: undefined`，确保无文档仓权限调用方不泄露原型数据）。
  - 解析 `prototypes.json`，构建 `PrototypesIndex` 挂在 `Snapshot.prototypes?: PrototypesIndex`：
    - 若文档仓不存在 `prototypes.json`：`snapshot.prototypes = undefined`。
    - 若存在但体积超限（`!prototypesDoc.readable`）或 JSON/Schema 非法：仍返回 `snapshot.prototypes = { schemaVersion: 2, nodes: [], trailPrototypes: {}, diagnostics }`，使 UI 可展示清晰诊断提示。
    - 合法时递归解析每个叶子节点：填充 `trailKey`、`trailRelDir`、`trailTitle`、`trailArchived`、`viewportIssues`（校验每个非 URL 视口路径是否存在于 `allDocBlobPaths`），同时生成反向索引 `trailPrototypes: Record<string, TrailPrototypeRef[]>` 供 Trail 概览快捷跳转。

## 6. OpenFolio 前端设计（Slice 3）

### 6.1 条件第四主导航位与 URL 状态

- `Module` 扩展为 `"home" | "specs" | "trails" | "prototypes" | "connections"`。
- `Shell` 根据 `Boolean(data?.prototypes)` 条件构造导航列表：存在 `prototypes.json` 时展示 4 项（`我的仓库` / `Specs` / `Trails` / `原型`，图标 `Layers`），覆盖桌面展开侧栏、收起态浮动胶囊、移动端底部浮动胶囊（移动端 4 项微调每项宽度避免溢出）；无 `prototypes.json` 时严格保持原有 3 项。
- 同步更新 `Shell` 中的 `reading` 判断（`module === "specs" || module === "trails" || module === "prototypes"`）以及 `SyncStatus` 的文档仓同步展示条件，确保原型页在收起侧栏/移动端拥有仓库切换器与同步刷新按钮。
- `WorkspaceContext` 新增：
  - `trailFileUrl(trailRelDir: string, relFilePath: string): string`：构造路径鉴权 URL（UTF-8 安全 `TextEncoder` + `base64url` 编码 `[ctx]`、`~` 编码 `[trailScope]`、逐段 `encodeURIComponent` 文件路径）。
  - `openPrototype(prototypeId: string)`：切换至 `?m=prototypes&p=<prototypeId>` 并清理 `trail/tdoc/s/doc/da/anchor/raw/vp`；同步在 `openTrail` 中清理 `p/vp`。
- URL 参数：`m=prototypes`、`p=<nodeId>`、`vp=pc|ipad|mobile`。区分 `!data`（加载/错误态）与 `data && !data.prototypes`（无 `prototypes.json` 空态并引导跳转 Specs / Trails）。切换仓库时清理 `p` 与 `vp` 参数。

### 6.2 原型浏览页面（`apps/web/src/components/prototypes.tsx` + `reader.tsx` 扩展）

严格遵循 `DESIGN.md`（暖石窗口壳 + 纯白圆角画布 + `0.5px` 细线 + 陶土主色仅用于选中态与主操作，复用 `@open-folio/ui` 原语）：

- **`Reader` 画布模式扩展（`apps/web/src/components/reader.tsx`）**：新增可选 `layout?: "prose" | "wide" | "canvas"`（默认按原 `wide` 映射到 `"prose"`/`"wide"`；`"canvas"` 模式解除 `max-w-[1040px]` 上限并采用紧凑画布内边距以支撑 PC 满宽原型与 Trail 宽幅 HTML）与 `readingControls?: boolean`（默认 `true`，原型页与 HTML/图片视图传 `false` 隐藏无效的字号设置按钮）。
- **左侧递归目录树**：分组节点支持折叠/展开（`localStorage` 持久化）且点击分组名称选中该分组进入多状态总览网格；叶子节点显示类型图标（图片/HTML）与标题；支持超长截断 `OverflowTooltip`。
- **分组多状态总览视图**：
  - 顶部显示分组标题、描述与直属子原型数量；若包含子分组则提供紧凑子分组入口行，下方以自适应网格展示直属子原型卡片。
  - **缩略图渲染**：自动选择首个已配置视口（优先 `pc` → `ipad` → `mobile`）。本地 `type: "image"` 与 `type: "html"` 原型**统一通过 `trailFileUrl` 加载**（兼容至 25 MB 无需查询 `documentId`；外链原型校验无凭据 `http/https` URL 后直连）。图片类型直接渲染 `<img>`；**HTML 类型采用前端 CSS 缩放 mini `<iframe>`**（带 `referrerPolicy="no-referrer"` 与 `loading="lazy"`，通过 `ResizeObserver` 监听卡片预览区宽度 `W`，内嵌逻辑宽度 `1280px` / `820px` / `390px` 的 `<iframe>` 并施加 `transform: scale(W / logicalWidth)`、`transform-origin: top left` 与 `pointer-events: none`，加载期间显示占位骨架，不做服务端截图）。
  - 卡片底部展示标题、类型 Badge、已配置视口标签，整卡可点击进入单原型预览。
- **单原型详情视图**：
  - 头部展示标题、描述、来源标识及「查看来源 Trail」跳转按钮（非 URL 原型调用 `openTrail`）；操作栏提供 `ToggleGroup` 仅列出该原型已配置视口（`PC` / `iPad` / `手机`）、HTML 刷新按钮、图片放大预览（复用 `DocumentImage`）以及「在新标签页打开」链接。
  - 预览舞台：`pc` 满宽展示，`ipad` 居中 `820px` 视口框，`mobile` 居中 `390px` 视口框；本地图片与 HTML 均走 `trailFileUrl`，HTML 通过无 `sandbox` 且带 `referrerPolicy="no-referrer"` 的 `<iframe>` 加载（外链校验无凭据 `http/https` 后加载）；配置缺失或目标文件不存在时展示 `Alert variant="warning"` 诊断信息。

### 6.3 Trail 详情页与 Markdown 链接预览升级（`context.tsx`、`trail-detail.tsx`、`reading-document.tsx`）

- 左侧资料清单展示全部第一层文件（按文件类型区分图标：`markdown` / `html` / `json` / `image` / `unsupported`）。
- **集中式 `useDocument` 保护**：在 `useDocument`（`apps/web/src/components/context.tsx`）内部直接校验目标 `DocumentRef.kind`，当 `kind !== "markdown" && kind !== "json"` 时跳过 `cache.watch` 与 `cache.readDocument` 并重置为空态；同时在 `TrailDetail` 与 `DocumentSheet` 按类型分流，`Reader` 的 `ready` 属性对 `html`/`image`/`unsupported` 置为 `true`（避免 `value` 恒空阻塞滚动恢复）。
- 选中 `kind === "html"` 时，在画布模式（`layout="canvas"`, `readingControls={false}`）渲染工具栏（文件名、重载、「在新标签页打开」）+ 全高无 `sandbox` 且带 `referrerPolicy="no-referrer"` 的 `<iframe>`（`src={trailFileUrl(trail.relDir, entry.relPath)}`），无缝加载同 Trail 子目录相对资源（若 `readable === false` 则展示体积超限提示）。
- 选中第一层 `kind === "image"` 时，通过 `trailFileUrl(trail.relDir, entry.relPath)` 展示大图预览（复用 `DocumentImage`，兼容至 25 MB 不受 5 MB 缓存上限限制）。
- 选中 `kind === "unsupported"` 时，展示清晰不可在线预览提示（含文件名与字节大小）。
- **`DocumentSheet` 兼容 Trail HTML 与不可预览链接**：当 Markdown 正文内链接指向 Trail 顶层 `.html` 文件（如 `[验收报告](./acceptance.html)`）并触发 `openDocument(docId)` 时，`DocumentSheet`（`apps/web/src/components/reading-document.tsx`）先检查 `doc.readable`（不可读时展示超限诊断），可读时通过 `parseTrailDocPath` 解析所属 Trail 路径并在 Sheet 内渲染 `trailFileUrl` `<iframe>`（带 `referrerPolicy="no-referrer"` 及「在新标签页打开」按钮）；指向 `unsupported` 文件时展示清晰不可预览提示，均不调用 `/documents/[id]`。
- `TrailOverview` 新增「关联原型」区块：若 `data.prototypes?.trailPrototypes[trail.key]` 非空，列出引用当前 Trail 的原型入口，点击直接跳转对应原型详情。

## 7. 边界情况与风险控制

1. **路径安全与非 Trail 目录隔离**：`trailScope` 将代理可读空间严格限定在合法 Trail 目录命名空间内，阻断对文档仓根目录 `prototypes.json`、`.git` 等非 Trail 路径的访问；`filePath` 逐段拒绝 `..`/`.`，纯只读 `readBareBlob` 限定普通 blob（`100644`/`100755`），杜绝符号链接与目录读取。
2. **多用户权限隔离与并发只读安全**：`trail-files` 每次请求严格校验设备会话、代码仓读权限与文档仓读权限（无文档仓权限返回 `403`/`404`）；`readBareBlob` 不读写 `docs.git/config`，与并发 `fetchBranch` 完全隔离；`withoutDocuments` 隐藏 `prototypes` 索引；`private, no-store` 防止权限撤销后命中缓存。
3. **`prototypes.json` 归档并发与脏改**：`change archive` / 解归档前若 `prototypes.json` 已有未提交本地修改且需要自动改写，提前阻断并提示先发布 `prototypes`，避免把无关修改混入归档提交。
4. **同名历史归档歧义**：简写 `source.id` 命中多条归档目录时显式报错提示填写 `YYYY-MM-DD-<id>`，绝不静默选错版本。
5. **HTML 缩略图性能**：分组视图仅渲染当前选中分组的直属子原型卡片，且给 mini `<iframe>` 设置 `loading="lazy"` 与加载状态，避免深层整树同时拉起大量 iframe。

## 8. 测试与验收策略

- **Core / CLI 单元测试**（保留核心高价值回归测试）：
  - `prototypes.json` schema 校验（嵌套分组、互斥校验、全局 ID 唯一、URL/相对路径合法性、目录/不存在文件拦截）。
  - `workflow.json` `maxTrailSizeMb` 校验与 `doc publish` 超限拦截。
  - `doc publish --scope prototypes`、`change archive` / 解归档 / `spike archive` / `change cancel --mode keep` 引用改写，以及 `change cancel --mode delete` 删前阻断。
- **OpenFolio 服务端测试**：
  - `scanTree` + `indexTrails` 第一层全量索引（含 `.html` 与 `unsupported`，排除子目录 `.js/.css` 混入主列表）与 `indexPrototypes` 校验。
  - `trail-files` 静态代理：相对路径 HTML + JS + CSS + 子目录图片读取、权限隔离（无文档仓权限 403/404）、路径穿越与目录/符号链接拦截、`X-Frame-Options: SAMEORIGIN`。
- **端到端黑盒验收**：启动真实 OpenFolio 服务与含多文件 HTML/图片原型及 Trail HTML 的测试文档仓，在真实浏览器中端到端核验条件 4 导航位、递归树、分组 CSS 缩放 iframe 网格、单原型多视口、Trail 第一层资料与 HTML 相对资源加载、权限与越界拦截，输出 `acceptance.html` 报告。
