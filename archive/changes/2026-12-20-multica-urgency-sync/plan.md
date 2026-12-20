# 实施计划：同步 Change 优先级（urgency）到 Multica

> 遵循 [requirement.md](./requirement.md) 与 [technical.md](./technical.md)，按垂直切片顺序串行执行（`T1 -> T2 -> T3`），每完成一项均保持全仓可编译、测试通过。

## T1：Multica 原生 `priority` 映射、建单透传与常规同步静默回写

- **交付目标**：完成 `urgency` ↔ Multica `priority` 5 态双向转换、`client.ts` 的 `priority` 解析/透传、`sync.ts` 的建单透传与常规同步静默回写（`doc publish`、`change stage` 含 `substage` 快路径、`change archive`、`change rename`、解归档回流），保持终态归档与 `cli status` 不回写。
- **涉及范围**：`packages/core/src/multica/{client.ts,config.ts,sync.ts}`、`packages/cli/test/multica.test.mjs`。
- **验证命令与预期**：`pnpm typecheck && pnpm build:skill && pnpm test` 全绿；假 CLI 测试验证 5 态建单透传、`doc publish`/`change stage --substage`/`change archive` 静默改值与清空、终态/缺失字段/`cli status` 不误写。

## T2：`cli change update --urgency` 冲突拦截、`--force` 覆盖与即时同步推送

- **交付目标**：在 `sync.ts` 导出 `inspectMulticaChangeUrgencyBeforeUpdate`、`applyMulticaChangePriority`（严格只写 `priority`，相同值 no-op）及统一 `toMulticaSpecTrailError` 错误码映射；在 `packages/cli/src/commands/change/update.ts` 拆分 `planTargetBranchChange` 与 `resetRemoteBranchCas`（推迟至 `beforeCommit` 内执行并在失败时 CAS 回滚），让 `syncParentAndDescendantLinks` 返回精确改写路径与关联 scope，接入写入前实时核对、冲突 `GATE_FAILED` 带引号引导、`--force` 强制覆盖（含本地无 diff 强刷远端）、混合参数/既有脏 `change.json` 复用 `syncMulticaEntities`、`publishDocScopes` 定向推送与联合回滚，以及 `packages/cli/src/help.ts` 帮助文案更新。
- **前置依赖**：依赖 T1 的 `MulticaPriority` 类型与映射函数。
- **涉及范围**：`packages/core/src/multica/sync.ts`、`packages/cli/src/commands/change/update.ts`、`packages/cli/src/help.ts`、`packages/cli/test/multica.test.mjs`。
- **验证命令与预期**：`pnpm typecheck && pnpm build:skill && pnpm test` 全绿；假 CLI 测试验证一致即时推送、不一致无 `--force` 零副作用拦截（含带引号 `--urgency ""`）、带 `--force` 覆盖与无 diff 强刷、混合参数（`--title`/`--parent` + `--urgency`）同步、未配置/未绑定零回归、`get-error`/`update-error` 失败中止与多文件/分支重置完整回滚、所有写操作携带 `--no-start`。

## T3：接入文档、项目 Specs 同步与分发产物重建

- **交付目标**：更新 `skills-src/spec-trail/references/setup.{md,zh.md}`（补充看板 Display 勾选 **Priority** 及 `urgency` ↔ `priority` 双向与冲突拦截说明），同步 `docs/project/specs/spec-trail/{spec.md,cli-help.zh.md,cli-io.zh.md}`，重建分发产物并核验 token 变化与全量测试。
- **前置依赖**：依赖 T1 与 T2 契约与输出文案定稿。
- **涉及范围**：`skills-src/spec-trail/references/setup.{md,zh.md}`、`docs/project/specs/spec-trail/{spec.md,cli-help.zh.md,cli-io.zh.md}`、`.agents/skills/`（由 `pnpm build:skill` 生成）。
- **验证命令与预期**：`pnpm build:skill && pnpm token-report && pnpm typecheck && pnpm test` 均退出码 0，报告精确 token 变化，随后进入自验与 BOE `folio-test` 实测验收。
