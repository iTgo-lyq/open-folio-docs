# 验收记录：修复 Multica `edit-description` 协同文档序列化失配并规范 PR 链接格式（`multica-edit-description-live-retry`）

## 1. 交付范围

- **CLI 失败载荷解析（`packages/core/src/multica/client.ts`）**：
  - 新增 `MulticaDescriptionEditFailure` 与 `parseMulticaDescriptionEditFailure(detail)`，以左至右 JSON 字符串感知的大括号平衡扫描器 + 配对边界/行尾校验提取 `issue_description_edit_failed` 中的 live `content`、`actual_revision`（非负安全整数校验）与 `failure.reason`，兼容外层 `(...)` 包装、裸 JSON、尾部多行 stderr 警告与 `content` 内嵌括号/同名 JSON 片段。
  - 在 `classifyCliError` 中挂载 `MulticaCliError.descriptionEditFailure` 并修正 `notFound: !descriptionEditFailure && ...`（避免 `"old_text was not found in the description"` 被误判为 404）。
- **增量描述同步有界重试（`packages/core/src/multica/sync.ts`）**：
  - 新增 `syncManagedDescriptionIncremental` 与 `countSubstringOccurrences`：当 `edit-description` 返回 `issue_description_edit_failed` 时，用服务端返回的 live `content` 重新执行 `spliceManagedBlock`：
    - live 受管区块已与目标一致 → 直接成功免重发；
    - live 中存在唯一匹配的受管区块且未在 `attemptedOldTexts` 中出现 → 用该 live 区块重试 `edit-description`（上限 2 次，总计最多 3 次调用）；
    - live 中受管区块被删或出现多份完全一致重复块（`ambiguous`）→ 仅在 `failure.actualRevision` 本身为有效非负安全整数时回退一次带 `--description-base-revision` 的实时协同合并 `updateMulticaIssueDescription`（绝不借用可能过期的 DB `remote.description_revision`）；
    - 缺 `actual_revision`、命中同 `--old` 保护、重试耗尽或任意非描述匹配错误（如 500/403）→ 立即抛出进入既有 fail-closed 熔断锁。
- **PR 链接规范化（`packages/core/src/multica/description.ts`）**：
  - 新增 `formatPrMarkdownLink(url)`（GitHub `/pull/<n>` → `[#<n>](url)`，GitLab/Codebase `/merge_requests/<n>` → `[!<n>](url)`，其余 → `[查看 PR](url)`，空串返回 `""`），应用于 Change / Topic / 子模块 4 处 PR 元信息。
- **Specs 与构建产物**：
  - 同步更新 `docs/project/specs/spec-trail/spec.md` §3 `multica.json` 契约；
  - 重构建 `.agents/skills/spec-trail/cli.mjs` 与 `.agents/skills/spec-trail/scripts/relay.mjs`（因捆绑 `client.ts` 同步更新，零漂移）。

## 2. 评审与验证证据

| 检查项 | 命令 / 评审 | 结果 |
| --- | --- | --- |
| 独立设计与计划评审 | `tech-design` 独立评审（clean-context `research`） | **通过（`Human review not needed`）**，已采纳全部 3 项意见（删掉旧 DB revision 回退防误回滚、修正 `notFound: false`、兼容多行 stderr 警告） |
| 独立白盒代码评审 | `code-review` 独立评审（clean-context `research`） | **Verdict: Go**（0 P0/P1；已顺手关闭唯一 P2 `CR-001` 补充 HTTP 500 非重试 fail-closed 端到端断言） |
| Skill 构建与零漂移校验 | `pnpm build:skill` + `git status -- .agents/skills` | **Pass**（零漂移） |
| 全仓严格类型检查 | `pnpm typecheck` | **Pass**（6 个 workspace 包/应用全绿） |
| 全仓生产构建（与 CI 一致） | `pnpm ui:build && pnpm build:web && pnpm build:site` | **Pass** |
| 全仓自动化测试 | `pnpm test` + `multica.test.mjs`（含 `CR-001` 复跑） | **Pass**（`packages/*` **91/91** 通过、`apps/web` **29/29** 通过，总计 **120/120**） |
| 真实 Multica Live TipTap 往返验证 | 在集成测试空间 `folio-test` 创建独立测试单（`FOLI-70`，验证后已删除）执行裸 URL → 显式链接替换与二次 `edit-description` | **Pass**：`[!176](...)`、`[#61](...)`、`[查看 PR](...)` 经真实 TipTap/Yjs 往返零转义，后续 `edit-description` 首轮即命中，且服务端 `issue_description_edit_failed` 错误格式与解析器完全一致 |

## 3. 未决项

- 无未决项，等待人类确认后归档并合入 `develop`。
