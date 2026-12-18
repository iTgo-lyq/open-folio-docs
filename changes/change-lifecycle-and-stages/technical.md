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

1. `moveAndPublishTrail` 增加可选参数 `extraScopes?: DocScope[]`：
   - 组合 `scopes = [scope, ...extraScopes, ...(hasPrototypes ? [prototypesScope] : [])]`（按 `raw` 去重），用于 `change rename` 同时声明 `change/<old>`、`change/<new>` 及可选父项 `change/<parent>` 的受控范围；
   - `explicitPrefixes` 保持 `[fromRelDir, toRelDir, ...extraPaths]`。
2. 新增 `deleteAndPublishTrail`（位于 `packages/core/src/publish.ts`，与 `moveAndPublishTrail` 对称）用于 `change cancel --mode delete` 的原子删除发布：
   - 入参：`{ docDir, docBranch, docRepository?, scopes, targetRelDir, commitMessage, maxTrailSizeMb?, extraFileRewrites? }`；
   - 前置校验：`extraFileRewrites` 目标文件未处于 dirty、`assertNoRelatedDirtyScopes(docDir, scopes, commitMessage, [targetRelDir, ...extraPaths])`；
   - 执行与回滚：先将 `join(docDir, targetRelDir)` 移至系统临时备份目录（`mkdtempSync(join(tmpdir(), "spectrail-del-"))`）并写出 `extraFileRewrites`，再调用 `autoCommitAndPush`；若 `autoCommitAndPush` 在提交前抛错且目录仍未提交，将备份目录移回原路径并还原 `extraFileRewrites`；提交成功或已无须回滚时在 `finally` 清理临时备份目录。
   - 若待删除目录从未提交进 `HEAD`（纯本地未发布新建草稿）且无其他脏文件变更：`autoCommitAndPush` 返回 `committed: false, pushed: false`，仍安全干净返回。

### 2.3 `cli change stage` 契约扩展

- 文件：`packages/cli/src/commands/change/handoff-stage.ts`
- 参数：
  - `--id <id>`（在 `change/<id>` 工作区可省略）
  - `--to <discuss|execute|accept>`（当提供 `--substage` 时可省略）
  - `--substage <agent|none>`（可选）
- 校验规则：
  - `--to` 与 `--substage` 至少提供一个，否则 `INVALID_ARGS`；
  - `--substage` 若提供且非 `"agent"` / `"none"` → `INVALID_ARGS`；
  - 归档待合入 Change 解归档回流时**必须**提供 `--to execute|discuss`（仅传 `--substage` 报错 `GATE_FAILED`）；解归档同时传 `--substage agent` 时直接附带写入 `substage: "agent"`。
- 活跃 Change 状态转移矩阵：
  - `nextStage = toStage ?? fromStage`；
  - `nextSubstage`：
    - 显式 `--substage agent` → `"agent"`；
    - 显式 `--substage none` → `undefined`；
    - 未传 `--substage` 且 `nextStage !== fromStage` → `undefined`（跨阶段自动防滞留清除）；
    - 未传 `--substage` 且 `nextStage === fromStage` → 保留原 `fromSubstage`（幂等无变更）。
  - 既有阶段门禁不变（禁 `discuss -> accept`、`discuss -> execute` 要求 worktree + 非 JSON 留痕、`-> accept` 要求直接子项闭环）。
- 返回 JSON：`{ change, from, to, substage: next.substage ?? null, fromSubstage: fromSubstage ?? null, changed: boolean }`。
- `changeArchive` 与 `changeCancel (--mode keep)` 均显式置 `substage: undefined` 后经 `pruneEmptyKeys` 写出，确保归档与取消态永不残留 `substage`。

### 2.4 共享分支无变更守卫：`branch-guard.ts`

