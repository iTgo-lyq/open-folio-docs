# 一屏决策摘要 · `register-pr-branch-warning`

- **核心机制**：在 `cli change register-pr` 与 `cli topic register-pr`（均含主仓与 `--submodule` 子模块 PR）中复用 `platform.getPrState`、`resolveChangeTargetBranch` 与 `resolveSubmoduleTargetBranch`，登记时自动核对 PR 的源分支与目标分支，偏离预期时输出 `- 警告：...`（`--json` 附带 `warnings`）。
- **关键取舍与不做项**：严格只做非阻断警告（退出码始终为 `0`），不修改 `cli status` 提示文案，也不放宽 `cli change archive` 与 `cli ci check-pr` 的既有硬门禁。
- **风险、不可逆影响与恢复**：无数据格式变更、无不可逆副作用；平台离线/认证失败/404 时自动捕获并输出“无法核对分支信息，已照常登记”的警告，绝不阻断登记。
- **待拍板项 / 关键假设**：需求与边界已由用户确认，无阻断待决项；将先经独立方案评审后进入独立 worktree 实施。
