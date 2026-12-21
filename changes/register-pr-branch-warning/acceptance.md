# 验收记录：`register-pr-branch-warning`

## 改动范围

- `packages/cli/src/pr-warnings.ts`：新增共享辅助函数 `checkRegisteredPrBranches`，通过 `platform.getPrState` 核对登记 PR 的 `headBranch` 与 `baseBranch`，偏离预期或平台查询失败时返回非阻断警告（多行错误自动折为单行，不抛异常）。
- `packages/cli/src/commands/change/register-pr.ts`、`packages/cli/src/commands/change/handoff-stage.ts`、`packages/cli/src/commands/change/index.ts`：将 `changeRegisterPr` 拆分为独立命令模块，合并幂等与更新路径的告警与输出逻辑，为主仓与 `--submodule` 子模块 PR 接入分支告警。
- `packages/cli/src/commands/topic.ts`：为 `topicRegisterPr` 主仓与 `--submodule` 子模块批次 PR 接入分支告警。
- `packages/cli/src/help.ts`、`docs/project/specs/spec-trail/spec.md`、`cli-help.zh.md`、`cli-io.zh.md`：同步更新命令帮助与契约文档。
- `.agents/skills/spec-trail/cli.mjs`：通过 `pnpm build:skill` 重新打包分发产物。
- `packages/cli/test/cli.test.mjs`：新增父 Change、独立分支 Topic、子模块、幂等重复登记及 404 降级落盘的端到端回归测试。

## 实测验证证据

1. **全量类型检查、构建与自动化测试**（隔离 worktree 内执行 `pnpm typecheck && pnpm build:skill && pnpm test`）：
   - TypeScript 全仓严格类型检查通过（`core` / `cli` / `plugin` / `ui` / `web` / `site`）；
   - `pnpm build:skill` 成功重建 `.agents/skills/spec-trail/cli.mjs`（575.0 KB）；
   - `packages/core` + `packages/cli` + `packages/plugin` 77/77 通过；`@open-folio/web` 20/20 通过。
2. **定向边界实测（覆盖白盒评审 Verification Focus）**：
   - 多行 `gh` stderr 错误：退出码 `0`，状态已落盘，告警折为单行；
   - 未初始化子模块工作区 + `workflow.submodules.branches` 覆盖目标分支（`override-branch`）：精准告警目标分支 `develop` 与推导分支 `override-branch` 不一致；
   - 无匹配平台适配器的自定义 PR 链接：退出码 `0`，成功落盘并输出无法核对的单行告警。

## 独立评审结论

- **设计评审（Design & Plan Reviewer）**：`Approve`，`Human review not needed`；已采纳路径归位至 `packages/cli/src/pr-warnings.ts`、先落盘后核对及多行错误单行化建议。
- **白盒代码评审（White-Box Code Reviewer）**：
  - 初审 `No-Go`：提出 `CR-001`（将 `changeRegisterPr` 从超千行 `handoff-stage.ts` 拆分至 `register-pr.ts` 并消除 4 处重复告警组装）与 `CR-002`（规范 `无法核对 <subjectLabel>` 空格）；
  - 复核 **`Go`**：`CR-001` 与 `CR-002` 均已闭环，无直接回归。

## 遗留项与风险

- `githubAdapter.getPrState` 沿用既有 30s 超时；网络完全无响应时 `register-pr` 会在落盘后最多等待 30s 再降级输出警告并正常退出（无数据丢失风险）。
- 本次按用户要求严格仅在 `register-pr` 输出非阻断警告，未改动 `cli status`、`cli change archive` 或 `cli ci check-pr`。
