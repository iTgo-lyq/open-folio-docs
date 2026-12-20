# 需求：归档合码冲突分流与重冲突回流规范

## 目标与背景

目前 `spec-trail` 的 `SKILL.{md,zh.md}` 与 `references/archiving.{md,zh.md}` 仅约定归档前清洁度/依赖/PR 核对以及归档后 PR Review 修改的回流规则，未明确「与目标分支合码」及「合并冲突」的处理原则。Agent 在归档或合 PR 遇到重冲突时，容易只做机械解冲突后直接强合，忽略上游模块或上层设计变化带来的方案失效与回归风险。

## 范围、行为变更与不做项

- **范围（纯 Skill 规范与 Spec 更新）**：
  - `skills-src/spec-trail/SKILL.{md,zh.md}`：在归档阶段说明中补充目标分支冲突检查与重冲突回流底线提醒，并在「归档与 Specs 同步」引导语中覆盖合码冲突场景。
  - `skills-src/spec-trail/references/archiving.{md,zh.md}`：补充归档前目标分支拉取检查规则，并将合码冲突分流与归档后 PR Review 返工规则统一收敛到第 2 节。
  - `docs/project/specs/spec-trail/spec.md`：同步更新归档与合入分离段落中的目标分支检查及轻/重冲突回流契约。
  - 运行 `pnpm build:skill` 重建 `.agents/skills/spec-trail/` 英文分发产物，并运行 `pnpm token-report` 记录精确 token 变化。
- **核心变更（现状 → 目标）**：
  - 归档前核对：`仅核对分支干净已推、PR/子项/依赖/Spike` → 增加「拉取并核对最新目标分支；仅在有冲突或上游触及重叠模块、契约或上层设计时先合码，无冲突且无关改动不强行合码」。
  - 合码冲突与返工（同时覆盖归档前同步与归档后 PR 合入/评审）：`仅提及 PR Review 改行为须解归档` → 明确二分：
    - **轻度修改与机械冲突**：不改行为的评审小修，或不影响方案假设、契约与语义的孤立机械冲突（如独立 import、无关邻行、lockfile），就地解决、补跑必要验证并推送即可（已归档时无需解归档）。
    - **重冲突、上游设计变化或实质改行为**：涉及重叠业务逻辑、共享契约/数据/Specs，或目标分支相关模块/上层设计已有明显变化，或 PR Review 需实质改行为时，**严禁解完冲突直接强合**，须当作**回流**处理：退回 `execute` / `discuss`（已归档时先执行 `cli change stage --to execute|discuss` 解归档，自动将 PR 转回草稿并移回 `changes/<id>/`），基于最新目标分支重新评估方案与计划、调整实现、重新评审、重跑测试与验收并复核 Specs 后再归档。
- **明确不做项（Non-Goals）**：
  - 不在 CLI `change archive` 中新增 `git merge-tree` 等自动冲突拦截门禁。
  - 不强制归档前无条件合入最新目标分支。
  - 不修改 `package.json` 版本号（开发期不提前升版）。

## 澄清决策

- **Q1（改动范围）**：选择纯 Skill 规范与 Spec 更新，不改 CLI 门禁（零误拦成本，先落地规范观察效果）。
- **Q2（归档前目标分支同步时机）**：选择「先拉取核对，仅在有冲突或上游明显改动重叠模块/契约/上层设计时先合码」，避免被无关提交反复打断归档与 CI。
- **核心原则确认**：无论归档前还是归档后合 PR，一旦冲突较大或目标分支相关模块/上层设计有明显变化，必须当作回流重新评审方案和测试，绝不能解完冲突了事。

## 验收标准

- `skills-src/spec-trail/SKILL.{md,zh.md}` 与 `references/archiving.{md,zh.md}` 中英文语义一致，明确覆盖：归档前按需合码、轻度机械冲突就地处理、重冲突/上游设计变化/实质改行为强制回流重评方案/重审/重测验收/复核 Specs。
- `docs/project/specs/spec-trail/spec.md` 与 Skill 规范一致，且仅改动必要段落。
- `pnpm build:skill` 仅更新 `.agents/skills/spec-trail/SKILL.md` 与 `references/archiving.md`，不产生 `package.json`、`cli.mjs`、`plugin/` 或其他 Skill 的无关变更。
- `pnpm token-report` 产出精确 token 增量，`pnpm typecheck` 与 `pnpm test` 全部通过。
