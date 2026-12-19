# 技术设计：分享页与工作台首屏打开自动后台刷新（SWR）

## 端到端机制与数据流

```mermaid
sequenceDiagram
  participant UI as SharedProvider / SharedPrototypesProvider / WorkspaceProvider
  participant Hook as useRefreshCycle
  participant API as share-api / repository-api
  participant Store as Store (single-flight refresh)

  UI->>Hook: mount / cycleKey 变化 (enabled=true)
  Hook->>UI: load(triggerRefresh=false, automatic=false)
  UI->>API: GET trail / index / workbench
  alt 命中本地缓存快照
    API-->>UI: snapshot (refreshed: false)
    UI-->>Hook: "cached"
    opt document.visibilityState === "visible"
      Hook->>UI: load(triggerRefresh=true, automatic=true)
      UI->>API: GET ?refresh=1 / POST /refresh?automatic=1
      API->>Store: refresh() (单飞合并 + 快速路径)
      Store-->>API: snapshot
      API-->>UI: snapshot (refreshed: true)
    end
  else 冷启动无缓存或 SHARE_SOURCE_UNAVAILABLE 兜底刷新
    API->>Store: refresh()
    Store-->>API: fresh snapshot
    API-->>UI: snapshot (refreshed: true)
    UI-->>Hook: "refreshed" (跳过二次刷新)
  else 请求失败 / 取消
    UI-->>Hook: "failed" / "aborted" (不紧接着重试)
  end
  Hook->>Hook: 调度 60s 定时器 + 监听 visibilitychange
```

## 共享契约与数据模型

### 1. 服务端分享 API（`apps/web/src/server/share-api.ts`）

- 将 `loadAuthorizedSnapshot` 的返回类型从 `Promise<Snapshot>` 调整为 `Promise<{ snapshot: Snapshot; refreshed: boolean }>`：
  - `options.forceRefresh === true`：执行 `ctx.refresh(limits, true)`，返回 `{ snapshot: outcome.snapshot, refreshed: true }`；
  - 传入 `options.snapshotId`：读取固定快照，返回 `{ snapshot: existing, refreshed: false }`；
  - 命中有效本地缓存快照（`cached && !cached.documentStorage.message && cached.documentStorage.commit`）：返回 `{ snapshot: cached, refreshed: false }`；
  - 冷启动无有效缓存：执行 `ctx.refresh(limits, true)`，返回 `{ snapshot: outcome.snapshot, refreshed: true }`。
- `sharedResponse`（Trail 分享详情 `GET /api/shared-trails/trail`）与 `sharedPrototypesResponse`（原型分享索引 `GET /api/shared-prototypes/index`）：
  - 若初次 `projectTrail` / `projectPrototypes` 抛出 `SHARE_SOURCE_UNAVAILABLE` 并触发 `forceRefresh: true` 重试成功，必须将 `refreshed` 更新为 `true`；
  - JSON 响应体追加 `refreshed` 字段（布尔值）；
  - 其余 3 处 `loadAuthorizedSnapshot` 调用点（`createShareLinkResponse`、`sharedResponse` 的 `trail-files`、`sharedPrototypesResponse` 的 `trail-files`）仅解构 `snapshot`，与 `documents` / `assets` / `agent` 响应体一同保持对外契约不变。

### 2. 前端共享类型

- `apps/web/src/lib/shared-trail.ts`：`SharedTrail` 新增 `refreshed?: boolean;`。
- `apps/web/src/lib/shared-prototypes.ts`：`SharedPrototypes` 新增 `refreshed?: boolean;`。
- 设为可选字段以兼容既有测试构造或静态类型消费者，服务端详情与索引接口始终返回显式布尔值。

### 3. 共享 Hook：`apps/web/src/components/use-refresh-cycle.ts`

```ts
export type LoadOutcome = "cached" | "refreshed" | "failed" | "aborted";

export function useRefreshCycle(options: {
  enabled: boolean;
  cycleKey: string;
  load: (triggerRefresh: boolean, automatic: boolean) => Promise<LoadOutcome>;
  onReset?: () => void;
  onCleanup?: () => void;
}): void;
```

