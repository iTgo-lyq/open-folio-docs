# 技术方案：Markdown 支持外部 HTTPS 图片渲染与原型模块匿名分享

## 1. 端到端机制与数据流

```mermaid
flowchart LR
  subgraph Authenticated["登录工作台"]
    PUI["Prototypes 页 (组/叶)"] -->|"POST /api/share-links (kind=prototypes)"| API_CREATE["share-api: createShareLinkResponse"]
    API_CREATE -->|"校验会话/Origin/Revision/双仓权/节点存在"| STORE_SL["ShareLinks (share-links/<id>.json)"]
  end

  subgraph Anonymous["匿名只读访客"]
    VISIT["GET /s/<shortId>"] -->|"ShareLinks.read(id)"| ROUTER{"target.kind?"}
    ROUTER -->|"topic/change/spike"| TRAIL_PAGE["SharedTrailPage"]
    ROUTER -->|"prototypes"| PROTO_PAGE["SharedPrototypesPage"]
    PROTO_PAGE -->|"GET /api/shared-prototypes/index?shortId=..."| API_IDX["sharedPrototypesResponse (index)"]
    PROTO_PAGE -->|"HTML/Image iframe & img"| API_FILE["GET /api/shared-prototypes/trail-files/<shortId>/<snap>/<leafId>/<...path>"]
    API_IDX -->|"readSharedTarget (双仓鉴权 + 凭据故障切换)"| PROJ["projectPrototypes (白名单脱敏)"]
    API_FILE -->|"readSharedTarget + snapshotId + leafId 映射"| BLOB["store.readTrailFile (bare docs.git)"]
  end
```

### 1.1 Markdown 外部 HTTPS 图片渲染
- **URL 校验（`apps/web/src/lib/markdown.ts`）**：新增 `resolveExternalHttpsImageUrl(raw: string): string | undefined`：
  - 仅当 `new URL(raw)` 解析成功、`url.protocol === "https:"` 且 `!url.username && !url.password` 时返回 `url.href`，否则返回 `undefined`。
  - 拒绝 `http:`、`data:`、`blob:`、`javascript:`、协议相对 `//...` 及含凭据 URL。
- **图片组件与失败降级（`apps/web/src/components/document.tsx`）**：
  - `DocumentImage` 增加可选 `referrerPolicy?: React.HTMLAttributeReferrerPolicy`（默认 `"no-referrer"`）；用 `failedSrc: string | null` 记录加载失败的 `src`，渲染期派生 `const failed = failedSrc === src`（避免 `useEffect` 同步镜像状态）。当 `failed` 为真时必须渲染**行内短语元素** `<span>`（而非块级 `<div>`，因为 `MarkdownImage` 位于 `<p>` 或 `<a>` 内）展示降级提示（`图片加载失败：${alt || "无法加载图片"}`）；正常加载时保留点击打开 Lightbox 缩放能力（若处于链接内则保持链接语义）。
  - `MarkdownImage` 顺序解析：
    1. 若 `resolveDocumentLink` 判定为 `internal`，按原有逻辑在 `ctx.data.documents` 匹配同 `source`/`branch`/`commit` 且 `kind === "image" && readable` 的仓库图片；
    2. 否则调用 `resolveExternalHttpsImageUrl(src)`，命中后渲染 `<DocumentImage alt={alt ?? ""} loading="lazy" src={externalUrl} referrerPolicy="no-referrer" />`；
    3. 均未命中时渲染提示：`图片未预览：${alt || "仅支持同提交仓库图片或外部 HTTPS 图片"}`。
- **范围覆盖**：工作台 Specs、Trail 文档、`DocumentSheet` 与匿名 Trail 分享页共用 `Markdown` / `DocumentImage`，一次性全覆盖；`agent-share.ts` 原有 `link.kind !== "external"` 逻辑已保留外部 HTTPS 图片 URL。

## 2. 共享契约、数据模型与兼容边界