- 新建 `packages/cli/src/commands/change/branch-guard.ts`，统一供 `change rename` 与 `change cancel --mode delete` 复用，避免两套不一致逻辑：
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
  2. `findWorktreeForBranch(repoRoot, branch) === null`（含主工作区与任意同级 worktree，确保该分支未被检出或有未提交改动）；
  3. 成功拉取 `origin/<targetBranch>` 并解析 `targetSha`（拉取失败按 `GIT_ERROR` 诚实报错）；
  4. 检测远端分支 `origin/<branch>`：尝试 `fetchBranch(repoRoot, branch)`，成功取 `remoteBranchSha`；失败时核验 `getRemoteBranchSha(repoRoot, branch)`，若远端实际存在但拉取失败则抛 `GIT_ERROR`，否则 `remoteBranchSha = null`；
  5. 检测本地分支 `refs/heads/<branch>`：存在则取 `localBranchSha`；
  6. 严格独有提交计数：`revCount(repoRoot, "${targetSha}..${remoteBranchSha}", true) === 0` 且 `revCount(repoRoot, "${targetSha}..${localBranchSha}", true) === 0`（数学上等价于本地与远端均不含任何未在 `origin/<targetBranch>` 中的提交）。
- 提供辅助清理 `deleteEmptyLocalBranchCas(repoRoot, branch, expectedSha)`：使用 `git update-ref -d refs/heads/<branch> <expectedSha>`，相比 `git branch -d` 不受当前 `HEAD` 所在分支限制，且具备 CAS 防误删保护。

### 2.5 新增 `cli change rename`

- 文件：`packages/cli/src/commands/change/rename.ts`，在 `packages/cli/src/commands/change/index.ts` 与 `packages/cli/src/help.ts` 注册。
- 用法：`cli change rename [--id <old-id>] --to <new-id> [--title <文本>] [--json]`
- 前置门禁（全部在修改任何文件或远端分支之前完成）：
  1. `newId` 为合法 kebab-case 且 `newId !== oldId`；若提供 `--title` 则 trim 后非空；
  2. 目标 `oldId` 必须为活跃 Change（若存在于归档目录则明确提示已归档不可重命名）；
  3. `assertActiveIdAvailable(store, newId)` 与 `assertBranchAbsent(ctx.repoRoot, "change/" + newId, "重命名")`；
  4. **无外部引用检查**：
     - 自身 `rec.state.children` 为空；
     - 扫描全部活跃与归档 Change（`c.id !== oldId`）：禁止任何项 `parent === oldId` 或 `dependsOn` 包含 `oldId`；禁止除当前活跃父 Change 以外的任何项 `children` 包含 `oldId`；
     - 若 `rec.state.parent` 存在，其父 Change 必须处于活跃态（若父项已归档则拒绝，避免修改只读归档 JSON）；
     - 扫描全部活跃与归档 Spike：禁止任何项 `change === oldId`，且自身 `rec.state.spikes` 为空；
     - 扫描 `prototypes.json`：`findPrototypeReferencesByRelDir(ctx.docDir, "change", rec.relDir)` 必须为空；
  5. **业务分支无变更检查**：调用 `inspectUntouchedChangeBranch(ctx.repoRoot, rec, targetBranch)`，若 `!check.untouched` 直接抛 `GATE_FAILED` 并列出全部阻断原因；
  6. **文档仓前置健康与脏范围预检**：
     - `assertDocCheckoutHealthy`；
     - 若存在活跃父 Change `parentRec`，构造 `extraFileRewrites`（将 `parentRec.state.children` 中 `oldId` 替换为 `newId`），校验 `parentRec.relJsonPath` 当前不脏；
     - `assertNoRelatedDirtyScopes` 覆盖 `[change/<oldId>, change/<newId>, ...(parentRec ? [change/<parentId>] : [])]`；
     - `checkTrailSizeLimit` 校验 `changes/<oldId>` 未超体积上限。
- 跨仓执行与失败恢复顺序：
  1. `createRemoteBranchAtomic(ctx.repoRoot, check.targetSha, newBranch)`；
  2. `moveAndPublishTrail(...)`（迁移 `changes/<oldId>` → `changes/<newId>`，写入更新后的 `change.json` 与可选父项 `children`，自动提交推送）；
     - 若第 2 步抛错：立即调用 `deleteRemoteBranchCas(ctx.repoRoot, newBranch, check.targetSha)` 回滚远端新分支；若回滚也失败则抛 `ROLLBACK_FAILED`（附 `completedSteps`），再抛出原错；
  3. 第 2 步成功后清理旧空分支：
     - 若 `check.remoteBranchSha` 存在，执行 `deleteRemoteBranchCas(ctx.repoRoot, oldBranch, check.remoteBranchSha)`；
     - 若 `check.localBranchSha` 存在，执行 `deleteEmptyLocalBranchCas(ctx.repoRoot, oldBranch, check.localBranchSha)`；
     - 若远端旧分支删除失败，抛 `SpecTrailError`（`exitCode: 2`、`completedSteps` 标明已完成新分支与文档仓发布），提示人工清理 `origin/<oldBranch>`。