- 通过 refs 保存最新的 `load`、`onReset`、`onCleanup`，`useEffect` 仅依赖 `[enabled, cycleKey]`，避免无关状态变化重复重启周期。
- 当 `!enabled`：先调用 `onCleanupRef.current?.()`（仅取消在途请求与推进 `seq`，不在卸载路径做额外 `setState`），再调用 `onResetRef.current?.()` 重置状态后直接返回，不启动首屏加载、定时器或 `visibilitychange` 监听。
- 当 `enabled`：
  1. 执行 `onResetRef.current?.()`；
  2. 维护局部阶段状态 `let initialPhase: "loading" | "refreshing" | "done" = "loading"`；
  3. 定义 `schedule()`：先 `clearTimeout(timer)`，在 `AUTO_REFRESH_MS`（60s）后触发；仅当 `active && document.visibilityState === "visible"` 时执行 `void loadRef.current(true, true).finally(schedule)`，否则直接再次 `schedule()`；
  4. 定义 `runInitial()`：
     ```ts
     const outcome = await loadRef.current(false, false);
     if (!active) return;
     if (outcome === "cached" && document.visibilityState === "visible") {
       initialPhase = "refreshing";
       await loadRef.current(true, true);
     }
     if (!active) return;
     initialPhase = "done";
     schedule();
     ```
  5. 注册 `visibilitychange` 监听：切回 `visible` 时，若 `initialPhase !== "done"` 则直接返回（`"loading"` 时让首屏缓存读取先落地，落地后 `runInitial()` 会按最新可见性决定是否紧接 SWR；`"refreshing"` 时让已在途的 SWR 自然完成并由 `runInitial()` 进入 `schedule()`），仅当 `initialPhase === "done"` 时先 `clearTimeout(timer)`，再执行 `void loadRef.current(true, true).finally(schedule)`（避免与刚排队的定时刷新叠加）；
  6. Cleanup：设置 `active = false`、`clearTimeout(timer)`、移除 `visibilitychange`、调用 `onCleanupRef.current?.()`。

> **边界核对**：`schedule()` 在 `runInitial()`（含可能紧随的 SWR 刷新）结束后才启动；`onVisible` 在 `initialPhase !== "done"` 时不抢占首屏缓存读取或在途 SWR，避免慢网络或后台开标签页切回时打断缓存秒开或重复拉取。

### 4. 三个 Provider 适配

- **`SharedProvider`（`apps/web/src/components/shared-context.tsx`）**：
  - `load(triggerRefresh, automatic): Promise<LoadOutcome>`：
    - 每次 `await` 后检查 `if (currentSeq !== seq.current) return "aborted";`；
    - 内部 `apply(path)` 返回 `Promise<{ refreshed: boolean } | "aborted">`，避免在被新请求抢占时误返回 `"cached"`；
    - 成功后：`triggerRefresh || applied.refreshed` 返回 `"refreshed"`，否则返回 `"cached"`；
    - `catch` 中若 `currentSeq !== seq.current || e.name === "AbortError"` 返回 `"aborted"`，否则返回 `"failed"`；
    - 仅 `triggerRefresh && !automatic` 递增 `refreshVersion`。
  - 拆出独立 `useEffect` 处理 `popstate` / `syncFromLocation`（依赖 `[target]`）。
  - 用 `useRefreshCycle({ enabled: true, cycleKey: scopeId, load, onCleanup: () => { seq.current += 1; controllerRef.current?.abort(); } })` 替代原有的挂载加载 + 定时器 + `visibilitychange` 逻辑（`seq.current += 1` 防止 `fetch()`/`json()` 已 resolve 后的微任务在卸载或切换后回写旧状态）。
- **`SharedPrototypesProvider`（`apps/web/src/components/shared-prototypes-context.tsx`）**：
  - `load` 返回 `Promise<LoadOutcome>`，规则与 `SharedProvider` 一致（使用 `value.refreshed`）；
  - 拆出独立 `useEffect` 处理 `popstate` / `syncFromLocation`（依赖 `[savedLocation]`）；
  - 用 `useRefreshCycle({ enabled: true, cycleKey: shortId, load, onCleanup: () => { seq.current += 1; controllerRef.current?.abort(); } })` 统一驱动。