### 2.1 `ShareTarget` 判别联合与短链持久化
- **`apps/web/src/lib/share-link.ts`**：
  ```ts
  export const PROTOTYPE_SHARE_READING_KEYS = ["p", "vp"] as const;
  export type PrototypeShareLocation = {
    p?: string;
    vp?: PrototypeViewportKey;
  };

  export type TrailShareTarget = {
    repository: string;
    kind: EntityKind;
    trail: string;
    integrationBranch?: string;
    shortId?: string;
    location?: ShareLocation;
  };

  export type PrototypeShareTarget = {
    repository: string;
    kind: "prototypes";
    integrationBranch?: string;
    shortId?: string;
    location?: PrototypeShareLocation;
  };

  export type ShareTarget = TrailShareTarget | PrototypeShareTarget;
  ```
  - 提供类型守卫 `isPrototypeShareTarget` / `isTrailShareTarget`，并将 Trail 专用辅助函数与组件（`shareParams`、`agentSharePath`、`sharedReadUrl`、`sharedTrailFileUrl`、`SharedTrailPage`、`SharedProvider`、`renderAgentShare`）的参数类型收窄为 `TrailShareTarget`。
  - `ShareLinks.prepare` 提供按目标类型重载的签名，并在序列化前剔除空 `location: {}`；Trail 短链字段集合与键顺序保持 100% 不变，保证既有短链哈希完全稳定。
  - 新增 `prototypeReadingParams(query: URLSearchParams, saved?: PrototypeShareLocation): URLSearchParams`：
    - 仅提取合法的 `p`（非空字符串）与 `vp`（`pc | ipad | mobile`）。
    - 当 URL 显式传入 `p` 时，忽略 `saved.vp`（仅采用显式 `vp`），避免切换到其他原型节点时误沿用旧节点视口；未显式传入 `p` 时合并 `{ ...saved, ...explicit }`。
  - 新增 URL 构造器：
    - `sharedPrototypeIndexUrl(shortId: string, options?: { refresh?: boolean }): string` -> `/api/shared-prototypes/index?shortId=<id>[&refresh=1]`
    - `sharedPrototypeFileUrl(shortId: string, snapshotId: string, leafId: string, relFilePath: string): string` -> `/api/shared-prototypes/trail-files/<shortId>/<snapshotId>/<encodeURIComponent(leafId)>/<encodedPath>[?query][#hash]`
- **`apps/web/src/server/share-links.ts`**：
  - `targetSchema` 升级为 `z.discriminatedUnion("kind", [trailTargetSchema, prototypeTargetSchema])`。
  - 既有 Trail 短链 JSON 结构与字段顺序 100% 保持不变，零迁移、不改变既有短链哈希。
  - 原型短链落盘结构：`{ repository, kind: "prototypes", integrationBranch, location?: { p?, vp? } }`，沿用 22 位 SHA-256 base64url 内容哈希与 `wx` + `link` + `unlink` 原子发布。

### 2.2 匿名原型 DTO 与服务端白名单投影
- **`apps/web/src/lib/shared-prototypes.ts`**：
  ```ts
  export type SharedPrototypes = {
    snapshotId: string;
    capturedAt: string;
    projectName: string;
    integrationBranch: string;
    docBranch: string;
    docCommit: string | null;
    prototypes: PrototypesIndex;
    spacePath?: string;
  };
  ```
- **`apps/web/src/server/shared-prototypes.ts`**：
  - `projectPrototypes(snapshot: Snapshot, projectName: string): SharedPrototypes`：
    - 校验 `snapshot.documentStorage.message` 为空且 `commit` 存在（否则抛 `403 READ_DENIED`），校验 `snapshot.prototypes` 存在且 `nodes.length > 0`（否则抛 `404 SHARE_SOURCE_UNAVAILABLE`）。
    - 递归白名单克隆 `nodes`：
      - `group` 保留 `kind`, `id`, `title`, `description`, `children`。
      - `leaf` 保留 `kind`, `id`, `title`, `description`, `type`, `viewports`，并对 Trail 来源执行脱敏：
        - 剥离 `trailKey`, `trailTitle`, `trailArchived`。
        - 当 `leaf.source.kind !== "url"` 时，将 `source` 脱敏为 `{ kind: leaf.source.kind, id: "" }`；仅当存在有效 `leaf.trailRelDir` 且无 `sourceError` 时，将 `trailRelDir` 设为 `leaf.id`（作为面向客户端的公开作用域标识，隐藏真实 `archive/changes/...` 目录路径）。
        - 对 `sourceError` / `viewportErrors` 脱敏，将包含真实 Trail ID 或内部目录路径的诊断收敛为通用可读提示（如「来源暂不可用」「目标文件不存在」）；`trailPrototypes` 固定置 `{}`；顶层 `diagnostics` 置 `[]`（避免泄露文档仓内部路径与归档命名）。
  - `resolveSharedPrototypeFile(snapshot: Snapshot, leafId: string, relFilePath: string): { fullDocPath: string }`：
    - 仅在 `snapshot.prototypes.nodes` 中精确查找 `kind === "leaf" && id === leafId` 的节点。
    - 要求 `leaf.source.kind !== "url"`、无 `sourceError` 且 `leaf.trailRelDir` 存在（否则抛 `404 NOT_FOUND`）。
    - 拒绝访问 Trail 根目录状态文件（`change.json` / `topic.json` / `spike.json`）及任意层级的 Markdown 文件（`*.md` / `*.markdown`，不区分大小写），抛出非鉴权专属错误码 `SHARE_FILE_FORBIDDEN`（HTTP `403`，**禁止使用 `FORBIDDEN`**，避免命中 `shared-source.ts` 的 `lostSource` 触发误故障切换及被 `share-api.ts` 改写为 `SHARE_UNAVAILABLE`）。
    - 当 `leaf.type === "image"` 时，收集该叶子全部配置视口（`pc`/`ipad`/`mobile`，含字符串与 `{ light, dark }`）经 `splitRelativeTarget` 提取的 `filePath` 集合，仅放行精确命中集合的 `relFilePath`（否则抛 `404 NOT_FOUND`）。
    - 当 `leaf.type === "html"` 时，放行经 `validateTrailFileSegments` 校验且不命中上述禁止列表的 `${leaf.trailRelDir}/${relFilePath}`，确保 HTML 内部相对引用的 CSS/JS/JSON/图片/字体正常加载。

