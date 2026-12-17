# 执行记录：`status-worktree-cleanup`

## 实际交付范围

1. **CLI 残留工作区检测（`packages/cli`）**：
   - `packages/cli/src/commands/status.ts` 与 `status-render.ts`：新增 `collectCleanupWorktrees`、`CleanupWorktreeItem` 与 `actions` 提醒文案；在 `reconcileArchivedPrs` 完成后扫描 `listWorktrees(repoRoot).slice(1)`，识别已终结 `change/*`（`merged` / `cancelled`）与 `spike/*`（`settled` / `dropped`），并守卫同名活跃项、磁盘活跃目录、同名待合入 `archived`/`pendingMerge`（含 `MERGED_LOCAL`）与 `store.errors` 损坏文件；缺失配置/未初始化返回 `cleanupWorktrees: []`。
   - `packages/cli/test/cli.test.mjs`：补齐合并前不提示、合并后主工作区与 worktree 内（`current: true`、`worktree: "."`）检测、清理后消失、取消 Change / 归档 Spike、ID 复用、待合入/`MERGED_LOCAL` 与损坏 JSON 防误报用例。
2. **双语 Skill 指引（`skills/spec-trail/`）**：
   - `SKILL.zh.md` / `SKILL.md`：精要补齐宿主绑定/解绑工具示例（Claude Code `EnterWorktree`/`ExitWorktree`、Codex `codex_app__attach_worktree` / `codex_app__remove_attachment` 配 `attachment_type: "worktree"`），并将 Change PR 合入后清理纳入闭环（核对无未推代码/文档改动与进程占用 → 用户确认 → 已绑定先解绑切回主工作区 → 删除）。
   - `references/archiving.zh.md` / `archiving.md`：补充 PR 合入后按 `cli status` 提示清理与按需快进主工作区（不重复工具名）。
3. **Specs 与分发产物**：
   - 同步 `docs/project/specs/spec-trail/spec.md`、`cli-help.zh.md`、`cli-io.zh.md`、`packages/cli/src/help.ts`，运行 `pnpm build:skill` 更新 `.agents/skills/spec-trail/`。

## 验证命令与结果

- `pnpm build:skill`：通过（`.agents/skills/spec-trail/` v1.1.0，`cli.mjs` 234.5 KB）
- `pnpm typecheck`：全部 5 个包（`core`、`cli`、`plugin`、`ui`、`web`）0 错误通过
- `pnpm test`：`packages/{core,cli,plugin}` 28/28 通过，`apps/web` 6/6 通过
- `pnpm token-report`（`o200k_base`）：
  - `spec-trail/SKILL.md`：EN `2152 -> 2240`（`+88`），ZH `2705 -> 2803`（`+98`）
  - `spec-trail/references/archiving.md`：EN `689 -> 731`（`+42`），ZH `853 -> 902`（`+49`）
  - `spec-trail subtotal`：EN `3764 -> 3894`（`+130`），ZH `4631 -> 4778`（`+147`）
  - `DIST TOTAL`：`52244 -> 52374`（`+130`）
