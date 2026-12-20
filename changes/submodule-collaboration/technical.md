# 技术设计：Git Submodule 协同交付一等支持

## 1. 整体架构与端到端流程

```mermaid
flowchart TB
  subgraph Config["配置与数据契约 (schemaVersion: 2)"]
    WF[".spectrail/workflow.json\nsubmodules: { enabled, ignore?, branches? }"]
    GM[".gitmodules"]
    CJ["change.json\npr + previousPrs + submodulePrs"]
    TJ["topic.json\nprs + submodulePrs"]
  end

  subgraph Core["packages/core"]
    SUB["submodules.ts\n解析 / URL 规范化 / 三点 diff / 目标分支 / 懒建基线"]
    SCH["schema.ts & types.ts"]
    PLAT["platform/\nPrStateResult.mergeCommit + PlatformContext.repoCwd"]
    MUL["multica/\n多 PR 同步 + 主 PR 优先关联"]
  end

  subgraph CLI["packages/cli"]
    HO["change handoff\n白名单 --reference 初始化 + 本地分支 + pre-push 护栏"]
    REG["change/topic register-pr\n--submodule + URL 校验"]
    GATE["stage --to accept / archive / unarchive\nworkspace-guard(ignore) + 联动 Ready/Draft"]
    SYNC["change sync-submodules\n对齐 mergeCommit + 防回退 + 仅提交 gitlink"]
    ST["status\n全景状态 / 中间态提示 / 全 merged 翻转"]
    CI["ci check-pr (纯离线)\n三点 diff + submodulePrs 完整性与 URL 匹配"]
    HK["hook pre-push --submodule"]
  end

  subgraph Web["apps/web"]
    WSCH["server/schema.ts + lib/model.ts"]
    GH["providers/github.ts\n按 owner/repo 分组 GraphQL 批量查询"]
    TR["trails.ts / store.ts / agent-share.ts"]
    UI["trail-detail.tsx / trails-directory.tsx"]
  end

  WF --> SUB
  GM --> SUB
  SUB --> HO & REG & GATE & SYNC & ST & CI & HK
  PLAT --> GATE & SYNC & ST
  SCH --> CJ & TJ
  CJ & TJ --> MUL & TR
  WSCH --> TR --> UI
  GH --> TR
```

### 归档后短窗口合入状态机

```mermaid
stateDiagram-v2
  [*] --> execute: handoff(白名单初始化 + 本地 change/<id> + hook)
  execute --> accept: 改动子仓分支/推送/gitlink 就绪
  accept --> archived: archive(前置校验主/子 PR，发布文档仓，联动转 Ready)
  archived --> execute: stage --to execute(全部子 PR 未 MERGED -> 联动退 Draft)
  archived --> blocked_unarchive: 任一子 PR 已 MERGED -> 硬阻断
  archived --> gitlink_synced: 合入子仓 PR -> cli change sync-submodules
  gitlink_synced --> merged: 合入主仓 PR -> status 确认主/子全部 MERGED
```

## 2. 共享契约与数据模型（`schemaVersion: 2`）

### 2.1 `workflow.json`（可选字段）

```ts
export interface WorkflowSubmodulesConfig {
  enabled: boolean;
  /** 规范化相对路径列表（如 "third_party/restricted-creds"）；同时被 workspace-guard 跳过。 */
  ignore?: string[];
  /** 可选：覆盖特定子仓默认集成分支（优先级高于 .gitmodules 的 branch 与 workflow.integrationBranch）。 */
  branches?: Record<string, string>;
}
```

- 校验规则：
  - `enabled` 必须为 boolean。
  - `ignore` 可选，为无重复的合法相对路径数组（无前导/尾随 `/`，禁 `..`、`.`、反斜杠、空段）。
  - `branches` 可选，key 为合法规范化相对路径，value 为合法 Git 分支名；若 `ignore` 与 `branches` 存在同一路径，校验不报错但 `ignore` 优先生效。
- **开关边界**：`isSubmoduleWorkflowEnabled(workflow)` 仅在 `workflow.submodules?.enabled === true` 时返回 `true`。`ignore` 列表即使在 `enabled: false` 时仍被 `workspace-guard.ts` 尊重（避免已初始化的受限凭证子仓误阻断）。

### 2.2 `change.json` & `topic.json`（可选字段）

