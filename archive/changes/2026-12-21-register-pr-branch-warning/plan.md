# 实施计划：`register-pr` 分支非阻断警告

## T1：实现 `register-pr` 分支校验告警、补齐回归测试与契约同步

- **交付目标**：`cli change register-pr` 与 `cli topic register-pr`（主仓及 `--submodule`）在登记时核对 PR 源/目标分支并输出非阻断警告，平台查询失败时降级警告不阻断，全量测试与 CLI 构建产物同步通过。
- **主要改动**：
  - 新增 `packages/cli/src/commands/pr-warnings.ts`（`checkRegisteredPrBranches`）；
  - 接入 `packages/cli/src/commands/change/handoff-stage.ts`（`changeRegisterPr` 主仓与子模块及幂等路径）与 `packages/cli/src/commands/topic.ts`（`topicRegisterPr` 主仓与子模块）；
  - 同步 `packages/cli/src/help.ts`、`docs/project/specs/spec-trail/spec.md`、`cli-io.zh.md`、`cli-help.zh.md`；
  - 在 `packages/cli/test/cli.test.mjs` 新增主仓/子模块、父 Change/Topic、幂等与平台查无此 PR 的端到端回归测试；
  - 运行 `pnpm typecheck && pnpm build:skill && pnpm test` 验证全量通过。

## T2：`change handoff` 改为读取目标 worktree 的 `workflow.json`

- **前置**：依赖 T1 已完成并回流至 `execute`。
- **交付目标**：在 `develop` 等主工作区对父 Change / Topic 下的子 Change 执行 `cli change handoff` 时，先检出并快进目标 worktree，再读取目标 worktree 自身的 `.spectrail/workflow.json` 执行文档仓初始化与受管子模块初始化。
- **主要改动**：
  - 调整 `packages/cli/src/commands/change/handoff-stage.ts`：`fastForwardEmptyBranchToTarget` 后调用 `requireWorkflowConfig(actualAbsPath)`，传入 `cloneOrSyncDocRepo`、`handoffManagedSubmodules` 与 JSON `submodules` 字段判定；
  - 同步 `docs/project/specs/spec-trail/spec.md` 中 `handoff` 契约说明；
  - 在 `packages/cli/test/cli.test.mjs` 新增端到端回归测试（`develop` 未启用 `submodules`、父 Change 分支启用 `submodules` 时从 `develop` 执行子 Change `handoff`）；
  - 运行 `pnpm typecheck && pnpm build:skill && pnpm test` 验证全量通过。
