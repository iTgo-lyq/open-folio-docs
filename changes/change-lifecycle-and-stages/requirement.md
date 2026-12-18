# 需求规格：优化需求早登记、分支改名删除与 Agent 主理中状态

## 1. 目标与背景

在实际使用 SpecTrail 与 OpenFolio 协作时，存在三处体验断点：

1. 新需求刚进入讨论阶段时，Agent 常等到需求完全澄清才建 Change，导致早期讨论无档案跟踪、工作台与插件不可见；
2. 早期建档后若讨论方向大幅偏移，当前仅支持改标题与改归属目标分支（`--parent` / `--topic`），不支持重命名 Change ID 与 `change/<id>` 分支；且取消删除（`--mode delete`）不会自动清理未动过的空远端分支；
3. 需求确认后的技术方案设计与方案自审、开发中的长自主迭代、以及开发完成后的独立评审与黑盒自测期间，工作台与插件只显示固定 4 阶段（讨论/执行/验收/待合入），无法区分「Agent 正在自主推进」还是「等待人工介入/验收」。

目标是在保持现有 4 阶段骨架简洁的前提下，补齐早期登记指引、未变更分支的安全重命名与空分支清理删除，以及轻量的 `substage`（「Agent 主理中」）状态展示。

## 2. 范围、行为变更与非目标

### 2.1 新需求早期登记指引（Skill）

- **现状 → 目标**：
  - 现状：`skills-src/spec-trail/SKILL.md` / `SKILL.zh.md` 仅说明「新建与移交无需询问」，未约定在需求讨论初期就先建档落梗概。
  - 目标：明确当对话出现**明显迭代意图**（不属于免建流程的纯问答、只读调研或机械小修）时，不必等待需求完全澄清，即先执行 `cli change create`，将精简需求梗概写入 Trail 下的 `requirement.md` 并 `cli doc publish`；讨论过程中若方向大偏移，主动通过 `change update` / `change rename` / `change cancel` 调整或清理。

### 2.2 Change ID 与自身分支重命名，以及未变更分支的同步删除（CLI + Core）

- **新增 `cli change rename --id <old-id> --to <new-id> [--title <title>]`**：
  - **允许前提（严格门禁，任一不满足即阻断）**：
    1. 目标 Change 处于 `status: "active"`；
    2. 新 ID `<new-id>` 为合法小写 kebab-case，未与任何活跃 Topic / Change / Spike 重名，且本地与远端均不存在 `change/<new-id>` 分支；
    3. **业务仓库分支无变更**：无已登记 `pr` 与 `previousPrs`、无已绑定的代码 worktree、且本地与远端 `change/<old-id>` 分支相对其递归目标分支均无独有代码提交；
    4. **ID 未被其他对象引用**：无子 Change（`children` 为空，且无任何活跃或归档 Change 的 `parent` / `dependsOn` 指向 `<old-id>`）、无任何活跃或归档 Spike 的 `change` 指向 `<old-id>`、且 `prototypes.json` 中无引用 `change/<old-id>` 的条目。
  - **执行结果**：
    - 原子迁移 Trail 目录 `changes/<old-id>/` → `changes/<new-id>/`，更新 `change.json` 中的 `id`、`branch`（`change/<new-id>`）及可选 `title`；若当前 Change 挂在某个父 Change 下，同步更新父 Change 的 `children` 数组；
    - 通过 CAS 原子建立远端 `origin/change/<new-id>` 并删除旧空分支 `origin/change/<old-id>`（若本地存在对应空分支亦一并清理）；
    - 自动提交并推送文档仓迁移变更（支持 `--json` 输出），避免跨目录改名后手动 `--scope` 遗漏旧目录删除。
- **增强 `cli change cancel --mode delete`**：
  - 现状：`--mode delete` 仅删除本地 Trail 目录（并从父项 `children` 移除），不清理远端空分支，需再手动发布文档仓并手工删远端分支。
  - 目标：在既有的无子项/无活跃 Spike/无入边 `dependsOn`/无 `prototypes.json` 引用/无未关闭 PR 门禁基础上，**当业务仓库分支确实无变更**（无绑定 worktree、无本地/远端相对目标分支的独有提交）时，自动 CAS 删除空远端分支 `origin/change/<id>`（及本地空分支）并原子发布文档仓删除，实现早期草稿 Change 的干净一步清理；若分支已存在代码提交或已绑定 worktree，则保持现有安全行为（仅删除 Trail 并提示人工核对后清理分支/worktree）。
  - 授权红线不变：Agent 调用 `change cancel --mode delete` 仍须先获用户明确确认。

### 2.3 轻量 `substage`（`Agent 主理中`）状态（Core + CLI + Web + Plugin + Skill）