```ts
export interface SubmodulePrState {
  pr: string;
  previousPrs?: string[];
}

// ChangeState 新增：
submodulePrs?: Record<string, SubmodulePrState>;

// TopicState 新增：
submodulePrs?: Record<string, string[]>;
```

- 写入时统一按子仓路径 key 字典序排序，保持文档仓 diff 稳定。
- `validateChange` 校验 `submodulePrs` 为 plain object，key 为合法规范化相对路径，value 仅含 `pr`（必填合法 http/https URL）与可选 `previousPrs`（无重复合法 http/https URL 数组）。
- `validateTopic` 校验 `submodulePrs` 为 plain object，key 为合法规范化相对路径，value 为无重复合法 http/https URL 数组。

### 2.3 `PrPlatformAdapter` 扩展（`packages/core/src/platform/`）

```ts
export interface PrStateResult {
  state: PrLifecycleState;
  isDraft?: boolean;
  headBranch?: string;
  baseBranch?: string;
  /** Merged commit SHA reported by platform (`mergeCommit.oid` on GitHub). */
  mergeCommit?: string;
}

export interface PlatformContext {
  cwd: string;
  /** Optional submodule working directory for platform CLIs that inspect local repo config. */
  repoCwd?: string;
}
```

- `githubAdapter.getPrState` 查询字段增加 `mergeCommit`，解析 `parsed.mergeCommit?.oid`（`gh` 返回 `{ oid: string } | null`）。

### 2.4 `packages/core/src/submodules.ts` 核心接口

- `normalizeSubmodulePath(raw: string): string`：去除尾随 `/` 与前导 `./`，拒绝空串、绝对路径、`..`、反斜杠。
- `isSubmoduleWorkflowEnabled(workflow: WorkflowConfig): boolean`
- `getIgnoredSubmodulePaths(workflow: WorkflowConfig): Set<string>`
- `parseGitmodules(repoRoot: string, options?: { ref?: string; offline?: boolean }): GitmoduleEntry[]`：
  - `ref` 未传时读取工作区 `.gitmodules`（不存在返回 `[]`）；传入时用 `git show <ref>:.gitmodules` 离线读取。
  - 通过 `git config --file <tmp|stdin>` 或 `git config -z --blob` / `--file` 解析 `submodule.<name>.path` / `.url` / `.branch`（使用 `-z` 正确处理特殊字符，注意：无 `.gitmodules` 时返回空数组不抛错）。
- `getManagedSubmodules(repoRoot: string, workflow: WorkflowConfig, options?: { ref?: string; offline?: boolean }): GitmoduleEntry[]`
- `normalizeRepoIdentity(rawUrl: string, baseOriginUrl?: string | null): string | null`：
  - 支持绝对 HTTPS/HTTP URL、SSH URL（`ssh://user@host:port/org/repo.git`）、SCP 语法（`git@host:org/repo.git`）、以及相对 URL（`../sub.git` 或 `./sub.git`，按 `baseOriginUrl` 解析），统一输出小写 `<host>/<path-without-.git>`（不特判 `file://` 或本地裸路径，测试使用合成 HTTP/SSH URL 或直测 `normalizeRepoIdentity`）。
- `extractPrRepoIdentity(prUrl: string): string | null`：
  - 识别 GitHub `/pull/<n>`、GitLab `/-/merge_requests/<n>`、Gitea/Bitbucket 常见 `/pulls/<n>` / `/pull-requests/<n>` / `/merge_requests/<n>`，提取所属仓库 `<host>/<path>`。
- `doesPrUrlMatchRepo(prUrl: string, repoUrl: string, baseOriginUrl?: string | null): boolean`
- `resolveSubmoduleTargetBranch(sub: GitmoduleEntry, mainTargetBranch: string, workflow: WorkflowConfig): string`：
  - 若 `mainTargetBranch === workflow.integrationBranch`，返回 `workflow.submodules?.branches?.[sub.path] ?? sub.branch ?? workflow.integrationBranch`。
  - 否则（`mainTargetBranch` 为 `change/*` 或 `topic/*`）1:1 返回 `mainTargetBranch`。
