# 技术方案：需求早登记、分支改名删除与 Agent 主理中状态

## 1. 端到端机制与数据流

```mermaid
flowchart LR
  subgraph Skill["Skill 引导 (skills-src/spec-trail)"]
    S1["明显迭代意图 -> 早建 Change + requirement.md 梗概"]
    S2["高强度自主任务前 -> stage --substage agent + doc publish"]
    S3["交还人工 -> stage --substage none / 切阶段 + doc publish"]
  end

  subgraph CoreCLI["Core & CLI (packages/core + packages/cli)"]
    C1["ChangeState.substage?: 'agent'"]
    C2["cli change rename (未变更分支 + 无引用 -> CAS 切远端分支 + 原子迁移发布)"]
    C3["cli change cancel --mode delete (未变更分支 -> 原子发布删除 + CAS 清空分支)"]
    C4["cli change stage --to/--substage (跨阶段/归档/取消自动清除)"]
    C5["cli status 文本与 JSON 输出 substage"]
  end

  subgraph UI["展示层 (apps/web + packages/plugin)"]
    W["OpenFolio 工作台 (列表 / 4列看板 / 详情徽标与阶段条)"]
    P["SpecTrail 插件 (Antigravity & Codex 卡片/面板/胶囊)"]
  end

  S1 --> CoreCLI
  S2 --> C4
  S3 --> C4
  C1 --> W
  C1 --> P
  C5 --> P
```

## 2. 共享契约与数据模型

### 2.1 `change.json` Schema 扩展（零历史迁移）

- `packages/core/src/types.ts`：
  ```ts
  export type ChangeSubstage = "agent";
  export interface ChangeState {
    // ... existing fields ...
    stage: ChangeStage;
    substage?: ChangeSubstage;
    status: ChangeStatus;
  }
  ```
- `packages/core/src/schema.ts`：
  - `CHANGE_KEYS` 新增 `"substage"`；
  - `VALID_CHANGE_SUBSTAGE = new Set<ChangeSubstage>(["agent"])`；
  - `validateChange` 校验：
    - 若 `value.substage !== undefined`：
      - 非 `"agent"` 报错：`substage 必须为 "agent"`；
      - `value.status !== "active"` 报错：`仅 status 为 active 时允许设置 substage`。
- `apps/web/src/lib/model.ts` 与 `apps/web/src/server/schema.ts`：
  - 新增 `ChangeSubstage = "agent"` 与 `SUBSTAGE_LABELS: Record<ChangeSubstage, string> = { agent: "Agent 主理中" }`；
  - `changeStateSchema` 增加 `substage: z.enum(["agent"]).optional()`，并用 `.refine((v) => !v.substage || v.status === "active", { message: "仅 active 状态允许设置 substage" })` 保持与 Core 同口径。
- **兼容性**：`substage` 为可选字段且无值时经 `pruneEmptyKeys` 省略，全部历史归档与现有活跃 `change.json` 零迁移天然通过校验。

### 2.2 `packages/core/src/publish.ts` 事务扩展

1. `ExtraFileRewrite` 增加可选 `allowDirty?: boolean`（用于刚新建未发布的子 Change 立即改名或删除时，在已验证父 `change.json` 相对 `HEAD` 仅多了该子项 `children` 的前提下放行重写，同时保留当前工作区原文 `originalContent` 供失败回滚）。
2. `moveAndPublishTrail` 扩展：
   - 增加可选 `extraScopes?: DocScope[]`（按 `raw` 去重合并进 `scopes`）与可选 `mediaGate?: PublishMediaGateOptions`（透传给 `publishDocScopes`，防止未发布草稿含未上传二进制媒体绕过 `mediaStorage` 门禁；已提交对象通过既有 `collectDeletedHeadBlobShas` SHA-1 比对自动豁免）；
   - 记录 `headBefore = getLocalRefSha(docDir, "HEAD")`：仅当 `catch` 时 `getLocalRefSha(docDir, "HEAD") === headBefore`（确定为提交前失败）才执行本地目录与 `extraFileRewrites` 回滚；若本地已提交仅 `push` 失败则保留本地提交，绝不误回滚。
