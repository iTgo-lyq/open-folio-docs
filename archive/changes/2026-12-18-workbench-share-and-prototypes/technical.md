# 技术方案：恢复工作台与 CLI 只读分享能力并补充系统原型

## 1. 端到端机制与数据流

```mermaid
flowchart LR
  subgraph Workbench["登录态工作台（Trail 详情）"]
    SM["ShareManager 弹层"] -->|"POST /api/share-links<br/>(登录+同源+Revision+双仓读权)"| SL_STORE["OPENFOLIO_DATA_DIR/share-links/<id>.json"]
  end
  subgraph OfflineCLI["SpecTrail CLI（完全离线）"]
    CLI_SHARE["cli share link / create / status"] -->|"openfolioUrl + origin"| LONG["/share?... & /share/agent?..."]
  end
  subgraph PublicShare["匿名只读入口（免登录）"]
    SHORT["/s/<id> & /s/<id>/agent"] --> SL_STORE
    SHORT --> API["/api/shared-trails/... (GET/HEAD)"]
    LONG --> API
    API --> SRC["shared-source.ts: readSharedTarget<br/>遍历已绑定未停追工作台，校验代码仓+文档仓双权"]
    SRC --> REPOS["Repositories.readShared + SnapshotStore"]
    REPOS --> PROJ["shared-trail.ts: projectTrail<br/>单 Trail 白名单投影"]
    PROJ --> WEB_PAGE["SharedTrailPage + PublicShell<br/>复用 TrailDetail & DocumentSheet"]
    PROJ --> AGENT_TXT["agent-share.ts<br/>text/plain Markdown 渲染"]
    SRC --> TFILES["/api/shared-trails/trail-files/[tok]/[snap]/[...path]<br/>共享 server/trail-files.ts 匿名 HTML/静态代理"]
  end
```

## 2. 共享契约、数据模型与路由设计

### 2.1 分享目标与定位模型（`apps/web/src/lib/share-link.ts`、`apps/web/src/lib/shared-trail.ts`）

```ts
export const SHARE_READING_KEYS = ["tdoc", "anchor", "raw"] as const;
export type ShareLocation = Partial<
  Record<(typeof SHARE_READING_KEYS)[number], string>
>;

export type ShareTarget = {
  repository: string;          // 规范 HTTPS 仓库地址，如 https://github.com/owner/repo
  kind: EntityKind;            // "topic" | "change" | "spike"
  trail: string;               // 活跃 <id>、唯一归档简写 <id> 或完整 YYYY-MM-DD-<id>
  integrationBranch?: string;  // 单来源仓库可省略；多集成分支仓库必填
  shortId?: string;            // 22 位 base64url 内容哈希（/s/<id>）
  location?: ShareLocation;    // 仅保留跨快照稳定的阅读定位，不含临时 doc 哈希或个人列表筛选
};
```

- **持久化短链存储（`apps/web/src/server/share-links.ts`）**：
  - 存储目录：`join(dataDirectory(), "share-links")`（`0700`），记录文件 `<shortId>.json`（`0600`），原子临时文件（`flag: "wx"`）+ 硬链接 `link()` 发布；同目标 + 同定位复用同一 22 位 SHA-256 base64url `shortId`。
  - 仅保存 `{ repository, kind, trail, integrationBranch, location? }`，严禁保存凭据、分享者身份或文档正文；属于长期持久数据，独立于可重建仓库缓存，不设过期时间。
