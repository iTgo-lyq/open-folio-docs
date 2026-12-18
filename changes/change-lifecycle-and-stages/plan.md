# 实施计划：需求早登记、分支改名删除与 Agent 主理中状态

按垂直切片顺序执行（`T1 -> T2 -> T3 -> T4`），每步产出可独立验证与提交的可运行增量。

## T1：Core Schema、文档仓原子移动/删除原语与 `substage` 契约

- **目标**：在 `@open-folio/core` 锁定 `ChangeSubstage` 数据模型与严格校验，扩展 `moveAndPublishTrail` 多范围支持并补齐对称的 `deleteAndPublishTrail`。
- **范围**：
  - `packages/core/src/types.ts`、`packages/core/src/schema.ts`、`packages/core/src/publish.ts`、`packages/core/src/index.ts`；
  - 补充核心 Schema 校验与事务发布单元测试。
- **验证**：`pnpm typecheck` 与 `packages/core` 测试全部通过。

## T2：CLI `change stage --substage`、`change rename`、`cancel --mode delete` 空分支清理与 `status`

- **目标**：完成全部 CLI 状态与分支操作能力（含跨仓原子发布与失败回滚），更新 CLI `--help` 与 `status` 展示。
- **范围**：
  - 新建 `packages/cli/src/commands/change/branch-guard.ts` 与 `packages/cli/src/commands/change/rename.ts`；
  - 更新 `packages/cli/src/commands/change/index.ts`、`handoff-stage.ts`、`archive-cancel.ts`、`status-render.ts`、`help.ts`；
  - 在 `packages/cli/test/cli.test.mjs` 补充覆盖 `substage` 流转与自动清理、`rename` 正常路径与全部门禁、`cancel --mode delete` 无变更自动清分支与有变更保护的核心业务流程测试。
- **验证**：`pnpm test` 中 Core 与 CLI 全部测试通过。

## T3：OpenFolio 工作台与 SpecTrail 插件的 `Agent 主理中` 展示

- **目标**：在 Web 工作台（Schema、关联列表、4 列看板、Trail 详情头与阶段条）与 SpecTrail 插件（Antigravity & Codex 卡片/面板/胶囊）完整呈现 `substage: "agent"`。
- **范围**：
  - `apps/web/src/lib/model.ts`、`apps/web/src/server/schema.ts`、`apps/web/src/components/trails-directory.tsx`、`apps/web/src/components/trail-detail.tsx`；
  - `packages/plugin/src/trails.ts`、`packages/plugin/src/client.ts`、`packages/plugin/src/template.html`；
  - 补充 Web Schema 与 Plugin 渲染测试。
- **验证**：`pnpm typecheck`、`pnpm test`、`pnpm build:web` 通过。

## T4：SpecTrail Skill 双语更新、构建分发产物与 Specs 同步

- **目标**：更新 `skills-src/spec-trail/` 中英双语指引（早登记梗概、`rename`/`cancel` 偏移处理、`substage` 高强度自主任务纪律），构建 `.agents/skills/spec-trail/` 与插件包，同步 `docs/project/specs/`。
- **范围**：
  - `skills-src/spec-trail/SKILL.md`、`skills-src/spec-trail/SKILL.zh.md`；
  - 运行 `pnpm build:skill` 与 `pnpm token-report` 检查精简度与 token 变化；
  - 同步 `docs/project/specs/spec-trail/`（`spec.md`、`cli-help.zh.md`、`cli-io.zh.md`、`config-demos.md`）与 `docs/project/specs/workbench/trails-tracking/spec.md`。
- **验证**：全仓 `pnpm typecheck && pnpm test && pnpm build:web` 通过，进入 `accept` 并发派发独立白盒 Code Review（通用 + 前端）与独立黑盒验收。
