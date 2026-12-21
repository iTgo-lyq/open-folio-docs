# 需求：`register-pr` 分支非阻断警告与 `handoff` 目标工作区配置加载

## 目标

1. 在 `cli change register-pr` 与 `cli topic register-pr`（均包含主仓及 `--submodule` 子模块 PR）登记 PR URL 时，核对 PR 平台上的源分支与目标分支是否符合推导规则；若不一致，仅输出明确警告，不阻断登记。
2. 在 `cli change handoff` 检出并快进对齐目标 worktree 后，改为读取新 worktree 内的 `.spectrail/workflow.json` 驱动文档仓初始化与受管子模块初始化（避免在 `develop` 主工作区移交父 Change / Topic 子项时误用 `develop` 上的旧配置）。

## 范围与边界

- **纳入**：
  1. `cli change register-pr`（主仓 PR 与 `--submodule <path>` 子模块 PR）；
  2. `cli topic register-pr`（主仓批次 PR 与 `--submodule <path>` 子模块批次 PR）；
  3. 仅非阻断警告（纯文本输出 `- 警告：...`，`--json` 附带 `warnings: string[]`，退出码保持 `0`）；
  4. 平台查询失败（离线、未登录、未找到 PR、适配器不支持等）时同样不阻断登记，以非阻断警告提示未能核对；
  5. `cli change handoff` 在创建/复用 worktree 并完成空分支快进对齐后，从目标 worktree 读取 `.spectrail/workflow.json` 执行 `cloneOrSyncDocRepo` 与 `handoffManagedSubmodules`（及 JSON 输出中的 `submodules` 字段判定）。
- **不做**：
  - 不修改 `cli status` 提示文案；
  - 不改变 `cli change archive` 与 `cli ci check-pr` 现有的硬门禁行为；
  - 不引入新的 CLI 参数或环境变量。

## 验收标准

1. 子 Change 或专属分支 Topic 下的 Change 登记主仓或子模块 PR 时，若 PR `baseBranch` 与推导目标分支不一致（如错提向 `develop` 而非父 Change 分支 `change/<parent>` 或 `topic/<id>`），命令成功退出（退出码 `0`）并输出清晰警告（纯文本 `- 警告：...`、`--json` 含 `warnings`）。
2. PR `headBranch` 与预期源分支（`change/<id>` 或 `topic/<id>`）不一致时同样输出非阻断警告。
3. `cli topic register-pr`（主仓与 `--submodule`）的 `headBranch` / `baseBranch` 偏离 `topic/<id>` / 推导集成分支时同样输出非阻断警告。
4. 源/目标分支均匹配时，不输出任何警告（`--json` 不含 `warnings` 字段）。
5. 幂等重复登记同一 URL 时保持相同校验与警告行为。
6. 平台查询失败（离线 / 404 / 未安装平台 CLI）时，登记仍正常落盘并返回退出码 `0`，附带无法核对的警告。
7. 当 `develop` 主工作区未开启 `submodules.enabled`（或配置了旧 `submodules.ignore`），而父 Change / Topic 分支开启或更新了 `workflow.json` 中的 `submodules` 配置时，在 `develop` 主工作区执行 `cli change handoff --id <child>` 能按目标 worktree 的最新 `workflow.json` 完成受管子模块初始化与输出。
