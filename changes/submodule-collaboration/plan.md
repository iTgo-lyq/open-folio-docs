# 实现计划：Git Submodule 协同交付一等支持

## 任务清单（垂直切片，默认串行 `T1 -> T5`）

| 任务 | 前置 | 可独立验证的交付结果 |
| :--- | :--- | :--- |
| **T1** | — | Core Schema、`packages/core/src/submodules.ts` 引擎、`PrPlatformAdapter` 扩展与核心单测通过 |
| **T2** | T1 | CLI `handoff` 白名单初始化/本地分支/护栏、`workspace-guard` ignore、`register-pr`、`topic` 与分支守卫可用（完成后早开 Draft PR） |
| **T3** | T2 | CLI `archive` 联动 Ready/放行已合、`unarchive` 阻断/退 Draft、`sync-submodules`、`status` 中间态与终态、纯离线 `ci check-pr` 及多仓 E2E 集成测试通过 |
| **T4** | T1 | Multica 多 PR 同步（主 PR 优先关联、Change 保持原生 `prAutoComplete`）与 OpenFolio Web 跨仓 PR 分组查询/展示/测试通过 |
| **T5** | T3, T4 | 双语 Skill 文档、本仓 Specs 同步，`pnpm build:skill` / `token-report` / `typecheck` / `test` / `build:web` 全绿 |

### T1 — Core Schema、子模块引擎与平台适配（`packages/core`）
- 扩展 `types.ts`、`schema.ts`（`WorkflowSubmodulesConfig`、`SubmodulePrState`、`ChangeState.submodulePrs`、`TopicState.submodulePrs`）。
- 新增 `submodules.ts` 并从 `index.ts` 导出（路径规范化、开关/ignore、`.gitmodules` 解析、跨协议 URL 匹配、目标分支 1:1 解析、三点 diff 改动判定、`gitlink` 读取、懒建上游分支）。
- 扩展 `PrPlatformAdapter`（`mergeCommit`、`repoCwd`）与 `githubAdapter.getPrState`（解析 `mergeCommit.oid`）。
- `publish.ts` 的 `commitAndPushSingleArchiveMerge` 增加锁内 `submodulePrs` 一致性校验。
- 在 `packages/core/test/core.test.mjs` 补充核心用例并运行通过。

### T2 — CLI 工作区、护栏、PR 登记与 Topic 支持（`packages/cli`）
- 更新 `workspace-guard.ts` 尊重 `ignore` 并提供 `assertModifiedSubmodulesReady`。
- `context.ts` + `hook.ts` 增加 `installSubmoduleGitHooks` 与 `hook pre-push --submodule`。
- 更新 `handoff-stage.ts`（`handoff` 白名单 `--reference` 初始化、空分支快进对齐、本地 `change/<id>`、护栏、`--ensure-submodule-base`；`stage --to accept`；`register-pr --submodule` 与防误登）。
- 更新 `branch-guard.ts`、`update.ts`、`archive-cancel.ts`（`cancel --mode delete`）覆盖 `submodulePrs`（`rename.ts` 已委托 `branch-guard.ts`，无需重复改动）。
- 更新 `topic.ts`（`register-pr`、`update --remove-pr`、`archive`、`cancel --mode delete` 覆盖 `submodulePrs`）。
- 推送并早开 Draft PR，立即 `cli change register-pr --url <url>` 并发布文档仓。

### T3 — CLI 归档、反归档、`sync-submodules`、`status` 与纯离线 `ci check-pr`
- 更新 `changeArchive`（前置校验主/子 PR、放行已 `MERGED` 且 gitlink 对齐的子仓 PR、归档后联动转 Ready）。
- 更新 `unarchiveChange`（任一子 PR 已 `MERGED` 硬阻断；均未合入时联动退回 Draft 后移回 `changes/<id>/`）。
- 新增 `commands/change/sync-submodules.ts` 并注册到 `change/index.ts` 与 `help.ts`。
- 更新 `status.ts` & `status-render.ts`（全景 PR 状态、中间态待办、主合子未合异常告警、全 `MERGED` 才翻 `merged`、清理待办含子仓远端分支）。
- 更新 `ci.ts`（纯离线三点 diff 判定改动受管子仓，校验 `submodulePrs` 完整性与仓库 URL 匹配）。
- 在 `packages/cli/test/cli.test.mjs` 补充真实多本地 bare 仓 E2E 集成测试并跑通（覆盖 squash-merge 导致 `mergeCommit !== changeBranchHead` 时的 `sync-submodules` 与 `archive` fetch-before-ancestor 路径）。

### T4 — Multica 同步与 OpenFolio Web
- 更新 `packages/core/src/multica/description.ts` 与 `sync.ts`（展示并关联子仓 PR，Change 保持原生 `prAutoComplete` 并强制主 PR 优先关联护栏；仅 Topic 维持 `prAutoComplete: "off"`），补充 `packages/cli/test/multica.test.mjs`。
- 更新 `apps/web/src/lib/model.ts`、`server/schema.ts`、`server/providers/github.ts`（按 `owner/repo` 分组 GraphQL 查询，单子仓失败局部降级）、`server/trails.ts`、`server/store.ts`、`server/agent-share.ts`。
- 读取 `frontend-development` skill 后更新 `components/trail-detail.tsx` 与 `components/trails-directory.tsx` 展示主/子仓 PR 卡片与紧凑数量徽标。
- 补充 `apps/web` 自动化测试并跑通。

### T5 — Skill 文档、Specs 与全仓构建验证
- 更新 `skills-src/spec-trail/SKILL.md` / `SKILL.zh.md`（一句话内联核心预期）、`references/archiving.md` / `archiving.zh.md` 与 `references/setup.md` / `setup.zh.md` 第 6 节（不单建 `submodules.md`）。
- 更新 `docs/project/specs/spec-trail/` 与 `docs/project/specs/workbench/trails-tracking/spec.md`。
- 执行 `pnpm build:skill`、`pnpm token-report`、`pnpm typecheck`、`pnpm test`、`pnpm build:web` 确认全绿。
