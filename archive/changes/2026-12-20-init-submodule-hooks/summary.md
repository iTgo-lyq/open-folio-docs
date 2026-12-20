# 决策摘要（init-submodule-hooks）

- **PR**：https://github.com/iTgo-lyq/open-folio/pull/42（Draft -> `develop`）

## 核心机制

- `cli init` 在 `submodules.enabled: true` 时复用 `installSubmoduleGitHooks`，为本地已初始化的受管子模块幂等安装 `pre-push` 护栏，并在文本（仅新装时）与 JSON（`hooks.submodulesInstalled`）中报告新装列表。
- `cli hook pre-push --submodule-cwd` 去掉 `isMainFormal` 前置限制：无论主仓位于 `develop`、发版分支还是 detached HEAD，受管子模块推送任意 `change/*` / `topic/*` 都必须与主仓当前分支一致，否则阻断。

## 关键取舍与非目标

- **不主动初始化未检出子模块**：`cli init` 只给已本地初始化的受管子模块装 hook，避免意外触发拉取克隆；后续手动初始化后重跑 `cli init` 即可补齐。
- **主仓非正式分支提示语去误导**：主仓位于 `develop` 或 detached HEAD 时，提示「请切换到对应工作区后再推送」，不提示「推送同名分支 `develop`」。
- **非目标**：不调整主工作区/子模块快进策略，不提前升级 `package.json` 版本号。

## 风险、不可逆影响与恢复

- 无数据模型或持久化 schema 变更；hook 本身运行期动态定位宿主仓与 `workflow.json`，关闭 `submodules.enabled` 或加入 `submodules.ignore` 后自动跳过。
- CLI 内部懒建上游分支（`--ensure-submodule-base`）走 `git push --no-verify`，不受该校验收紧影响。
- 若需回滚，直接 revert PR 并重跑 `pnpm build:skill` 即可。

## 待确认项 / 关键假设

- 设计评审 `Approve`、白盒代码审查 `Go`（1 条非阻塞 P3）、构建/类型检查/全量测试（94/94）与临时目录实测全部通过；等待用户验收确认后归档。