### 2.3 API 契约与响应头
- **`POST /api/share-links`（`apps/web/src/server/share-api.ts`）**：
  - 使用判别联合校验请求体：
    - `kind: "topic" | "change" | "spike"`：保持原行为，返回 `{ web, agent, shortId }`。
    - `kind: "prototypes"`：接收 `{ connectionId, repositoryKey, repository, kind: "prototypes", integrationBranch?, selector?, location?: { p?, vp? } }`；校验会话、Origin、`X-OpenFolio-Revision`、仓库地址一致、双仓读权、`snapshot.prototypes && snapshot.prototypes.nodes.length > 0`（空节点或损坏配置拒绝创建并返回 `404 SHARE_SOURCE_UNAVAILABLE`）；若传入 `location.p`，校验对应节点存在于 `snapshot.prototypes.nodes`（否则返回 `404 SHARE_SOURCE_UNAVAILABLE`）；持久化后返回 `{ web: "/s/<shortId>", shortId }`。
- **`GET|HEAD /api/shared-prototypes/[...segments]`（新路由 `apps/web/src/app/api/shared-prototypes/[...segments]/route.ts` -> `sharedPrototypesResponse`）**：
  - `share-api.ts` 内抽取共享辅助函数 `serveTrailFileResponse`（统一 MIME、HTML/静态 CSP、`X-Frame-Options: SAMEORIGIN` 与 `HEAD` 处理）与 `formatPublicShareError`（统一失权映射与 `PUBLIC_HEADERS`），避免 `sharedResponse` 与 `sharedPrototypesResponse` 在安全头与错误语义上漂移。
  - `["index"]`：
    - 允许查询参数：`shortId`（必填，22 位 base64url）、`refresh`（可选，仅允许 `"1"`）。
    - 通过 `ShareLinks.read(shortId)` 加载目标并校验 `target.kind === "prototypes"`（非原型短链返回 `404 SHARE_LINK_NOT_FOUND`）。
    - 调用 `readSharedTarget` + `noteRepositoryActivity` + `loadAuthorizedSnapshot` + `projectPrototypes`（当冷缓存命中 `SHARE_SOURCE_UNAVAILABLE` 且非 `refresh=1` 时，与 `sharedResponse` 一致执行一次 `forceRefresh: true` 重试后再判定 404），附带 `spacePath`（`/?repo=...&fullName=...&integrationBranch=...&m=prototypes`；若 `target.location?.p` 存在则附 `&p=...`），在交付前二次校验 `ctx.assertRead()` 与 `ctx.store.assertDocumentsAccess(snapshot)`。
    - 响应附统一 `PUBLIC_HEADERS`（`Cache-Control: no-store`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `X-Robots-Tag: noindex, nofollow`）。
  - `["trail-files", shortId, snapshotId, leafId, ...fileSegments]`：
    - 校验 `shortId`（`ShareLinks.read` 且 `kind === "prototypes"`）、`snapshotId`（UUID）、`leafId`（非空且 ≤ 200 字符）、`validateTrailFileSegments(fileSegments)`。
    - 按 `readSharedTarget` 加载指定 `snapshotId`（过期/缺失返回 `409 SHARE_VERSION_CHANGED`），调用 `resolveSharedPrototypeFile` 解析 `fullDocPath`，调用 `ctx.store.readTrailFile`（`HEAD` 走 `metadataOnly: true`），交付前复验双仓读权。
    - 响应头：准确 `Content-Type`、`Content-Length`、`X-Frame-Options: SAMEORIGIN`、HTML 使用 `sandbox allow-scripts allow-forms allow-popups; frame-ancestors 'self'`（非 HTML 使用 `default-src 'none'; style-src 'unsafe-inline'; sandbox; base-uri 'none'; form-action 'none'; frame-ancestors 'self'`）、`Access-Control-Allow-Origin: *` 与 `PUBLIC_HEADERS`。
