# 技术设计：同步 Change 优先级（urgency）到 Multica

## 1. 端到端机制与流程

本设计在不新增持久化状态、不新增 `multica.json` 字段、不改变 OpenFolio Web schema 的前提下，将 SpecTrail `Change.urgency` 与 Multica 原生 `priority` 打通为两条边界清晰的同步路径。

```mermaid
flowchart TD
  subgraph Normal["路径 A：常规写/发布同步点（doc publish / change stage / archive / rename / 解归档）"]
    A1["同步目标 Change"] --> A2{"远端 Issue 已存在?"}
    A2 -- "否（首次建单）" --> A3["若已设 urgency，createMulticaIssue 透传 --priority"]
    A2 -- "是（已有 Issue）" --> A4{"status 为 merged/cancelled 或 remote.priority 缺失?"}
    A4 -- "是" --> A5["跳过（保持历史只读或防误清空）"]
    A4 -- "否" --> A6["映射 remote.priority -> remoteUrgency"]
    A6 --> A7{"remoteUrgency !== local.urgency?"}
    A7 -- "是" --> A8["以 Multica 为准静默覆写/删除 change.json urgency，加入 modifiedPaths 随同提交"]
    A7 -- "否" --> A9["保持不变"]
  end

  subgraph Explicit["路径 B：主动 CLI 更新（cli change update --urgency）"]
    B1["本地参数校验 + validateChange + 等待图防环"] --> B2["inspectMulticaChangeUrgencyBeforeUpdate"]
    B2 --> B3{"mode === bound?"}
    B3 -- "否（skip / unbound）" --> B4["保持纯本地更新（必要时告警）"]
    B3 -- "是" --> B5{"remoteUrgency !== oldState.urgency 且 !force?"}
    B5 -- "是" --> B6["抛 GATE_FAILED 警告中止（不改本地与远端，提示 --force 与接受命令）"]
    B5 -- "否" --> B7["执行改挂检查（如目标分支变化）并备份待写 JSON"]
    B7 --> B8{"待提交 JSON 有实际 Git diff?"}
    B8 -- "是" --> B9["publishDocScopes 定向推送，beforeCommit 内调 applyMulticaChangePriority（--no-start）+ 按需 resetRemoteBranchCas / syncMulticaEntities"]
    B8 -- "否（如本地已是目标值但远端漂移）" --> B10["按需 resetRemoteBranchCas 后直接调 applyMulticaChangePriority 强刷远端（不造空提交）"]
    B9 -- "未提交前失败" --> B11["回滚全部已写 JSON、暂存区与已执行的远端分支 CAS 重置，并重抛"]
    B9 -- "已提交但 push 失败" --> B12["抛 exitCode=2 retryable（提示 cli doc publish 补推）"]
  end
```

### 1.1 常规写/发布同步路径（`syncSingleEntity` 与 `syncMulticaChangeStatusFastPath`）

- **建单（`!remote`）**：仅当 `rec.kind === "change"` 且 `state.urgency !== undefined` 时，调用 `createMulticaIssue(..., { priority: urgencyToMulticaPriority(state.urgency) })`；缺省时不传 `--priority`（平台默认 `"none"`）。
- **已有单（`remote` 存在）**：在 `syncSingleEntity` Step 3 `persistIssueRef` 之后、Step 3a 发写请求之前，以及 `syncMulticaChangeStatusFastPath` 获取 `remote` 之后，复用私有辅助函数 `reconcileChangeUrgencyFromRemote`（不依赖写接口响应保留 `priority`）：
  - 若 `rec.kind !== "change"` 或 `state.status === "merged" || state.status === "cancelled"`，直接跳过（历史终态只读保护）。
  - 若 `remote.priority === undefined`，直接跳过（避免远端响应缺少该字段时误清空本地 `urgency`）。
  - 计算 `remoteUrgency = multicaPriorityToUrgency(remote.priority)`：
    - 当 `remoteUrgency === state.urgency` 时无副作用。
    - 不一致时静默更新本地内存对象与磁盘 `change.json`（`remoteUrgency === undefined` 则 `delete state.urgency`，否则赋值 `state.urgency = remoteUrgency`），将 `rec.relJsonPath` 加入 `modifiedPaths` 纳入本次原子提交。
  - **常规同步绝不向 Multica 反向覆盖 `priority`**（`fieldPatch` 不包含 `priority`）。
