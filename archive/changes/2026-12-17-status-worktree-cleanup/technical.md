# 技术方案：工作区清理指引与 `cli status` 残留检测

## 端到端机制

`cli status` 在 `reconcileArchivedPrs` 完成（此时刚合入且推送成功的 PR 已被更新为 `status: "merged"` 并重新加载 `store`）后，调用纯本地只读检查 `collectCleanupWorktrees(repoRoot, store, pendingMerge)` 扫描当前仓库的关联 worktree，生成结构化列表 `cleanupWorktrees` 并追加到 `actions`。

### 检测规则与边界不变量

1. **数据源**：调用既有 `@open-folio/core` 的 `listWorktrees(repoRoot)`（`git worktree list --porcelain`）。
2. **主工作区排除**：固定跳过 `entries[0]`（Git 保证首项为主工作区，不可执行 `git worktree remove`）。
3. **分支过滤**：仅处理 `wt.branch` 非空且经 `inferBranchEntity(wt.branch)` 解析为 `kind === "change"` 或 `kind === "spike"` 的 worktree（忽略 detached HEAD、`topic/*` 及非 SpecTrail 分支）。
4. **重名复用、待合入与损坏文件防误报**：
   - **原始活跃目录与损坏 JSON 守卫**：参考 `assertActiveIdAvailable`，若 `join(store.docDir, plural, ent.id)` 目录在磁盘上存在，**或** `store.errors` 中任一异常路径经 `docPathToScope` 归属为该 `ent.kind`/`ent.id`（无论位于活跃目录还是归档目录），立即跳过，避免损坏的新记录导致误匹配历史已合入归档。
   - `change/<id>`：若 `pendingMerge` 包含该 `id`（含 `OPEN`、`MERGED_LOCAL`、`MERGED_PENDING_SYNC`、`MERGED_UNSYNCED`、`MISMATCH`、`UNKNOWN`），或 `store.activeChanges` 存在同 `id` 活跃项，或 `store.archivedChanges` 存在同 `id` 且 `status === "archived"` 项，立即跳过；否则取 `store.archivedChanges` 中满足 `c.id === ent.id && c.state.branch === wt.branch && (c.state.status === "merged" || c.state.status === "cancelled")`、按 `dirName` 倒序最新的一条。
   - `spike/<id>`：若 `store.activeSpikes` 存在同 `id` 活跃项，立即跳过；否则取 `store.archivedSpikes` 中满足 `s.id === ent.id && s.state.branch === wt.branch`、按 `dirName` 倒序最新的一条（`status` 为 `"settled"` / `"dropped"`）。
   - 无对应归档记录（如 `--mode delete` 已删记录或外部未登记分支）时跳过，宁漏不误报。
5. **相对路径与当前工作区识别**：
   - `const relPath = relative(repoRoot, wt.path).split("\\").join("/") || "."`（与 `handoff-stage.ts` 保持一致）。
   - `const current = relPath === "."`。
   - 按 `current` 优先（`true` 在前），再按 `branch` 字典序稳定排序。

## 共享契约变更

### `cli status --json`

新增顶层字段 `cleanupWorktrees`（向后兼容增量字段；`renderMissingWorkflowOutput` 与 `renderMissingDocOutput` 统一返回 `[]`）：

```ts
export interface CleanupWorktreeItem {
  kind: "change" | "spike";
  id: string;
  status: "merged" | "cancelled" | "settled" | "dropped";
  branch: string;
  worktree: string; // 相对 repoRoot 的 POSIX 路径，在目标 worktree 内运行时为 "."
  current: boolean;
}
```

### 纯文本待办文案（追加到 `actions`，位于文档发布/代码推送待办之后）

状态标签映射：`merged -> 已合入`、`cancelled -> 已取消`、`settled | dropped -> 已归档`。

- `current === true`：
  - `{Change|Spike} \`{id}\` {状态标签}，当前工作区与分支 \`{branch}\` 待清理（请经用户确认后，先解绑/切回主工作区再清理）。`
- `current === false`：
  - `{Change|Spike} \`{id}\` {状态标签}，待清理本地 worktree \`{worktree}\` 与分支 \`{branch}\`（请经用户确认后清理）。`

## 失败路径与容错

- `collectCleanupWorktrees` 为纯本地只读操作，零网络依赖，不修改任何 Git 状态或文档仓文件。
- 当文档仓离线、分叉或推送失败导致记录留在 `pendingMerge`（如 `MERGED_PENDING_SYNC` / `MERGED_LOCAL` / `MERGED_UNSYNCED`）时，按 `pendingMerge` 守卫跳过清理提醒，避免尚未远端同步（甚至本地 worktree 的 `.spectrail/docs` 正存着未推合入提交）就被提示删除。
- 若某 worktree 目录已被手工删除但尚未 `git worktree prune`，`git worktree list --porcelain` 仍会列出其注册项与分支，给出待清理提醒有助释放分支锁定，符合预期。

## 关键取舍

- **不修改 `upstream-gone` 逻辑**：保留 `appendCodeRepoTodos` 既有 `upstream-gone` 契约，避免破坏已有边界语义；清理待办作为独立条目清晰指引收尾。
- **Skill 措辞去重**：宿主工具名（`EnterWorktree` / `codex_app__attach_worktree` 与 `ExitWorktree` / `codex_app__remove_attachment` 配 `attachment_type: "worktree"`）只在 `SKILL.md` / `SKILL.zh.md` 写一次，`references/archiving.*` 仅简述 PR 合入后经用户确认解绑清理与按需快进主工作区，控制 token 增量。

## 验证策略

- 在 `packages/cli/test/cli.test.mjs` 新增与补充端到端自动化测试，覆盖：
  1. Change PR `OPEN` 时不出现在 `cleanupWorktrees`；PR `MERGED` 后主工作区与 worktree 内运行 `cli status` 分别返回 `current: false`（相对路径）与 `current: true`（`"."` + 解绑提示）；
  2. 移除 worktree 后提醒消失；
  3. Change `--mode keep` 取消与 Spike 归档后的残留 worktree 检测；
  4. 同名 ID 被新活跃 Change 复用时不误报；存在同名 `status: "archived"`（待合入）或处于 `pendingMerge`（如 `MERGED_LOCAL`）时不误报；存在同名损坏 JSON（`store.errors`）或磁盘活跃目录时不误报。
- 运行 `pnpm typecheck`、`pnpm build:skill`、`pnpm token-report`、`pnpm test`。