- **现状 → 目标**：
  - 现状：`change.json` 仅有 4 态 `stage`（`discuss` / `execute` / `accept` / `archive`），工作台与插件无法区分「Agent 自主高强度推进」与「等待人工协同/验收」。
  - 目标：保留 4 阶段主骨架不变，在 `change.json` 增加可选字段 `substage?: "agent"`（缺省省略，不引入子场景细分枚举，仅允许在 `status === "active"` 时存在）。
- **CLI 状态维护**：
  - `cli change stage` 支持 `--substage agent|none`（可单独调用切换 `substage`，也可与 `--to <stage>` 组合使用，例如 `cli change stage --to execute --substage agent`）。
  - **自动防滞留清理**：
    - 执行 `cli change stage --to <newStage>` 且未显式传 `--substage` 时，自动清除 `substage`；
    - 执行 `cli change archive`、`cli change cancel` 时自动清除 `substage`。
  - `cli status` 文本与 JSON 输出同步体现 `substage`（例如 `discuss · Agent 主理中`）。
- **OpenFolio 工作台与 SpecTrail 插件展示**：
  - **OpenFolio Web**（`apps/web`）：在 Trail 列表行、4 阶段看板卡片与 Trail 详情阶段区，当活跃 Change 的 `substage === "agent"` 时，在阶段旁醒目展示轻量 **`Agent 主理中`** 徽标/标记；保持 4 列看板与现有筛选栏简洁，不新增额外筛选控件。
  - **SpecTrail 插件**（`packages/plugin`，覆盖 Antigravity 内联卡片/侧边面板/`@` 胶囊与 Codex 面板/引用）：`stageLabel` 在 `substage === "agent"` 时展示为 `<阶段> · Agent 主理中`（如 `讨论中 · Agent 主理中`、`开发中 · Agent 主理中`、`验收中 · Agent 主理中`），让用户在插件列表一眼分辨。
- **Skill 使用纪律（严禁锁式滥用）**：
  - 在 `skills-src/spec-trail/SKILL.md` / `SKILL.zh.md` 明确约定：**仅在即将进入真正高强度的自主推进任务时设置 `substage: "agent"` 并 `doc publish`**——典型场景包括：① 需求确认后进入技术方案设计与独立方案自审（`discuss` + `agent`）；② 切入独立 worktree 进行成段自主编码（`execute` + `agent`）；③ 编码完成进入 `accept` 并发派发独立 Code Review 与黑盒自测（`accept` + `agent`）。
  - 一旦阶段性收口并交还人工（如方案自审触发 `Human review required`、自测完成提交人工验收、或遇到阻塞停下等用户决策），须及时清除 `substage` 并 `doc publish`。
  - **明确禁止**在日常多轮问答、快速微调或短对话来回时频繁加解锁式地切换 `substage`。

### 2.4 明确非目标（Non-Goals）

- **不修改人工验收返修后的补审策略**：点 5 保持 `code-review` Skill 现有规则不变，本次不在 `spec-trail` 或 `archiving` 新增额外补审提醒或硬门禁。
- **不将 `stage` 拆分为 6 阶段，也不在 `substage` 下细分子场景枚举**（如不拆分 `design` / `coding` / `review` / `blackbox` 等多个子状态）。
- **不支持已开工（已有代码提交/worktree/PR）或已被其他对象引用的 Change 重命名 ID/分支**。
- **不在 OpenFolio 工作台新增独立的 `substage` 筛选器或自动化心跳锁机制**。

## 3. 技术可行性与实现思路

- **数据模型零迁移**：`substage?: "agent"` 为 `change.json` 可选字段（无值时 `pruneEmptyKeys` 省略），且仅对 `status === "active"` 合法；全部既有活跃与归档 `change.json` 无需迁移、天然兼容。
- **复用现有 Core 基础设施**：
  - `change rename` 复用 `assertActiveIdAvailable`、`assertBranchAbsent`、`revCount`、`findWorktreeForBranch`、`createRemoteBranchAtomic`、`deleteRemoteBranchCas`、`findPrototypeReferencesByRelDir` 与 `moveAndPublishTrail`（需支持顺带更新父 Change `children` 并在失败时完整回滚）；
  - `change cancel --mode delete` 复用相同的分支无变更检测与 `deleteRemoteBranchCas`；
  - Web 端复用 `apps/web/src/server/schema.ts`、`apps/web/src/lib/model.ts`、`trails-directory.tsx`、`trail-detail.tsx`；插件端复用 `packages/plugin/src/trails.ts` 与 `client.ts`（`stageLabel` 已贯通 Antigravity 与 Codex 两个宿主）。
- **产物与规范同步**：同步更新 `skills-src/spec-trail/` 中英双语文档与 `docs/project/specs/`（`spec-trail/spec.md`、`cli-help.zh.md`、`cli-io.zh.md`、`config-demos.md`、`workbench/trails-tracking/spec.md`），运行 `pnpm build:skill` 与 `pnpm token-report`，合入 `develop` 后执行 `pnpm service:restart`。

