# 验收汇总：分享页与工作台首屏打开自动后台刷新（SWR）

- **结论**：**有条件通过（可进入人工验收）**
- **Draft PR**：[PR #25](https://github.com/iTgo-lyq/open-folio/pull/25)（分支 `change/workbench-mount-swr-refresh` -> `develop`）
- **交付提交**：`7e0f0a1`（主体实现）+ `c6441a1`（审查优化）
- **黑盒验收交互报告**：[./acceptance.html](./acceptance.html)

## 实际交付范围

- **分享 API `refreshed` 契约**：`GET /api/shared-trails/trail` 与 `GET /api/shared-prototypes/index` 新增 `refreshed: boolean`（`SharedTrail` / `SharedPrototypes` 同步声明可选字段），准确区分缓存命中（`false`）与已执行实时刷新（`true`）；冷启动已刷新后遇到 `SHARE_SOURCE_UNAVAILABLE` 直接跳过二次抓取（`CR-001`）。`trail-files` / `documents` / `assets` / `agent` 对外契约不变。
- **共享 `useRefreshCycle` Hook**：统一编排三个 Web 入口（Trail 分享 `SharedProvider`、原型分享 `SharedPrototypesProvider`、登录态工作台 `WorkspaceProvider`）的首屏加载、命中缓存且可见时立即静默 SWR、60s 可见轮询、`visibilitychange` 恢复刷新与卸载/切换取消（含 `initialPhase` 阶段守卫、`seq` 递增取消与 effect 同步 refs）。
- **自动化测试与 Spec 同步**：`apps/web/test/shares.test.ts` 补齐 Trail 与原型分享各四种 `refreshed` 状态断言；`docs/project/specs/workbench/spec.md` 同步首屏 SWR 与 `refreshed: boolean` 契约。

## 自动化验证

- `pnpm typecheck`：通过（含 core / cli / plugin / ui / web）。
- `pnpm test`：通过（`7e0f0a1` 全量 core / cli / plugin 与 18/18 web 测试；`c6441a1` 后重跑 `pnpm --filter @open-folio/web test` 18/18 通过，含新增原型冷启动 `refreshed: true` 断言）。
- `pnpm build:web`：通过（`c6441a1` `BUILD_ID: XUero3J3lzRhTg5hNQVLJ`）。

## 独立白盒审查与前端审查

- **通用白盒代码审查（`initial`）**：**Go**（0 `P0` / 0 `P1`）。
  - `CR-001`（`P2`）：已在 `c6441a1` 中为 `sharedResponse` 与 `sharedPrototypesResponse` 的 `SHARE_SOURCE_UNAVAILABLE` 重试守卫补充 `refreshed ||`，避免冷启动不存在目标时重复触发第二次 Git 抓取。
  - `CR-002`（`P2`）：已在 `c6441a1` 中补充原型索引冷启动（空仓库缓存）`refreshed: true` 测试断言。
- **前端领域代码审查（`initial`）**：**Go**（0 `P0` / 0 `P1`）。
  - `FCR-001`（`P2`）：已在 `c6441a1` 中将 `useRefreshCycle` 回调 refs 同步移至周期 effect 之前声明的 `useEffect`，符合 React 19 并发渲染规范。
  - `FCR-002`（`P3`）：已在 `c6441a1` 中提取局部 `runAutoRefresh()` 并在 `WorkspaceProvider` 空态分支复用 `cleanupWorkbench()` / `resetWorkbench()`。
- （注：按 `code-review/SKILL.md` §1，两项审查首轮均为 `Go` 且无 `P0`/`P1`，局部 `P2`/`P3` 清理后未再重派审查。）

## 独立黑盒验收（`re-verify` @ `c6441a1`）

- **结论**：**有条件通过**（10 项 AC 全部核验：0 Failed、0 Human Required、2 项真后端/SSR Passed、8 项隔离生产包无头浏览器 + `page.route()` 桩 API Degraded）。
- **核心覆盖**：真实本地 bare Git 下 `shares.test.ts` 4/4 通过；隔离 `next start` SSR/HTTP 8/8 通过；浏览器端 `TC-1`–`TC-10`、`TC-4C`、`TC-6B`、`TC-8B` 覆盖 Trail/原型/工作台首屏 SWR、无变更不重载 iframe、冷启动不重复刷新、隐藏标签页延迟刷新与 `runAutoRefresh` 重置定时器、失败不重试风暴、切回首页/切换仓库/卸载中止在途请求。
- **非阻断观察**：未显式携带 `integrationBranch` 直达 `/?repo=...&m=trails` 时，`GET /api/repositories` 解析默认分支后 `cycleKey` 从 `""` 变为 `"develop"` 会重启一次周期（首次在途 `POST A/refresh?automatic=1` 被正常 `net::ERR_ABORTED` 取消）；属既有分支解析时序，详见 [./acceptance.html](./acceptance.html)。
- **降级说明**：隔离验收环境无真实 GitHub Token，浏览器端 `/api/*` 采用 `page.route()` 桩数据验证客户端 SWR 状态机；真实服务端 Git/API 链路已由 `shares.test.ts`（真实 bare Git）与 `HTTP-SSR` 覆盖。
