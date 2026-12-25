# 需求说明：工作台同步全链路提速与 CLI 推送主动刷新

> 探索依据：关联 Spike `workbench-sync-speed-limit`（[notes.md](../../spikes/workbench-sync-speed-limit/notes.md)）。

## 1. 目标与背景

- **现状痛点**：
  1. OpenFolio 工作台单次文档更新实测需 **4.0–6.7 秒**（闲置 >5 分钟回来因 4 次串行权限 REST + 2 次串行子进程 `git fetch` + 两遍全量 Markdown `remark` 解析；无变更校验亦需 **2.4 秒**）。
  2. 服务端几乎没有任何同步链路日志（仅 `background-refresh.ts` 失败时打印裸错误码 `GIT_READ_FAILED`，无耗时拆解与 `stderr` 摘要），性能与故障完全黑盒。
  3. SpecTrail CLI 推送文档仓后，OpenFolio 服务端不会感知，需等到用户打开页面重新拉取或等待 60 秒后台轮询。
- **目标**：
  1. **Phase 1 同步全链路提速与可观测性**：将本地增量更新与前后端增量传输压缩至毫秒级（对标探索实测本地 1,392 ms -> ~2–5 ms），真实 GitHub 单次按需同步压至 **1 RTT 量级**（消除冗余权限 RTT、串行 `git fetch` 与全量重扫），并补齐结构化同步耗时与错误摘要日志。
  2. **免鉴权唤醒接口与 CLI 推送主动刷新**：OpenFolio 新增免鉴权、带 1 QPS 限流（命中静默返回）的刷新通知接口；SpecTrail CLI 在任意文档仓推送成功后，若解析到有效的 OpenFolio 实例地址，静默通知后台立即触发刷新，让用户进入工作台时大概率直接命中内存热快照。

## 2. 范围、行为变更与明确边界

### 2.1 OpenFolio 同步提速与可观测性（`apps/web`）
- **结构化同步日志**：
  - 现状：仅 `background-refresh.ts` 报错时输出 `OpenFolio background refresh: <code>`；Git `stderr` 被吞掉。
  - 目标：每次同步（手动、自动、后台轮询、CLI 唤醒、分享刷新）输出单行结构化日志（触发源、仓库/分支、路径模式、总耗时与分阶段耗时、变更文件数、脱敏错误码与 `stderr` 摘要）；严禁泄露 Token、Cookie、凭据头或反代域名。
- **GitHub 1-RTT 并发增量同步与平台适配扩展**：
  - 现状：权限缓存过 5 分钟后串行 4 次 REST；随后串行执行代码仓浅 `git fetch` 与文档仓全量 `git fetch`；每次 spawn 新 `git` 进程，零连接复用。
  - 目标：在 `RepositoryProvider` 扩展可选增量接口，GitHub 适配器通过复用的 Keep-Alive 并发连接执行「代码仓 `If-None-Match` `304` 校验 + 文档仓 `compare/{prev}...{branch}`（带 `If-None-Match` `304`）1-RTT 拉取 + 已有活跃 PR 的并行 GraphQL 查询」，权限校验直接由带当前工作台 Token 的请求响应融合验证（401/403/404 严格沿用现有隔离与 `preserved-denied` 降级逻辑，并发合并等待方不绕过权限检查）。
  - 文本变更通过 unified patch 在内存重建并做 **Git blob SHA-1 密码学校验**；遇二进制/大文件无 `patch`、SHA 不一致、force-push/分叉或超限，以及未实现可选增量接口的其他平台适配器，均自动回退到 Git fetch + 增量 `git diff-tree` 扫描。
  - 1-RTT Compare 路径发布快照后，在后台异步补齐 `docs.git`（保证 `trail-files`/HTML 原型一致）；若静态文件代理在异步补齐完成前收到新提交的读取请求，则按需等待本次补齐完成后再读取。
