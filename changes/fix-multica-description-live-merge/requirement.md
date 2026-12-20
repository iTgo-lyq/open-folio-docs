# 需求：修复 Multica 描述更新绕过实时协同导致重复写入

## 背景

`relay.mjs link-trail` 调用 `updateMulticaIssueDescription` 追加 `## Related Trails` 时固定携带 `--no-start`（HTTP body 附加 `suppress_run: true`），且仅在 `baseRevision > 0` 时传递 `--description-base-revision`。

在 Multica Live Description 开启且用户浏览器正打开目标 Issue 时：
1. `suppress_run` 不在 Multica 服务端 `issueUpdateOnlyDescription` 白名单内，导致请求绕过实时协同路径，先直写 DB（`rev 0 -> 1`）；
2. 事后 `syncIssueDescriptionCollab` 用仍停留在 `rev 0` 的协同文档回写 DB，命中 `409 Conflict`；
3. `reconcile` 做三路合并时，编辑器 `withTrailingParagraph` 给末尾列表补的空段落与 DB 正文块数不一致，判定冲突并采用 `both` 双份拼接，导致同一 `## Related Trails` 与 `mention://issue/<uuid>` 重复写入两次（`rev 1 -> 2`，中间夹 `\n\n\n\n`）。

## 范围与验收标准

- `updateMulticaIssueDescription` 移除 `--no-start`（状态与字段更新 `updateMulticaIssueFields` / `setMulticaIssueStatus` / `urgency.ts` 保留 `--no-start`）；
- `--description-base-revision` 判断从 `baseRevision > 0` 改为 `typeof options.baseRevision === "number" && Number.isInteger(options.baseRevision) && options.baseRevision >= 0`，覆盖新建 Issue 的初始版本 `0`；
- `packages/cli/test/multica.test.mjs` 与 `packages/cli/test/relay.test.mjs` 更新 mock 断言，覆盖纯描述更新不传 `--no-start`、字段更新仍传 `--no-start` 以及 `description_revision: 0` 正确透传 `--description-base-revision 0`；
- 同步更新 `docs/project/specs/spec-trail/spec.md` 与 `pnpm build:skill` 分发产物；
- `pnpm typecheck` 与 `pnpm test` 全绿。