3. 新增对称原语 `deleteAndPublishTrail`（位于 `packages/core/src/publish.ts`）：
   - 入参：`{ docDir, docBranch, docRepository?, scopes, targetRelDir, commitMessage, maxTrailSizeMb?, extraFileRewrites? }`；
   - 前置校验：校验未声明 `allowDirty` 的 `extraFileRewrites` 目标文件不脏、`assertNoRelatedDirtyScopes(docDir, scopes, commitMessage, [targetRelDir, ...extraPaths])`；
   - 同文件系统安全备份：在 `getGitDir(docDir)` 下通过 `mkdtempSync(join(getGitDir(docDir), "spectrail-del-"))` 建临时备份目录（与 `docDir` 同文件系统避免 Linux 跨盘 `EXDEV`，且对代码仓与文档仓 `git status` 均不可见）；
   - 执行与回滚：
     1. 记录 `headBefore = getLocalRefSha(docDir, "HEAD")`；
     2. 将 `targetAbs` 移至备份目录并写出 `extraFileRewrites`；
     3. 检查 `getDirtyEntries(docDir)` 是否存在匹配 `explicitPrefixes`（`[targetRelDir, ...extraPaths]`）的脏文件：
        - 若**无任何匹配脏文件**（纯本地未发布新建草稿，且父项 `children` 已还原到与 `HEAD` 一致），直接跳过 `autoCommitAndPush`，返回 `{ committed: false, pushed: false, ... }`（既不误推无关未推送提交，也不因离线阻塞纯本地草稿清理）；
        - 否则调用 `autoCommitAndPush`；若抛错且 `getLocalRefSha(docDir, "HEAD") === headBefore`（提交前失败），将备份目录移回 `targetAbs` 并还原 `extraFileRewrites`；
     4. `finally` 清理临时备份目录。

### 2.3 `cli change stage` 契约扩展

- 文件：`packages/cli/src/commands/change/handoff-stage.ts`
- 参数：
  - `--id <id>`（在 `change/<id>` 工作区可省略）
  - `--to <discuss|execute|accept>`（当提供 `--substage` 时可省略）
  - `--substage <agent|none>`（可选）
- 校验规则：
  - `--to` 与 `--substage` 至少提供一个，否则 `INVALID_ARGS`；
  - `--substage` 若提供且非 `"agent"` / `"none"` → `INVALID_ARGS`；
  - 当目标非活跃 Change 且未提供 `--to` 时：先查 `findArchivedChanges(store, id)`，不存在抛 `NOT_FOUND`，存在则抛 `GATE_FAILED`（提示已归档 Change 须通过 `--to execute|discuss` 解归档回流，不能单独设置 `--substage`）；解归档同时传 `--substage agent` 时一并写入 `substage: "agent"`。
- 活跃 Change 状态转移矩阵：
  - `nextStage = toStage ?? fromStage`；
  - `nextSubstage`：
    - 显式 `--substage agent` → `"agent"`；
    - 显式 `--substage none` → `undefined`；
    - 未传 `--substage` 且 `nextStage !== fromStage` → `undefined`（跨阶段自动防滞留清除）；
    - 未传 `--substage` 且 `nextStage === fromStage` → 保留原 `fromSubstage`。
  - 幂等判据：`fromStage === nextStage && fromSubstage === nextSubstage` 时返回 `changed: false`；
  - 既有阶段门禁不变（禁 `discuss -> accept`、`discuss -> execute` 要求 worktree + 非 JSON 留痕、`-> accept` 要求直接子项闭环）。
- 返回 JSON：`{ change, from, to, substage: next.substage ?? null, fromSubstage: fromSubstage ?? null, changed: boolean }`。
- `changeArchive` 与 `changeCancel (--mode keep)` 显式置 `substage: undefined` 后经 `pruneEmptyKeys` 写出，保证非活跃态永不残留 `substage`。