- **本地 O(变更文件数) 增量索引、轻量 Markdown 提取与仓库清理**：
  - 现状：文档仓只要变 1 个提交即全量 `ls-tree` + 全量 `cat-file --batch` + 对全部文档跑两遍 `new unified().use(remarkParse).use(remarkGfm)` + 重复尝试写全部 blob；bare repo 长期禁 `gc.auto` 导致松散对象堆积。
  - 目标：引入单遍轻量 `fastInspectMarkdown`（与现有标题/目录/链接契约保持一致）并消除二次重复解析；仅对变更文件读取/解析/写盘，仅重建受影响的 Trail bucket；`trailHistory` 优先由 Compare `commits` 或增量 `git log` 合并；仅将新增 blob 与新快照落盘，旧快照清理与低频 `git gc --auto` 在后台异步执行。
- **前后端 Delta 增量协议与活跃正文内联**：
  - 现状：`POST /refresh` 仅返回 `{ snapshotId, capturedAt }`，前端随后再发一次 `GET /workbench`（~302 KB 全量 JSON）与 `GET /documents/:id`。
  - 目标：`POST /api/repositories/[key]/refresh` 支持可选查询参数 `sinceSnapshot` 与 `activeDocIds`，命中增量条件时直接返回紧凑 Delta 与已变更活跃文档正文，前端 O(1) 合并并回填 `ReadingCache`，省去多余往返与全量载荷；不带参数或无法增量合并时平滑回退全量读取。

### 2.2 免鉴权刷新通知接口与 CLI 推送联动（`apps/web` + `packages/core` + `packages/cli`）
- **服务端接口 `POST /api/sync/notify`**：
  - 免鉴权，接受 `{ repository: string, integrationBranch?: string }`（限制请求体体积与标准 HTTPS 仓库地址格式）。
  - 仅匹配当前服务中**已绑定且未停追**的仓库，触发其后台刷新（复用 `RepositoryRefresher` 与 `SnapshotStore` 去重锁，不阻塞 HTTP 响应）。
  - 限流策略：按「仓库 + 集成分支」维度限制为 **1 QPS**（叠加全局轻量保护上限防滥用）；**命中限流、正在刷新中或仓库未追踪时一律静默返回 `202`，不返回限流告警或暴露仓库存在性**。
- **CLI 推送后自动通知**：
  - 复用 `resolveEffectiveOpenfolioUrl`（`OPENFOLIO_URL` 环境变量/`.env.local`/`.env` > `workflow.json.openfolioUrl`）与 `normalizeCodeRepoWebUrl`（从代码仓 `origin` 解析规范地址）。
  - 覆盖所有向文档仓实际推送成功的 CLI 入口（统一收敛在 `packages/core/src/publish.ts` 的 `publishDocScopes` 与 `commitAndPushSingleArchiveMerge`）。
  - 推送成功后发起短超时（1.5 秒）异步通知，仅等待服务端快速返回 `202`；**未配置有效地址、`origin` 为本地测试路径、保留示例域名（如 `example.com`）、网络不可达、超时或命中限流时全部静默跳过，绝不阻断或拖慢 CLI 发布，也不向用户输出错误或提醒**。

### 2.3 明确非目标（Non-Goals）
- 不引入前端 SSE / WebSocket 长连接实时推送（维持现有 SWR、切回刷新、手动刷新与 60s 轮询）。
- 不引入外部 Redis / KV / R2 增量镜像缓存（Git 仍为唯一数据真源）。
- 不改变 `Snapshot`、`trail-history.json`、`.spectrail/workflow.json` 的持久化 schema 版本，不涉及数据迁移。
- 不修改匿名分享页（`SharedProvider` / `SharedPrototypesProvider`）的前端协议（分享接口自动受益于服务端 `SnapshotStore` 与 HTTP/2 提速）。

## 3. 澄清决策记录

- **Q1（已打开页面是否增加 SSE 实时推送）**：选择 **方案 A（不引入 SSE）** — 保持前端简洁，依赖 CLI 主动唤醒后台 + Phase 1 增量引擎，进入/切回工作台即命中热快照或 1.5 KB Delta。
- **Q2（CLI 通知触发范围）**：选择 **方案 A（覆盖所有文档仓推送入口）** — 统一收口在 `packages/core/src/publish.ts`，覆盖 `doc publish`、`change stage/update/archive/rename/cancel`、`spike start` 与 `status` 自动标 `merged`。
- **Q3（限流响应行为）**：用户明确要求 **命中 QPS 限流静默返回，无需在接口或 CLI 提醒**。
- **Q4（关联 Spike `workbench-sync-speed-limit` 处置）**：暂保留至本 Change 收口阶段再按确认流程归档清理。

