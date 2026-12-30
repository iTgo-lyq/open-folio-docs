# 技术设计：CLI 默认工作台短链与显式只读分享

## 1. 端到端架构与数据流

本方案在不为 CLI 引入登录态的前提下，将 CLI 链接出口默认切换为**工作台短链（`/w/<shortId>`）**，在 Web 端按登录会话自动重定向恢复为标准工作台 URL（`/?repo=...&m=trails&trail=...`）；当离线或服务不可达时静默回退为离线拼装的工作台长链（`/open?...`）；仅当显式传入 `--share` 时输出匿名只读分享链接（在线 `/s/<shortId>` + `/s/<shortId>/agent`，离线 `/share?...` + `/share/agent?...`）。

```mermaid
flowchart TD
  CLI["CLI / Multica / Plugin\n(cli link / create / status / multica sync)"] --> Mode{"模式与网络"}
  Mode -->|"默认在线（无 --offline）"| ApiCli["POST /api/cli/links\n(无认证 / 1.5s超时 / 限流 / 仅已跟踪仓库)"]
  ApiCli -->|"200 OK (mode=workbench)"| WShort["/w/<shortId>"]
  ApiCli -->|"200 OK (mode=share)"| SShort["/s/<shortId> + /s/<shortId>/agent"]
  ApiCli -->|"超时 / 网络异常 / 未跟踪"| Fallback
  Mode -->|"--offline 或保留示例域名"| Fallback["离线直接拼装"]
  Fallback -->|"workbench"| WLong["/open?repository=...&kind=...&trail=...&integrationBranch=..."]
  Fallback -->|"share"| SLong["/share?... + /share/agent?..."]

  WShort --> Resolve["Web 服务端路由\n/w/[id] 或 /open"]
  WLong --> Resolve
  Resolve --> Auth{"读取当前登录会话\nopenfolio-v2-account"}
  Auth -->|"已登录 + 活跃连接命中仓库"| Redir["HTTP 307 重定向\n/?repo=<key>&fullName=...&m=trails&trail=<trailKey>&tdoc=..."]
  Auth -->|"未登录"| Login["渲染 AccountLogin\n(不泄露服务端目标信息)"]
  Login -->|"登录成功"| ClientApi["POST /api/workbench-links/resolve\n(鉴权 + 同源 + Revision)"]
  ClientApi -->|"resolved"| ClientJump["window.location.replace(/?repo=...)"]
  Auth -->|"已登录 + 命中同账号其他连接"| Switch["工作台提示页\n一键切换连接并打开"]
  Switch -->|"POST /api/session/switch"| ClientApi
  Auth -->|"已登录 + 账号下无该仓库"| Unavail["工作台提示页\n刷新仓库目录 / 进入首页\n(绝不降级只读分享)"]
```

## 2. 共享契约、数据模型与不兼容处理

### 2.1 短链持久化模型扩展（`apps/web/src/server/share-links.ts`）

复用现有内容寻址持久目录 `OPENFOLIO_DATA_DIR/share-links/<shortId>.json`（`SHA256(body).digest("base64url").slice(0, 22)`，原子 `wx` + `link` 写入，零新增目录）。

- **Schema 变更**：在 `trailTargetSchema` 中增加可选字段 `mode: z.literal("workbench").optional()`：
  - 既有只读分享文件（无 `mode` 字段）与 CLI `mode: "share"` 新建文件结构**完全一致**，因此同一 Trail 在 Web 端点击「分享」与 `cli link --share` 产出**同一个 `shortId`**，天然去重且 100% 兼容历史 `/s/<shortId>` 链接。
  - 工作台短链写入 `"mode": "workbench"`，因 JSON 字节不同，`SHA256` 哈希天然与只读分享隔离，不会发生 `shortId` 碰撞。
  - `prototypeTargetSchema` 不允许 `mode: "workbench"`，保持原有只读原型分享契约不变。
