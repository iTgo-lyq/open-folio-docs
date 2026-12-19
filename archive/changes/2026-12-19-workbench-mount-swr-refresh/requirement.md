# 需求说明：分享页与工作台首屏打开自动后台刷新（SWR）

## 目标与背景

目前打开 Trail 分享（`/s/<id>`、`/share?...`）、原型分享（`/s/<id>`）或登录态工作台时，首屏仅读取服务端缓存快照；只要本地已有快照且目标存在，就不会主动向远端 Git 拉取最新提交。叠加服务端后台轮询对空闲仓库为 5 分钟周期（活跃仓库 1 分钟），用户刚推送完改动就打开链接时，往往会先看到旧内容，需要等待最多 60 秒前端轮询、切换标签页或手动点击「检查更新 / 刷新」。

期望结果：上述三个 Web 入口保留「先展示缓存秒开」的体验，同时在页面可见时紧接着自动发起一次静默后台刷新（SWR），有新快照时无感切换；若首屏请求本身已在服务端执行了实时刷新（冷启动或兜底补拉），则跳过紧随的二次刷新。

## 范围、行为变化与非目标

### 行为变化（current -> target）

- **Trail 网页分享（`SharedProvider`）**：首屏 `GET /api/shared-trails/trail` 读到缓存快照后立即渲染，不再停留在旧快照等待 60 秒 -> 若响应 `refreshed !== true` 且页面处于可见状态（`document.visibilityState === "visible"`），紧接着自动触发一次静默 `refresh=1`（`automatic = true`），刷新期间同步图标旋转，有新快照时自动更新，不强制重载未变化的 iframe（不递增 `refreshVersion`）。
- **原型网页分享（`SharedPrototypesProvider`）**：首屏 `GET /api/shared-prototypes/index` 同上 -> 缓存命中且页面可见时紧接着自动触发一次静默 `refresh=1`（`automatic = true`）。
- **登录态工作台（`WorkspaceProvider`）**：首次进入或切换仓库 / 连接 / `epoch` / 集成分支时，首屏 `GET /api/repositories/[key]/workbench` 命中缓存快照后立即渲染 -> 若响应返回了已有快照（未走冷启动 `POST .../refresh`）且页面可见，紧接着自动触发一次静默 `POST .../refresh?automatic=1`。
- **分享详情 / 索引 API 契约（增量可选字段）**：`GET /api/shared-trails/trail` 与 `GET /api/shared-prototypes/index` 的 JSON 响应新增 `refreshed: boolean`，准确标记该次响应是否已在服务端执行实时 Git 刷新（`forceRefresh`、冷启动无缓存、或 `SHARE_SOURCE_UNAVAILABLE` 兜底重试时为 `true`；命中已有缓存或指定固定 `snapshotId` 时为 `false`）。
- **Spec 同步**：在 `docs/project/specs/workbench/spec.md` 中简洁补充工作台与网页分享页的首屏 SWR 刷新契约。

### 非目标

- **Agent 文本分享（`/s/<id>/agent`、`/share/agent`）**：保持缓存优先与显式 `?refresh=1` 触发，不新增首屏自动刷新。
- **服务端后台轮询周期**：`RepositoryRefresher` 维持活跃仓库 1 分钟、空闲仓库 5 分钟的策略不变，不新增环境变量。
- **强制重载未变化原型 iframe**：自动后台刷新（`automatic = true`）不递增 `refreshVersion`，仅在 `snapshotId` 真实变化时切换快照。
- **`capturedAt` 展示语义**：保持现有「上次更新 / 最近读取」时间语义不变。
- **`trail-files` / `documents` / `assets` 接口**：不增加 `refreshed` 字段。

## 技术可行性与方案概览

- **复用现有刷新接口与单飞去重**：服务端 `Store.refresh` 已按 `sourceKey` 做并发单飞合并（`pendingMap`），代码/文档仓未变化时走快速路径，成本可控。
- **统一客户端刷新周期编排**：新增 `useRefreshCycle` Hook 统一接管「首屏加载 -> 命中缓存且可见时立即自动刷新一次 -> 每 60 秒轮询 -> `visibilitychange` 恢复可见刷新 -> 卸载/切换取消」，避免三处 Provider 重复维护定时器、竞态和清理逻辑。
- **避免冷启动双重刷新**：分享 API 通过显式 `refreshed: boolean` 告知前端首屏是否已执行实时刷新；工作台通过 `wb.snapshot` 是否为空判断是否已走冷启动 `POST .../refresh`，两端均保证冷启动只拉一次远端。

## 澄清决策记录

- 用户先询问分享链接打开不自动刷新及后台轮询机制，确认非分享模式同样没有首屏 SWR 后明确要求「优化吧」，故本 Change 统一覆盖 Trail 分享、原型分享与登录态工作台三个 Web 入口，并采用增量 `refreshed` 字段 + 共享刷新周期 Hook 实现。

## 验收标准

- **Trail 分享命中缓存（远端无更新）**：预置缓存快照且远端无新提交 -> 打开 `/s/<id>` 或 `/share?...` -> 首屏立即展示缓存内容，页面可见时紧接着发出 1 次 `refresh=1` 请求，同步图标短暂旋转后恢复已同步，不重复重载 iframe（`refreshVersion` 不变）。
- **Trail 分享命中缓存（远端有更新）**：缓存停留在旧提交，远端已推送新改动 -> 打开分享页 -> 先展示缓存快照，紧接着后台 `refresh=1` 拉取到新快照并无感切换展示新内容。
- **原型分享命中缓存**：预置缓存快照且远端有/无新提交 -> 打开原型分享 `/s/<id>` -> 首屏渲染缓存后自动发起 1 次 `refresh=1` 并在有新快照时自动更新。
- **登录态工作台命中缓存**：已选仓库且磁盘存在缓存快照 -> 打开工作台或切换仓库/分支 -> 首屏渲染缓存 `workbench` 后自动发起 1 次 `POST .../refresh?automatic=1`，完成后再读最新 `workbench`。
- **冷启动 / 兜底补拉不双重刷新**：无缓存快照或缓存内目标不存在触发 `SHARE_SOURCE_UNAVAILABLE` 兜底刷新时 -> 分享 API 返回 `refreshed: true` -> 前端首屏渲染后不再紧接着发第二次 `refresh=1`；工作台 `!wb.snapshot` 冷启动完成后同样不重复发第二次 `POST .../refresh`。
- **隐藏标签页延迟刷新**：首屏加载完成时 `document.visibilityState === "hidden"` -> 不立即发起后台刷新，待标签页切回 `visible` 时再触发刷新并重置定时器。
- **首屏失败不重试风暴**：首屏请求返回错误（如 `SHARE_UNAVAILABLE`、网络错误、权限错误）-> 返回 `failed`，不紧接着发起自动 `refresh=1`。
- **卸载或切换取消**：首屏请求或紧随的后台刷新尚未完成时切换仓库或卸载页面 -> `AbortController` 取消在途请求，过期响应不会回写状态或触发额外 `refresh=1`。