### 2.4 共享分支无变更守卫：`branch-guard.ts`

- 新建 `packages/cli/src/commands/change/branch-guard.ts`，统一供 `change rename` 与 `change cancel --mode delete` 复用：
  ```ts
  export type UntouchedBranchCheck =
    | {
        untouched: true;
        targetBranch: string;
        targetSha: string;
        remoteBranchSha: string | null;
        localBranchSha: string | null;
      }
    | {
        untouched: false;
        targetBranch: string;
        reasons: string[];
      };
  ```
- 判定不变量（全部满足才返回 `untouched: true`）：
  1. 无已登记 `pr` 且 `previousPrs` 为空；
  2. `findWorktreeForBranch(repoRoot, branch) === null`（含主工作区与任意同级 worktree）；
  3. 成功拉取 `origin/<targetBranch>` 并解析 `targetSha`（拉取失败抛 `GIT_ERROR`）；
  4. 检测远端分支 `origin/<branch>`：尝试 `fetchBranch(repoRoot, branch)`，成功取 `remoteBranchSha`；失败时核验 `getRemoteBranchSha(repoRoot, branch)`，若远端实际存在但拉取失败抛 `GIT_ERROR`，否则 `remoteBranchSha = null`；
  5. 检测本地分支 `refs/heads/<branch>`：存在则取 `localBranchSha`；
  6. 严格独有提交计数：`revCount(repoRoot, "${targetSha}..${remoteBranchSha}", true) === 0` 且 `revCount(repoRoot, "${targetSha}..${localBranchSha}", true) === 0`。
- 提供安全本地分支删除 `deleteEmptyLocalBranchCas(repoRoot, branch, expectedSha)`：执行 `git update-ref -d refs/heads/<branch> <expectedSha>`，不受当前 `HEAD` 所在分支限制且具 CAS 保护。
- 提供父项仅新增子项脏改判定 `isParentDirtyOnlyForChildAdd(docDir, parentRec, childId)`：读取 `HEAD:<parentRec.relJsonPath>`，校验移除 `childId` 后的 `parentRec.state` 与 `HEAD` 状态对象完全等价，仅在该精准情形下允许未发布子 Change 立即改名或删除。

### 2.5 新增 `cli change rename`

- 文件：`packages/cli/src/commands/change/rename.ts`，在 `packages/cli/src/commands/change/index.ts` 与 `packages/cli/src/help.ts` 注册。
- 用法：`cli change rename --id <old-id> --to <new-id> [--title <文本>] [--json]`（`--id` 必填，因为在 `change/<old-id>` worktree 内本身就会被分支占用门禁拦截）。
- 同步前置：`withSyncedWorkspace(runtime.cwd, { targetScopes: [makeActiveScope("change", oldId), makeActiveScope("change", newId)] }, ...)`。
- 前置门禁（全部在修改任何文件或远端分支之前完成）：
  1. `oldId` 与 `newId` 均为合法 kebab-case 且 `newId !== oldId`；若提供 `--title` 则 trim 后非空；
  2. 目标 `oldId` 必须为活跃 Change（若存在于归档目录则提示已归档不可重命名）；
  3. `assertActiveIdAvailable(store, newId)` 与 `assertBranchAbsent(ctx.repoRoot, "change/" + newId, "重命名")`；
  4. **无外部引用检查**：
     - 自身 `rec.state.children` 为空；
     - 扫描全部活跃与归档 Change（`c.id !== oldId`）：禁止任何项 `parent === oldId` 或 `dependsOn` 包含 `oldId`；禁止除当前活跃父 Change 以外的任何项 `children` 包含 `oldId`；
     - 若 `rec.state.parent` 存在，其父 Change 必须处于活跃态（若父项已归档则拒绝）；
     - 扫描全部活跃与归档 Spike：禁止任何项 `change === oldId`，且自身 `rec.state.spikes` 为空；
     - 扫描 `prototypes.json`：`findPrototypeReferencesByRelDir(ctx.docDir, "change", rec.relDir)` 必须为空；
  5. **离线 Schema 与成环预检**：构造 `nextState`（及可选 `nextParentState`），提前运行 `validateChange(nextState)`、`validateChange(nextParentState)` 与 `detectWaitGraphCycle`（拦截 `dependsOn` 含 `newId` 等异常）；
  6. **业务分支无变更检查**：调用 `inspectUntouchedChangeBranch(ctx.repoRoot, rec, targetBranch)`，不满足则抛 `GATE_FAILED`；
  7. **文档仓前置健康、体积与脏范围预检**：`assertDocCheckoutHealthy`、构造 `parentRec` 的 `ExtraFileRewrite`（若 `parentRec` 脏且 `isParentDirtyOnlyForChildAdd` 为真则置 `allowDirty: true`，否则拒改）、`assertNoRelatedDirtyScopes`、`checkTrailSizeLimit`。