- `detectModifiedManagedSubmodules(repoRoot: string, baseRef: string, headRef: string, workflow: WorkflowConfig, options?: { offline?: boolean }): ModifiedSubmodule[]`：
  - 运行 `git diff --raw --no-renames -z <baseRef>...<headRef>`（三点 diff 天然排除单纯合入目标分支带来的其他子仓更新；浅克隆无 merge-base 时 `strict` 抛 `GATE_FAILED` fail-closed）。
  - 受管子仓清单默认从 `headRef` 的 `.gitmodules` 离线解析（`ref: headRef`），避免 detached HEAD 或同 PR 修改 `.gitmodules` 时读错工作区。
  - 筛选 `oldMode === "160000" && newMode === "160000" && oldSha !== newSha` 或 `oldMode === "000000" && newMode === "160000"` 且存在于受管子仓列表的条目。
- `getGitlinkShaAtRef(repoRoot: string, ref: string, subPath: string, offline?: boolean): string | null`：通过 `git ls-tree <ref> -- <subPath>` 获取 mode `160000` 的 commit SHA。
- `isCommitReachableInSubmodule(subDir: string, commitSha: string, targetBranch?: string): boolean`：若传入 `targetBranch` 先复用 `git.ts` `fetchBranch` 拉取 `origin/<targetBranch>`，再运行 `git merge-base --is-ancestor` 校验可达性（避免依赖 `uploadpack.allowReachableSHA1InWant` 直接 fetch 裸 SHA）。
- `ensureSubmoduleRemoteTargetBranch(repoRoot: string, subDir: string, subPath: string, targetBranch: string): { created: boolean; baseSha: string }`：
  - 先查子仓远端是否已存在 `origin/<targetBranch>`；若已存在直接返回 `{ created: false }`。
  - 若不存在，从主仓 `origin/<targetBranch>` 读取 `subPath` 的 gitlink SHA，确认子仓本地存在该 commit 后调用 `createRemoteBranchAtomic(subDir, baseSha, targetBranch)` 原子建分支。

## 3. 各 CLI 命令契约与门禁细节

### 3.1 `workspace-guard.ts`
- `assertCodeWorkspaceReady(ctx, expectedBranch, action)`：
  - 递归 `submodule foreach` 列表按 `getIgnoredSubmodulePaths(ctx.workflow)` 过滤（同时跳过任意前缀匹配的嵌套子模块）。
  - 对主仓执行 `assertClean` 时，逐条解析 `git status --porcelain=v1 -z -uall --ignore-submodules=none`（正确消费 `R`/`C` 的双 NUL token）：对命中 `ignore` 路径的条目，**仅跳过未暂存工作区脏项（`X === " "`）**，仍保留暂存区 gitlink 变更（`X !== " "`）的阻断检查。
  - 当 `isSubmoduleWorkflowEnabled(ctx.workflow)` 为 `false` 时，保持现有行为（仅尊重 `ignore`）。
- 新增 `assertModifiedSubmodulesReady(ctx, change, store, mode: "accept" | "archive")`（供 `stage --to accept` 与 `changeArchive` 复用）：
  - 先 fetch 主仓 `origin/<mainTargetBranch>`，再用 `detectModifiedManagedSubmodules` 判定本 Change 改动受管子仓。
  - 对每个改动受管子仓：确认已检出、当前位于同名分支 `change/<id>`、已推送且与 `origin/change/<id>` 一致、主仓 gitlink SHA == 子仓 `HEAD`（若 `archive` 阶段该子仓 PR 已 `MERGED` 且主仓 gitlink 已指向 `mergeCommit` 或含 `mergeCommit` 的提交，则允许 detached HEAD / 分支停留在 `mergeCommit`）。

### 3.2 `change handoff` & `hook pre-push`
- `installSubmoduleGitHooks(subDir: string)`：
  - 子仓 hooks 目录位于共享的 `<primary>/.git/modules/<name>/hooks/`（尊重子仓 `core.hooksPath`），跨所有 worktree 共享，因此**严禁硬编码某个 change worktree 路径或固定 `subPath`**。
  - 写入幂等 `# SpecTrail managed hook`：运行时动态通过 `SUPER="$(git rev-parse --show-superproject-working-tree)"` 定位当前宿主 worktree 与 `cli.mjs`，并交由 `cli.mjs hook pre-push --submodule-cwd "$(pwd)"`（CLI 内通过 `realpath` 相对 `SUPER` 推导 `subPath`）执行。