- **隔离读取方法**：
  - `ShareLinks.prepareWorkbench(target, location?)`：写入带 `mode: "workbench"` 的 Trail 目标（仅允许 `tdoc` 安全第一层文件名），返回 `TrailShareTarget & { shortId: string; mode: "workbench" }`。
  - `ShareLinks.read(id)`（供 `/s/[id]` 与 `/s/[id]/agent` 使用）：读取后若 `parsed.data.mode === "workbench"`，直接抛出 `404 SHARE_LINK_NOT_FOUND`。
  - `ShareLinks.readWorkbench(id)`（供 `/w/[id]` 与 `/api/workbench-links/resolve` 使用）：仅当 `kind !== "prototypes"` 且 `mode === "workbench"` 时返回，否则抛出 `404 SHARE_LINK_NOT_FOUND`。
- **隔离不变量**：将 `/w/<id>` 的路径前缀手工改成 `/s/<id>`（或反之）必定返回 `404`，杜绝工作台短链串通匿名只读入口。

### 2.2 已跟踪仓库公共匹配与无认证建链接口

#### 公共只读匹配辅助（`apps/web/src/server/tracked-repositories.ts`）
从 `apps/web/src/server/sync-notify.ts` 提取 `findTrackedRepositories(service, repositoryUrl, integrationBranch)`：
- 使用 `service.sessions.registry.parseRepositoryUrl(url.href)` 与遍历 `service.sessions.repositoryBindings()` + `service.discoveries.knownRepositories(binding.workspaceId)`。
- 仅匹配本地已缓存的未归档、未取消跟踪的仓库（零外部 Git/托管平台网络探测）。
- `sync-notify.ts` 与新增 `cli-links.ts` 共用同一份匹配逻辑，保证语义一致。

#### 新增路由：`POST /api/cli/links`（`apps/web/src/app/api/cli/links/route.ts` + `apps/web/src/server/cli-links.ts`）
- **鉴权**：无登录态（面向本地 CLI），强制 `Content-Type: application/json`、4 KiB body 上限、响应头 `Cache-Control: private, no-store` 与 `X-Frame-Options: DENY`。
- **请求体（Zod `.strict()`）**：
  ```ts
  {
    mode?: "workbench" | "share"; // 默认 "workbench"
    repository: string;           // 标准无凭据 HTTPS 仓库 URL，max 512
    kind: "topic" | "change" | "spike";
    trail: string;                // kebab-case 或 YYYY-MM-DD-<id>，max 200
    integrationBranch: string;    // 合法分支名，max 256
    tdoc?: string;                // 可选，第一层安全文件名（对齐 isSafeFirstLevelDocName，且拒绝 `__` 前缀哨兵键），max 256
  }
  ```
- **校验与防护**：
  1. 复用 `validateShareTargetInput` 校验 `repository`、`kind`、`trail`、`integrationBranch`，并严格校验 `tdoc`（拒绝 `.`、`..`、首尾空白、`/`、`\`、控制字符 `\x00-\x1f`/`\x7f`、`?`、`#` 及工作台内部 `__` 前缀哨兵键；明确拒绝 `prototypes`）。
  2. **分层限流（防磁盘 inode 耗尽）**：
     - 请求入口限流（读取/命中共用）：全局 `60 req/s`、单规范化仓库 `30 req/s`（有界 LRU 上限 1024 个 key），超限返回 `429 RATE_LIMITED`。
     - **新建落盘配额（双窗口/令牌桶）**：先通过 `ShareLinks.has(id)` 检查内容哈希对应的 `<shortId>.json` 是否已存在；已存在则幂等直接返回（不消耗新建配额）。仅当需要写入新文件时，校验令牌桶配额——单规范化仓库突发 `25`、持续 `60/min`，全局突发 `50`、持续 `200/min`（有界 LRU 上限 1024），超限返回 `429 RATE_LIMITED`。既满足 `multica sync` 单次批量并发建链，又将无认证永久写盘上界严格控在安全范围内。
  3. **已跟踪仓库白名单**：调用 `findTrackedRepositories(service, url, integrationBranch)`；若无匹配仓库，不写盘，直接返回 `404 REPOSITORY_NOT_TRACKED`。
  4. **规范化落盘**：取匹配到的 `found.repository.webUrl` 与 `found.integrationBranch` 作为规范目标：
     - `mode === "workbench"`：调用 `shareLinks.prepareWorkbench(target, location)`，返回 `200`：
       ```json
       { "mode": "workbench", "shortId": "<22-char>", "web": "/w/<shortId>" }
       ```
     - `mode === "share"`：调用 `shareLinks.prepare(target, location)`，返回 `200`：
       ```json
       {
         "mode": "share",
         "shortId": "<22-char>",
         "web": "/s/<shortId>",
         "agent": "/s/<shortId>/agent"
       }
       ```
       （当 `tdoc` 为 `.md`/`.markdown`/`.json` 时，`/s/<shortId>/agent` 路由本身已自动读取 `stored.location.tdoc` 作为默认 `document`，无需重复拼查询串。）

