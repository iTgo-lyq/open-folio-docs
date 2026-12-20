# 需求说明

## 背景与目标

当前启用子模块协同（`submodules.enabled: true`）的仓库存在两个护栏缺口：

1. 受管子模块的共享 `pre-push` hook 仅在 `cli change handoff` 时安装到 linked worktree 专属的模块 git 目录（`<主仓>/.git/worktrees/<wt>/modules/<name>`），主工作区（`<主仓>/.git/modules/<name>`）并未安装，无法防止开发者或 Agent 在主工作区子模块中误直推协作/发版分支。
2. `cli hook pre-push --submodule-cwd <dir>` 当前仅在主仓位于 `change/*` 或 `topic/*` 时才校验子模块推送的正式分支是否与主仓分支一致；当主仓位于 `develop` 或 detached HEAD 时，在主工作区子模块中推送 `change/*` / `topic/*` 会被放行，与主仓 `pre-push` 规则不一致。

本次改动目标：

1. `cli init` 在 `submodules.enabled` 为 `true` 时，自动为所有**本地已初始化**的受管子模块安装 `pre-push` hook（幂等追加、不主动初始化未检出子模块）。
2. 收紧 `cli hook pre-push --submodule-cwd <dir>`：无论主仓位于何种分支（含集成分支、发版分支或 detached HEAD），从受管子模块推送任意 `change/*` / `topic/*` 分支都必须与主仓当前分支一致，否则阻断并给出准确提示。

## 范围与非目标

### 范围

- `packages/cli/src/commands/init.ts`：补充已初始化受管子模块 `pre-push` 安装及文本/JSON 输出。
- `packages/cli/src/commands/hook.ts`：移除 `runSubmodulePrePush` 中 `isMainFormal &&` 前置条件并按主仓是否处于正式分支区分提示语。
- `packages/cli/src/help.ts` 与 `docs/project/specs/spec-trail/{cli-help.zh.md,cli-io.zh.md,spec.md}`、`skills-src/spec-trail/references/setup.{md,zh.md}`：同步契约与说明。
- `packages/cli/test/cli.test.mjs`：覆盖 `cli init` 安装/幂等/跳过忽略项与未初始化项、主工作区子模块直推集成分支拦截、主工作区子模块跨工作区推 `change/*` 拦截。
- 重新构建 `.agents/skills/`（`pnpm build:skill`）。

### 非目标

- 不在 `cli init` 中执行 `git submodule update --init` 拉取或初始化未检出子模块。
- 不调整主仓/子模块快进同步策略。
- 不修改根 `package.json` 版本号（开发期不提前升版）。

## 验收标准

1. 开启 `submodules.enabled: true` 后运行 `cli init`，已初始化受管子模块的共享 `hooks/pre-push` 被幂等安装，忽略项（`submodules.ignore`）和未初始化子模块被跳过且不会被初始化。
2. 再次运行 `cli init --json` 返回 `hooks.submodulesInstalled: []`；未开启 `submodules.enabled` 时 `json.hooks` 不附带 `submodulesInstalled` 字段。
3. 在主工作区（如 `develop`）的已初始化受管子模块内，不带 `[skip-spectrail]` 直推子模块集成分支被拦截（提示 `禁止直接向子模块`）。
4. 在主工作区（如 `develop`）或 detached HEAD 的已初始化受管子模块内，推送 `change/*` / `topic/*` 分支被拦截（提示 `禁止跨工作区推送正式分支`，且不误导提示「推送同名分支 `develop`」）；主仓处于正式分支 `change/a` 时推 `change/b` 仍提示 `请推送同名分支 \`change/a\` 或切换到对应工作区后再推送。`。
5. `cli change handoff --ensure-submodule-base` 等内部 `--no-verify` 推送不受影响。
6. `pnpm build:skill`、`pnpm typecheck`、`pnpm test` 全部通过（含 `cli-help.zh.md` 字节级一致性校验），并报告 `pnpm token-report` 精确 token 变化。
