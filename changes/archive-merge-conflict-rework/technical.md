# 技术方案：归档合码冲突分流与重冲突回流规范

## 改动点

- `skills-src/spec-trail/SKILL.md` & `SKILL.zh.md`：第 4 步 `archive` 与「归档与 Specs 同步」引导语做极简补充，控制常驻 token 增量。
- `skills-src/spec-trail/references/archiving.md` & `archiving.zh.md`：第 2 节将「归档前目标分支检查」写入前置核对项，并将「合码冲突分流」与原「归档后 PR Review 返工」合并为一条双子项规则，避免重复表述。
- `docs/project/specs/spec-trail/spec.md`：更新「归档与合入分离」一条中的规则摘要，保持长期契约与 Skill 一致。
- `.agents/skills/spec-trail/SKILL.md` & `references/archiving.md`：通过 `pnpm build:skill` 自动同步生成。

## 设计取舍

- **常驻精简、按需展开**：详细分流标准（轻度机械冲突 vs 重冲突/上游设计变化）统一落在按需加载的 `references/archiving.{md,zh.md}`，`SKILL.{md,zh.md}` 只保留核心提醒与指针，避免常驻上下文膨胀。
- **合并既有条目**：将合码冲突规则直接并入既有 PR Review 返工规则，复用现成 `cli change stage --to execute|discuss` 解归档回流机制，不引入新阶段或新 CLI 参数。

## 风险与回退

- 本次仅修改文档与分发产物，无运行时逻辑、数据模型或 CLI 契约风险；如有表述需调整，直接修改 `skills-src/` 并重建分发产物即可。