### 2.3 Web 工作台跳转、重定向与解析契约

#### 公共 URL 构造（`apps/web/src/lib/share-link.ts`）
新增纯函数：
- `workbenchShortPath(shortId: string): string` -> `/w/${encodeURIComponent(shortId)}`
- `workbenchLongPath(target: TrailShareTarget, tdoc?: string): string` -> `/open?repository=...&kind=...&trail=...&integrationBranch=...`（可选 `&tdoc=...`）
- `isSafeWorkbenchDocName(value: string): boolean` -> 对齐 CLI `isSafeFirstLevelDocName` 并额外拒绝 `__` 前缀哨兵键。

#### 服务端解析函数（`apps/web/src/server/workbench-links.ts`）
- 提取 `parseSessionCookieHeader(rawCookieHeader: string | null): string` 供 `personal-http.ts` 与 Next.js Server Components（`await headers()`）共用，确保 Cookie 严格解析一致（含重复同名 Cookie 拒绝）。
- `resolveWorkbenchLinkTarget(repos, cookie, target)`（`integrationBranch` 在 `/open` 与 `resolve` 中均**必填**，确保分支定位无歧义）：
  1. `session = await repos.sessions.get(cookie)`；若 `!session.authenticated` 或 `!session.account` -> `{ status: "unauthenticated" }`。
  2. 解析 `target.repository`；不支持则返回 `{ status: "invalid", message }`。
  3. 从 `repos.sessions.repositoryBindings()` 筛选 `binding.accountId === session.account.id` 的全部连接，统一应用 `!r.archived && !binding.untrackedRepositories?.[found.key]` 过滤（确保活跃连接与非活跃连接对 `untrackedRepositories` 语义一致，不把用户已取消跟踪的仓库误判为可切换目标）。
  4. 优先匹配**当前活跃连接**（`session.workspace?.id`）：
     - 若命中：直接按纯规则构造目标 `trailRef`（**不绕过权限读取服务端磁盘缓存快照**，零快照泄漏与磁盘 I/O）：
       - 若 `target.trail` 匹配归档目录名 `/^\d{4}-\d{2}-\d{2}-[a-z0-9]+(?:-[a-z0-9]+)*$/` -> `trailKey(target.kind, true, target.trail)`；
       - 否则 -> `trailKey(target.kind, false, target.trail)`。
     - 组装标准工作台相对路径：
       `/?repo=<found.key>&repositoryId=<found.repository.repositoryId>&fullName=<found.repository.fullName>&integrationBranch=<found.integrationBranch>&m=trails&trail=<trailRef>`（若有 `tdoc`，附加 `&tdoc=<tdoc>`）。
     - 返回 `{ status: "resolved", url }`。
  5. 若当前活跃连接未命中：检查同一账号下的其余连接：
     - 若命中其他连接 -> 返回 `{ status: "switch_connection", connection: { id, label, identity }, repositoryFullName: found.repository.fullName }`。
     - 若均未命中 -> 返回 `{ status: "unavailable", repositoryFullName: parsedFullName }`。