- **`GET|HEAD /s/[id]/agent`**：
  - 当 `ShareLinks.read(shortId)` 返回 `kind === "prototypes"` 时，直接返回 `404` `text/plain; charset=utf-8`：`SHARE_AGENT_UNSUPPORTED: 原型分享不提供 Agent 文本入口。\n`。
- **`apps/web/next.config.ts`**：
  - 全局 `X-Frame-Options: DENY` 豁免正则补充 `api/shared-prototypes/trail-files/`。

### 2.4 共享源读取泛化（`apps/web/src/server/shared-source.ts`）
- 拆分 `validateShareRepository(repository: string, integrationBranch?: string): URL`；`validateShareTargetInput(target: ShareTarget)` 对 Trail 校验 `trail` 格式、对 Prototype 校验 `location`（若有）。
- `readSharedTarget` 统一服务 Trail 与 Prototype 分享，完全复用候选工作台枚举、`archived` / `untrackedRepositories` 过滤、多集成分支消歧与失效凭据自动切换。

### 2.5 前端路由与组件组织
- **`apps/web/src/app/s/[id]/page.tsx`**：
  - 通过 `React.cache` 封装 `readShareLink(id)` 避免 `generateMetadata` 与 `Page` 重复读盘；`generateMetadata` 捕获 404 `AppError` 返回默认元信息（不抛 500），命中时按短链 `kind` 返回 `"原型分享 · OpenFolio"` 或 `"Trail 分享 · OpenFolio"`（保留 `noindex, nofollow` 与 `no-referrer`）。
  - 页面按 `isPrototypeShareTarget(target)` 渲染 `<SharedPrototypesPage initialTarget={target} />` 或 `<SharedTrailPage initialTarget={target} />`。
- **`apps/web/src/components/shared-prototypes-context.tsx`**：
  - 提供 `WorkspaceContext`（`sharing: true`），维护 `urlQuery`（初始读取与 `popstate` 基于 `prototypeReadingParams(search, target.location)`；调用 `nav(patch)` 时在当前参数上应用 patch 后直接 `setUrlQuery(Object.fromEntries(params))` 而不重新合并 `target.location`，确保失效节点点击「返回原型目录」`nav({ p: null, vp: null })` 能顺利回退到首个可用根节点）、定时可见态自动刷新与手动刷新递增 `refreshVersion`、`trailFileUrl: (leafId, relPath) => sharedPrototypeFileUrl(shortId, data.id, leafId, relPath)`，终端失权/失效时清空缓存与数据。
- **`apps/web/src/components/shared-prototypes-page.tsx` & 共享只读壳组件**：
  - 抽取 `SharedSyncStatus`（同步状态 Popover + 同步失败重试横幅）供 `SharedTrailPage` 与 `SharedPrototypesPage` 共用，复用 `PublicShell` 与 `<Prototypes />`。
- **`apps/web/src/components/share-manager.tsx`**：
  - 内部抽取共享 `SharePopoverShell`（复用 `AbortController`、15 秒超时、重试与窄屏触发按钮状态机），同时导出 `ShareManager`（Trail：网页 + Agent 链接）与 `PrototypeShareManager`（原型：仅网页链接与「打开分享页」）。