- **`cli status` 只读边界**：`syncMulticaChangeMergedReadOnly` 保持现状，不拉取活跃 Change 的 `priority`，也不执行回写。

### 1.2 主动 CLI 更新路径（`cli change update --urgency`）

1. **前置本地校验**：先完成全部参数解析、枚举校验、`buildUpdatedActiveState`、`validateChange` 与 `detectWaitGraphCycle`。
2. **写入前实时核对（在 `alignOrGuardTargetBranchChange` 与写本地文件之前）**：
   - 仅当 `inputs.urgencyRaw !== undefined` 时调用 `inspectMulticaChangeUrgencyBeforeUpdate(ctx, store, activeRec)`：
     - 未配置 `multica.json` 或未启用 `projects.change` → `{ mode: "skip", warnings: [] }`，走原纯本地更新。
     - `multica.json` 存在但校验失败：若 `activeRec.state.multica?.id` 存在则快速失败抛 `SpecTrailError({ code: "CONFIG_ERROR" })`；否则返回 `{ mode: "skip", warnings: [...] }` 告警并走纯本地更新。
     - `activeRec.state.multica?.id` 存在 → 调用 `getMulticaIssue`：
       - CLI 缺失（`notInstalled`）抛 `CONFIG_ERROR`（`retryable: false`）；网络/超时/认证等其他错误抛 `PLATFORM_ERROR`（`retryable: true`）中止，避免仅改本地导致下次 `doc publish` 被远端静默覆盖。
       - 远端返回 404（`notFound`）→ 返回 `{ mode: "unbound", warnings: [...] }` 降级走纯本地更新。
       - 命中 → 返回 `{ mode: "bound", config, remote, remoteUrgency, conflict: remoteUrgency !== oldState.urgency, warnings: [] }`。
     - `activeRec.state.multica?.id` 缺失 → 尝试按 `bindingProperty`（`change/<id>`）查询未认领且非关闭 Issue：
       - 查询异常 → 降级告警，返回 `{ mode: "unbound", warnings: [...] }` 走纯本地更新。
       - 未命中 → 返回 `{ mode: "unbound", warnings: [] }`。
       - 命中多条 → 告警中止匹配，返回 `{ mode: "unbound", warnings: [...] }`（防止误认领同名历史单）。
       - 命中单条 → 补查 `getMulticaIssue`（失败回退列表 DTO），返回 `{ mode: "bound", config, remote, remoteUrgency, conflict, warnings: [] }`，并在后续写盘时顺带持久化 `multica` 引用。
3. **冲突拦截（`mode === "bound" && conflict && !inputs.force`）**：
   - 立即抛 `SpecTrailError({ code: "GATE_FAILED" })`，确保本地文件、分支与远端零副作用。
   - 错误信息列出文档库当前值（无则展示`未设置`）与 Multica 当前值（含 `remote.identifier` 与原始 `remote.priority`），空值必须带双引号输出 `--urgency ""`，并给出两条精确命令：
     - 覆盖 Multica：`cli change update --id <id> --urgency <请求值或""> --force`
     - 接受 Multica 当前值：`cli change update --id <id> --urgency <remoteUrgency或""> --force`（或等待下次常规 `doc publish` 自动静默回写）
