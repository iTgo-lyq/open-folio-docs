# 修复 Multica `edit-description` 协同文档序列化失配并规范 PR 链接格式

## 背景与问题

SpecTrail 启用 `multica.json` 后，更新已有 Issue 的 `## SpecTrail` 受管区块分为两条路径（`packages/core/src/multica/sync.ts`）：

- 有新验收报告附件上传时（`docsToUpload.length > 0`），走 `multica issue update --description-file ... --attachment ...` 全量写入；
- 仅更新受管区块文本（如 `change archive` 将 OpenFolio 链接切换为归档路径、或仅更新摘要/分支/PR）时，先通过 `multica issue get` 读取 DB 中的 `description`，截取 `## SpecTrail`…`*Managed by SpecTrail*` 作为 `--old-file`，再调用 `multica issue edit-description` 做局部替换。

线上实测暴露了稳定复现的失败路径：

1. **DB 快照与 live TipTap/Yjs 协同文档序列化失配**：
   - `buildManagedDescriptionBlock`（`packages/core/src/multica/description.ts`）目前将 PR / 批次 PR / 子模块 PR 渲染为**裸 URL**（如 `https://.../merge_requests/176`）。
   - Multica 的 `issue get` 返回 DB 存储的原始 Markdown，但 `issue edit-description` 实际在 **live TipTap/Yjs 协同文档**上做精确子串匹配。TipTap 会把裸 URL 自动链接化并转义显示文本中的下划线（`_` → `\_`，如 `[https://.../merge\_requests/176](https://.../merge_requests/176)`），更一般地，`summary.md` 中的裸链接、下划线、斜体/转义或人类实时编辑也会导致 DB 与 live 文本出现字面差异。
   - 于是 `edit-description` 返回 `issue_description_edit_failed`（`old_text was not found in the description`），并在错误 JSON 中附带最新的 live `content` 与 `actual_revision`。
2. **未利用服务端 live `content` 自愈，直接触发全仓熔断**：
   - `sync.ts` 未解析该结构化错误，直接抛出 `MulticaCliError` 并触发 fail-closed 熔断器，写入 `.spectrail/multica-sync-failed.json`，锁死整个仓库及其所有 worktree 的 SpecTrail 写操作；而前一步已先将 Issue 状态切至 `pending_merge`，留下半完成态。

## 目标与范围

1. **核心修复：`edit-description` 遇到 `issue_description_edit_failed` 时基于服务端 live `content` 有界自愈重试**：
   - 在 `packages/core/src/multica/client.ts` 中结构化解析 `issue_description_edit_failed` 错误体中的 live `content`、`actual_revision` 与 `failure.reason`（兼容 `multica` CLI 外层 `(...)` 包装、尾部多行 stderr 警告与裸 JSON，安全处理 `content` 内包含括号、`{...}` 或同名错误词条的嵌套文本，且不得将 `"old_text was not found"` 误判为 `notFound: true`）；
   - 在 `packages/core/src/multica/sync.ts` 中，当局部 `edit-description` 返回该错误时，基于服务端返回的 live `content` 重新执行 `spliceManagedBlock`：
     - 若 live 受管区块已与目标内容一致，直接视为成功返回；
     - 若 live 中存在唯一匹配的受管区块且未尝试过该 `--old` 文本，自动以 live 受管区块重试 `edit-description`（有界最多重试 2 次）；
     - 若 live 中受管区块已被删除或出现多份完全一致的重复块（`ambiguous`），且服务端错误体本身提供了有效非负安全整数 `actual_revision`（绝不借用可能过期的 DB `remote.description_revision`），改为执行一次带 `--description-base-revision` 保护的 `updateMulticaIssueDescription`（绝不无基线盲覆盖人类协同编辑）；
     - 重试耗尽、命中相同 `--old` 死循环保护、缺少有效 `actual_revision` 或遇到其他任意非 `issue_description_edit_failed` 错误时，继续严格 fail-closed 报错并触发熔断锁。
2. **源头减噪：规范受管区块中的 PR 链接渲染**：
   - 在 `packages/core/src/multica/description.ts` 中将 Change `PR`、Change `子模块 PR`、Topic `批次 PR` 与 Topic `子模块批次 PR` 统一渲染为显式 Markdown 链接（GitHub `/pull/<n>` → `[#<n>](<url>)`，GitLab/Codebase `/merge_requests/<n>` → `[!<n>](<url>)`，其余 URL → `[查看 PR](<url>)`），避免 TipTap 对裸 URL 自动链接并转义 `_`。
3. **Specs 与回归测试**：
   - 同步更新 `docs/project/specs/spec-trail/spec.md` 中 Multica 描述同步契约；
   - 在 `packages/core/test/core.test.mjs` 与 `packages/cli/test/multica.test.mjs` 中补充解析器、PR 链接格式化与端到端 live 序列化失配/删除/重复/耗尽/非重试错误回归测试，并重建 `.agents/skills/spec-trail/cli.mjs`。

## 非目标

- 不改变 fail-closed 熔断锁架构（非 `issue_description_edit_failed` 错误或重试耗尽后仍必须落锁阻断）；
- 不修改 `docsToUpload.length > 0` 附件上传分支或 `relay.mjs link-trail` 逻辑；
- 不新增环境变量或配置开关。

## 验收标准

1. **真实 TipTap 序列化失配自愈**：DB `issue get` 返回含裸 URL 的旧受管区块，live `edit-description` 持有 TipTap 序列化后的 `[https://.../merge\_requests/176](...)` 文本（且上下均有人类编写内容）并返回真实 `issue_description_edit_failed` 载荷时，同步自动基于 live `content` 重试 `edit-description` 成功，完整保留人类文本、写入 `[!176](...)` 新链接且不产生熔断锁。
2. **已对齐免写与缺块/重复块安全回退**：live `content` 受管区块已与目标一致时免重发直接成功；live 中受管区块被删除或重复出现时，仅在服务端返回合法非负安全整数 `actual_revision` 时走带 `--description-base-revision` 的 `issue update` 保留人类 live 内容；缺少 `actual_revision` 时拒绝借用旧 DB revision 或盲覆盖，直接报错落锁。
3. **边界与 fail-closed 守护**：`content` 自身包含 `(...)`、嵌套 `{"code":"issue_description_edit_failed"}` 文本或 stderr 尾部附带多行警告时仍精确提取外层服务端载荷，且 `MulticaCliError.notFound === false`；同一 `--old` 文本防重复死循环；超过最多 2 次重试或遇 403/500/超时等非描述匹配错误时严格 fail-closed 并落锁。
4. **PR 链接格式化与全仓构建校验**：GitHub PR、GitLab/Codebase MR 及通用 URL 分别渲染为 `[#<n>](url)`、`[!<n>](url)`、`[查看 PR](url)`；`pnpm build:skill` 零漂移，`pnpm typecheck` 与 `pnpm test` 全绿。