- `change handoff [--id <id>] [--ensure-submodule-base <path>]`：
  - 启用 `submodules.enabled` 时：
    - 仅当传了 `--ensure-submodule-base <path>`：在对应受管子仓上执行 `ensureSubmoduleRemoteTargetBranch`（目标分支必须为 `change/*` 或 `topic/*`，不得为 `integrationBranch` / `releaseBranch`）。
    - 常规 `handoff`：按白名单逐个检查受管子仓。若未初始化，先查看主工作区 `.git/modules/<name>`（或 `git -C <primaryRoot>/<path> rev-parse --git-common-dir`）是否存在，存在则 `git submodule update --init --reference <refDir> -- <path>`，不存在则 `git submodule update --init -- <path>`（输出提示首次克隆）。
    - 空分支主仓快进后，对干净且相对原 gitlink 无独有提交的受管子仓执行 checkout/fast-forward 对齐新 gitlink。
    - 若子仓处于 detached HEAD 或空分支（相对当前 gitlink 无独有提交且工作区干净），创建/切换**本地**分支 `change/<id>`（绝不预推远端）。
    - 若主仓 `origin/<mainTargetBranch>` 存在且某受管子仓已有改动提交，不覆盖；安装子仓 `pre-push` 护栏。
- `hook pre-push [--submodule-cwd <dir>]`：
  - 位于子仓工作区或传入 `--submodule-cwd` 时：动态定位 superproject 根目录与 `workflow.json`（仅在 `isSubmoduleWorkflowEnabled` 时生效，否则放行），复用 `hook.ts` 的严格提交枚举检查。
  - 禁止无 `[skip-spectrail]` 直推子仓集成分支（`workflow.submodules.branches[path] ?? sub.branch ?? workflow.integrationBranch`）或主仓 `releaseBranch`（若同名）。
  - 若 superproject 处于 `change/<id>` 或 `topic/<id>` 分支，禁止将子仓推送到不匹配的 `change/*` / `topic/*` 分支（删除操作放行）。

### 3.3 `change register-pr` & `topic register-pr` / `topic update` / `topic archive` / `topic cancel`
- `change register-pr --url <url> [--id <id>] [--submodule <path>]`：
  - 无 `--submodule`：校验 URL 不误匹配某个受管子仓仓库（若与主仓 `origin` 不匹配且匹配某个受管子仓，报错提示加 `--submodule <path>`；若主仓 `origin` 无法识别或 URL 与主仓匹配则正常放行）。
  - 有 `--submodule <path>`：要求 `isSubmoduleWorkflowEnabled(workflow)` 且**已登记主仓 `change.pr`**（保证主仓 PR 最先开启、最后合入），校验 `<path>` 属于受管子仓且 `doesPrUrlMatchRepo(url, sub.url, mainOriginUrl)` 为真；写入 `submodulePrs[path].pr`，若已有旧 PR 则追加到 `submodulePrs[path].previousPrs`（按 key 排序写入）。
- `topic register-pr --url <url> [--id <id>] [--submodule <path>]`：
  - 支持将子仓批次 PR 登记进 `topic.submodulePrs[path]`，校验启用了 `topic.branch` 且 URL 匹配。
- `topic update --remove-pr <url> [--submodule <path>]`：支持移除子仓批次 PR。
- `topic archive`：校验 `topic.prs` 与全部 `topic.submodulePrs` 均为 `MERGED` 且 `headBranch === topic.branch`。
- `topic cancel --mode delete`：校验 `topic.prs` 与全部 `topic.submodulePrs` 均为 `CLOSED`。

### 3.4 `change rename` / `change update`（改挂）/ `change cancel --mode delete` / `branch-guard.ts`
- `inspectUntouchedChangeBranch`：将 `submodulePrs` 任一条目（含 `previousPrs`）视作已登记 PR。
- `changeCancel --mode delete`：将主仓 `pr` / `previousPrs` 与全部 `submodulePrs`（含各子仓 `previousPrs`）合并去重，逐个校验均为 `CLOSED`。
- `changeUpdate` 改挂目标分支：`hasPr` 判断覆盖 `submodulePrs`。