- **`apps/web/src/components/prototypes.tsx`**：
  - 将无条件调用的 `usePersonal()` 改为 `useOptionalPersonal()`，避免在匿名 `/s/[id]`（无 `PersonalProvider`）崩溃。
  - 从 `useWorkspace()` 读取 `sharing`：
    - 工具栏：当 `selected` 存在时，叶子显示视口切换 +（非分享态下）「查看来源 Trail」+（非分享态下）`<PrototypeShareManager nodeId={selected.id} viewport={activeVp} />`；分组仅在非分享态下渲染 `<PrototypeShareManager nodeId={selected.id} />`。
    - 树节点 `PrototypeTreeRow`：分享态构建 `?p=<node.id>`（不加 `m=prototypes`），保证修饰键/中键新标签打开落在 `/s/<shortId>?p=<node.id>`。
    - 树折叠持久化 key：分享态使用 `openfolio.v2.shared-proto-tree.${projectId}`，与登录态隔离。
    - 来源标签：分享态下三处展示位（分组卡片、HTML 叶子、图片叶子）均省略内部 `leaf.source.id` 与 `" · "` 分隔符；空态不展示登录工作台专属的「前往 Specs / 前往 Trails」按钮。

## 3. 失败路径、并发与安全边界

- **无枚举面**：匿名原型 API 强制经 `shortId` 读取已落盘的 `ShareLinks` 记录，不允许匿名端以任意 `repository` 参数扫描未分享仓库的 `prototypes.json`。
- **双仓权限与防降级**：所有读取均复用 `loadAuthorizedSnapshot` 与交付前二次 `ctx.assertRead()` + `ctx.store.assertDocumentsAccess(snapshot)`；失权映射为 `403 SHARE_UNAVAILABLE`，不回退低权限或旧缓存。
- **跨快照一致性**：`trail-files` 固定校验 URL 中的 `snapshotId`，快照淘汰返回 `409 SHARE_VERSION_CHANGED`，前端手动/自动刷新获取新快照后自动切新 URL。
- **并发与竞态**：`SharedPrototypesProvider` 使用递增请求序列号 `seq` 与 `AbortController` 丢弃迟到响应；`ShareLinks.prepare` 沿用原子 `wx` + hardlink 保证并发创建同短链幂等。

## 4. 关键取舍

- **以 `shortId` 驱动匿名原型 API（而非无状态 `repository` 查询串）**：虽然与 Trail 无状态 `/share?...` 不同，但因原型分享明确只支持持久短链，按 `shortId` 寻址可直接闭合“匿名枚举未分享仓库原型”的风险面，且 URL 更短更干净。
- **静态代理路径使用公开 `leafId` 而非 `trailScope`**：拒绝把内部 `archive/changes/YYYY-MM-DD-...` 路径暴露到匿名响应与浏览器地址栏，由服务端基于固定快照反查 `trailRelDir` 并按叶子类型施加更细粒度的文件白名单。
- **复用 `Prototypes` 组件而非复制一份只读版**：通过 `WorkspaceContext.sharing` 控制隐藏写/回跳入口与 URL 参数形态，保证工作台与分享页在布局、明暗双链接、视口切换与全幅 HTML 渲染上 100% 行为一致、零漂移。

## 5. 验证策略

- **单元测试（`apps/web/test/`）**：
  - 扩充 `shares.test.ts`（或独立覆盖）：
    - `resolveExternalHttpsImageUrl` 边界测试（合法 `https://`、拒绝 `http://` / `data:` / `javascript:` / 含凭据 URL / 非法 URL）及 `agent-share` 保留外部 HTTPS 图片。
    - 原型短链创建（校验权限/节点存在/幂等复用）、匿名 `index` 脱敏投影（确认无 `trailKey`/`trailTitle`/`source.id`/其他 Trail 泄露）、匿名 `trail-files` 放行与越权拦截（未登记 Trail、`..`、`change.json`、`*.md`、图片型叶子未登记文件、快照过期 `409`、失权 `403`）、`/s/<protoId>/agent` 返回 `404`。
- **静态检查与构建**：`pnpm typecheck`、`pnpm test`、`pnpm build:web`。
- **独立代码审查与真实浏览器黑盒验收**：
  - 调度独立白盒 code review 与前端 code review；
  - 启动真实生产服务（隔离端口或测试构建）进行黑盒验收：覆盖工作台与分享页 Markdown 外部 HTTPS 图片渲染 + Lightbox + 破图降级、分组/叶子原型分享短链生成、无 Cookie 匿名访问（目录切换、视口切换、明暗切换、HTML 全幅渲染与新标签打开、手动刷新、404/失权负向验证），并将验收结论汇总至 `acceptance.md` / `acceptance.html`。