## 4. 技术可行性与核心约束

- 探索分支 `spike/workbench-sync-speed-limit` 已在真实仓库完成端到端可行性验证：
  - `fastInspectMarkdown` 165 篇实测 622 ms -> 8.0 ms（77.9x），标题与标题数 165/165 精确一致；
  - GitHub Compare API + SHA-1 校验在 5 个连续真实提交（新增、修改、归档重命名）上 8/8 文件 100% 字节级精确匹配；
  - 纯本地增量 + Delta 端到端 1,392 ms -> 2.23 ms（624.7x），载荷 492 KB -> 1.5–3.0 KB；
  - 真实 GitHub 冷进入 6,693 ms -> ~550–709 ms（9.4x–12x），叠加 CLI 推送预热后用户进入命中热内存快照 <20 ms。
- 平台适配边界：GitHub 专属 Compare 与 ETag `304` 能力收敛在 `apps/web/src/server/providers/github.ts`，核心 `SnapshotStore` 仅消费 `RepositoryProvider` 可选能力，确保下游 fork 零破坏。

## 5. 验收标准

1. **同步耗时与日志可观测**：
   - 前置：服务运行并绑定目标仓库；动作：触发手动刷新、后台刷新及 CLI 唤醒刷新；预期：`service.log` 输出包含触发源、仓库/分支、模式（`compare-fast`/`git-incremental`/`unchanged`）、总耗时与各阶段毫秒数的单行日志，且不包含任何 Token、Authorization 头或敏感 URL；模拟 Git 失败时日志含脱敏 `stderr` 摘要。
2. **本地增量与 1-RTT 同步提速及结果等价**：
   - 前置：文档仓新增 1 个 Markdown/JSON 提交或修改 1 篇 Markdown；动作：通过前端或 API 触发同步；预期：走 Compare 1-RTT 增量路径并校验 SHA-1，产出快照与全量扫描在文档列表、标题/目录、Trail 状态、归档与 `specRelatedTrails` 上语义一致；单次增量刷新网络载荷 <10 KB（仅返回 Delta 与活跃变更正文），本地处理耗时 <20 ms；无变更刷新走 `304` 且零 GitHub Rate Limit 消耗。
3. **回退与边界安全**：
   - 前置：遇到大文件/二进制无 `patch`、SHA-1 校验失败、force-push 分叉、非 GitHub Provider 或低权限 Token（无文档仓读权）；动作：触发同步；预期：正常回退至 `git fetch` + `git diff-tree` 增量扫描（低权限保持 `preserved-denied` 不污染高权限快照，前端剥离文档仓内容）；在 1-RTT 刚完成后立即访问新提交内的 HTML 原型 `trail-files`，等待后台 `docs.git` 补齐后正常返回 `200`。
4. **免鉴权唤醒与 1 QPS 静默限流**：
   - 前置：OpenFolio 运行中，已追踪某仓库；动作：在 1 秒内连续 3 次无 Cookie/Token 调用 `POST /api/sync/notify`；预期：3 次均静默返回 `202` 且无告警文案，但后台仅执行 1 次刷新；传入未追踪仓库地址同样静默返回 `202` 且不触发任何外部 GitHub 请求；畸形 JSON 或非法 URL 返回 `400`。
5. **CLI 推送自动联动与静默容错**：
   - 前置：配置有效 `openfolioUrl`（或 `OPENFOLIO_URL` 覆盖）；动作：执行 `cli doc publish` 或 `cli change stage` 等推送文档仓命令；预期：推送成功后自动请求 `<openfolioUrl>/api/sync/notify` 唤醒后台刷新；当 `openfolioUrl` 指向不可达端口/超时、或命中限流、或处于本地测试仓库时，CLI 仍正常成功退出且不输出通知错误或限流提示。
6. **回归与质量门禁**：
   - `pnpm typecheck`、`pnpm build:skill`、`pnpm test`、`pnpm build:web` 全部通过，且生产常驻服务平滑重启探活通过。