### 3.5 `change archive`
1. 现有前置门禁（`active/accept`、子项闭环、`assertCodeWorkspaceReady`、`dependsOn` 全 `merged`、无活跃 Spike、主仓 PR 已登记）。
2. 当 `isSubmoduleWorkflowEnabled(workflow)` 时：
   - 计算 `mainTargetBranch = resolveChangeTargetBranch(...)` 与改动受管子仓列表 `modifiedSubs`。
   - 检查每个改动受管子仓均已在 `change.json.submodulePrs` 登记。
   - **合并校验集合**：`modifiedSubs` ∪ `Object.keys(change.submodulePrs ?? {})`（防止已登记但误删提交/回退 gitlink 的子仓漏检）。
   - **前置拉取全部 PR 状态（在移动 Trail 之前）**：
     - 主仓 PR：不得为 `CLOSED` / `MERGED`（保持现有语义或对非 `OPEN` 报清晰错误）。
     - 每个子仓 PR：
       - `CLOSED`：硬阻断。
       - `headBranch` / `baseBranch` 不匹配（应为 `change.branch` -> `resolveSubmoduleTargetBranch`）：硬阻断。
       - `OPEN`：要求子仓本地干净、在 `change.branch`、已推送一致、gitlink == 子仓 `HEAD`，加入 `toReadySubPrs`。
       - `MERGED`：先在子仓 fetch `origin/<subTargetBranch>`（若子仓已初始化），校验 `mergeCommit` 已存在且主仓当前 gitlink 等于 `mergeCommit`（或 `mergeCommit` 是当前 gitlink 的祖先）；对齐则放行并记录 `alreadyMergedSubPrs`（跳过 Ready 切换），不对齐则硬阻断并提示**手动更新主仓该子仓 gitlink 到 `mergeCommit` 并提交推送后重试归档**（`sync-submodules` 仅面向归档后状态）。
3. 发布文档仓（移动至 `archive/changes/YYYY-MM-DD-<id>/`）。
4. **联动转 Ready**：依次对 `toReadySubPrs` 与主仓 PR 执行 `setPrDraft(url, false, { cwd, repoCwd })`。任一失败抛出 `SpecTrailError`（`exitCode: 2`, `retryable: true`），`completedSteps` 精确列出已归档 Trail 与已成功切换 Ready 的 PR，并给出失败 URL 手动切换指引。

### 3.6 反归档（`change stage --to execute|discuss`）
1. 在移动 Trail 或改 PR 之前，前置查询主仓 PR 与全部 `change.submodulePrs` 当前状态。
2. 若主仓 PR 已 `MERGED` 或**任一子仓 PR 已 `MERGED`**：硬阻断（`GATE_FAILED`），列出已合入的子仓 PR 与 `mergeCommit`，给出两条清晰恢复路径：① 刷新 gitlink 合入当前 Change 后开新 Change；② 在对应子仓 revert 已合入提交后重开新 PR。
3. 均未合入时：先将主仓 PR（若 `OPEN`）与全部 `OPEN` 子仓 PR 依次转回 Draft，任一失败立即中止且明确列出 `completedSteps`；全部退回 Draft 成功后，再把 Trail 移回 `changes/<id>/` 并发布文档仓。

### 3.7 新增 `cli change sync-submodules [--id <id>] [--push]`
1. 校验处于 `change/<id>` 工作区、Change 为 `archived`、主仓工作区干净（跳过 `ignore`）、`isSubmoduleWorkflowEnabled(workflow)` 为真、已登记至少一个 `submodulePrs`。
2. 查询主仓 PR（要求仍为 `OPEN`）与全部 `submodulePrs`（要求全部 `MERGED` 且返回了有效 `mergeCommit`）。
3. 对每个已登记子仓先检查是否已在当前 worktree 初始化（未初始化则 fail-fast 报错引导先运行 `cli change handoff --id <id>`）；fetch 主仓 `origin/<mainTargetBranch>`，并逐个在子仓 fetch `origin/<subTargetBranch>`（兼容 squash-merge 且不依赖 fetch 裸 SHA），校验防回退：
   - 对每个已登记子仓 `subPath`，读取 `origin/<mainTargetBranch>` 的 `baseGitlink`。
   - 若当前 `HEAD` 的 gitlink 已等于 `mergeCommit`，跳过（幂等）。
   - 若 `baseGitlink` 存在且与 `mergeCommit` 不同，在子仓内确认 `baseGitlink` 是 `mergeCommit` 的祖先；若不是祖先，硬阻断并提示先在主仓回合 `origin/<mainTargetBranch>`。
4. 更新主仓 gitlink：`git update-index --cacheinfo 160000,<mergeCommit>,<subPath>`（同时若该子仓目录已初始化且干净，切换检出到 `mergeCommit`，避免工作区立刻显示 gitlink mismatch），不触碰任何其他主仓文件。
5. 若有变更：`git commit --only -m "chore(submodules): sync merged gitlinks for <id>" -- <changedPaths...>`（带 `--push` 时推送 `origin/<branch>`，失败提示手动 `git push`）。无变更时幂等输出"已对齐，无需提交"。

