# 实施计划

1. 在独立 worktree（`change/archive-merge-conflict-rework`）更新 `skills-src/spec-trail/SKILL.{md,zh.md}`、`skills-src/spec-trail/references/archiving.{md,zh.md}` 与 `docs/project/specs/spec-trail/spec.md`。
2. 运行 `pnpm build:skill` 与 `pnpm token-report`，核对 `git status` / `git diff` 确保无无关产物波动并记录精确 token 变化。
3. 运行 `pnpm typecheck` 与 `pnpm test` 验证全仓构建与测试通过。
4. 提交并推送分支，创建 Draft PR 指向 `develop` 并登记 PR URL，补充 `acceptance.md` 后进入 `accept` 交由用户验收。