#### 客户端 `findTrail` 归档平滑兜底与 URL 规范化（`apps/web/src/lib/trails-view.ts` + `apps/web/src/components/trail-detail.tsx`）
当某活跃 Trail 后续被归档，重定向后的工作台 URL 可能带有 `<kind>:active:<id>`，而工作台通过鉴权接口加载最新快照后该 Trail 已变为 `<kind>:archive:YYYY-MM-DD-<id>`：
- 在 `findTrail(snapshot, ref)` 中，若精确 `key` 与 `dirName` 均未命中，且 `ref` 匹配 `/^(topic|change|spike):(active|archive):(.+)$/`：
  - 仅在对应 `kind` 池内查找：先按 `dirName` 匹配，再按 `resolveLatestById(kindPool, id)` 匹配（保留同 `kind` 约束，避免跨 `kind` 同名 `id` 碰撞）。
- 在 `TrailDetail` 中，当工作台（非分享模式）加载完授权快照并命中 `trail` 且 `trail.key !== trailRef` 时，通过 `useEffect` 调用 `nav({ trail: trail.key }, true)`（`history.replaceState`）把地址栏规范化为最新真实 `trail.key`（同时顺带修复旧书签）。

#### 新增 Web 页面、响应头与鉴权解析 API
1. **响应头加固（`apps/web/next.config.ts`）**：为 `/w/:path*` 与 `/open` 配置 `X-Robots-Tag: noindex, nofollow` 与 `Referrer-Policy: no-referrer`，确保 HTTP 307 重定向响应同样携带完整隐私/防索引头。
2. **`GET /w/[id]`**（`apps/web/src/app/w/[id]/page.tsx`，`dynamic = "force-dynamic"`）：
   - 调用 `ShareLinks.readWorkbench(id)`；404 则 `notFound()`。
   - 调用 `resolveWorkbenchLinkTarget(repos, cookie, target)`：
     - `status === "resolved"` -> 直接 `redirect(res.url)`（HTTP 307 瞬间恢复标准工作台 URL）。
     - 其他状态 -> 渲染 `<WorkbenchLinkPage source={{ kind: "short", shortId: id }} initialState={...} />`。
   - **隐私红线**：当 `status === "unauthenticated"` 时，服务端**严禁**向客户端 props 透传 `repository`、`trail` 或任何服务端数据，仅传 `shortId` 与 `status: "unauthenticated"`。
3. **`GET /open`**（`apps/web/src/app/open/page.tsx`，`dynamic = "force-dynamic"`）：
   - 解析并校验 `searchParams`（`repository`、`kind`、`trail`、`integrationBranch` 必填，`tdoc?` 可选）；参数缺失或非法则渲染清晰错误页（绝不降级只读分享）。
   - 校验通过后调用 `resolveWorkbenchLinkTarget`：`resolved` 时直接 `redirect(res.url)`；其余状态渲染 `<WorkbenchLinkPage source={{ kind: "query", target }} initialState={...} />`。
4. **`POST /api/workbench-links/resolve`**（`apps/web/src/app/api/workbench-links/resolve/route.ts`）与 `api.ts` 白名单：
   - 严格走登录态守卫：`requirePersonalOrigin` + `sessionCookie` + `requestRevision` 校验。
   - 在 `apps/web/src/components/api.ts` 的 `X-OpenFolio-Revision` 自动附加路径白名单中加入 `/api/workbench-links`。
   - 请求体接受 `{ shortId: string }` 或 `{ repository, kind, trail, integrationBranch, tdoc? }`（二选一 `.strict()`，`integrationBranch` 必填）。
   - 复用 `resolveWorkbenchLinkTarget`，返回 `{ status: "resolved", url }` | `{ status: "switch_connection", connection, repositoryFullName }` | `{ status: "unavailable", repositoryFullName }`。
