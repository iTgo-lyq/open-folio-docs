# 验收记录：归档合码冲突分流与重冲突回流规范

## 实际改动范围

共 7 个文件（+22 / -16，提交 `14a81c8`），未改动 `package.json`、`cli.mjs`、`plugin/` 或其他 Skill：

- `skills-src/spec-trail/SKILL.md` / `SKILL.zh.md`：第 4 步 `archive` 补充目标分支合码检查与重冲突回流提醒；「归档与 Specs 同步」引导语覆盖合码冲突场景。
- `skills-src/spec-trail/references/archiving.md` / `archiving.zh.md`：第 2 节前置核对补充目标分支拉取检查规则；合并统一「合码冲突与归档后 PR 返工」二分规则（轻度小修/机械冲突 vs 重冲突/上游设计变化/实质改行为）。
- `docs/project/specs/spec-trail/spec.md`：同步更新「归档与合入分离」段落。
- `.agents/skills/spec-trail/SKILL.md` & `references/archiving.md`：由 `pnpm build:skill` 同步生成。

## Token 变化（`gpt-tokenizer` / `o200k_base`）

- `spec-trail/SKILL.md`：EN `2785 -> 2815`（`+30`）｜ ZH `3421 -> 3468`（`+47`）
- `spec-trail/references/archiving.md`：EN `731 -> 950`（`+219`）｜ ZH `902 -> 1184`（`+282`）
- `spec-trail` subtotal：EN `10156 -> 10405`（`+249`）｜ ZH `11938 -> 12267`（`+329`）
- `SOURCE TOTAL`：EN `26279 -> 26528`（`+249`）｜ ZH `32423 -> 32752`（`+329`）
- `DIST TOTAL`：`63699 -> 63948`（`+249`）

## 验证证据

- **构建与分发校验**：`pnpm build:skill` 通过（`spec-trail v1.10.0`，`cli.mjs=470.5 KB`，`plugin=164.7 KB`）；`git diff --stat` 仅含上述 7 个预期文件。
- **类型检查**：`pnpm typecheck` 通过（core / cli / plugin / ui / web 全绿）。
- **自动化测试**：`pnpm test` 通过（`core`/`cli`/`plugin` 66/66 通过，`web` 18/18 通过，失败 0）。
- **中英文一致性与自检**：逐段核对 `SKILL.{md,zh.md}` 与 `references/archiving.{md,zh.md}`，语义与边界一致；完整分流规则集中于按需加载的 `archiving.{md,zh.md}`，`SKILL.{md,zh.md}` 仅增 +30/+47 tokens，无冗余重复或防御性堆砌。
- **代码评审**：纯文档/规范变更，未涉及代码逻辑、契约实现或安全边界，按 `code-review` 范围规则免派独立代码评审。

## PR 与遗留项

- Draft PR：https://github.com/iTgo-lyq/open-folio/pull/36（目标分支 `develop`）
- 遗留项：无。