- 输出 JSON：`{ change: nextState, oldId, newId, oldBranch, newBranch, targetBranch, trailDir, parentUpdated: string | null }`。

### 2.6 增强 `cli change cancel --mode delete`

- 文件：`packages/cli/src/commands/change/archive-cancel.ts`
- 在现有门禁（无活跃/待合入子项、无活跃 Spike、无活跃入边 `dependsOn`、无 `prototypes.json` 引用、全部已登记 PR/previousPrs 为 `CLOSED`）之后，检查分支是否完全无变更：
  - 仅当 `!rec.archived`（活跃 Change）时调用 `inspectUntouchedChangeBranch(ctx.repoRoot, rec, targetBranch)`；
  - **路径 A（`untouched === true`：早期草稿无任何代码提交/worktree/PR）**：
    1. 若存在 `parentRec`，预构造 `extraFileRewrites`（从 `children` 移除 `id`）并走 `deleteAndPublishTrail` 原子删除 `changes/<id>/` 并发布文档仓（若 `parentRec` 未提交脏改则诚实报错阻断，避免顺带提交无关改动）；
    2. 文档仓发布后，若 `remoteBranchSha` 存在则 CAS 删除 `origin/change/<id>`；若 `localBranchSha` 存在则 CAS 删除本地 `change/<id>`；
    3. 若远端分支删除失败，抛 `exitCode: 2` 并列出已完成步骤与待手工清理分支；
    4. 成功输出：`branchDeleted: true, published: pubRes.pushed`。
  - **路径 B（`untouched === false` 或 `rec.archived === true`：已有 PR/提交/worktree）**：
    - 保持现有行为不变：仅本地删除 Trail 目录并从父 `children` 摘除，提示待人工核对后发布文档仓并清理分支/worktree（`branchDeleted: false, published: false`），确保既有测试与安全边界零回归。

### 2.7 `cli status` 与展示层（Web + Plugin）

- `packages/cli/src/commands/status-render.ts`：
  - 活跃树行：`Change \`${ch.id}\`（${ch.state.stage}${ch.state.substage === "agent" ? " · Agent 主理中" : ""}）`；
  - `buildFocusView`（change）：文本加入 `子状态：\`Agent 主理中\``（仅当存在），JSON 新增 `substage: ch.substage ?? null`；
  - `active.changes[]` JSON 新增 `substage: c.state.substage ?? null`。
- **OpenFolio Web（`apps/web`）**：
  - 复用 `@open-folio/ui` 的 `<Badge variant="accent">`（`bg-primary-soft text-primary-text`）与 `lucide-react` 的 `<Bot />`，不新增自定义颜色与筛选控件；
  - 4 处展示位置：
    1. `trails-directory.tsx` 的 `StageDots`（关联列表与 Topic 内嵌列表）：在阶段文字后紧跟 `<Badge variant="accent"><Bot aria-hidden="true" />Agent 主理中</Badge>`；
    2. `trails-directory.tsx` 的 4 列看板卡片徽标区：置顶展示 `<Badge variant="accent"><Bot aria-hidden="true" />Agent 主理中</Badge>`；
    3. `trail-detail.tsx` 顶部元信息徽标行：紧跟主状态徽标后展示 `<Badge variant="accent"><Bot aria-hidden="true" />Agent 主理中</Badge>`；
    4. `trail-detail.tsx` 4 阶段进度条的当前活跃步骤格子内：附轻量 `Agent 主理中` 内联标签。
- **SpecTrail 插件（`packages/plugin`）**：
  - `packages/plugin/src/trails.ts`：`TrailItem` 增加 `substage?: "agent"`；当活跃 Change 存在 `substage === "agent"` 时，`stageLabel` 格式化为 `${formatStageZh(stage)} · Agent 主理中`（自然透传至 `pillLabel`、`attachContextText`、`inspectPrompt` 及 Codex 宿主列表）；
  - `packages/plugin/src/client.ts` 与 `packages/plugin/src/template.html`：`getBadgeInfo` 对 `item.substage === "agent"` 返回 `cls: "pill-agent"`（复用现有 `--accent-bg` / `--accent` 语义变量），使插件内联卡片与侧边栏中「Agent 主理中」项一眼可辨。

