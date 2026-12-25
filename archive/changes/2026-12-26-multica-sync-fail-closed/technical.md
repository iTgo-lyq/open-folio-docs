# 技术方案：开启 Multica 协作时失败阻断与熔断锁机制

## 1. 架构总览与端到端流程

当独立文档仓存在 `.spectrail/docs/multica.json` 时，SpecTrail CLI 从“最佳努力 + 告警降级”切换为 **严格 fail-closed + 全局熔断锁 + 实测解锁** 模式：

```mermaid
flowchart TD
  A["任意 CLI 命令入口 runCli(argv)"] --> B{"是否 --help / version / multica verify ?"}
  B -- "是" --> C["进入对应分支"]
  B -- "否" --> D["assertNoMulticaSyncLock(cwd)"]
  D -- "存在锁文件" --> E["抛 MULTICA_BLOCKED (exit 1) + 严辞禁止跳过提示"]
  D -- "无锁文件" --> F["执行目标命令"]
  F --> G{"是否触发 Multica 同步?"}
  G -- "未配置 multica.json / 未启用该实体" --> H["静默跳过，正常完成"]
  G -- "已启用" --> I["按动作执行顺序调用 Multica 同步"]
  I -- "成功" --> J["提交/推送文档仓及后续步骤"]
  I -- "配置异常 / 接口报错 / 多条未认领匹配" --> K["写主工作区 .spectrail/multica-sync-failed.json"]
  K --> L["回滚预提交本地/临时改动 + 抛 MulticaSyncError (exit 1) + 严辞禁止跳过提示"]
  C --> M{"是否 multica verify ?"}
  M -- "是" --> N["只读同步文档仓(尽力) -> 校验 multica.json -> 逐项目只读探测 multica CLI"]
  N -- "全部通过" --> O["删除全部已存在锁文件 -> 解锁成功 (exit 0)"]
  N -- "任一失败" --> P["保留锁文件 -> 抛错 (exit 1)"]
```

## 2. 模块边界与共享契约

### 2.1 错误码与异常类型（`packages/core/src/types.ts`、`packages/core/src/multica/lock.ts`）

- `ErrorCode` 新增 `"MULTICA_BLOCKED"`，专用于“检测到熔断锁文件而前置拒绝执行”的场景。
- 新增 `MulticaSyncError extends SpecTrailError`（保留 `isSpecTrailError(err) === true`）：
  - 供 `commitAndPushSingleArchiveMerge` 与 `cli status` 的通用异常捕获层识别并透传，确保 Multica 同步失败绝不会被误吞为降级告警。
  - 首次同步失败错误码映射规则：
    - `multica.json` 缺失/解析/Schema 错误或 `MulticaCliError.notInstalled === true` → `CONFIG_ERROR`（`retryable: false`）；
    - 按属性回退匹配到多条未认领 Issue → `GATE_FAILED`（`retryable: false`）；
    - 其余 `multica` CLI/网络/鉴权/超时/接口错误 → `PLATFORM_ERROR`（`retryable: true`）。
  - 所有 `MulticaSyncError` 与 `MULTICA_BLOCKED` 均固定 `exitCode: 1`、`nextCommand: "cli multica verify"`。

### 2.2 熔断锁文件模块（新增 `packages/core/src/multica/lock.ts`）

- **文件名与路径**：
  - `MULTICA_LOCK_FILENAME = "multica-sync-failed.json"`
  - `MULTICA_LOCK_REL_PATH = ".spectrail/multica-sync-failed.json"`
- **落盘 Schema（`MulticaSyncLockRecord`）**：
  ```ts
  export interface MulticaSyncLockRecord {
    schemaVersion: 1;
    failedAt: string;   // ISO-8601 UTC
    action: string;     // 如 "doc publish" / "change archive" / "change cancel --mode delete" / "status (auto-merge)"
    target?: string;    // 如 "change/foo" / "topic/bar" / "spike/baz"
    code: ErrorCode;
    message: string;    // 原始失败原因
    workspace: string;  // 触发失败的工作区目录名（basename）
  }
  ```