- **短链创建收口到鉴权接口 `POST /api/share-links`**：
  - 请求体 Schema：`{ connectionId: uuid, repositoryKey: hex64, repository: httpsUrl, kind: EntityKind, trail: string, integrationBranch?: string, selector?: { repositoryId: string, fullName: string }, location?: ShareLocation }`。
  - 前端 `apps/web/src/components/api.ts` 为 `/api/share-links` 自动附带 `X-OpenFolio-Revision`。
  - 后端显式执行 `requirePersonalOrigin(request)`、设备会话校验与 `current.browserRevision === requestRevision(request)` 核对；随后经 `repos.read(...)` 核验 `ctx.repository.webUrl === repository`、文档仓读权（`!snapshot.documentStorage.message` 且 `assertDocumentsAccess` 通过）与 `projectTrail` 命中目标，再调用 `ShareLinks.prepare(...)` 返回 `{ web: "/s/<id>", agent: "/s/<id>/agent" }`。
  - `ShareManager` 发送 `trail.archived ? trail.dirName : trail.id`，保证已归档链接永久固定、活跃链接归档后仍可自动解析。
- **路由总览**：
  - `GET /share`：`apps/web/src/app/share/page.tsx`（`robots: noindex, nofollow`，`referrer: no-referrer`），从查询参数 `repository`、`kind`（`topic | change | spike`）、`trail` 与可选 `integrationBranch` 及阅读参数恢复目标。
  - `GET /s/[id]`：`apps/web/src/app/s/[id]/page.tsx`（`dynamic = "force-dynamic"`），读取 `ShareLinks.read(id)`（不存在触发 `notFound()`），渲染 `<SharedTrailPage initialTarget={target} />`。
  - `GET|HEAD /share/agent` 与 `GET|HEAD /s/[id]/agent`：分别调用 `sharedResponse(request, ["agent"])` 与 `sharedResponse(request, ["agent", id])`，直接返回 `text/plain; charset=utf-8` Markdown；短链入口禁止通过查询参数改写 `repository`/`kind`/`trail`/`integrationBranch`。
  - `GET|HEAD /api/shared-trails/[...segments]`：
    - `trail`（支持 `?refresh=1`）：返回白名单投影 `SharedTrail & { spacePath }`，其中 `spacePath` 固定为 `/?${new URLSearchParams({ repo: repositoryKey, fullName: r.fullName, integrationBranch: ctx.project.integrationBranch, m: "trails", trail: data.trail.key })}`（不暴露 `repositoryId` 或内部路径）；若缓存无快照或目标为新推送 Trail（`SHARE_SOURCE_UNAVAILABLE` 且未显式带 `snapshot`/`refresh`），自动触发一次共享刷新后重试。
    - `documents/[docId]`（必填 `?snapshot=<uuid>`）：按请求的不可变 `snapshot` 加载并核验双仓读权，校验 `docId` 属于本次投影 `documents` 且为 `markdown | json`，返回 `{ document, body }`；仅当请求的 `snapshot` 已被淘汰（`SNAPSHOT_EXPIRED`）时映射返回 `409 SHARE_VERSION_CHANGED`。
    - `assets/[docId]`（必填 `?snapshot=<uuid>`）：同上按不可变 `snapshot` 校验 `docId` 属于本次投影且为 `image`，返回二进制图片与严格沙箱 CSP。
    - `trail-files/[targetToken]/[snapshot]/[...filePath]`：路径鉴权匿名 bare-Git 静态文件代理，复用抽离的共享模块 `apps/web/src/server/trail-files.ts`（统一 MIME 表与路径段安全校验）。`targetToken` 为 UTF-8 base64url 编码的 `{ r: repository, k: kind, t: trail, b?: integrationBranch }`（上限 1024 字节）；`snapshot` 为 UUID；按请求的不可变 `snapshot` 校验 `readSharedTarget` 与单 Trail 投影，仅允许读取 `${trail.relDir}/${filePath}` 普通 blob（禁 `..`/斜杠穿越/符号链接/目录，单文件 `<= 25 MB`），**仅在此端点**返回 `X-Frame-Options: SAMEORIGIN` + `Content-Security-Policy: frame-ancestors 'self'`（并在 `apps/web/next.config.ts` 全局 `DENY` 负向先行断言中放行 `api/shared-trails/trail-files/`）；其余所有公开分享路由保持 `X-Frame-Options: DENY`，不产生冲突双头。
    - `agent` / `agent/[shortId]`：供 `/share/agent` 与 `/s/[id]/agent` 复用。

