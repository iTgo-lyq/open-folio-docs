# 验收记录：`register-pr-branch-warning`

## 改动范围

### T1：`register-pr` 源/目标分支非阻断警告
- `packages/cli/src/pr-warnings.ts`：新增共享辅助函数 `checkRegisteredPrBranches`，通过 `platform.getPrState` 核对登记 PR 的 `headBranch` 与 `baseBranch`，偏离预期或平台查询失败时返回非阻断警告（多行错误自动折为单行，不抛异常）。
- `packages/cli/src/commands/change/register-pr.ts`、`packages/cli/src/commands/change/handoff-stage.ts`、`packages/cli/src/commands/change/index.ts`：将 `changeRegisterPr` 拆分为独立命令模块，合并幂等与更新路径的告警与输出逻辑，为主仓与 `--submodule` 子模块 PR 接入分支告警。
- `packages/cli/src/commands/topic.ts`：为 `topicRegisterPr` 主仓与 `--submodule` 子模块批次 PR 接入分支告警。
- `packages/cli/src/help.ts`、`docs/project/specs/spec-trail/spec.md`、`cli-help.zh.md`、`cli-io.zh.md`：同步更新命令帮助与契约文档。

### T2：`change handoff` 改为读取目标 worktree 的 `.spectrail/workflow.json`
- `packages/cli/src/commands/change/handoff-stage.ts`：`changeHandoff` 检出/复用目标 worktree 后先执行 `fastForwardEmptyBranchToTarget`，再调用 `requireWorkflowConfig(actualAbsPath)` 加载目标 worktree 自身的 `.spectrail/workflow.json`（缺失或损坏时显式抛出带目标工作区与分支上下文的 `WORKFLOW_INVALID`，不静默回退调用方配置）；将其传入 `cloneOrSyncDocRepo`、`handoffManagedSubmodules`（移除参数中的旧 `ctx`）及 JSON `submodules` 判定。
- `docs/project/specs/spec-trail/spec.md`、`docs/project/specs/spec-trail/cli-io.zh.md`：同步更新 `handoff` 契约说明。
- `.agents/skills/spec-trail/cli.mjs`：通过 `pnpm build:skill` 重新打包分发产物（575.4 KB）。
- `packages/cli/test/cli.test.mjs`：补齐 T1（父 Change、独立分支 Topic、子模块、幂等、404 降级）与 T2（`develop` 禁用子模块而父 Change 启用子模块 + 忽略子模块、目标 worktree 损坏 `workflow.json` fail-closed）端到端回归测试。

## 实测验证证据

1. **全量类型检查、构建与自动化测试**（隔离 worktree 内执行 `pnpm typecheck && pnpm build:skill && pnpm test`）：
   - TypeScript 全仓严格类型检查通过（`core` / `cli` / `plugin` / `ui` / `web` / `site`）；
   - `pnpm build:skill` 重建 `.agents/skills/spec-trail/cli.mjs`（575.4 KB）；
   - `packages/core` + `packages/cli` + `packages/plugin` 77/77 通过；`@open-folio/web` 20/20 通过；微调 T2 错误文案后重跑 `pnpm typecheck && pnpm build:skill` 及 `submodule collaboration E2E` 通过。
2. **T1 定向边界实测**：
   - 多行 `gh` stderr 错误：退出码 `0`，状态已落盘，告警折为单行；
   - 未初始化子模块工作区 + `workflow.submodules.branches` 覆盖目标分支（`override-branch`）：精准告警目标分支 `develop` 与推导分支 `override-branch` 不一致；
   - 无匹配平台适配器的自定义 PR 链接：退出码 `0`，成功落盘并输出无法核对的单行告警。
3. **T2 定向边界实测**：
   - 冷主工作区（`develop` 无任何 `.git/modules/` 且未启用子模块）+ 已复用空子 worktree，父 Change 新增子模块并开启 `submodules.enabled: true` 后在 `develop` 重跑 `cli change handoff --id c1`：自动快进对齐、首次克隆 `ext/sub` 并输出首次克隆提示、创建本地分支 `change/c1` 与安装护栏；
   - 目标 worktree 缺失 `.spectrail/workflow.json`：返回退出码 `1`、`WORKFLOW_INVALID`，消息带目标工作区与分支上下文且不附带误导性 `cli init` 建议。

## 独立评审结论

- **T1 设计评审**：`Approve`（`Human review not needed`）。
- **T1 白盒代码评审**：初审 `No-Go`（`CR-001` 拆分 `register-pr.ts` 并消除 4 处重复组装、`CR-002` 规范告警空格）→ 复核 **`Go`**。
- **T2 设计评审**：`Approve`（`Human review not needed`；采纳移除 `handoffManagedSubmodules` 旧 `ctx` 参数与上下文包装 `WORKFLOW_INVALID`）。
- **T2 白盒代码评审**：**`Go`**（顺手采纳 P3 冒号文案微调）。

## 遗留项与风险

- `githubAdapter.getPrState` 沿用既有 30s 超时；网络完全无响应时 `register-pr` 会在落盘后最多等待 30s 再降级输出警告并正常退出（无数据丢失风险）。
- `register-pr` 严格仅输出非阻断警告，未改动 `cli status`、`cli change archive` 或 `cli ci check-pr` 既有硬门禁。