### 3.8 `status` & `status-render.ts`
- `reconcileArchivedPrs`：
  - 对每个 `status === "archived"` 的 Change，汇总查询主仓 PR 与所有 `submodulePrs` 状态。
  - **自动翻转 `merged`**：仅当主仓 PR 与**全部**已登记 `submodulePrs` 均为 `MERGED`（且 `headBranch` 均匹配）时，才调用 `commitAndPushSingleArchiveMerge`（并在锁内重读校验 `submodulePrs` 未被并发改写）。
  - **异常告警**：若主仓 PR 已 `MERGED` 但存在未 `MERGED` 的子仓 PR，禁止自动翻 `merged`，输出高优告警列出未合入子仓 PR。
  - **中间态提示**：若子仓 PR 已 `MERGED` 且主仓 PR 仍 `OPEN`，对比主仓分支 `HEAD` / `origin/<branch>` gitlink 与 `mergeCommit`；未对齐时输出待办提示运行 `cli change sync-submodules --id <id> --push`。
- 聚焦活跃 `execute` Change 时：若启用子仓协同且存在改动受管子仓未登记 `submodulePrs`，输出待办提醒 `cli change register-pr --submodule <path> --url <url>`。
- `status` 头部在 `workflow.submodules?.enabled` 时输出一行子仓协同已开启提示及 `references/submodules.md` 指引（未开启零输出）。
- `cleanupWorktrees` / `actions`：对已 `merged`/`cancelled` 且含 `submodulePrs` 的 Change，在清理待办中提示一并检查清理相关子仓的 `change/<id>` 分支。

### 3.9 纯离线 `cli ci check-pr`
- 保持 100% 离线零网络（`offline: true`）。
- Rule 4（免建路径）：`getDiffNameOnly` 天然会包含子仓路径（不会在 `specsPath/` 内），所以修改子仓不可能被 `exempt-specs` 误放行。
- Rule 3（Topic 批次 PR）：本次暂不校验 `topic.submodulePrs`（由 `topic archive` 强校验与宿主联网 CI 兜底）。
- Rule 5（归档 Change 校验）：当 `isSubmoduleWorkflowEnabled(workflow)` 时，解析 `baseRef` 与 `headRef`（与 Rule 4 相同使用 `resolveOfflineRef`；**两者均须可解析，若任一缺失则 `GATE_FAILED` 拒绝静默跳过**），执行 `detectModifiedManagedSubmodules(repoRoot, baseRef, headRef, workflow, { offline: true })`（从 `headRef` 读取 `.gitmodules`；浅克隆无 merge-base 时 `GATE_FAILED` fail-closed，CI 检出须保留足够历史）。
  - 对每个改动的受管子仓：确认 `change.submodulePrs?.[path]?.pr` 存在，且 `doesPrUrlMatchRepo(prUrl, sub.url, mainOriginUrl)` 为真（`mainOriginUrl` 从本地 `git config --get remote.origin.url` 离线读取）。

## 4. Multica 与 OpenFolio Web 改造

### 4.1 Multica（`packages/core/src/multica/`）
- `description.ts`：`buildManagedDescriptionBlock` 在 Change / Topic 元信息中展示 `submodulePrs` 列表。
- `sync.ts`：
  - `getEntityPrUrls` 纳入 Change / Topic 的全部子仓当前 PR URL。
  - `createMulticaIssue`：仅 `topic` 固定传 `prAutoComplete: "off"`；`change` 保持 Multica 原生 `prAutoComplete` 行为（核实 Multica 源码 `server/internal/handler/pr_auto_complete.go`：仅在所有已关联 PR 均 `merged` 时触发自动流转）。
  - `syncPrLinksBestEffort`：对存在 `submodulePrs` 的 Change 强制主 PR 优先关联（若主仓 `pr` 未登记或本次主仓 `link` 失败，则直接跳过本次子仓 PR 关联，防止出现“Multica 仅关联了子仓 PR 且已合入”导致的误触发 `all_merged`）。