### 2.2 匿名来源解析、双仓权限不变量与故障切换（`apps/web/src/server/shared-source.ts`）

- 在 `ProviderRegistry`（`apps/web/src/server/providers/registry.ts`）新增 `parseRepositoryUrl(input)` 方法，供 `shared-source.ts` 按已注册平台解析规范 HTTPS 仓库地址（零硬编码 GitHub）。
- 严格校验 `repository`（仅接收 `https:`、无凭据/端口/查询/片段）、`kind`、`trail`（合法 kebab-case 或 `YYYY-MM-DD-<id>`，`<= 200` 字符）、`integrationBranch`（可选，`validBranchName`）。
- 遍历排序后的 `sessions.repositoryBindings()` 及 `discoveries.knownRepositories(binding.workspaceId)`，跳过 `binding.untrackedRepositories?.[found.key]` 与 `found.repository.archived`（与 `background-refresh.ts` 口径一致），收集匹配候选；省略 `integrationBranch` 且命中多个不同集成分支时返回 `400 SHARE_BRANCH_REQUIRED`。
- 在 `SnapshotStore`（`apps/web/src/server/store.ts`）暴露 `assertDocumentsAccess(snapshot)`（对 `snapshot.documentStorage` 实时调用当前工作台的 `authorizeDocuments` 而不吞错），确保双仓权限闭环：
  - 逐候选执行 `repos.readShared(...)`，核对 `ctx.repository.fullName` 一致；
  - 缓存读取若 `snapshot.documentStorage.message` 非空或 `assertDocumentsAccess(snapshot)` 抛出失权错误（`403`/`404`/`READ_DENIED`/`FORBIDDEN`/`NOT_FOUND`），或主动刷新返回 `outcome.docStatus !== "refreshed"`，均视为该候选工作台缺乏文档仓权限，立即故障切换至下一个已绑定候选工作台；
  - 每次交付前显式执行 `ctx.assertRead()`（代码仓）+ `ctx.store.assertDocumentsAccess(snapshot)`（文档仓），全部候选不可用时返回统一 `404 SHARE_UNAVAILABLE`（绝不以过期缓存延续访问，绝不泄露绑定或账号信息）。
- 所有公开分享响应统一附带：`Cache-Control: no-store`、`X-Content-Type-Options: nosniff`、`Referrer-Policy: no-referrer`、`X-Robots-Tag: noindex, nofollow`。

### 2.3 单 Trail 白名单投影（`apps/web/src/server/shared-trail.ts`）

- `projectTrail(snapshot, kind, trailRef, projectName): SharedTrail`：
  - 严禁透传完整 `Snapshot`；按 `kind` 在 `snapshot.topics | snapshot.changes | snapshot.spikes` 定位单条目标 Trail（完整 `YYYY-MM-DD-<id>` 精确匹配归档目录名；简写 `<id>` 按 `resolveLatestById` 优先活跃、次选待合入、再选最新归档）。
  - 仅投影：
    - 顶层元信息：`snapshotId`、`capturedAt`、`projectName`、`integrationBranch`、`specsPath`、`codeCommit`、`docBranch`、`docCommit`；
    - `trail`：目标单条 `TrailRecord`；
    - `documents`：严格筛选 `d.source === "documents" && d.path.startsWith(trail.relDir + "/")` 且 ID 出现在目标 `trail` 的 `documents` / `assets` / `stateDocumentId` 中的记录；
    - `relatedSummaries`：仅提取与目标 Trail 直接相关的轻量只读摘要 `{ key, kind, id, title, statusLabel }`（覆盖 Change/Spike 的 `topic`/`parent`/`children`/`spikes`/`dependsOn`/`change`，以及 Topic 下直接归属的 Change 与 Spike 列表），使分享概览准确展示关联关系（避免 Topic 误显 `0`）且绝不泄露其他 Trail 正文或完整状态；
    - `linkedPrototypes`：仅投影 `snapshot.prototypes?.trailPrototypes[trail.key] ?? []`。