## 4. 澄清决策记录

| 决策项 | 最终结论 | 核心理由 |
| --- | --- | --- |
| 新需求早登记时机 | 出现明显迭代意图即先建 Change 并落盘 `requirement.md` 梗概发布，不必等需求完全澄清 | 让早期讨论即刻进入工作台与插件追踪，不新增额外文件名 |
| 重命名与删除能力 | 新增 `change rename`（限定业务分支无变更且 ID 未被引用），并增强 `cancel --mode delete` 在无变更时一并清理空分支 | 与早登记形成闭环，方向偏移可无痛改名或干净删除，不遗留空远端分支 |
| 阶段扩展形态 | 保留 4 阶段，新增轻量单值 `substage`（展示为 `Agent 主理中`），不细分子场景 | 保持看板与心智简洁，只需区分「Agent 自主推进」与「等待人工」；仅高强度自主任务设置，避免锁式滥用 |
| 人工验收收敛后补审提醒 | 维持现状，不纳入本次变更 | `code-review` Skill 已有收口评审规则，暂不额外加重主流程约束 |

## 5. 验收标准

1. **Skill 引导（早登记 & `substage` 纪律）**：
   - `skills-src/spec-trail/SKILL.md` 与 `SKILL.zh.md` 同步包含「出现明显迭代意图即先建 Change 并写 `requirement.md` 梗概发布」「方向偏移主动更新/重命名/取消」以及「仅在高强度自主任务设置、交还人工即清除 `substage`，禁每轮对话锁式占用」的简洁明确指引；
   - `pnpm build:skill` 与 `pnpm token-report` 通过，`.agents/skills/spec-trail/` 与源码一致。
2. **`cli change rename` 正常路径与门禁**：
   - 前置：活跃 Change `foo` 无 worktree、无 PR、远端/本地 `change/foo` 相对目标分支无独有提交，且无其他 Change/Spike/`prototypes.json` 引用 → 执行 `cli change rename --id foo --to bar --title "新标题"` → `changes/foo` 迁移为 `changes/bar`、`change.json` 更新为 `id: "bar"` / `branch: "change/bar"` / `title: "新标题"`（若有父 Change 则其 `children` 同步替换）、远端 `origin/change/bar` 存在且 `origin/change/foo` 已删除、文档仓已自动提交推送。
   - 异常拦截（负向约束）：
     - 若分支存在独有提交、或已绑定 worktree、或已登记 `pr`/`previousPrs` → 拒绝重命名（退出码非 0），不改动本地/远端分支与文档仓；
     - 若被任一 Change（活跃或归档）通过 `parent`/`dependsOn` 引用、或存在关联 Spike、或被 `prototypes.json` 引用 → 拒绝重命名；
     - 若目标 ID 已被活跃项占用或目标分支已存在 → 拒绝重命名；
     - 若归档 Change 调用 `rename` → 拒绝重命名。
3. **`cli change cancel --mode delete` 空分支清理**：
   - 前置：活跃 Change 分支无独有提交、无绑定 worktree、无未关闭 PR、无引用 → 执行 `cli change cancel --id foo --mode delete` → 删除 `changes/foo`（并从父项 `children` 移除）、删除远端空分支 `origin/change/foo`（及本地空分支）并自动发布文档仓；
   - 负向约束：若分支已有独有提交或已绑定 worktree → 仅删除 Trail 目录，**不得**擅自删除代码分支或 worktree，并明确输出待人工确认清理提示。
4. **`substage` Schema、CLI 与自动清理**：
   - `cli change stage --id foo --substage agent` → 写入 `substage: "agent"`；`cli change stage --id foo --substage none` → 删除 `substage` 字段；
   - `cli change stage --id foo --to accept --substage agent` → 同时推进到 `accept` 并设置 `substage: "agent"`；
   - `cli change stage --id foo --to accept`（不传 `--substage`）→ 推进到 `accept` 并自动清除原有 `substage`；
   - `cli change archive` 与 `cli change cancel --mode keep` → 自动清除 `substage`；
   - Schema 校验：非 `active` 状态携带 `substage` 或 `substage` 为非法值时报错拦截；缺少 `substage` 的历史/现有 `change.json` 校验完全通过。
5. **工作台、插件与 `cli status` 展示**：
   - 当 Change 设置 `substage: "agent"` 并发布后：
     - `cli status` 与 `cli status --json` 准确输出 `substage` 与 `Agent 主理中` 提示；
     - OpenFolio 工作台的 Trails 关联列表、4 阶段看板卡片、Trail 详情页均清晰展示 `Agent 主理中` 标识，且原有 4 列看板结构与未设置 `substage` 的条目样式不受破坏；
     - SpecTrail 插件（Antigravity 内联卡片/面板/胶囊与 Codex 列表/引用）均清晰显示 `<阶段> · Agent 主理中`，清除 `substage` 后恢复原阶段文案。