4. **即时更新与定向自动推送（`mode === "bound" && (!conflict || inputs.force)`）**：
   - 将原 `alignOrGuardTargetBranchChange` 拆为纯只读校验+规划 `planTargetBranchChange`（返回 `{ fromSha, toSha } | null`）与副作用执行 `resetRemoteBranchCas`；在写入前先完成 `planTargetBranchChange` 门禁校验，避免分支提前被重置导致失败脑裂。
   - 计算 `targetPriority = urgencyToMulticaPriority(cleanedNext.urgency)`；若从属性兜底命中且 `cleanedNext.multica` 缺失，则一并写入 `multica: { id, identifier, url }`。
   - 写盘前检测 `hadPreExistingDirtyJson = getDirtyEntries(ctx.docDir).some((e) => e.path === activeRec.relJsonPath)` 与 `hasOtherMulticaFields = inputs.title !== undefined || inputs.parentRaw !== undefined || inputs.topicRaw !== undefined || inputs.dependsOnRaw !== undefined`。
   - `syncParentAndDescendantLinks` 返回精确被写入的 `{ syncedDescendants, syncedSpikes, modifiedPaths, modifiedScopes }`；写盘前按路径备份所有将被修改的 JSON 原文（自身 `change.json` 及受影响的父/子 Change、关联 Spike JSON）。
   - 写入并汇总去重后的 `touchedRelPaths`、`touchedScopes` 与 `affectedSyncTargets`。
   - 判断 `touchedRelPaths` 相对文档仓 `HEAD` 是否存在实际 Git diff（通过 `getDirtyEntries(ctx.docDir)` 按精确路径匹配）：
     - **有 diff（常规场景）**：调用 `publishDocScopes`（`explicitPathPrefixes: touchedRelPaths`、`scopes: touchedScopes`、`message: "${id}: update urgency${...}"`），在 `beforeCommit` 内按序执行：
       1. 若 `resetPlan` 存在，先执行 `resetRemoteBranchCas(ctx.repoRoot, activeRec.state.branch, resetPlan.fromSha, resetPlan.toSha)` 并标记 `branchResetDone = true`（确保分支重置失败时远端 `priority` 未被修改）；
       2. `applyMulticaChangePriority(config, remote.id, targetPriority, remote.priority, ctx.repoRoot)`（严格只写 `priority`，携带 `--no-start`；若 `remote.priority === targetPriority` 直接 no-op 跳过远端写入）；
       3. 若 `hasOtherMulticaFields || hadPreExistingDirtyJson`，对受影响实体调用既有 `syncMulticaEntities`（因远端 `priority` 已更新为目标值，后续 `syncSingleEntity` 不会误回写覆盖），并透传其 `modifiedPaths` / `warnings`。
       - 若首次写盘、`syncParentAndDescendantLinks` 或 `publishDocScopes` 在本地提交前抛错（含 `beforeCommit` 远端更新失败、健康/脏范围校验失败）：按备份恢复全部 `touchedRelPaths` 并执行 `git reset -- <paths>`，若已执行 `branchResetDone && resetPlan` 则 best-effort CAS 回滚 `origin/<branch>` 至 `resetPlan.fromSha`，再重抛原错误。
       - 若已在本地提交但推送远端失败：抛 `SpecTrailError({ code: errCode, exitCode: 2, retryable: true, completedSteps: [...], nextCommand: "cli doc publish", ... })`。
     - **无 diff（如本地已是 `high`、远端被人工改为 `urgent`，用户执行 `--urgency high --force`）**：先按需执行 `resetRemoteBranchCas`，再直接调用 `applyMulticaChangePriority` 强刷远端，不产生空文档提交。

### 1.3 热路径与扩展性

- `inspectMulticaChangeUrgencyBeforeUpdate` 对已绑定 Change 仅发起 **1 次** `multica issue get`；未绑定时最多 **1 次** `issue list`（命中时补 1 次 `get`）。
- 常规同步零新增网络请求：直接复用 `syncSingleEntity` / `syncMulticaChangeStatusFastPath` 已取得的 `remote` DTO 中的 `priority` 字段。
- `cli status` 保持零活跃 Change 远端调用，避免随历史规模线性退化。

## 2. 共享契约、数据模型与兼容性

### 2.1 `packages/core/src/multica/client.ts`

