# 一屏决策摘要 · `register-pr-branch-warning`

- **核心机制**：
  1. `cli change register-pr` 与 `cli topic register-pr`（主仓与 `--submodule` 子模块 PR）在落盘后核对 PR 源/目标分支，偏离预期或平台查询失败时输出非阻断 `- 警告：...`（`--json` 附 `warnings`）；
  2. `cli change handoff` 改为先检出并快进目标 worktree，再从目标 worktree 读取 `.spectrail/workflow.json` 执行文档仓与受管子模块初始化，确保父 Change / Topic 分支上的最新配置生效。
- **关键取舍与不做项**：`register-pr` 严格仅告警不阻断，不改 `cli status`、`archive` 与 `ci check-pr`；子模块 `--reference` 仍仅指向永久主工作区 `.git/modules/`，不指向可删除父 worktree 以防损坏 `alternates`。
- **风险、不可逆影响与恢复**：无数据格式变更；若目标 worktree 的 `workflow.json` 损坏/缺失，`handoff` 显式报错不静默回退旧配置。
- **待拍板项 / 关键假设**：需求均已明确，T2 设计评审通过后即落地并更新至 PR #46。
