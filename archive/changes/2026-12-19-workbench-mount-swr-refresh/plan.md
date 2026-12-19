# 实施计划：分享页与工作台首屏打开自动后台刷新（SWR）

关联：[requirement.md](./requirement.md) · [technical.md](./technical.md)

## 执行顺序（T1 -> T2）

- **T1：分享 API 返回 `refreshed` 标记并完成接口验证**
  - 目标：`GET /api/shared-trails/trail` 与 `GET /api/shared-prototypes/index` 准确返回 `refreshed: boolean`（`SharedTrail` / `SharedPrototypes` 类型同步增加可选字段），覆盖缓存命中（`false`）、`?refresh=1`（`true`）、冷启动无缓存（`true`）与 `SHARE_SOURCE_UNAVAILABLE` 兜底重试（`true`），`trail-files` / `documents` / `assets` / `agent` 不变。
  - 验证：更新并运行 `apps/web/test/shares.test.ts` 断言上述四种场景（Trail 与原型两条路径）。

- **T2：统一首屏 SWR 刷新周期并同步工作台 Spec**
  - 前置：T1。
  - 目标：新增 `apps/web/src/components/use-refresh-cycle.ts`（`LoadOutcome` + `useRefreshCycle`），接入 `SharedProvider`、`SharedPrototypesProvider` 与 `WorkspaceProvider`，实现缓存首屏秒开 + 可见态立即后台静默刷新 + 冷启动/失败/取消不二次刷新 + 60s 轮询与 `visibilitychange` 统一调度；同步更新 `docs/project/specs/workbench/spec.md`。
  - 验证：运行 `pnpm typecheck`、`pnpm test`、`pnpm build:web` 全部通过；通过隔离环境 `next start` 黑盒验收实测 Trail 分享、原型分享与登录态工作台首屏 SWR 行为。