```ts
export type MulticaPriority = "urgent" | "high" | "medium" | "low" | "none";

export interface MulticaIssueDto {
  // ...既有字段
  priority?: MulticaPriority;
}

export interface CreateMulticaIssueParams {
  // ...既有字段
  priority?: MulticaPriority; // 仅定义且 !== "none" 时透传 --priority
}

export interface UpdateMulticaIssueFieldsParams {
  // ...既有字段
  priority?: MulticaPriority; // !== undefined 时透传 --priority（含 "none" 用于清空），保留 --no-start
}
```

- `normalizeIssueDto` 仅在 `isMulticaPriority(obj.priority)` 为真时赋值 `priority`，避免非法/缺失字段被误判为 `"none"` 导致错误清空。

### 2.2 `packages/core/src/multica/config.ts`（经 `multica/index.ts` 与 `core/src/index.ts` 导出）

```ts
export function isMulticaPriority(value: unknown): value is MulticaPriority;
export function urgencyToMulticaPriority(urgency?: Urgency): MulticaPriority;
export function multicaPriorityToUrgency(priority: MulticaPriority): Urgency | undefined;
```

映射表固定如下：`urgent ↔ urgent`、`high ↔ high`、`normal ↔ medium`、`low ↔ low`、`undefined ↔ none`。

### 2.3 `packages/core/src/multica/urgency.ts`（经 `multica/index.ts` 与 `core/src/index.ts` 导出）

```ts
export type MulticaUrgencyInspection =
  | { mode: "skip"; warnings: string[] }
  | { mode: "unbound"; warnings: string[] }
  | {
      mode: "bound";
      config: MulticaConfig;
      remote: MulticaIssueDto;
      remoteUrgency: Urgency | undefined;
      conflict: boolean;
      warnings: string[];
    };

export function inspectMulticaChangeUrgencyBeforeUpdate(
  ctx: MulticaSyncContext,
  store: LoadedStore,
  rec: StoredRecord<ChangeState>,
): MulticaUrgencyInspection;

export function applyMulticaChangePriority(
  config: MulticaConfig,
  issueId: string,
  priority: MulticaPriority,
  currentRemotePriority: MulticaPriority | undefined,
  repoRoot: string,
): boolean;
```

- 统一内部转换函数 `toMulticaSpecTrailError(err: unknown, actionDesc: string): SpecTrailError`：`SpecTrailError` 直通、`MulticaCliError && err.notInstalled` → `CONFIG_ERROR`（`retryable: false`），其余 → `PLATFORM_ERROR`（`retryable: true`）；在 `inspectMulticaChangeUrgencyBeforeUpdate` 与 `applyMulticaChangePriority` 两处统一复用（不影响常规同步 best-effort 语义）。
- `reconcileChangeUrgencyFromRemote(rec, remote, modifiedPaths)` 为 `sync.ts` 内部私有辅助，供 `syncSingleEntity` 与 `syncMulticaChangeStatusFastPath` 共享。

### 2.4 持久化 Schema 与兼容策略

- `change.json`、`multica.json`、`workflow.json` 及 OpenFolio Web Zod Schema **零字段增删、零不兼容变更**。
- `cli change update` 复用既有 `--force` 开关（同时覆盖目标分支改挂与 Multica 优先级冲突覆盖），更新 `packages/cli/src/help.ts` 与 `docs/project/specs/spec-trail/{spec.md,cli-help.zh.md,cli-io.zh.md}`。
- `skills-src/spec-trail/references/setup.{md,zh.md}` 更新双向同步机制说明，并在「开启看板卡片属性显示」建议中补充勾选 **Priority**。

## 3. 失败路径、并发与恢复