### 2.4 Agent 文本分享渲染（`apps/web/src/server/agent-share.ts`）

- 适配统一 Trail（`Topic` / `Change` / `Spike`）：
  - 顶部元数据（项目、类型、ID、仓库、集成分支、文档仓分支/提交、快照 ID、采集时间、网页阅读与重新读取绝对链接，使用 `requestOrigin(request)` 构造）；
  - 状态 JSON（`trail.state`）、PR 元信息（`trail.pr` / `trail.prs`）、诊断列表；
  - 第一层文本材料目录（按 `summary.md`、`requirement.md`、`technical.md`、`plan.md`、`acceptance.md`、`overview.md`、`notes.md` 优先排序，附分篇绝对链接）；
  - 正文合计 `<= 512 KiB` 时输出全部第一层 Markdown/JSON 原文（指定 `?document=<relPath>` 或短链 `location.tdoc` 指向文本文件时仅输出该单篇）；超 `512 KiB` 时输出完整目录与分篇链接并明示未内联正文；
  - 合并多篇文档时隔离 Markdown 引用定义与脚注标识符；将文档内指向同 Trail 材料/图片/HTML 的相对链接改写为固定快照的绝对链接（文本 → Agent 分篇链接，图片 → 匿名 `assets` 链接，HTML → 匿名 `trail-files` 链接），范围外引用标注 `#share-reference-unavailable` 并追加说明；
  - 末尾列出 HTML 材料（附匿名 `trail-files` 绝对链接）、图片资源（附匿名 `assets` 绝对链接）与关联原型说明。

### 2.5 前端复用架构（`apps/web/src/components/`）

- **统一 `WorkspaceContext` 扩展（`context.tsx`）**：
  - 导出 `WorkspaceContext`，新增可选字段 `sharing?: boolean`、`spacePath?: string`、`repositoryWebUrl?: string`、`sharedRelations?: SharedTrailRelations`。
  - `SharedProvider`（`shared-context.tsx`）提供投影后的单 Trail `Snapshot`、`sharedRelations`、`readUrl`（将 `"workbench"` 映射到目标作用域的 `trail` URL，确保 `ReadingCache` 缓存作用域不冲突）、`trailFileUrl`（映射到 `/api/shared-trails/trail-files/<targetToken>/<snapshotId>/<filePath><suffix>`）、`refreshVersion`（手动点击同步状态里的「检查更新」时递增，联动全幅 HTML 重载）及仅限 `SHARE_READING_KEYS`（`tdoc`/`anchor`/`raw`）的 URL 导航。
  - **内部链接处理（`SharedProvider.openDocument`）**：点击指向同 Trail 第一层文档的 Markdown 相对链接时，直接切换 `nav({ tdoc: entry.relPath, anchor: anchor || null, raw: null })`（`stateDocumentId` 切至 `tdoc: "__state__"`）；点击同 Trail 子目录图片/附件等非第一层文件时，通过组件本地临时态 `sheetState: { doc, da }` 打开 `DocumentSheet`（不写入短链 `location`），保证分享页内链完全可用且短链零孤儿参数。
- **`TrailDetail` 分享态适配（`trail-detail.tsx`）**：
  - `!sharing` 时在 `<ToolbarSlot side="right">` 渲染 `<ShareManager trail={trail} />`；
  - `sharing === true` 时隐藏左上角「返回 Trails」按钮与 `<ShareManager />`；概览优先消费 `sharedRelations` 渲染只读关联徽章/列表（含 Topic 下子 Change/Spike 列表，点击不触发无权的工作台模块跳转）。
- **`ShareManager`（`share-manager.tsx`）**：
  - 基于 `@open-folio/ui` `Popover`、`Button`、`FieldGroup`、`Field`、`FieldLabel`、`FieldDescription`、`Input`（readOnly）、`Spinner`，点击展开后调用 `POST /api/share-links` 生成并展示「网页链接（`/s/<id>`）」与「Agent 文本链接（`/s/<id>/agent`）」，支持一键复制（含剪贴板降级全选提示）与「打开分享页」。