- 跨仓执行与分态恢复顺序：
  1. `createRemoteBranchAtomic(ctx.repoRoot, check.targetSha, newBranch)`；
  2. 记录 `docHeadBefore = getLocalRefSha(ctx.docDir, "HEAD")`，调用 `moveAndPublishTrail`（传 `extraScopes` 与可选 `mediaGate`）；
     - 若第 2 步抛错：
       - 若 `getLocalRefSha(ctx.docDir, "HEAD") === docHeadBefore`（提交前失败，文档仓已回滚）：调用 `deleteRemoteBranchCas(ctx.repoRoot, newBranch, check.targetSha)` 回滚远端新分支（回滚亦失败则抛 `ROLLBACK_FAILED`），再抛出原错；
       - 若 `getLocalRefSha(ctx.docDir, "HEAD") !== docHeadBefore`（文档仓已本地提交，仅推送失败）：**保留** `origin/change/<new>` 防止脑裂，抛出 `SpecTrailError`（`exitCode: 2`、`retryable: true`、`completedSteps`、`nextCommand: "cli doc publish"`），提示先完成文档仓推送再清理 `origin/change/<old>`；
  3. 第 2 步成功后清理旧空分支：
     - `check.remoteBranchSha` 存在时执行 `deleteRemoteBranchCas(ctx.repoRoot, oldBranch, check.remoteBranchSha)`；
     - `check.localBranchSha` 存在时执行 `deleteEmptyLocalBranchCas(ctx.repoRoot, oldBranch, check.localBranchSha)`；
     - 若远端旧分支删除失败，抛 `SpecTrailError`（`exitCode: 2`、`completedSteps` 标明新分支与文档仓已发布），提示人工清理 `origin/<oldBranch>`。
- 输出 JSON：`{ change: nextState, oldId, newId, oldBranch, newBranch, targetBranch, trailDir, parentUpdated: string | null }`。

### 2.6 增强 `cli change cancel --mode delete`

- 文件：`packages/cli/src/commands/change/archive-cancel.ts`
- 在既有门禁（无活跃/待合入子项、无活跃 Spike、无活跃入边 `dependsOn`、无 `prototypes.json` 引用、全部已登记 PR/previousPrs 为 `CLOSED`）通过后：
  - 仅当 `!rec.archived` 时调用 `inspectUntouchedChangeBranch(ctx.repoRoot, rec, targetBranch)`；
  - **路径 A（`untouched === true`）**：
    1. 若存在活跃 `parentRec`，构造 `ExtraFileRewrite`（若 `parentRec` 脏且 `isParentDirtyOnlyForChildAdd` 为真则 `allowDirty: true`）；
    2. 调用 `deleteAndPublishTrail` 原子删除 `changes/<id>/` 并按需提交推送文档仓；
    3. 文档仓删除完成后，CAS 删除远端空分支 `origin/change/<id>` 与本地空分支 `change/<id>`（若远端分支删除失败抛 `exitCode: 2` 并列出已完成步骤）；
    4. 输出包含 `branchDeleted: true, published: pubRes.pushed`。
  - **路径 B（`untouched === false` 或 `rec.archived === true`）**：
    - 保持现有行为不变：仅本地删除 Trail 目录并从父 `children` 摘除，提示待人工核对后发布文档仓并清理分支/worktree（`branchDeleted: false, published: false`）。

