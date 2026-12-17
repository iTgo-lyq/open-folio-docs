# 验收汇总：开发机常驻服务托管与工作台共享读取性能优化

- **Change**：`service-hosting-and-read-perf`（Topic：`openfolio-service`）
- **草稿 PR**：https://github.com/iTgo-lyq/open-folio/pull/7
- **验收提交**：`7a051cb`
- **总结论**：**自验通过（有条件通过，待人工确认）** — 白盒复审 `Go`，黑盒验收 5 通过 / 2 降级（本地真实 Git + 外部 GitHub API 桩）/ 0 失败，详见 [acceptance.html](./acceptance.html)。

## 实际交付范围

1. **双仓采集解耦、代码仓浅拉取、流式增量历史与热缓存**（`apps/web/src/server/git.ts`、`store.ts`、`errors.ts`）
   - `GitReader` 收敛为纯 Git 原语：代码仓 `--depth=1` 浅拉取、`readWorkflow`、`isAncestor` 与原始 `Buffer` 按 `0x1e` 切分的流式增量 `readTrailHistory`（自动识别 force-push 回退全量、取消静默吞错、增量与全量协作者排序 100% 一致）。
   - `SnapshotStore` 编排代码仓与文档仓按各自 commit 独立复用（含 `FILE_TOO_LARGE` 不可读文件兼容与统一限额预算守恒）、`trail-history.json` 在 `beforePublish` 后原子持久化、调用方私有错误不污染共享 `errorMap`、`while (true)` 串行并发队列隔离，以及每仓库上限 3 份的进程内热快照内存缓存。
2. **多用户共享单仓库实例与去重后台刷新**（`apps/web/src/server/repositories.ts`、`repository-api.ts`、`background-refresh.ts`、`personal-http.ts`）
   - 缓存根切换至 `OPENFOLIO_DATA_DIR/repositories-v3/<sourceKey>/`，消除按 `workspaceId` 的 N 份重复克隆与快照；热读路径延迟 `gitTransport` 构造。
   - 低权限用户（无文档仓权限）触发刷新时以 `docStatus: "preserved-denied"` 保留共享有效文档仓数据与 PR 元信息，读取侧仍经 `authorizedSnapshot` 严格剥离。
   - `BackgroundRefresher` 按 `(repoKey, integrationBranch)` 去重，基于 `RefreshOutcome.docStatus` 锁定首选工作台并在失权/限流/文档仓无权限时自动切换其他绑定。
   - `personal-http.ts` 抽离 `isSecureRequest` 兼容多级反向代理 `x-forwarded-proto` 头。
3. **开发机生产常驻托管与运维约定**（`scripts/lib/service-config.mjs`、`scripts/service.mjs`、`apps/web/next.config.ts`、`apps/web/tsconfig.json`、`.gitignore`、`package.json`、`AGENTS.md`）
   - 新增 `pnpm service:start|stop|restart|status|logs`（支持 `pnpm ... -- --no-build` / `--lines N` 与 `--help`），直接托管 `next/dist/bin/next` 生产进程，默认监听 `[::]:11117` 并双栈探活 `http://[::1]:11117/api/session` 与 `http://127.0.0.1:11117/api/session`。
   - 交替双槽 `.next-service-a/b` 构建配合独立 gitignored `tsconfig.service-<slot>.json`，保障构建失败 0 中断且 `git status` 零污染；启动前预检端口占用防止错写 PID；`tailLog` 限制尾读 256 KB。
   - `AGENTS.md` 固化合入 `develop` 后执行 `pnpm service:restart` 及严禁公开代理 URL 入库/入日志红线。

## 自动化验证证据

- `pnpm typecheck`（全仓 5 个包）：通过（0 错误），且在 `.next-service-a` 与 `.next-service-b` 均已构建状态下保持通过。
- `pnpm test`：全仓 46 项测试通过（`packages/{core,cli,plugin}` 36/36 + `apps/web` 10/10，含新增 [shared-store-perf.test.ts](../../../apps/web/test/shared-store-perf.test.ts) 核心流程与回归用例）。

## 独立白盒代码评审结论

- **初审（`884d5e1`）**：`No-Go` — 发现 `CR-001`（P1 端口占用前检缺失）、`CR-002`（P2 `isManagedNextProcess` 过宽及 `sendSignal` 回退跳空）、`CR-003`（P2 中止信号被降级吞掉）、`CR-004`（P2 `tailLog` 无界读盘）、`CR-005`（P3 闲置死代码）。
- **复审（`77f636f`）**：**`Go`** — 上述 5 项及黑盒缺陷 `AC-1`/`AC-6` 全部验证闭环，无直接回归。

## 独立黑盒验收结论

- **完整报告**：[acceptance.html](./acceptance.html)（含 3 张经真实 Merlin HTTPS 代理的无头 Chromium 截屏，均位于 `./assets/` 且零公开 URL 泄漏）。
- **汇总（`7a051cb`）**：**5 通过**（`AC-1`、`AC-2`、`AC-3`、`AC-6`、`AC-7`）/ **2 降级验证**（`AC-4`、`AC-5`：受外部 GitHub 多真实账号 Token 环境限制，改用本地真实 Git 裸仓 + 真实 HTTP 路由 + 外部平台 Stub 完整验证）/ **0 失败** / **0 需人工**。
- **关键实测指标**：
  - Merlin HTTPS 代理链路：首页及 13 份 `/_next/static/*` 全部 200，跨源写请求返回 403 `ORIGIN_DENIED`，同源注册/登录/刷新保活正常且 Cookie 携带 `HttpOnly; SameSite=Lax; Secure`。
  - 双槽重启与运维：`service:restart`（`a -> b`）切换停服窗口约 403 ms，构建失败旧服务不中断，端口被占用时快败且不写脏 `service.json`，`tailLog` 38/38 边界用例通过（8.20 MB 日志响应 ~41 ms，256 KB 内存上限生效）。
  - 读取性能：热快照 P50 `0.0017 ms` vs 冷读盘 `0.1822 ms`（约 107x）；8 组增量/回流/多提交/force-push `readTrailHistory` 与冷全量扫描 100% 逐项一致；代码仓真实浅克隆深度为 1。

## 残余风险与待人工确认项

- **多账号真实 GitHub 远端验证（降级项 `AC-4`/`AC-5`）**：已通过本地真实 Git 仓 + HTTP 路由验证所有共享/权限/故障切换逻辑；如需在合入并重启常驻服务后用真实两个 GitHub 账号实测，可在合并重启后顺手复核。
- **归档前同步 Specs**：确认验收通过后，需按 SpecTrail 归档流程同步更新 `docs/project/specs/workbench/spec.md`（将缓存目录约定更新为 `repositories-v3/<sourceKey>/` 共享单实例并记录常驻服务与性能契约），再归档 Change 并待你确认后合入 `develop` 与执行主工作区 `pnpm service:restart`。