- **`PublicShell`（`public-shell.tsx`）**：
  - 遵循 `DESIGN.md`：顶部磨砂工具栏展示 `BrandMark`、仓库名（有 `spacePath` 时可点回登录工作台）、`Badge`「只读分享」、`ToolbarSlotContext`、右侧同步状态 `Popover`（含手动「检查更新」）与浅/深色切换按钮，主区域无缝承接 `Reader`（`prose`/`wide`/`canvas`/`bleed`）。

### 2.6 SpecTrail CLI 分享命令与提示（`packages/core`、`packages/cli`、`skills/spec-trail`）

- **`packages/core/src/share.ts`**（零外部依赖，离线纯函数）：
  - `normalizeCodeRepoWebUrl(remoteUrl: string): string | null`：规范化 SSH（`git@host:owner/repo.git`、`ssh://git@host/owner/repo.git`）与 HTTPS（`https://host/owner/repo.git`）为无凭据无 `.git` 后缀的 `https://host/owner/repo`；非受支持格式（如本地 `file://`）返回 `null`。
  - `buildShareLinks({ openfolioUrl, repositoryUrl, integrationBranch, kind, trail, document? })`：
    - 校验 `openfolioUrl`（合法 `http`/`https`，无凭据、无 query/hash；保留子路径部署前缀，如 `https://host/folio` → `/folio/share` 与 `/folio/share/agent`）；
    - 校验 `kind`、`trail`（合法 kebab-case 或 `YYYY-MM-DD-<id>`）及可选 `document`（合法 Trail 第一层文件名：非空、不含 `/`、`\`、控制字符，非 `.` / `..`，与工作台第一层文档索引口径一致）；
    - 返回 `{ webUrl, agentUrl }`（`webUrl` 带 `tdoc`，`agentUrl` 带 `document`）。
  - `tryBuildRepoShareLinks(repoRoot, workflow, target)`：读取 `git remote get-url origin`，成功返回 `{ webUrl, agentUrl }`，若为本地测试仓库或无合法远端则安静返回 `null`。
- **新增独立命令 `cli share link`（`packages/cli/src/commands/share.ts`）**：
  - 纯离线执行（不连 OpenFolio 服务端、不触发远端文档仓同步）。
  - 统一精简参数：`[--id <id>] [--kind <change|topic|spike>] [--doc <filename>] [--json]`（与其余 SpecTrail 命令参数风格完全一致）：
    - 省略 `--id` 时自动从当前分支（`change/<id>` / `topic/<id>` / `spike/<id>`）推导 `kind` 与 `id`；
    - 传入 `--id` 且省略 `--kind` 时，若本地 `.spectrail/docs` 存在唯一匹配类型则自动识别，无法唯一确定时明确报错提示指定 `--kind`。
  - 纯文本输出紧凑展示「网页链接」与「Agent 文本」，`--json` 输出 `{ kind, trail, integrationBranch, repository, webUrl, agentUrl, ...(document ? { document } : {}) }`。
- **现有命令默认输出提示**：
  - `change create`、`topic create`、`spike start`：当 `tryBuildRepoShareLinks` 返回有效链接时，纯文本追加 `- 分享链接：<webUrl>`，JSON 追加 `share: { webUrl, agentUrl }`。
  - `status [id]`：存在 `focusRecord` 且链接可用时，聚焦区块追加 `- 分享链接：<webUrl>`，JSON 在 `focus.share` 返回 `{ webUrl, agentUrl }`。
- **Skill 与 Specs 同步**：
  - 更新 `packages/cli/src/help.ts`、`skills/spec-trail/{SKILL.md,SKILL.zh.md}`、`docs/project/specs/spec-trail/{spec.md,cli-help.zh.md,cli-io.zh.md}`、`docs/project/specs/workbench/spec.md`，运行 `pnpm token-report` 与 `pnpm build:skill`。

### 2.7 补充 OpenFolio 系统原型与 R2 防膨胀登记

- 在 Change 2 核心代码构建完成后，于隔离生产实例运行真实 Chrome 浏览器，对当前 OpenFolio 核心界面按 **PC (`1440×900`) + Mobile (`390×844`) × `light` / `dark`** 实拍截图（登录与账号/Token 管理、我的仓库、Specs 阅读、Trails 关联视图与 4 阶段看板、Trail 详情与全幅 HTML、分享弹层、匿名只读分享页）。
- 所有截图通过 `node .agents/skills/spec-trail/cli.mjs media upload <files...> --scope change/workbench-share-and-prototypes --rm --json` 上传至 R2 对象存储（零二进制图片进入 `.spectrail/docs`），随后在 `.spectrail/docs/prototypes.json` 中分层分组登记（`source: { kind: "url" }`，`viewports.pc` 与 `viewports.mobile` 均配置 `{ light, dark }` 双链接），并附加 1 个 HTML 原型样例节点（指向归档验收报告 `acceptance.html`）。
- 通过 `cli doc publish --scope prototypes` 校验发布，确保零死链、零诊断。

## 3. 故障路径、安全与边界不变量

- **权限与防越权**：
  - 匿名分享绝不接受任意未接入仓库，绝不暴露非目标 Trail、仓库列表、账号/Token/设备信息。
  - 每次分享请求交付前均显式复核代码仓（`ctx.assertRead()`）与文档仓（`ctx.store.assertDocumentsAccess(snapshot)`）双仓读权；失权返回 `403/404 SHARE_UNAVAILABLE` 并清空客户端正文。
  - 固定 `snapshot` 的 `documents`/`assets`/`trail-files` 请求只要对应不可变快照仍保留在 `SnapshotStore` 且双仓权限有效即正常交付，仅快照被淘汰（`SNAPSHOT_EXPIRED`）时返回 `409 SHARE_VERSION_CHANGED`，避免后台 1 分钟刷新中断加载中的 HTML iframe 子资源。
  - `POST /api/share-links` 强制登录会话 + 同源 Origin + `X-OpenFolio-Revision` + 双仓读权，杜绝匿名刷盘 DoS。
- **安全红线**：
  - 严禁将开发机 Merlin 代理 URL 或任何真实 Token/R2 密钥写入代码、测试、文档、Specs、Trail 或 `prototypes.json`。

## 4. 验证策略

- **自动化单测**：
  - `packages/core/test/core.test.mjs` & `packages/cli/test/cli.test.mjs`：覆盖 `normalizeCodeRepoWebUrl`、`buildShareLinks`（含子路径部署前缀与第一层 `--doc` 校验）、`cli share link`（三类 Trail、分支推导、`--doc`、`--json`、异常报错）以及 `change create`/`topic create`/`spike start`/`status <id>` 分享链接输出。
  - `apps/web/test/shares.test.ts`：覆盖 `ShareLinks` 持久化与并发幂等、`POST /api/share-links` 登录/同源/Revision/权限保护、`readSharedTarget` 多工作台双仓权限故障切换（含停追/无文档仓权限跳过）、`projectTrail` 白名单防越权（Topic/Change/Spike 含 Topic 子项摘要）、不可变快照服务与淘汰 409、匿名 `documents`/`assets`/`trail-files` 代理与越界拦截、`X-Frame-Options` 隔离、`renderAgentShare`（全文/单篇/超 512 KiB/链接改写/隔离脚注）。
- **独立白盒评审 + 前端专项评审 + 独立黑盒浏览器验收**：
  - 实测「分享」弹层创建短链、匿名无 Cookie 打开 `/s/<id>` 与 `/share?...`（含全幅 HTML 文档与相对资源、Markdown 内部链接、明暗切换、同步刷新、回工作台链接）、`/s/<id>/agent` 与 `/share/agent?...` 文本返回、以及已登记 `.spectrail/docs/prototypes.json` 在「原型」页多端明暗自动切换效果。
