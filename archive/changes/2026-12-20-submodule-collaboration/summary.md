# 一屏决策摘要：Git Submodule 协同交付一等支持

## 核心机制
- `.spectrail/workflow.json` 新增显式开关 `submodules: { enabled, ignore?, branches? }`；`enabled !== true` 时零影响，且 `ignore` 同时被工作区守卫跳过。
- `change.json` / `topic.json`（保持 `schemaVersion: 2`）新增可选 `submodulePrs`，主子仓 PR 目标分支保持 1:1 递归一致，上游分支支持按需懒创建。
- `change handoff` 按白名单（复用本地 `.git/modules` 对象）初始化受管子仓、创建本地 `change/<id>` 分支并安装子仓 `pre-push` 护栏。
- `stage --to accept` 与 `archive` 放行已提前 `MERGED` 且 gitlink 对齐/包含 `mergeCommit` 的子仓 PR，并联动其余 `OPEN` PR 转 Ready；反归档遇任一已 `MERGED` 子仓 PR 硬阻断，否则联动退回 Draft。
- 新增 `cli change sync-submodules` 精准把 gitlink 刷至子仓 PR 的 `mergeCommit` 并防回退（锁外推送避免死锁）；`cli ci check-pr` 保持纯离线三点 diff 校验登记完整性。
- Multica 关联全部子仓 PR 且对含 `submodulePrs` 的 Change 强制主 PR 优先关联（Change 保持原生 `prAutoComplete`，Topic 维持 `"off"`）；OpenFolio Web 按 `owner/repo` 分组查询跨仓 PR 并在详情与列表展示（含 Topic `+N 子仓` 徽标）。

## 关键取舍与非目标
- 采用显式 `submodules.enabled` 开关而非默认开启，避免存量只读第三方 submodule 仓升级后被误拦。
- `handoff` 仅建本地子仓分支而不预推远端，避免未改动子仓产生大量远端空分支与多仓分布式回滚风险。
- 不把 `cli ci check-pr` 改为联网命令；子仓远端禁直推与 gitlink 祖先可达校验仍交由平台保护分支和宿主联网 CI。
- 不固化主仓 `archivedHeadSha`，用 `sync-submodules` + `mergeCommit` 区分机械刷 gitlink 与实质改动。

## 风险、不可逆影响与恢复
- 双端严格 Schema（`packages/core` 与 `apps/web`）需同步升级，避免旧版 OpenFolio 将含 `submodulePrs` 的 Change 标为 `STATE_SCHEMA_INVALID`。
- 归档/反归档涉及跨仓外部 PR 状态切换，先完成全部只读校验再执行写操作；部分切换失败返回 exit code 2 与 `completedSteps` 供手动补齐。
- `handoff` `--reference` 共享本地对象引用；勿在主仓 PR 开启前手动在子仓 PR 标题中写 Multica Issue 编号并提前合入。
- 开发期不提前升版根 `package.json`。

## 当前状态与待人工验收
- 实现与审查修复已推送至 Draft PR #35（`2e9f8ff`、`2b6fc86`、`d06e7f1`、`6b34105`、`3270e0e`、`eef4b77`），`pnpm typecheck`、`pnpm test`（72/72、20/20）、`pnpm build:web` 均通过。
- 独立前端评审 `Go`、独立白盒评审 `initial No-Go` -> 修复 -> `verification Go`。
- 详见同目录 `acceptance.md`；当前停在 `accept` 阶段待人工验收确认后再执行 `archive` 与合入。