- **文档仓并发锁**：`.spectrail/docs/.git/spectrail.lock` 由 `withSyncedWorkspace` 在整条 `changeUpdate` 流程外层可重入持有，覆盖校验、远端写入、本地提交与 rebase/push。
- **远端写失败零本地残留**：`applyMulticaChangePriority` 在 `beforeCommit` 内抛出（统一经 `toMulticaSpecTrailError` 映射为 `CONFIG_ERROR`/`PLATFORM_ERROR`）时，`changeUpdate` 检测 `HEAD` 未前进，自动恢复备份的全部 JSON、执行 `git reset -- <touchedRelPaths>`，并在已重置分支时 best-effort CAS 回滚 `origin/<branch>` 至 `fromSha`。
- **已提交但推送失败**：按 `change stage --substage` 既有约定抛 `exitCode: 2`、`retryable: true`、`nextCommand: "cli doc publish"`；此时远端与本地提交值已一致，补推零冲突。
- **并发竞争边界**：`inspectMulticaChangeUrgencyBeforeUpdate` 与 `applyMulticaChangePriority` 之间存在极短网络窗口；若在此窗口内发生人工修改，Multica 侧当前 CLI 无 `priority` 条件更新（CAS）原语，按本次主动操作最终值写入（不做额外重试或伪锁）。
- **关联脏范围提示**：`touchedRelPaths` 仅包含本次 `update` 实际改写的 JSON 文件；若存在其它未提交的关联范围，由 `publishDocScopes` 既有 `assertNoRelatedDirtyScopes` 拦截并在回滚后透出明确命令。
- **降级边界**：常规同步（`doc publish` / `change stage` / `change archive` / `change rename`）维持原有 best-effort 告警语义；主动 `change update --urgency` 对已知绑定（`state.multica?.id`）采 fail-closed 报错中止，防改动静默丢失。

## 4. 关键取舍与外部前置

- **拒绝“持久化上次同步基线快照”**：通过将主动 `change update --urgency` 改为即时核对并定向推送，彻底消除三方快照状态矩阵与漂移 bug。
- **拒绝改动 `publishDocScopes` 干净工作区 no-op 语义**：本地无 diff 但远端漂移（`--force` 强刷）时在调用方直接调 `applyMulticaChangePriority`，保持核心发布函数契约纯净。
- **外部前置**：依赖目标环境 `multica` CLI 支持 `--priority`（已核验 `0.1.49` 支持）与 BOE `folio-test` 在黑盒验收阶段实测 `--priority none` 清空语义（状态：待黑盒验收执行；阻塞：仅影响验收结论确认，不阻塞开发与离线测试）。

## 5. 验证策略

- **系统级假 `multica` CLI 集成测试**（`packages/cli/test/multica.test.mjs`，扩展假 CLI 支持 `priority` 存储、`--priority` 参数记录与可选 `failMode: "get-error" | "update-error"`）：
  1. 建单透传：`urgency: "high"` / `"normal"` / 未设置分别建出 `priority: "high"` / `"medium"` / `"none"`；
  2. 常规同步静默回写：`doc publish` 与 `change stage --substage agent` 在远端改为 `urgent` 时静默回写 `change.json` 并提交、远端改为 `none` 时删除 `urgency`、缺少 `priority` 字段的响应不误清空本地 `urgency`；`change archive` 归档时同理回写；
  3. 终态与 `status` 边界：已 `merged`/`cancelled` 归档 Change 不回写；`cli status` 不拉取/不回写活跃 Change 优先级；
  4. 主动更新一致推送：`change update --urgency urgent` 即时更新远端（带 `--no-start`）并定向提交推送 `change.json`；
  5. 主动更新冲突拦截与 `--force`：远端与本地旧值不一致时无 `--force` 抛 `GATE_FAILED`（空值输出带引号 `--urgency ""`）且本地/远端均未变；带 `--force` 覆盖远端并推送；本地已是目标值但远端漂移时带 `--force` 强刷远端且无空提交；
  6. 混合更新、失败回滚与零回归：同次传 `--title` / `--parent` + `--urgency` 同步至 Multica；已绑定 Change 遇 `get-error` / `update-error` 中止且多文件（自身 + 父项 `children`）与分支重置完整回滚；未配置 `multica.json` 或未绑定 Change 时仅本地更新。
- **真实 BOE `folio-test` 黑盒验收**：在隔离测试 Issue 上验证 `--priority` 写入、`--priority none` 清空、远端修改后 `doc publish` 静默回写与主动更新冲突拦截全链路。
- **构建与静态检查**：`pnpm typecheck && pnpm build:skill && pnpm token-report && pnpm test`。