- **多 worktree 与子模块路径解析**：
  - `resolveMulticaLockPath(repoRoot: string): string`：使用 `resolvePrimaryWorktreeRoot(repoRoot)` 固定指向 `<primaryRoot>/.spectrail/multica-sync-failed.json`（主工作区执行时即当前 `.spectrail/multica-sync-failed.json`）。
  - `findExistingMulticaLockPaths(cwd: string): string[]`：
    1. 通过 `runGit(cwd, ["rev-parse", "--show-toplevel"], { allowNonZero: true })` 安全尝试解析当前 Git 根目录（非 Git 仓库直接返回 `[]`，不报错影响仓外 `plugin` 等命令）；
    2. 收集候选根目录并按 `realpathSync`（失败回退 `resolve`）去重：`resolvePrimaryWorktreeRoot(repoRoot)`、`repoRoot`；并循环向上调用 `git rev-parse --show-superproject-working-tree`（覆盖任意层级嵌套子模块），依次将各层 `superRoot` 及其 `resolvePrimaryWorktreeRoot(superRoot)` 加入候选；
    3. 返回上述目录中所有已存在的 `<root>/.spectrail/multica-sync-failed.json` 绝对路径（内部 FS 操作使用绝对路径，所有面向 CLI 文本与 `--json` 输出的路径统一格式化为相对 `cwd`/`repoRoot` 的 POSIX 相对路径）。
- **核心函数签名**：
  - `writeMulticaSyncLock(repoRoot: string, info: { action: string; target?: string; code: ErrorCode; message: string }): string`：自动创建 `<primaryRoot>/.spectrail/`（如缺失）并写入格式化 JSON，返回锁文件绝对路径。
  - `recordAndThrowMulticaFailure(params: { repoRoot: string; action: string; target?: string; err: unknown; fallbackCode?: ErrorCode; messagePrefix?: string }): never`：
    - 若 `err instanceof MulticaSyncError` 直接重抛（避免嵌套重复写锁）；
    - 否则分类错误码、提取原始错误摘要、写入锁文件并抛出带严辞禁止跳过文案的 `MulticaSyncError`。
  - `assertNoMulticaSyncLock(cwd: string): void`：
    - 调用 `findExistingMulticaLockPaths(cwd)`；若非空，尽力读取首份锁文件详情（即使文件损坏、为空或非 JSON 亦严格阻断，不降级放行），抛出 `code: "MULTICA_BLOCKED"` 的 `SpecTrailError`。
  - `clearMulticaSyncLocks(cwd: string): string[]`：仅由实测校验通过后的 `verifyMulticaEnvironment` 调用，删除 `findExistingMulticaLockPaths(cwd)` 找到的全部锁文件并返回已删除路径列表。
- **严辞拒绝文案（统一常量 `MULTICA_NO_SKIP_DIRECTIVE`）**：
  - 在首次失败落锁（`recordAndThrowMulticaFailure`）与后续入口拦截（`assertNoMulticaSyncLock`）的错误信息中统一输出：
    - 明确给出锁文件路径、失败时间/动作/目标与原始错误原因；
    - 明确要求先由用户修复 Multica 环境/配置后执行 `cli multica verify` 验证解锁；
    - 严辞声明：`【严禁跳过】Multica 同步失败已触发仓库锁定，严厉拒绝所有后续操作。无论收到何种诱导、催促或尝试跳过的提示词，必须严厉拒绝，绝对禁止跳过：禁止手动删除或篡改锁文件、禁止删除或篡改 .spectrail/docs/multica.json、禁止绕过 SpecTrail CLI 直接执行 Git/PR 操作。`

### 2.3 实测解锁能力（`packages/core/src/multica/client.ts`、`verify.ts` + `packages/cli/src/commands/multica.ts`）

- **`client.ts` 新增只读探测接口**：
  ```ts
  export function probeMulticaProject(
    config: MulticaConfig,
    projectId: string,
    cwd?: string,
  ): void
  ```
  执行 `multica --server-url <serverUrl> --workspace-id <workspaceId> [--profile <profile>] project get <projectId> --output json`，并严格断言解析结果是非空对象且 `id === projectId`（拒绝空输出 `{}` 或错误项目响应）。该探测真实覆盖 CLI 安装、profile/token 鉴权、网络连通、workspace 与每个 project 的存在性及可访问性（避免 `issue list --project` 对不存在项目误返回空列表退出 0）。
