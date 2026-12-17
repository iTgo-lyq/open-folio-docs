# 实施计划：`status-worktree-cleanup`

## T1. `cli status` 残留工作区检测、测试与 Spec 同步

- 在 `packages/cli/src/commands/status.ts` 与 `status-render.ts` 实现 `collectCleanupWorktrees`、`CleanupWorktreeItem` JSON 字段及对应 `actions` 文案，并确保缺失配置/未初始化返回 `cleanupWorktrees: []`。
- 在 `packages/cli/test/cli.test.mjs` 补齐合并后检测、worktree 内运行（`current: true`）、清理后消失、取消 Change / 归档 Spike、ID 复用、待合入/`MERGED_LOCAL` 及损坏 JSON 防误报测试。
- 同步 `docs/project/specs/spec-trail/spec.md` 与 `docs/project/specs/spec-trail/cli-io.zh.md` 的 `cli status` 契约说明。
- 验证：`pnpm typecheck && pnpm test`。

## T2. 精要更新 `spec-trail` Skill 双语文档并重建分发产物

- 更新 `skills/spec-trail/SKILL.zh.md`、`SKILL.md`、`references/archiving.zh.md`、`references/archiving.md`，补齐宿主工作区绑定/解绑工具名与 PR 合入后清理指引，自检去除重复措辞。
- 运行 `pnpm build:skill` 同步 `.agents/skills/spec-trail/`（含 `cli.mjs` 与纯英文文档）并运行 `pnpm token-report` 核算精确 token 变化。
- 验证：`pnpm typecheck && pnpm test` 全量通过。
