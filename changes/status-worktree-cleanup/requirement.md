# 需求：强化归档后工作区清理指引与 `cli status` 提醒

## 目标

1. 补齐 `spec-trail` Skill 中 Change PR 合入后的 worktree/分支清理要求，并精要注明常见宿主的工作区绑定/解绑工具名，避免清理当前会话绑定 worktree 时导致 `cwd` 失效。
2. 在 `cli status` 中增加本地已终结工作区（已合入/已取消 Change、已归档 Spike）的残留检测与待办提醒，作为统一的清理触发时机。

## 范围

- **Skill 文档（中英同步，保持精要）**：
  - `skills/spec-trail/SKILL.zh.md` / `SKILL.md`：
    - 独立 worktree 绑定处补充常见绑定工具示例（Claude Code `EnterWorktree`、Codex `codex_app__attach_worktree`）。
    - 收尾与授权底线及 Change 归档阶段补充：Change PR 合入后按 `cli status` 提示清理分支/worktree；清理分支/worktree 前统一先核对无未推代码/文档改动与进程占用并经用户明确确认，若当前对话绑定了该 worktree 再先调用解绑工具（如 Claude Code `ExitWorktree`、Codex `codex_app__remove_attachment` 传入 `attachment_type: "worktree"`）切回主工作区后删除。
  - `skills/spec-trail/references/archiving.zh.md` / `archiving.md`：
    - 第 2 节补充 PR 合入后由 `cli status` 提示残留 worktree/分支、经用户确认先解绑再清理并按需快进主工作区（不重复罗列工具名）。
- **CLI（`packages/cli`）**：
  - `cli status` 在同步文档仓并完成 PR 合入状态回写后，扫描本机关联 worktree，识别已终结（`merged` / `cancelled` Change 或已归档 `settled` / `dropped` Spike）且未与活跃项或待合入项重名的残留 worktree，输出对应待办及 `--json` 的 `cleanupWorktrees` 字段。
- **Specs 与分发产物**：
  - 同步 `docs/project/specs/spec-trail/`（`spec.md`、`cli-io.zh.md`、`cli-help.zh.md` 如有变化），运行 `pnpm build:skill`、`pnpm token-report` 与全量测试。

## 不做项

- 不由 CLI 自动删除 worktree 或分支（严格遵守清理需用户明确确认底线）。
- 不在 `cli change archive` 时催促清理（归档时 PR 尚未合入，可能存在评审返工）。
- 不扫描无 worktree 挂载的孤立本地历史分支，避免对人工保留分支产生误报。

## 验收标准

- Change PR 处于 `OPEN`（`status: "archived"`）时，`cli status` 不提示清理其 worktree。
- Change PR 合入（首次翻转 `merged` 或后续再次运行 `cli status`）、Change `--mode keep` 取消、Spike 归档后，若本地仍存在对应关联 worktree，`cli status` 在 `actions` 与 `--json` 的 `cleanupWorktrees` 中给出相对路径与分支提醒；若当前就在该 worktree 内运行，`current: true`、`worktree: "."` 并提示先解绑/切回主工作区。
- 若已归档 ID 被新活跃 Change/Spike 复用，或存在同名待合入 `status: "archived"` Change，绝不误报清理。
- 主工作区（`listWorktrees()[0]`）绝不进入清理列表；移除对应 worktree 后提醒自动消失。
- `pnpm typecheck`、`pnpm test`、`pnpm build:skill`、`pnpm token-report` 全部通过且 Skill 增量精要无重复。