### 4.2 OpenFolio Web（`apps/web/`）
- `src/lib/model.ts` & `src/server/schema.ts`：扩展 `WorkflowConfig.submodules`、`ChangeState.submodulePrs`、`TopicState.submodulePrs` 及对应 Zod 严格校验（路径规范化规则与 `packages/core/src/schema.ts` 严格一致）。解析后记录类型：`ChangeRecord.submodulePrs?: Record<string, { pr: PullRequestInfo; previousPrs: PullRequestInfo[] }>`、`TopicRecord.submodulePrs?: Record<string, PullRequestInfo[]>`。
- `src/server/providers/github.ts`：`resolvePullRequests` 解除 `fullName !== repo.fullName` 硬过滤，改为按 `match.fullName.toLowerCase()` 分组批量发 GraphQL（每仓 50 条/批；`parseGitHubPullUrl` 仍强制 `https://github.com`，共享限流冷却）。某子仓无权限或查询失败仅降级该子仓的 PR 为 `unknown` + 提示，不影响主仓与其他子仓。
- `src/server/trails.ts`、`src/server/store.ts`、`src/server/agent-share.ts`：
  - `collectRegisteredPrUrls`、`pullRequestsFromSnapshot`、增量 PR 刷新映射与 `agent-share.ts` 全部覆盖 `submodulePrs`（包括子仓 `previousPrs`）。
- `src/components/trail-detail.tsx` & `src/components/trails-directory.tsx`：
  - `TrailDetail`：`embeddablePrs` 纳入子仓 PR；`ChangeOverviewBody` 在主 PR 下方渲染「子仓 PR」区块（复用 `PullRequestCard`，`label` 为子仓路径）并在存在子仓历史 PR 时展示；`TopicOverviewBody` 展示子仓批次 PR。
  - `TrailsDirectory`：在已有 `PrPill` 旁以紧凑徽标展示子仓 PR 数量（如 `+2 子仓`），保持行高紧凑。

## 5. 失败处理、并发与恢复

- **外部状态不可逆边界**：`archive` 与反归档先完成全部只读前置校验（Git 状态 + 全部远端 PR 状态），再执行文档仓变更与 PR 状态切换。一旦部分外部 PR 切换成功而后续失败，抛出 `SpecTrailError({ exitCode: 2, retryable: true, completedSteps })`，明示已完成项与待手动补齐项，绝不假装成功或盲目回滚已发布的文档仓。
- **并发写文档仓保护**：`commitAndPushSingleArchiveMerge` 在锁内重读 `change.json` 时精确比对主 PR 与 `submodulePrs` 的 **`path -> pr` URL 映射**（而非仅比对 key 集合），防止检查期间替换了子仓 PR URL 却被误翻 `merged`。
- **兼容与无子仓零开销**：`submodules.enabled !== true` 时不解析 `.gitmodules`、不触发子仓 PR 校验、不改 `SKILL.md` 的日常流程心智。

## 6. 验证策略

- **核心单测（`packages/core/test/core.test.mjs`）**：Schema 正负校验（`workflow.submodules`、`change.submodulePrs`、`topic.submodulePrs`）、`.gitmodules` 解析（工作区与离线 ref）、跨协议 URL 规范化与匹配（HTTPS/SSH/SCP/相对路径/GitLab MR）、三点 diff 排除 `develop` 同步更新的 gitlink 变更。
- **CLI 端到端集成测试（`packages/cli/test/cli.test.mjs`）**：构建真实本地 bare 多仓（主仓 + 2 个受管子仓 + 1 个忽略受限子仓 + 文档仓），通过测试注入 mock `PlatformAdapter` 验证：`handoff` 白名单 `--reference` 初始化 + 本地 `change/<id>` + 护栏、改 1 个受管子仓、`register-pr` 校验与防误登、`stage --to accept` / `archive` 联动 Ready、已提前 `MERGED` 子仓 PR 的 `archive` 放行、反归档阻断与退回 Draft、`sync-submodules` 刷 `mergeCommit` 与防回退、`status` 中间态/主合子未合告警/全 `MERGED` 翻转、纯离线 `ci check-pr`、以及 `ignore` 子仓被跳过。
- **Multica & Web 自动化测试**：`packages/cli/test/multica.test.mjs` 校验多子仓 PR 同步、主 PR 优先关联与失败拦截以及 Change 保持 `prAutoComplete: "on"`；`apps/web` 测试校验 Zod Schema、跨仓 `resolvePullRequests` 分组与 Snapshot PR 索引/复用。
- **全仓门禁**：`pnpm build:skill`、`pnpm token-report`、`pnpm typecheck`、`pnpm test`、`pnpm build:web`。
