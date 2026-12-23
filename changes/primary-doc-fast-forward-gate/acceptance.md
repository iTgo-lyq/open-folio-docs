# 验收

`cli status` 只同步和检查当前工作区的文档仓。无法快进时，文本首行与 JSON 的 `actions` 首位提示暂停任务、询问用户并等待答复。命令仍以退出码 `0` 返回诊断。

中英文 SpecTrail Skill 在讨论阶段明确要求，正式推进到执行前须获得用户明确授权。需求阶段可以登记 Change 和记录需求。

## 验证

- 隔离 Git 回归覆盖主工作区的提交分叉、本地未提交改动冲突和独立 worktree 分叉。主工作区存在冲突时，独立 worktree 的 `status` 成功快进自己的文档仓，主工作区的远端跟踪引用保持原值。
- `pnpm typecheck`、`pnpm test` 和 `git diff --check` 均通过，共通过 98 项测试。PR 的 Typecheck & Test 检查通过，目标分支合并预检通过。
- 已重建分发产物。按 `o200k_base` 统计，SpecTrail Skill 英文源码和英文分发各增加 13 token，中文源码增加 16 token。

用户已明确授权直接归档并合入。

[Draft PR #49](https://github.com/iTgo-lyq/open-folio/pull/49)，提交 `df7396a`。归档检查在 Change 归档后随 PR 转为 Ready 重新运行。
