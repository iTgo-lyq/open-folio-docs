# 实施计划：Multica 任务状态自动流转与协作同步

参考 [requirement.md](./requirement.md) 与 [technical.md](./technical.md)，按垂直切片拆分为 4 个独立可验证的交付任务（顺序执行 `T1 -> T2 -> T3 -> T4`）：

## T1. `multica.json` 配置、Trail Schema 扩展与 `packages/core/src/multica/` 核心同步引擎

- **目标**：建立 `multica.json` 配置校验与白名单 scope，扩展 `topic.json`/`change.json`/`spike.json` 可选 `multica` 字段，并升级 `publishDocScopes` / `autoCommitAndPush` / `moveAndPublishTrail` 支持 `beforeCommit` 回调（合并 `modifiedPaths` 并重新校验写回的 JSON）；实现 `packages/core/src/multica/`（`config.ts` / `client.ts` / `description.ts` / `sync.ts`）全套核心能力（基于已核实 `multica 0.1.44` 参数契约与 TipTap 兼容受管区块 + 原生 `issue metadata` 附件哈希幂等）。
- **验证**：`pnpm typecheck` 通过；运行核心测试验证配置不变量、受管区块保留人类正文与相对资源检测、跨项目父子/依赖差集与核心同步逻辑。

## T2. 生命周期检查点接入与 CLI 端到端闭环

- **目标**：在 `packages/cli/src/multica-hook.ts` 提取统一同步钩子与告警输出封装，接入 `doc publish`、`change stage`（含已绑定 `substage` 纯状态快路径与解归档）、`change archive`、`change rename`（含 Custom Property 更新）、`change cancel`（Path A 发布后删单 / Path B 删单）、`topic cancel`、`spike start`、`status`（合入翻 `done` 不弄脏文档仓），确保零新增顶层 CLI 子命令、未配置静默跳过、失败非阻塞降级。
- **验证**：构建 CLI 并运行基于 `PATH` 假 `multica` 可执行文件的端到端集成测试，覆盖全生命周期流转、`*.json` 单次提交回写、多 PR 关联、`acceptance.html` 幂等附件与相对资源告警、人工 blocker 保留、删单与异常降级。

## T3. OpenFolio Web Schema 放行与 Trail 详情页 Multica 链接展示

- **目标**：更新 `apps/web/src/lib/model.ts` 与 `apps/web/src/server/schema.ts` 放行三类状态 JSON 的可选 `multica` 字段；在 `apps/web/src/components/trail-detail.tsx` 头部元信息栏渲染可点击的 Multica Issue 跳转链接（覆盖 Topic / Change / Spike 及分享视图）。
- **验证**：`pnpm typecheck`、`pnpm test`、`pnpm build:web` 全部通过；验证含 `multica` 字段的 Trail 在 Web 端解析无诊断报错并正确展示外部链接。

## T4. `setup` 接入文档、Skill 构建与全链路验证

- **目标**：在 `skills-src/spec-trail/references/setup.{md,zh.md}` 补充 Multica Custom Property、三类项目工作流（含 `Change` 看板列序与 `execute` 末尾排布）与 `.spectrail/docs/multica.json` 接入示例，精炼更新 `skills-src/spec-trail/SKILL.{md,zh.md}`；执行 `pnpm build:skill` 与 `pnpm token-report` 核验打包产物与 token 变化。
- **验证**：执行独立白盒代码审查（`code-review`）与黑盒端到端自验（`blackbox-acceptance`，含真实 BOE Multica 测试空间验证），收敛 `acceptance.md` 与 `acceptance.html`。

## T5. 验收调整：精简 Change 工作流并改为原生看板标签（关联 T1 / T2 / T4）

- **目标**：将 `substage: "agent"` 与非 `agent` 的 `execute` 从独立状态列收敛为原生看板标签 `Agent Working`（`agentLabelId`）与 `疑似阻塞`（`blockedLabelId`）；`Change` 工作流精简为 4 个自定义状态（`discuss` / `execute` / `accept` / `pending_merge`）加内置 `done`/`cancelled`，`setup` 改用 `workflow create` 内联 `new_status` 不修改内置 `Default` 工作流；更新测试、Specs 与 Trail 文档。
- **验证**：`pnpm build:skill`、`pnpm typecheck`、`pnpm test`、`pnpm build:web`、`pnpm token-report` 通过；独立白盒复审 Go；在 BOE `folio-test` 空间恢复 `Default` 工作流、切换到精简工作流与双标签，并持久保留展示示例供人工确认。
