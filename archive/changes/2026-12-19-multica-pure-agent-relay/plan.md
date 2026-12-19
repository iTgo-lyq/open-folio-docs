# 实施计划：Multica 传话筒接入纯血 Coding Agent 链路

参照 [requirement.md](./requirement.md) 与 [technical.md](./technical.md)，按垂直切片顺序推进，每步独立可验证并保持仓库可运行。

## 任务清单

### T1：实现传话筒薄脚本（`packages/cli/src/relay/`）与 `build:skill` 分发打包
- **交付目标**：完成零外部依赖的 `packages/cli/src/relay/`（`bindings.ts`、`acpx.ts`、`trails.ts`、`index.ts`），复用 `@open-folio/core` 的 `readMulticaConfig` 与 `updateMulticaIssueDescription`，支持 `context`、`send`、`poll`、`set-wakeup`、`link-trail` 5 个薄原语；接入 `scripts/build-skill.mjs` 独立打包 `.agents/skills/spec-trail/scripts/relay.mjs`（不触碰 `cli.mjs`）并在 `.gitattributes` 登记 `linguist-generated=true`。
- **自验方式**：编写系统级测试 `packages/cli/test/relay.test.mjs`（假 `acpx`/`multica` 二进制 + 隔离 `HOME`），覆盖：相对路径 `--file ./prompt.md` 解析、`multica issue get --resolve-properties` 行解析、≥ 4 轮完工、增量读日志 + `.stream.1.ndjson` 轮转 + `turn_result` 防多步工具早判、`Thinking`/`ToolUse` 剥离（含 `steer` 场景）、`acpx status` 返回 `dead`/`idle`/`no-session` 准确清 `pending`、多传话筒二维隔离、引擎锁、归档日期正则匹配、`link-trail` 幂等追加与保留人工正文、跳过任意已绑定 Trail 单、并发冲突降级，以及校验 `cli.mjs` 零泄漏；运行 `pnpm typecheck`、`pnpm build:skill`、`pnpm test` 全部通过。

### T2：编写双语 Skill 规范文档（`SKILL` 硬禁令、`references/multica-relay`、`references/setup`）并同步 Specs
- **交付目标**：
  - `skills-src/spec-trail/SKILL.{md,zh.md}`：在工作区与通用约定显眼位置新增精炼 Multica 平台运行态禁令（严控 token 增量）；
  - `skills-src/spec-trail/references/multica-relay.{md,zh.md}`：编写完整传话筒协作指引（透明嘴替铁律、最新消息置顶原样 + 附件/历史置后原文排版、二维会话键与多传话筒隔离、传话筒自主 `@` 路由与防乒乓、薄脚本 5 原语用法与原生 `acpx`/`multica` 逃生命令、60s 短等 + `wakeup` 静默 `checkin` 与终态 `wakeup` 清理、非侵入弱关联卡片登记）；
  - `skills-src/spec-trail/references/setup.{md,zh.md}`：新增第 5 节「可选：接入 Multica 传话筒（纯血 Agent 转发）」；
  - 同步更新 `docs/project/specs/spec-trail/spec.md` 中分发产物与传话筒协作边界描述。
- **自验方式**：运行 `pnpm build:skill`、`pnpm token-report`、`pnpm typecheck`、`pnpm test`，确认 `.agents/skills/spec-trail/` 仅含英文文档与独立 `scripts/relay.mjs`，且主 `SKILL.md` token 增量受控、无内部/BOE/Merlin URL 泄露。

### T3：白盒代码评审与 BOE `folio-test` 真实端到端黑盒验收
- **交付目标**：
  - 派发独立清上下文 subagent 执行白盒代码审查（`code-review`），闭环全部阻断项；
  - 在 BOE `folio-test` 测试空间完成真实端到端黑盒验收（≥ 4 轮无思考泄露、双传话筒同入一 Issue 隔离、附件下载零仓污染、原生 `IssueMentionCard` 弱关联卡片、超 60s 长任务 `wakeup` + `checkin`、`acpx cancel`），将验收结论与证据归口至 `acceptance.md`（及必要时的交互式 `acceptance.html`，截图优先走 `cli media upload --rm`）。
- **自验方式**：全部自动化测试、白盒审查与 BOE 实测场景通过，产出完整验收材料后交由人工复核与提示词精调。