### 2.7 `cli status` 与展示层（Web + Plugin）

- `packages/cli/src/commands/status-render.ts`：
  - 活跃树行：`Change \`${ch.id}\`（${ch.state.stage}${ch.state.substage === "agent" ? " · Agent 主理中" : ""}）`；
  - `buildFocusView`（change）：文本加入 `子状态：\`Agent 主理中\``（仅当存在），JSON 新增 `substage: ch.substage ?? null`；
  - `active.changes[]` JSON 新增 `substage: c.state.substage ?? null`。
- **OpenFolio Web（`apps/web`）**：
  - 复用 `@open-folio/ui` `<Badge variant="accent">` 与 `lucide-react` `<Bot />`，不新增自定义颜色与筛选控件；
  - 4 处展示：`trails-directory.tsx`（`StageDots` 关联列表行、4 列看板卡片徽标区）、`trail-detail.tsx`（顶部徽标行、4 阶段进度条当前步骤格子内并采用可折行弹性布局保障 640–900px 视口不裁切溢出）。
- **SpecTrail 插件（`packages/plugin`）**：
  - `packages/plugin/src/trails.ts` 与 `packages/plugin/src/client.ts` 的 `TrailItem` 均新增 `substage?: "agent"`；
  - `stageLabel` 在活跃 Change 且 `substage === "agent"` 时格式化为 `${formatStageZh(stage)} · Agent 主理中`（自然透传至 `pillLabel`、`attachContextText`、`inspectPrompt` 与 Codex 宿主列表）；
  - `client.ts` 与 `template.html` 对 `substage === "agent"` 使用 `pill-agent`（复用既有 `--accent-bg` / `--accent` 语义变量）。

### 2.8 Skill 与 Specs 同步

- `skills-src/spec-trail/SKILL.zh.md` & `skills-src/spec-trail/SKILL.md`：
  - 明确「出现明显迭代意图即先 `cli change create`，先写精简 `requirement.md` 梗概并 `cli doc publish`，不必等需求完全澄清；方向大偏移时主动 `update`/`rename`/`cancel`」；
  - 明确 `substage` 使用纪律：仅在进入高强度自主推进任务（方案设计与自审、成段编码、独立评审与黑盒自测）前 `cli change stage --substage agent` 并发布，交还人工时及时清除（`--substage none` 或跨阶段切换）并发布；明确禁止每轮普通对话加解锁式占用；
  - 顶层 CLI 列表补充 `rename`。
- `docs/project/specs/` 同步更新：`spec-trail/spec.md`、`cli-help.zh.md`、`cli-io.zh.md`、`config-demos.md`、`workbench/trails-tracking/spec.md`。

## 3. 验证策略

- **持久化高价值自动化测试**（遵循 `preferences.md` 聚焦跨模块核心流与高价值安全/回滚边界）：
  - `packages/cli/test/cli.test.mjs`：`substage` 流转/跨阶段自动清除/归档取消清理/`status --json`；`change rename` 正常路径（含未发布子 Change 立即改名）与全部门禁（独有提交/worktree/PR/引用/dependsOn 冲突/归档态/跨仓失败恢复）；`change cancel --mode delete` 无变更自动清分支（含纯本地未发布草稿与已发布 Change）与有变更保护；
  - `packages/plugin/test/` 与 `apps/web` 测试验证 `substage: "agent"` 解析与展示。
- **全仓构建与独立双轨验收**：`pnpm typecheck && pnpm build:skill && pnpm test && pnpm build:web`，并发派发独立白盒 Code Review（通用 + 前端）与独立黑盒实测验收（含 OpenFolio Web 真实浏览器亮/暗模式与窄屏验证）。