### 2.8 Skill 与 Specs 同步

- `skills-src/spec-trail/SKILL.zh.md` & `skills-src/spec-trail/SKILL.md`：
  - 明确「出现明显迭代意图即先 `cli change create`，先写精简 `requirement.md` 梗概并 `cli doc publish`，不必等需求完全澄清；方向大偏移时主动 `update`/`rename`/`cancel`」；
  - 明确 `substage` 使用纪律：仅在进入高强度自主推进任务（方案设计与自审、成段编码、独立评审与黑盒自测）前 `cli change stage --substage agent` 并发布，交还人工时及时清除（`--substage none` 或跨阶段切换）并发布；明确禁止每轮普通对话加解锁式占用；
  - 顶层 CLI 列表补充 `rename`。
- `docs/project/specs/` 同步更新：`spec-trail/spec.md`、`cli-help.zh.md`、`cli-io.zh.md`、`config-demos.md`、`workbench/trails-tracking/spec.md`。

## 3. 失败路径、并发与恢复

- **跨仓原子性**：`rename` 严格按「离线全校验 + 文档仓预检 → CAS 建新远端分支 → 原子迁移并发布文档仓（失败则 CAS 回滚删新分支）→ CAS 删旧空分支（失败返退出码 2 标明已完成步骤）」执行；`cancel --mode delete`（无变更路径）严格按「离线全校验 + 文档仓预检 → 临时备份 + 原子删除并发布文档仓（失败则从临时备份恢复）→ CAS 删旧空分支（失败返退出码 2）」执行。
- **并发推送到旧分支保护**：若在校验与删旧分支的极短窗口内有人向 `origin/change/<old>` 推送了新提交，`deleteRemoteBranchCas` 因 SHA 不匹配被远端拒绝（绝不误删他人提交），返回退出码 2 留待人工核查。
- **单向防滞留**：跨阶段切换（未显式传 `--substage`）、归档、取消均自动清除 `substage`，消除历史滞留脏态。

## 4. 关键取舍

- **复用 `moveAndPublishTrail` + 对称新增 `deleteAndPublishTrail`**，而非在 CLI 命令里手写临时 git commit/push，保证并发 rebase 重试、文件锁与 Schema 校验统一受控。
- **拒绝用 `git branch -d` 清理本地空分支**：`git branch -d` 以当前 `HEAD` 判断合并状态，当父/Topic 分支领先 `develop` 时会误拒；改用 `git update-ref -d refs/heads/<branch> <expectedSha>` 既无视 `HEAD` 位置又有 CAS 保护。
- **`rename` 允许活跃父 Change 同步更新 `children`，但禁止归档父 Change 或任何入边引用**：既支持早建子 Change 改名，又恪守 `archive/` 只读与「ID 未被其他 Change 引用」约束。

## 5. 验证策略

- **核心/CLI 自动化测试**（`packages/cli/test/cli.test.mjs`、`packages/core/test/`）：
  - `substage` Schema 合法/非法校验、`change stage --substage agent|none`、跨阶段自动清除、`archive`/`cancel` 自动清除、`cli status --json` 输出；
  - `change rename` 正常路径（含活跃父 Change `children` 同步）、以及有独有提交/有 worktree/有 PR/被子项或 `dependsOn` 或 Spike 或 `prototypes.json` 引用/目标已存在/归档 Change 等全部门禁拦截；
  - `change cancel --mode delete` 无变更分支自动清理远端/本地空分支并发布文档仓，以及有提交/worktree/PR 时保留原有安全行为不删分支。
- **插件与 Web 自动化测试**（`packages/plugin/test/`、`apps/web` 现有测试 + `pnpm typecheck` + `pnpm test` + `pnpm build:skill` + `pnpm build:web`）。
- **独立双轨收口**：开发完成后并发派发独立白盒 Code Review（含前端专项 Review）与独立黑盒实测验收（含 OpenFolio Web 真实浏览器亮/暗模式与窄屏验证 `Agent 主理中` 展示）。
