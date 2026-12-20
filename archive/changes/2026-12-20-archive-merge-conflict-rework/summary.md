# 一屏决策摘要

- **核心机制**：
  - 归档前先拉取核对最新目标分支：无冲突且上游仅含无关改动时不强行合码；有冲突或上游触及重叠模块、契约或上层设计时先合码再归档。
  - 归档前后合码与 PR 评审统一二分：不改语义的小修或孤立机械冲突就地解决并复验推送；重冲突、目标分支模块/上层设计明显变化或实质改行为须按回流处理，退回 `execute`/`discuss`（已归档项先 `cli change stage --to execute|discuss` 解归档并将 PR 转回草稿），重评方案、重新评审、重测验收并复核 Specs 后再归档。
  - `SKILL.{md,zh.md}` 只留极简提醒与指针，完整分流标准放在按需加载的 `references/archiving.{md,zh.md}`，并同步更新 `docs/project/specs/spec-trail/spec.md`。
- **关键取舍与不做项**：
  - 仅改 Skill 文档与 Spec，不在 CLI `change archive` 新增冲突硬门禁。
  - 不强制归档前无条件合入最新目标分支，减少无关并行提交带来的反复打断。
  - 开发期不修改 `package.json` 版本号。
- **风险、不可逆影响与恢复**：
  - 纯规范与分发文档变更，无运行时逻辑、数据模型或 CLI 契约风险，可随时按 diff 修订或回退。
- **待拍板项 / 关键假设**：
  - Q1、Q2 均已确认，当前无阻断未决项；已提交 Draft PR（https://github.com/iTgo-lyq/open-folio/pull/36），等待验收确认后归档合入。
