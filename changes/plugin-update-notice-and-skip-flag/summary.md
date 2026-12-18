# 一屏决策摘要：优化插件自动更新提醒与程序化调用跳过检查机制

- **核心机制**
  - `cli status` 新增布尔参数 `--skip-plugin-check` 跳过插件检查与自动更新（覆盖正常路径与缺配置/缺文档仓早退路径），并同步写入 `cli status --help` 与 Specs。
  - 内置插件的面板/卡片刷新（`trails.ts`）与 Hook 后台预取（`hook.ts`）共用常量参数，统一改传 `["status", "--json", "--skip-plugin-check"]`，确保后台静默刷新不触发插件更新，尽量由 Agent 交互调用 `cli status` 触发。
  - `reconcilePluginStatus` 自动更新成功（`auto-updated`）时，除保留顶部 `statusLine` 外，同步向 `actions` 写入面向 Agent 的显式待办，要求告知用户在宿主重载/重启插件（宿主含 `antigravity` 时附带 `[SpecTrail](customization://spectrail-trails)` 快捷链接提示）。
- **关键取舍与不做项**
  - 彻底移除 `SPECTRAIL_SKIP_PLUGIN_CHECK` 环境变量，不保留双机制兼容层，也不在插件侧做旧 CLI 报错回退重试。
  - 不修改 `skills-src/spec-trail/SKILL.md`（零常驻 Skill token 增量），直接通过 `cli status` 的 `actions` 驱动 Agent 转告用户。
  - 独立 Change 推进，不建或挂载 Topic；不做跨宿主进程自动热重载。
- **风险、不可逆影响与恢复**
  - **Breaking Change**：本机全局插件升级后，若仍有业务仓停留在旧版 `cli.mjs`（v1.4.0 及以前），刷新卡片会触发 `INVALID_ARGS: 未知选项：--skip-plugin-check` 并在面板告警；恢复路径为升级该业务仓的 `.agents/skills/spec-trail/`（或回滚本次改动）。
- **待拍板项 / 关键假设**
  - 无阻断未决项；技术方案与实施计划已通过独立评审（`Human review not needed`），直接移交独立 worktree 进入执行。