5. **`<WorkbenchLinkPage>`**（`apps/web/src/components/workbench-link-page.tsx`）：
   - 包裹在 `<PersonalProvider>` 内，正确处理会话恢复与刷新时序：
     - `unauthenticated`：复用 `<AccountLogin />`；登录完成后等待 `personal.session?.authenticated && !personal.restoringConnection`（避免与单连接账号自动 `POST /api/session/switch` 触发的 `browserRevision` 递增产生竞态或误弹切换连接）再调用 `POST /api/workbench-links/resolve`，命中 `resolved` 立即 `window.location.replace(url)`。
     - `switch_connection`：展示工作台风格提示卡片，告知目标仓库位于当前账号的另一个连接 `<label>`，提供「切换至该连接并打开」按钮——点击后调用 `POST /api/session/switch`，`await personal.reloadSession(undefined, true)` 同步最新 `browserRevision` 后再重新调用 `resolve` 并 `window.location.replace(url)`；另提供「前往工作台首页」按钮。
     - `unavailable`：展示工作台风格提示卡片，**绝不降级为只读分享**：
       - 若 `!personal.connection`（账号尚未绑定任何连接或未选中连接），提供「前往管理连接（`/?m=connections`）」与「进入工作台首页」按钮；
       - 若已有 `personal.connection`，提供「刷新仓库目录并重试」——点击触发 `personal.rediscover()`，待 `personal.discovery?.state !== "running"` 后台发现完成后自动重新调用 `resolve`（同时提供手动重试与「前往工作台首页 / 管理连接」入口）。

### 2.4 Core 与 CLI 契约（破坏性替换 `cli share link` -> `cli link`）

#### Core 链接解析模块（`packages/core/src/share.ts`，保持单文件收口）
- 抽取公共工具 `isReservedExampleHost(hostname)`（与 `notify.ts` 共用，避免重复实现）。
- 保留纯同步离线构造器：
  - `buildWorkbenchLongLink(input)` -> 返回 `{ webUrl: "<base>/open?...", repository }`
  - `buildShareLinks(input)` -> 返回 `{ webUrl: "<base>/share?...", agentUrl: "<base>/share/agent?...", repository }`
- 新增统一异步解析器：
  ```ts
  export type OpenfolioLinkMode = "workbench" | "share";

  export interface ResolvedOpenfolioLink {
    mode: OpenfolioLinkMode;
    webUrl: string;
    agentUrl?: string; // 仅 mode === "share" 时存在
    repository: string;
    shortened: boolean;
  }

  export async function resolveOpenfolioLink(input: {
    openfolioUrl: string;
    openfolioUrlSource?: "env" | "workflow";
    repositoryUrl: string;
    integrationBranch: string;
    kind: EntityKind;
    trail: string;
    document?: string;
    mode?: OpenfolioLinkMode; // 默认 "workbench"
    offline?: boolean;
    timeoutMs?: number;       // 默认 1500ms
    signal?: AbortSignal;
  }): Promise<ResolvedOpenfolioLink>
  ```
  - **严格校验优先**：先校验 `kind`、`trail`、`document`、`openfolioUrl`、`repositoryUrl`（非法直接抛 `SpecTrailError`，与模式无关）。
  - **在线换短链 + 静默回退**：当 `!offline` 且 `!isReservedExampleHost(baseUrl.hostname)` 时，向 `${basePath}/api/cli/links` 发送 POST 请求（`redirect: "manual"`，`AbortSignal.timeout(1500)`）；校验返回的相对路径前缀合法（`workbench` 必须以 `/w/` 开头且后接 `[A-Za-z0-9_-]{22}`；`share` 必须以 `/s/` 开头且 `agent` 为 `/s/<id>/agent`），拼接 `baseUrl`（完整保留子路径部署前缀 `basePath`）返回 `shortened: true`。任何网络错误、超时、非 2xx 或非法响应体一律静默回退为离线长链（`shortened: false`）。
- 新增便捷仓库包装：
  ```ts
  export async function tryResolveRepoLink(
    repoRoot: string,
    workflow: WorkflowConfig,
    target: {
      kind: EntityKind;
      trail: string;
      document?: string;
      mode?: OpenfolioLinkMode;
      offline?: boolean;
      timeoutMs?: number;
    },
    batchHint?: { serverUnreachable?: boolean },
  ): Promise<ResolvedOpenfolioLink | null>
  ```
  - 当 `origin` 缺失或非受支持托管地址时返回 `null`。
  - 支持传入可选 `batchHint`：当同批次（如 `multica sync` 多条目同步）首次遭遇网络不可达/超时错误时设置 `batchHint.serverUnreachable = true`，同批后续条目直接离线构造，避免重复等待超时。