- **`WorkspaceProvider`（`apps/web/src/components/context.tsx`）**：
  - `loadWorkbench(triggerRefresh, automatic): Promise<LoadOutcome>`：
    - 若 `!projectId || !connectionId`，中止请求并清空 `data` / `error` / `errorCode` / `loading` / `refreshing`，返回 `"aborted"`；
    - 每次 `await` 后检查 `currentSeq !== seq.current`，抢占时返回 `"aborted"`；
    - 若 `triggerRefresh`：完成 `POST .../refresh` 与 `GET workbench` 后返回 `"refreshed"`；
    - 若 `!wb.snapshot && !triggerRefresh`：走冷启动 `POST .../refresh` 与二次 `GET workbench` 后返回 `"refreshed"`；
    - 若命中缓存 `wb.snapshot`：渲染后返回 `"cached"`（即使携带上一次暂态 `wb.refresh.error`，仍返回 `"cached"` 以便立即触发 SWR 尝试恢复并清除过期错误）；
    - 错误路径：`AbortError` 或抢占返回 `"aborted"`，其余错误返回 `"failed"`。
  - 将原有的两个独立 `useEffect`（挂载加载 + 定时器/可见性轮询）合并为一个 `useRefreshCycle`：
    - `enabled: Boolean(projectId && connectionId)`；
    - `cycleKey: JSON.stringify([projectId, connectionId, personal.epoch, integrationBranch ?? ""])`；
    - `onReset`：清空 `data` / `error` / `errorCode` / `loading` / `refreshing`（同时覆盖切回「我的仓库」/登出时的 `!enabled` 重置）；
    - `onCleanup`：执行 `seq.current += 1; activeController.current?.abort(); activeController.current = null;`（仅取消与递增序号，不在 unmount 路径调用 `setState`）。

## 失败路径、并发与恢复

- **并发去重**：若用户刚在 `SharedSyncStatusPopover` 手动点击「检查更新」或触发了 `visibilitychange`，`load` 内会通过 `controllerRef.current?.abort()` 与 `seq` 递增抢占旧请求；旧请求返回 `"aborted"`，不会触发额外二次刷新，也不覆盖最新状态。
- **服务端单飞**：多标签页同时打开同一仓库分享链接触发 `refresh=1` 时，由现有 `Store.refresh` `pendingMap` 自动合并为一次 Git 抓取。
- **失败显式暴露，无重试风暴**：首屏失败返回 `"failed"`，跳过紧随 SWR；后续仅按正常 60s 周期、切回可见或用户手动重试恢复。
- **权限与安全边界不变**：`refreshed` 为纯布尔元信息，不泄露仓库路径、Token、账号或未授权状态；匿名分享的 `Cache-Control: no-store` 与白名单投影不变。
- **回滚路径**：本次无持久化 schema 或迁移改动，回滚代码即可完全恢复。

## 关键取舍

- **用显式 `refreshed` 字段而非前端猜 `capturedAt` 年龄**：时间戳容易受时钟漂移或刚刚无变化 `checkedAt` 未变影响；服务端直接返回是否已执行 `refresh` 是唯一事实来源且仅增加一个布尔字段。
- **抽出 `useRefreshCycle` 而非三处复制**：三处 Provider 原本已存在高度一致的 `setTimeout` + `visibilitychange` + 清理代码，统一后仅新增一个约 55 行的小 Hook，直接消除状态机分叉与漂移风险。
- **保持 `automatic = true` 不递增 `refreshVersion`**：防止远端无变更时每次打开页面都白白闪动/重载原型或 HTML iframe。
- **工作台 `!enabled` 状态重置**：在 `onCleanup` 中中止请求并清空上下文状态即可满足登出/切回首页需求，无需在 `useRefreshCycle` 中塞入业务特定字段。

## 验证策略

- **自动化单测/集成测试（`apps/web/test/shares.test.ts`）**：校验 Trail 分享与原型分享接口在缓存命中时返回 `refreshed: false`，在 `?refresh=1`、冷启动无缓存、以及 `SHARE_SOURCE_UNAVAILABLE` 兜底重试时返回 `refreshed: true`。
- **静态检查与构建**：`pnpm typecheck`、`pnpm test`、`pnpm build:web` 全部通过。
- **独立审查与黑盒验收**：并行执行白盒代码审查、前端审查与隔离环境（临时 `OPENFOLIO_DATA_DIR` 与临时端口 `next start`，不触碰 11117 常驻服务）黑盒验收，实测三个入口的首屏 SWR 请求序列、冷启动不重复刷新、隐藏标签页延迟刷新与失败不重试。