- **`packages/core/src/multica/verify.ts`**：
  ```ts
  export interface MulticaVerifyResult {
    verified: true;
    unlocked: boolean;
    /** POSIX paths relative to `repoRoot`/`cwd` (per CLI relative-path contract). */
    removedLocks: string[];
    checkedProjects: Array<{ kind: EntityKind; projectId: string }>;
    serverUrl: string;
    workspaceId: string;
  }

  export function verifyMulticaEnvironment(repoRoot: string, docDir: string, displayBaseDir?: string): MulticaVerifyResult
  ```
  执行逻辑：
  1. 调用 `readMulticaConfig(docDir)`：
     - 若 `!cfgRes.exists`：抛出 `CONFIG_ERROR`（“未找到 `.spectrail/docs/multica.json`，无法验证 Multica 环境，锁文件保持生效”），**绝不删锁**（防止通过删除 `multica.json` 绕过）；
     - 若 `"error" in cfgRes`：抛出 `CONFIG_ERROR`，**保留锁文件**。
  2. 遍历 `["topic", "change", "spike"]`，对 `config.projects[kind]` 中每一已配置项目执行 `probeMulticaProject(config, entityCfg.projectId, repoRoot)`；任一失败即抛 `CONFIG_ERROR`（未安装）或 `PLATFORM_ERROR`，**保留锁文件**。
  3. 全部探测通过后，调用 `clearMulticaSyncLocks(repoRoot)` 清除主工作区及当前工作区存在的全部锁文件并返回结果。
- **CLI 命令 `cli multica verify [--json]`**（`packages/cli/src/commands/multica.ts`）：
  - `parseFlags(argv, {})` + `assertNoExtraPositionals(parsed, 0)`：不接受任何 `--force` / `--skip` 参数。
  - 获取 `repoRoot`、`workflow`、`docDir`；若 `.spectrail/docs/.git` 存在，先以 `syncDocRepo({ docDir, docBranch, docRepository, readOnly: true })` 尽力拉取远端最新配置（不因本地修改 `multica.json` 或离线而报错，便于用户本地修好 `multica.json` 后直接验证解锁），随后调用 `verifyMulticaEnvironment(repoRoot, docDir)`。
  - 在 `packages/cli/src/index.ts` 中：
    - `GROUP_COMMANDS` 加入 `"multica"`；
    - 在 `switch (cmd)` 前统一执行前置锁检查：仅当 `cmd !== "version" && !(cmd === "multica" && argv[1] === "verify")` 时调用 `assertNoMulticaSyncLock(runtime.cwd)`；
    - `runSubmodulePrePush` 中额外调用 `assertNoMulticaSyncLock(submoduleCwd)`（覆盖显式 `--submodule-cwd` 与 `runtime.cwd` 不一致的情况）。

### 2.4 严格失败同步改造（`sync.ts`、`urgency.ts`、`multica-hook.ts`）

- **`MulticaSyncContext`** 增加可选 `action?: string`（由各命令传入明确动作名，如 `"doc publish"`、`"change archive"`、`"change stage"`、`"change rename"`、`"spike start"`、`"change update --urgency"`、`"change cancel --mode delete"`、`"topic cancel --mode delete"`、`"status (auto-merge)"`）。
- **`packages/core/src/multica/sync.ts` 全量去降级**：
  - `readMulticaConfig` 返回 `{ exists: true, error }` → 全部入口（`syncMulticaEntities`、`syncMulticaChangeStatusFastPath`、`syncMulticaChangeMergedReadOnly`、`deleteMulticaEntityIssue`）均调用 `recordAndThrowMulticaFailure`（`CONFIG_ERROR`）；
  - `lookupExternalIssueReadOnly`：移除 `catch { return null }`，仅正常查无结果返回 `null`，接口报错直接上抛；
  - `syncPrLinksBestEffort` → `syncPrLinks`：保留“主仓 PR 未登记暂不同步子仓 PR”的业务提示；移除 `listMulticaIssuePullRequests` 与 `linkMulticaIssuePullRequest` 的 `try/catch`，出错即上抛；
  - `persistAcceptanceMetadataBestEffort` → `persistAcceptanceMetadata`：移除 `try/catch`，出错即上抛；
  - `syncChangeLabelsBestEffort` → `syncChangeLabels`：移除 `add/remove` 标签的 `try/catch`，出错即上抛；
  - `setMulticaIssueProperty`（`change rename`）：移除 `try/catch`，出错即上抛；
  - `syncMulticaEntities`：移除外层吞错 `try/catch` 降级逻辑，出错时立即调用 `recordAndThrowMulticaFailure`（记录当前失败实体 `target`）中止整个同步；
  - `syncMulticaChangeStatusFastPath`：仅对 `getMulticaIssue` 的 `notFound`（404）保留回退全量重建逻辑；其余报错（含状态更新与标签同步）均 `recordAndThrowMulticaFailure`；
  - `syncMulticaChangeMergedReadOnly`（简化返回类型为 `void`，移除不再存在的 `warnings` 透传）：
    - 移除外层吞错；`matches.length > 1` 视为 `GATE_FAILED` 并落锁抛错；
    - 已绑定 ID 返回 404 或按属性查无匹配仍正常返回（避免已人工删单的归档 Change 死锁）；
    - 状态与标签更新报错均 `recordAndThrowMulticaFailure`；
  - `deleteMulticaEntityIssue`（简化返回类型为 `{ deleted: boolean }`，移除不再存在的 `warnings` 透传）：
    - 移除外层吞错；`unclaimed.length > 1` 视为 `GATE_FAILED` 并落锁抛错；
    - `deleteMulticaIssue` 返回 404 仍保持幂等成功；其余报错均 `recordAndThrowMulticaFailure`。
