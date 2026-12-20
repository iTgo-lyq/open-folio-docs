# 技术设计

## 1. 端到端机制与数据流

复用既有 `installSubmoduleGitHooks(subDir)`（位于 `packages/cli/src/context.ts`）、`isSubmoduleWorkflowEnabled`、`getManagedSubmodules`、`isSubmoduleInitialized`（位于 `packages/core/src/submodules.ts`），不新增抽象层或环境变量。

### 1.1 `cli init` 安装已初始化受管子模块 `pre-push` 护栏

在 `packages/cli/src/commands/init.ts` 的 `installGitHooks(repoRoot)` 之后：

```ts
const submodulesEnabled = isSubmoduleWorkflowEnabled(config);
const submoduleHooksInstalled: string[] = [];
if (submodulesEnabled) {
  for (const sub of getManagedSubmodules(repoRoot, config)) {
    const subDir = join(repoRoot, sub.path);
    if (!isSubmoduleInitialized(subDir)) continue;
    const subHookRes = installSubmoduleGitHooks(subDir);
    if (subHookRes.installed) submoduleHooksInstalled.push(sub.path);
  }
}
```

- **跳过条件**：
  - `submodules.enabled !== true`：不遍历 `.gitmodules`，保持既有输出与 JSON 结构不变。
  - 命中 `submodules.ignore`：由 `getManagedSubmodules(repoRoot, config)` 过滤跳过。
  - 本地未初始化（`!isSubmoduleInitialized(subDir)`）：直接跳过，不执行 `git submodule update --init`。
- **幂等性**：`installSubmoduleGitHooks` 检查 `pre-push` 是否已包含 `--submodule-cwd` 片段，已存在时返回 `{ installed: false }`。
- **输出契约**：
  - 纯文本：仅当 `submoduleHooksInstalled.length > 0` 时，在「下一步」之前新增一行：
    `- 已安装子模块 \`pre-push\` 护栏：${submoduleHooksInstalled.map((p) => `\`${p}\``).join("、")}`
  - JSON：
    ```ts
    hooks: {
      installed: hookRes.installed,
      ...(submodulesEnabled ? { submodulesInstalled: submoduleHooksInstalled } : {}),
    }
    ```

### 1.2 `cli hook pre-push --submodule-cwd` 收紧跨工作区正式分支校验

在 `packages/cli/src/commands/hook.ts` 的 `runSubmodulePrePush` 中，移除 `isMainFormal &&` 前置条件：

```ts
if (upd.remoteBranch.startsWith("change/") || upd.remoteBranch.startsWith("topic/")) {
  if (upd.remoteBranch !== mainBranch) {
    const hint = isMainFormal
      ? `请推送同名分支 \`${mainBranch}\` 或切换到对应工作区后再推送。`
      : "请切换到对应工作区后再推送。";
    throw new SpecTrailError({
      code: "GATE_FAILED",
      message: `子模块 \`${subPath}\` 禁止跨工作区推送正式分支 \`${upd.remoteBranch}\`（主仓当前位于 \`${mainBranch ?? "(detached)"}\`），${hint}`,
    });
  }
}
```

- 删除分支（`upd.isDelete`）、非分支引用（`!upd.remoteBranch`）、`spike/*`、以及带 `[skip-spectrail]` 的受保护分支直推均不受影响。
- 主仓位于 `develop` / `master` / detached HEAD 时，`hint` 固定为 `请切换到对应工作区后再推送。`，避免误导用户向受保护分支名推送。
- CLI 内部懒建上游分支（`ensureSubmoduleRemoteTargetBranch` -> `createRemoteBranchAtomic`）使用 `git push --no-verify`，不受该 hook 影响。

## 2. 契约、文档与帮助信息同步

- `packages/cli/src/help.ts`：
  - 更新 `init` 帮助文案，说明启用 `submodules.enabled` 时一并为本地已初始化的受管子模块安装 `pre-push` 护栏。
  - 更新 `"hook pre-push"` 第 4 条说明：`--submodule-cwd <dir>` 校验受管子模块禁无 `[skip-spectrail]` 直推集成/发版分支，且推送任意 `change/*`/`topic/*` 必须与主仓当前分支一致。
- `docs/project/specs/spec-trail/cli-help.zh.md`：逐字节同步 `cli init --help` 与 `cli hook pre-push --help` 代码块（由 `packages/cli/test/cli.test.mjs` 强制字节级校验）。
- `docs/project/specs/spec-trail/spec.md` 与 `docs/project/specs/spec-trail/cli-io.zh.md`：同步 `init` 与 `hook pre-push --submodule-cwd` 行为描述。
- `skills-src/spec-trail/references/setup.md` 与 `setup.zh.md`：在初始化 hooks 说明处补一句简洁双语说明（启用 `submodules.enabled` 时 `cli init` 会为已初始化受管子模块安装 `pre-push` hook，不主动初始化未检出子模块）。

## 3. 失败路径、边界与回滚

- **运行期动态定位**：`installSubmoduleGitHooks` 写入的 hook 通过 `git rev-parse --show-superproject-working-tree` 动态定位宿主仓，不硬编码路径；后续关闭 `submodules.enabled` 或加入 `submodules.ignore` 时自动跳过。
- **自定义 `core.hooksPath`**：沿用 `installSubmoduleGitHooks` 既有逻辑（读取子模块 `core.hooksPath`，否则写入 `getGitCommonDir(subDir)/hooks/pre-push`）。
- **回滚**：无持久化 schema 或外部状态变更；若需回滚只需 revert PR 并重建 `.agents/skills/`。

## 4. 关键取舍

- **不主动初始化未检出子模块**：避免 `cli init` 触发大仓库克隆或拉取无关子模块；开发者后续手动初始化子模块后可重跑 `cli init` 补齐。
- **统一主仓与子模块的正式分支匹配规则（选项 B）**：与 `runPrePush` 主仓规则完全对齐，消除主工作区子模块推送 `change/*`/`topic/*` 的盲区。

## 5. 验证策略

- 扩展 `packages/cli/test/cli.test.mjs` 中既有子模块协同 E2E 用例：
  1. 首次 `cli init --json` 校验 `hooks.submodulesInstalled` 仅包含已初始化受管子模块（含 `packages/sub-a`、`packages/sub-b`，不含忽略项 `third_party/creds`）且子模块 `$(git rev-parse --git-common-dir)/hooks/pre-push` 存在；二次 `cli init --json` 幂等返回 `[]`。
  2. 主工作区（`develop`）子模块真实 `git push` 测试：无 `[skip-spectrail]` 直推 `develop` 拦截；推 `change/other-feat` 拦截并匹配 `/禁止跨工作区推送正式分支/` 且不含 `请推送同名分支`。
  3. 独立克隆未执行 `--recursive` 时运行 `cli init --json`：成功且不初始化子模块、`submodulesInstalled: []`。
- 执行 `pnpm build:skill`、`pnpm typecheck`、`pnpm test`、`pnpm token-report`。
