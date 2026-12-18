# 实施计划：开发机常驻服务托管与工作台共享读取性能优化

参考文档：[requirement.md](./requirement.md)、[technical.md](./technical.md)。按垂直切片 `T1 -> T2 -> T3` 依次交付与验证，每一步均保持仓库可编译、测试通过。

## T1：双仓采集解耦、流式增量 `readTrailHistory`、热快照缓存与 `RefreshOutcome` 契约

- **目标**：重塑 `GitReader`（纯原语）与 `SnapshotStore`（编排与缓存）职责边界，落定 `RefreshOutcome`（含 `docStatus`）及共享并发/错误隔离契约，实现代码仓浅拉取、双仓按各自 commit 独立复用、流式增量历史缓存与热快照内存缓存。
- **核心改动**：
  - `GitReader`（`apps/web/src/server/git.ts`）：抽离 `prepareGitInvocation` 共享隔离环境；`fetchBranch` 支持 `shallow: true`（`--depth=1`）；新增 `readWorkflow`、`isAncestor`（精确区分退出码与中止/错误）与基于 `spawn` + 原始 `Buffer` `0x1e` 切分的流式增量 `readTrailHistory`（移除 64 MB 整块缓冲、静默吞错及废弃的 `collect`）。
  - `SnapshotStore`（`apps/web/src/server/store.ts`）：承接双仓复用判断（仅对 `doc.readable` 校验磁盘 blob 完好、保持限额预算守恒）、低权限刷新保护（`docStatus: "preserved-denied"` 保留共享文档数据且从旧快照还原 PR 映射跳过 PR 重查）、`beforePublish` 后原子写 `trail-history.json`、共享 `isCallerScopedError` 判定不写入共享 `errorMap`、`while (true)` 串行并发刷新队列，以及插入时强制上限 3 份的进程内热快照与 `currentId` 内存缓存；同步在 `repositories.ts` 与既有 `trails-index.test.ts` 解包 `RefreshOutcome.snapshot` 保持 T1 独立可编译通过。
- **自测验证**：基于真实本地临时 Git 裸仓补充集成测试覆盖双仓解耦（含 `FILE_TOO_LARGE` 复用）、代码仓浅拉取深度、中文 UTF-8 跨 chunk 流式增量/force-push/错误传播 `readTrailHistory`、热快照缓存与并发错误隔离；运行 `pnpm typecheck` 与 `pnpm --filter @open-folio/web test`。

## T2：多用户共享 `repositories-v3` 实例、去重后台刷新与代理头兼容

- **目标**：将所有工作台统一到共享单仓库实例，后台刷新按 `(repoKey, integrationBranch)` 去重并按 `RefreshOutcome.docStatus` 自动故障切换，确保多用户权限隔离与代理头兼容。
- **核心改动**：
  - `Repositories`（`apps/web/src/server/repositories.ts`）：缓存根切换至 `OPENFOLIO_DATA_DIR/repositories-v3`，`cacheIdentity` 去掉 `workspaceId`，删除闲置 `folioStoresV2`，抽离 `createRepositoryReader` 统一将 `docs.git` 落盘于 `<sourceKey>/docs.git` 且将 `gitTransport` 延迟至实际刷新路径；适配 `ReadContext.refresh` 返回 `RefreshOutcome`（`repository-api.ts` 消费 `outcome.snapshot`）。
  - `BackgroundRefresher`（`apps/web/src/server/background-refresh.ts`）：`noteRepositoryActivity` 与 `targetKey` 去除 `workspaceId` 聚合候选 `{ binding, repository }`；维护并同步清理 `preferredWorkspace`，仅当 `outcome.docStatus === "refreshed"` 时锁定首选绑定，遇 `isCallerScopedError` 或 `docStatus !== "refreshed"` 时清除失效首选并切换下一候选。
  - `personal-http.ts`：抽离 `isSecureRequest` 兼容逗号分隔 `x-forwarded-proto` 头。
- **自测验证**：补充多用户共享实例、低权限刷新防护、跨用户并发错误隔离、后台刷新去重与多绑定故障切换、以及多级代理头单测；运行全量 `pnpm typecheck` 与 `pnpm test`。

## T3：开发机生产常驻托管脚本（`service:*`）、双槽无污染构建与实机黑盒验收

- **目标**：提供不污染 Git 工作区的双槽生产构建与常驻守护脚本，默认监听 `[::]:11117` 复用本机 Merlin 代理，并固化合入 `develop` 后的重启约定。
- **核心改动**：
  - `apps/web/tsconfig.json`（排除 `.next-service-a` / `.next-service-b`）、根 `.gitignore`（忽略 `.next-service-*/` 与 `tsconfig.service-*.json`）与 `apps/web/next.config.ts`（仅当 `OPENFOLIO_BUILD_DIR` 匹配 `/^\.next-service-(a|b)$/` 时使用独立 gitignored `typescript.tsconfigPath` 且显式 `include` 槽位类型目录）。
  - 新增 `scripts/lib/service-config.mjs`（fail-fast 校验 `OPENFOLIO_HOST` / `OPENFOLIO_PORT` / `OPENFOLIO_DATA_DIR`）与 `scripts/service.mjs`（直接 spawn `next/dist/bin/next` 并显式注入 `NODE_ENV`/`OPENFOLIO_BUILD_DIR`/`OPENFOLIO_DATA_DIR`、进程组信号停止并等待 `ESRCH`、双槽交替构建防中断、`--no-build` 沿用当前槽位、早退快败 + `[::1]`/`127.0.0.1` 双栈 `/api/session` 探活），并在根 `package.json` 注册 `service:start|stop|restart|status|logs`。
  - 在 `AGENTS.md` 补充合入 `develop` 后执行 `pnpm service:restart` 与严禁泄露 Merlin 公开 URL 的运维约定。
- **自测验证**：
  - 验证 `service:start`、`status`、`restart`（含构建失败保留旧进程与 `git status` 零脏文件）、`logs`、`stop` 全流程；
  - 执行独立白盒代码评审与黑盒实机验收（含 `[::1]:11117`、`127.0.0.1:11117` 及 Merlin 代理链路真实登录/刷新测试，并核查代理 `Host`/`X-Forwarded-Proto` 行为与零公开 URL 泄露）。