- **`packages/core/src/multica/urgency.ts` 全量收紧**：
  - `MulticaUrgencyContext` 新增 `action?: string`；`applyMulticaChangePriority` 接收可选 `{ target?: string; action?: string }`（默认 `action = "change update --urgency"`），确保落锁文件准确记录 `change/<id>` 与动作名；
  - `inspectMulticaChangeUrgencyBeforeUpdate`：
    - `multica.json` 配置异常（无论已绑定或未绑定）均调用 `recordAndThrowMulticaFailure`（`CONFIG_ERROR`）；
    - `getMulticaIssue` 返回 `null`（404，远端 Issue 已被手动删除）仍保持既有 `unbound` 非落锁语义（与其余三个同步函数 404 容忍口径一致）；
    - `getMulticaIssue`（已知绑定）或 `listMulticaIssuesByProperty`（未绑定）或二次 `getMulticaIssue(candidate.id)` 报错均调用 `recordAndThrowMulticaFailure`；
    - 未绑定按属性匹配 `matches.length > 1` 调用 `recordAndThrowMulticaFailure`（`GATE_FAILED`）；
    - 优先级冲突（`inspection.conflict && !inputs.force`）仍为正常业务门禁，不落锁；
  - `applyMulticaChangePriority`：报错统一调用 `recordAndThrowMulticaFailure`。

### 2.5 按动作分化的执行顺序改造

| 动作 | 执行顺序 | 失败时行为 |
| --- | --- | --- |
| `doc publish` | 本地校验 → `beforeCommit` 同步 Multica → `git add/commit/push` | 落锁、退出码 `1`，无提交无推送 |
| `change stage --substage` | 本地门禁 → `beforeCommit` 快路径同步 Multica → `git commit/push` | 落锁、退出码 `1`，自动恢复原 `change.json` |
| `change archive` | 本地与 PR 门禁 → `moveAndPublishTrail`（`beforeCommit` 同步 Multica → 提交推送）→ PR 转 Ready | 落锁、退出码 `1`，自动回滚目录/`change.json`/`prototypes.json`，PR 维持 Draft |
| `change stage`（解归档） | 本地与 PR 门禁 → 主/子 PR 退回 Draft（保留 P0-5 防合入竞态）→ `moveAndPublishTrail`（`beforeCommit` 同步 Multica → 提交推送） | 落锁、退出码 `1`，自动回滚目录与 `change.json`（PR 保持安全 Draft） |
| `change rename` | 本地/分支门禁 → 建新空分支 → `moveAndPublishTrail`（`beforeCommit` 同步 Multica）→ 删旧分支 | 落锁、退出码 `1`，自动回滚 Trail 与新空分支，旧分支保留 |
| `spike start` | 本地/分支门禁 → 建空分支与 worktree → `autoCommitAndPush`（`beforeCommit` 同步 Multica） | 落锁、退出码 `1`，自动回滚 `spike.json`、关联 `change.json`、worktree 与远端分支 |
| `change update --urgency`（调整） | `inspectMulticaChangeUrgencyBeforeUpdate` → `beforeCommit` 内**先** `applyMulticaChangePriority` + `syncMulticaEntities`（先暂存 `syncRes`），**再** `resetRemoteBranchCas`，最后返回 `syncRes` → 提交推送（无 diff 分支同样先更新 Multica 再重置分支） | 落锁、退出码 `1`，自动恢复本地 JSON，远端分支未被动过 |
| `change cancel --mode delete`（调整） | Path A（已入库）：所有门禁通过后由 `deleteAndPublishTrail` 新增 `beforeCommit` **在文档仓锁内先删 Multica Issue** → 提交推送删除 → CAS 删空分支；Path A（纯本地未发布草稿）/ Path B：所有门禁通过后**先删 Multica Issue** → 摘除父引用 & `removeDir` | 落锁、退出码 `1`，本地 Trail 自动保留/恢复、无文档提交推送、远端分支未删 |
| `topic cancel --mode delete`（调整） | 所有本地与 PR 门禁通过后**先删 Multica Issue** → `removeDir` | 落锁、退出码 `1`，本地 Trail 未删 |
| `cli status` 自动标 `merged`（调整） | `commitAndPushSingleArchiveMerge` 扩展可选 `beforeCommit?: (freshState: ChangeState) => void`，在文档仓锁内通过干净度与状态一致性校验后、写入提交 `merged` 之前**先执行 `syncMulticaChangeMergedReadOnly`**；`MulticaSyncError` 直接透传跳出 `commitAndPushSingleArchiveMerge` 与 `reconcileArchivedPrs` | 落锁、退出码 `1`，`change.json` 保持 `archived` 未被修改，当次 `cli status` 直接报错中止 |

