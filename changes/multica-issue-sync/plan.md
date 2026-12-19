# 实施计划：Multica 任务状态自动流转与协作同步

参考 [requirement.md](./requirement.md) 与 [technical.md](./technical.md)，按垂直切片拆分为 4 个独立可验证的交付任务（顺序执行 `T1 -> T2 -> T3 -> T4`）：

## T1. `multica.json` 配置、Trail Schema 扩展与 `packages/core/src/multica/` 核心同步引擎

- **目标**：建立 `multica.json` 配置校验与白名单 scope，扩展 `topic.json`/`change.json`/`spike.json` 可选 `multica` 字段，实现 `packages/core/src/multica/`（`config.ts` / `client.ts` / `description.ts` / `sync.ts`）全套核心能力（跨项目建单/查重、父子与 `blocked-by` 同步、受管描述与文档优先级回退、`acceptance.html` 哈希幂等附件上传、多 PR 关联、删单与非阻塞降级）。
- **验证**：`pnpm typecheck` 通过；运行核心单元测试覆盖配置不变量（独立项目 ID、合法 URL/statusMap）、描述拼接/人类正文保留、相对资源检测与核心同步逻辑。

## T2. 生命周期检查点接入与 CLI 端到端闭环

- **目标**：在 `publishDocScopes`（`beforeCommit` 回调）、`doc publish`、`change stage`、`change archive`、`change rename`、`change cancel`、`topic cancel`、`spike start`、`status`（自动翻 `merged`）挂载 Multica 同步与告警输出，确保零新增顶层 CLI 子命令、未配置静默跳过、失败非阻塞降级。
- **验证**：构建 CLI 并运行基于 `PATH` 假 `multica` 可执行文件的端到端集成测试，覆盖三类对象跨项目父子挂靠、`*.json` 单次提交回写、状态与 `substage: "agent"` 流转、多 PR 关联、`acceptance.html` 幂等上传与相对资源告警、`cancel` 留存/删单以及异常降级。

## T3. OpenFolio Web Schema 放行与 Trail 详情页 Multica 链接展示

- **目标**：更新 `apps/web/src/lib/model.ts` 与 `apps/web/src/server/schema.ts` 放行三类状态 JSON 的可选 `multica` 字段；在 `apps/web/src/components/trail-detail.tsx` 头部元信息栏渲染可点击的 Multica Issue 跳转链接（覆盖 Topic / Change / Spike 及分享视图）。
- **验证**：`pnpm typecheck`、`pnpm test`、`pnpm build:web` 全部通过；验证含 `multica` 字段的 Trail 在 Web 端解析无诊断报错并正确展示外部链接。

## T4. `setup` 接入文档、Skill 构建与全链路验证

- **目标**：在 `skills-src/spec-trail/references/setup.{md,zh.md}` 补充 Multica 工作流搭建（含 `Change` 看板列序与 `execute` 末尾排布）与 `.spectrail/docs/multica.json` 接入示例，精炼更新 `skills-src/spec-trail/SKILL.{md,zh.md}`；执行 `pnpm build:skill` 与 `pnpm token-report` 核验打包产物与 token 变化。
- **验证**：执行独立白盒代码审查（`code-review`）与基于真实 BOE Multica 测试空间的黑盒端到端自验（`blackbox-acceptance`），收敛 `acceptance.md` 与 `acceptance.html`。
