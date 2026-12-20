# 验收记录

## 实际变更范围

- `packages/core/src/multica/client.ts`：`updateMulticaIssueDescription` 移除 `--no-start`，并将 `--description-base-revision` 传递条件放宽至 `Number.isInteger(options.baseRevision) && options.baseRevision >= 0`（覆盖新建 Issue 初始版本 `0`）。
- `packages/cli/test/multica.test.mjs`：mock 校验纯描述更新不含 `--no-start`，字段更新仍必带 `--no-start`。
- `packages/cli/test/relay.test.mjs`：mock 校验纯描述更新不含 `--no-start`，并验证 `description_revision: 0` 时透传 `--description-base-revision 0`。
- `docs/project/specs/spec-trail/spec.md`：补记纯描述更新省略 `--no-start` 并透传 `baseRevision >= 0`。
- `.agents/skills/spec-trail/cli.mjs` 与 `.agents/skills/spec-trail/scripts/relay.mjs`：`pnpm build:skill` 重建产物。

## 验证证据

- `pnpm typecheck`：全仓通过。
- `pnpm build:skill`：成功构建全部 6 个 Skill（`skills-src/` 无改动，token 零变化）。
- `node --test packages/core/test/*.test.mjs packages/cli/test/*.test.mjs packages/plugin/test/*.test.mjs`：74/74 通过，0 失败，0 跳过。

## 验收与发布授权

- 用户已明确豁免人工验收，授权直接归档、合入 `develop` 并发布 `master`。