#### CLI 命令：`cli link`（`packages/cli/src/commands/link.ts`，删除 `packages/cli/src/commands/share.ts`）
- 顶层路由 `packages/cli/src/index.ts`：移除 `share` 分组命令，新增顶层命令 `link`（无需子命令，跳过文档仓自动同步，保持轻量快速）。
- 标志：`--id <id>`、`--kind <change|topic|spike>`、`--doc <filename>`、`--share`（boolean）、`--offline`（boolean）、`--json`（boolean）。
- 文本输出：
  - 默认（工作台模式）：
    ```text
    OpenFolio 工作台链接（Change `token-rotate`）
    - 工作台链接：https://folio.example.com/w/<shortId>
    ```
  - 带 `--share`（只读分享模式）：
    ```text
    OpenFolio 只读分享链接（Change `token-rotate` · requirement.md）
    - 网页链接：https://folio.example.com/s/<shortId>
    - Agent 文本：https://folio.example.com/s/<shortId>/agent
    ```
- JSON 输出：
  ```json
  {
    "mode": "workbench",
    "shortened": true,
    "kind": "change",
    "trail": "token-rotate",
    "integrationBranch": "develop",
    "repository": "https://github.com/org/repo",
    "webUrl": "https://folio.example.com/w/<shortId>"
  }
  ```
  （带 `--share` 时增加 `"agentUrl": "..."`；带 `--doc` 时增加 `"document": "..."`。）

#### 日常命令与 Multica 同步统一
- `change create`、`change rename`、`topic create`、`spike start`、`status [id]`：
  - 调用 `await tryResolveRepoLink(repoRoot, workflow, { kind, trail })`（默认 `mode: "workbench"`）。
  - 纯文本行由 `- 分享链接：...` 改为 `- 工作台链接：...`。
  - JSON 字段由 `share: { webUrl, agentUrl }` 改为 `link: { mode: "workbench", shortened, webUrl }`。
- `packages/core/src/multica/sync.ts`：
  - 将 `syncMulticaEntities`、`syncMulticaChangeStatusFastPath` 升级为 `async`（所有调用点 `multica-hook.ts`、`change/update.ts` 均处于 `async` 上下文，且 `BeforeCommitHook` 已原生支持 `Promise`）；**保持 `syncMulticaChangeMergedReadOnly` 为同步函数**（不生成 OpenFolio 链接，且在同步 `commitAndPushSingleArchiveMerge` 钩子内调用）。
  - 单个实体的主链接与验收报告链接并发调用 `Promise.all` 解析（共用同批次 `batchHint`），单次延迟受 1.5s 上界约束，离线零报错自动回退 `/open?...`。
  - `description.ts` 里的 `excludeUrls` 自动排除解析后的 `openfolioUrl`，不破坏附件链接解析。

#### 插件适配（`packages/plugin/src/trails.ts`）
- `runCliShareLink` 重命名/保留清晰导出 `runCliOpenfolioLink`（兼顾导出整理）：
  - 优先执行 `node <cli> link --id <trailRef> --kind <kind> --json`；
  - 若目标业务仓仍运行旧版 CLI（返回结构化错误 `INVALID_ARGS` 且提示未知命令 `link`，或非零退出且输出包含 `未知命令：link`），自动单次回退调用 `node <cli> share link --id <trailRef> --kind <kind> --json`；
  - 其余失败（超时、配置错误等）直接透出错误，不做无意义二次尝试。
  - 返回的 `webUrl` 均严格过 `isValidHttpUrlNoCredentials` 校验后由宿主打开。

## 3. 失败路径、并发与安全不变量

1. **安全不变量**：
   - 无认证 `POST /api/cli/links` 绝不触发外部网络探测，绝不为未跟踪仓库写盘，绝不接受 `kind: "prototypes"`。
   - `/w/[id]` 与 `/s/[id]` 通过 `mode` 严格隔离，互不串访。
   - `/w/[id]` 在未登录时不向客户端 HTML 泄露任何服务端目标字段，且永不降级到匿名只读分享。
   - `POST /api/workbench-links/resolve` 严格校验设备 Cookie、同源 Origin 与 `X-OpenFolio-Revision`，仅扫描当前登录账号自己的连接。