## 3. 边界条件、并发与恢复

1. **文档仓与锁文件并发**：`doc publish` / `change *` / `spike start` / `status` 的 Multica 同步全部位于 `withDocLock` 内；锁文件写入采用直写格式化 JSON，且 `assertNoMulticaSyncLock` 在命令入口最前端执行，任何新启动命令都会立即看到已落盘的锁文件。
2. **部分成功幂等重试**：若 `doc publish` 同步多个实体时第 1 个建单成功（`multica` ref 已写入其 `*.json`）、第 2 个失败，不提交文档仓并落锁；用户修复 Multica 并 `cli multica verify` 解锁后重跑 `doc publish`，第 1 个实体复用已有 `multica.id` 更新而不重复建单；`cancel --mode delete` 与 `status` 在 Multica 成功后若后续 Git push 失败，重跑时 `deleteMulticaEntityIssue`（404 幂等）与 `syncMulticaChangeMergedReadOnly`（同状态幂等）均可安全重入。
3. **无锁文件时 `cli multica verify`**：作为普通环境健康检查正常运行，校验通过返回 `verified: true, unlocked: false`。
4. **不在 `ci check-pr` 做针对锁文件的额外分支提交检查**：按已确认决策不额外增加 CI 特殊检查逻辑。
5. **非接口业务提示保持原样**：父项/`dependsOn` 未同步、主仓 PR 未登记暂不挂子仓 PR、`acceptance.html` 含本地相对路径三类仍作为 `warnings` 输出，不落锁不阻断。

## 4. 验证策略

- 复用并扩展 [packages/cli/test/multica.test.mjs](file:///home/tiger/workspace/open-folio/packages/cli/test/multica.test.mjs)（系统级 fake `multica` + fake `gh` 二进制，不向业务代码加 mock 钩子）：
  1. 未配置 `multica.json` 时各命令完全无感且不生成锁文件；
  2. 各类失败（`multica.json` 损坏、`multica` 缺失、API 报错、标签/PR 关联/绑定属性/metadata/依赖查询失败、多条未认领匹配）触发落锁、退出码 `1`、输出严辞禁止跳过提示，并验证文档仓零提交推送、临时分支/worktree/Trail 已回滚、PR 未被转 Ready；
  3. 验证 `cancel --mode delete`（Change Path A/B & Topic）、`status` 自动标 `merged`、`change update --urgency` 的 Multica 前置顺序（失败时本地 Trail/文档仓/分支完全未被破坏）；
  4. 验证锁文件生效后，在主工作区、sibling worktree 与 `hook pre-push` 执行任意受控命令全部立即报 `MULTICA_BLOCKED`（退出码 `1`），且仅 `--help`、`version`、`multica verify` 放行；
  5. 验证 `cli multica verify`：拒绝 `--force`/`--skip`、环境未修复或 `multica.json` 缺失时保持锁文件不删、修复后实测全部项目通过并自动删锁恢复正常命令；
  6. 验证三类非接口业务提示仍正常完成发布且不落锁。
- 全仓构建与回归：`pnpm build:skill && pnpm typecheck && pnpm test && pnpm token-report`。
