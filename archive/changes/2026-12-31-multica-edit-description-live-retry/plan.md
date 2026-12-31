# 实施计划：Multica `edit-description` Live 协同文档重试与 PR 链接规范化

本变更体量紧凑、共享契约集中于 `packages/core/src/multica/`，按 2 个端到端可验证垂直切片顺序推进（`T1 -> T2`）：

## T1. `edit-description` 结构化失败解析、live 重试自愈与 PR 链接规范化

- **目标**：完成核心运行逻辑与单元/端到端回归测试，使 SpecTrail 在 DB 与 live TipTap/Yjs 描述序列化失配或受管块变动时稳定自愈，同时新生成的 PR 元信息不再以裸 URL 触发 TipTap 改写。
- **改动范围**：
  - `packages/core/src/multica/client.ts`：定义 `MulticaDescriptionEditFailure`、实现 `parseMulticaDescriptionEditFailure`（左至右 JSON 字符串感知外层提取 + 配对边界与行尾校验），在 `classifyCliError` 中挂载至 `MulticaCliError.descriptionEditFailure` 并修正 `notFound: false`。
  - `packages/core/src/multica/sync.ts`：提取 `syncManagedDescriptionIncremental`，实现 `issue_description_edit_failed` 有界 live `content` 重试（最多 2 次、已对齐免写、`attemptedOldTexts` 防死循环、删块/重复块仅在 `failure.actualRevision` 为有效非负安全整数时回退带 `--description-base-revision` 的 `update`、缺 `actual_revision` 或其他错误严格 fail-closed）。
  - `packages/core/src/multica/description.ts`：实现 `formatPrMarkdownLink`（含空串守卫），统一改造 Topic / Change / 子模块 PR 渲染。
  - `packages/core/test/core.test.mjs` 与 `packages/cli/test/multica.test.mjs`：补充解析器、PR 链接格式化及完整 fake `multica` CLI live/DB 分离回归测试。
- **验收**：`pnpm build:skill && pnpm typecheck && pnpm test` 全绿。

## T2. 同步 SpecTrail Spec 契约与构建分发产物复验

- **目标**：将新契约沉淀到 `docs/project/specs/spec-trail/spec.md`，完成全仓构建校验（与 CI 一致）及独立白盒代码评审。
- **改动范围**：
  - `docs/project/specs/spec-trail/spec.md`：更新 §3 `multica.json` 的增量描述重试与 PR 链接渲染契约。
  - `.agents/skills/spec-trail/cli.mjs`：由 `pnpm build:skill` 同步重构建并确认零漂移。
- **验收**：`pnpm build:skill` 零漂移、`pnpm typecheck`、`pnpm ui:build && pnpm build:web && pnpm build:site`、`pnpm test` 全绿，独立白盒代码评审结论 `Go`。
