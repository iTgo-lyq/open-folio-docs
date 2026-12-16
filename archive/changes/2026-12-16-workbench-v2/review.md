# 独立实现审查记录

由独立审查 Subagent 对 `change/workbench-v2` 工作区完成全量审阅，发现 10 项实质问题并已全部修复复验：

## 高优先级修复
1. **CI 冷检出 `pnpm typecheck` 缺少 `next-env.d.ts`**：新增 `apps/web/src/ambient.d.ts` 声明 CSS/Module 类型、`.gitignore` 忽略 `*.tsbuildinfo`，CI 增补 `pnpm ui:build && pnpm build:web`，并在删除 `.next`/`next-env.d.ts` 后复验通过。
2. **`PersonalProvider` 中 `connection` 未 `useMemo` 导致工作台每 30 秒闪空重载**：对 `connection` 做细粒度 `useMemo`，并在 `WorkspaceProvider` 中稳定 `readUrl`/`loadWorkbench`、补齐前序 `AbortController` 取消与仅在仓库/连接/分支真正变化时重置数据。
3. **PR 内嵌 `iframe` 缺少校验与沙箱，且 Topic 多 PR 仅能打开首个**：在服务端 `store.ts` 与前端 `trail-detail.tsx` 双向校验 `embedUrl`（仅允许 `https:` 或本机 `http:`），iframe 增加严格 `sandbox` 属性，改为 `__pr_embed__:<index>` 支持多 PR 精确定位。

## 中低优先级修复
4. **GitHub 含 `/` 分支名匹配失败**：`github.ts` 改为逐段编码 `branch.split("/").map(encodeURIComponent).join("/")`，并补单测覆盖 `team/develop`。
5. **仓库发现丢弃手动仓库、限流中断跳页及「重新检查」未重探测**：`discovery.ts` 持久化 `manualRepos`、异常前把剩余未探测项回写 `job.pending`，`personal-home.tsx` 的「重新检查」改为触发 `rediscover(true)`。
6. **依赖解析与重名归档优先级与 `packages/core` 冲突**：引入 `resolveLatestById` 优先匹配活跃/待合入、其次取最新归档；修复 `buildChangeForest` 同名活跃/待合入挂载隔离与 Topic 筛选菜单去重，并补回归断言。
7. **Trail 跨仓指向 Specs 链接失效与 `DocumentSheet` 忽略锚点**：`document.tsx` 支持 Trail 相对/直链跳转代码仓 `specsPath`，`reading-document.tsx` 的 `DocumentSheet` 补齐 `q.da` 锚点滚动。
8. **初始 `/api/session` 失败卡死骨架屏**：`workspace.tsx` 在 `!session && sessionError` 时展示错误与重试按钮。
9. **共享 `SnapshotStore.refresh` 受首个 HTTP 请求断开影响**：`repositories.ts` 改用工作台级 `credentialLease` 执行共享刷新。
10. **看板与细节体验**：看板保留未匹配活跃 Change 的 Spike 与 `mine` Topic 过滤；Trail 链接改为真实查询 URL 并放行 Cmd/Ctrl/中键新标签打开；修复 Strict Mode 下单 Token 自动恢复被中断与空 `writer.lock` 误判。

## 复验结论
全部修复完成后，清零 `.next` / `next-env.d.ts` 重跑 `pnpm typecheck && pnpm ui:build && pnpm build:web && pnpm test`，全部通过。
