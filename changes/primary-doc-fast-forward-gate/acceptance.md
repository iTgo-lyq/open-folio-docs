# 验收

本记录对应上一版主工作区范围及提交 `805df67`。当前范围见 [需求](./requirement.md)。

主工作区的文档仓无法快进时，`cli status` 首行提示暂停任务、询问用户并等待答复。状态命令仍以退出码 `0` 返回诊断，JSON 将同一提示放在 `actions` 首位。独立 worktree 的文档仓继续显示原有同步待办。

## 验证

- 隔离 Git 仓库回归覆盖主工作区的提交分叉、本地未提交改动冲突，以及独立 worktree 分叉。检查了提示位置、原有诊断、本地改动保留及独立工作区的发布建议。
- `pnpm typecheck`、`pnpm test` 和 `git diff --check` 均通过，共通过 98 项测试。
- 已重建分发产物。按 `o200k_base` 统计，SpecTrail Skill 英文源码和英文分发各增加 64 token，中文源码增加 68 token。

[Draft PR #49](https://github.com/iTgo-lyq/open-folio/pull/49)。归档检查在 Change 归档后随 PR 转为 Ready 重新运行。