2. **并发与幂等**：
   - `ShareLinks.prepareWorkbench` / `prepare` 使用临时文件 `wx` + 硬链接 `link` 原子写入，并发创建相同目标幂等返回同一 `shortId`。
   - `multica sync` 并发建链在服务端限流阈值内（单仓库 30 req/s、全局 60 req/s），不会误触发 `429`。
3. **离线与降级**：
   - 任何 CLI 建链网络失败、超时（1.5s）或服务端返回非 2xx，都静默降级到离线拼装长链（`/open?...` 或 `/share?...`），不写 stderr、不改变退出码、不阻断发布或同步流程。
   - 若部署在带子路径前缀的 `OPENFOLIO_URL`（如 `https://host.example/folio`），在线短链（`https://host.example/folio/w/<id>`）与离线长链（`https://host.example/folio/open?...`）均完整保留前缀。

## 4. 关键取舍与被拒方案

- **被拒方案 1：仅靠无状态可读路径（`/open/github.com/org/repo/change/id`）不做服务端短链**
  - 拒绝原因：用户明确需要与 `/s/<shortId>` 一致的短链体验并在离线时回退直拼。
- **被拒方案 2：新建独立 `workbench-links/` 目录与第二套持久化类**
  - 拒绝原因：复用 `ShareLinks` 并增加 `mode: "workbench"` 即可借助 SHA256 内容哈希实现天然隔离与原子写入复用，减少维护面。
- **被拒方案 3：`/w/[id]` 未登录时自动降级展示匿名只读分享**
  - 拒绝原因：破坏工作台链接与显式 `--share` 只读链接的权限边界，用户已确认严格停留在工作台登录/引导流程。
- **被拒方案 4：保留 `cli share link` 并叠加 `--share` 参数**
  - 拒绝原因：`cli share link --share` 语义冗余反直觉；直接替换为 `cli link` + `--share`，仅在多仓库宿主插件里保留对旧版业务仓 CLI 的窄范围兼容回退。

## 5. 验证策略

- **Web 单元测试与集成测试**（`apps/web`）：
  - `ShareLinks` 隔离测试：`/w/<id>` 与 `/s/<id>` 互读返回 404，旧无 `mode` 文件向后兼容，同目标 `prepareWorkbench` 幂等。
  - `POST /api/cli/links` 接口测试：已跟踪仓库返回 `/w/<id>` 与 `/s/<id>` + `/s/<id>/agent`；未跟踪仓库返回 404 且不写盘；拒绝 `prototypes` / 非法 `tdoc`；触发限流返回 429。
  - `resolveWorkbenchLinkTarget` & `POST /api/workbench-links/resolve` 测试：已登录活跃连接命中（含活跃 Trail、归档 Trail、带 `tdoc`、无缓存快照回退 `findTrail`）、未登录不泄露信息、命中同账号其他连接返回 `switch_connection`、无权返回 `unavailable` 且不降级只读。
- **Core / CLI / Plugin 自动化测试**（`packages/core`、`packages/cli`、`packages/plugin`）：
  - 用本地 HTTP stub server 验证 `cli link` 在线换 `/w/<id>`、`cli link --share` 在线换 `/s/<id>` + `/s/<id>/agent`、子路径前缀保留、`--offline` 与服务不可达/404/超时静默回退 `/open?...` 与 `/share?...`。
  - 验证 `change create` / `change rename` / `topic create` / `spike start` / `status [id]` / `multica sync` 输出默认工作台链接及 JSON 结构，且旧 `cli share link` 返回未知命令错误。
  - 验证 `packages/plugin` 优先调用 `cli link --json` 并在老 CLI 模拟场景下回退 `cli share link --json`。
- **真机黑盒验收**（重启本地 OpenFolio 服务后在常驻 Chrome 实测）：
  - 实测 `cli link` 拿真实 `/w/<shortId>` -> 浏览器已登录态打开自动重定向恢复为标准工作台 URL；
  - 实测匿名窗口（未登录态）打开 `/w/<shortId>` -> 进登录页且不泄露只读内容，登录后直达目标 Trail；
  - 实测离线长链 `/open?...` 重定向恢复；
  - 实测 `cli link --share` 输出 `/s/<shortId>` -> 匿名打开仍保持只读分享页。
