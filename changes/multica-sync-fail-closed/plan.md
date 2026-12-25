# 执行计划：开启 Multica 协作时失败阻断与熔断锁机制

本计划按垂直可验证切片组织，依次落地核心熔断锁与实测解锁、严格 fail-closed 同步与前置重排、契约文档同步与全量回归。顺序执行：`T1 -> T2 -> T3 -> T4`。

## T1：熔断锁机制、全局 CLI 前置拦截与 `cli multica verify` 实测解锁

- **目标**：建立主工作区 `.spectrail/multica-sync-failed.json` 熔断锁生命周期、所有 CLI 动作的统一前置拦截（含 worktree 与 `hook pre-push`）以及无跳过参数的实测解锁命令 `cli multica verify`。
- **核心范围**：
  - `packages/core/src/types.ts` 新增 `MULTICA_BLOCKED` 错误码；
  - 新增 `packages/core/src/multica/lock.ts`（`MulticaSyncError`、锁文件读写/多 worktree & 子模块路径查找、`assertNoMulticaSyncLock`、`recordAndThrowMulticaFailure`、严辞防跳过文案）与 `packages/core/src/multica/verify.ts`（`verifyMulticaEnvironment`）；
  - `packages/core/src/multica/client.ts` 新增只读 `probeMulticaProject`；导出至 `packages/core/src/multica/index.ts`；
  - 新增 `packages/cli/src/commands/multica.ts`（`cli multica verify`，拒绝未知参数），在 `packages/cli/src/index.ts`、`packages/cli/src/commands/hook.ts`（子模块 `--submodule-cwd`）与 `packages/cli/src/help.ts` 接入前置锁检查与帮助文本。
- **验证**：构建 `pnpm build:skill` 与 `pnpm typecheck`，验证手动放置锁文件时主工作区/worktree/`hook pre-push` 均被 `MULTICA_BLOCKED` 拦截，且 `cli multica verify` 仅在真实探测通过后清除锁文件、拒绝 `--force`/`--skip`。

## T2：Multica 同步核心全量 fail-closed 与全链路自动落锁

- **目标**：将 `doc publish`、`change stage`（`--substage` 与解归档）、`change archive`、`change rename`、`spike start` 的 Multica 同步全部收紧为严格失败阻断并自动落锁，同时保留三类非接口业务提示不误锁。
- **核心范围**：
  - `packages/core/src/multica/sync.ts`：`readMulticaConfig` 异常、`lookupExternalIssueReadOnly`、`syncPrLinks`、`persistAcceptanceMetadata`、`syncChangeLabels`、`setMulticaIssueProperty`、`syncMulticaEntities`、`syncMulticaChangeStatusFastPath`、`syncMulticaChangeMergedReadOnly`、`deleteMulticaEntityIssue` 全部改为失败即 `recordAndThrowMulticaFailure`；
  - `packages/core/src/multica/urgency.ts`：`inspectMulticaChangeUrgencyBeforeUpdate`（含配置损坏、未绑定查单报错、多条未认领匹配）与 `applyMulticaChangePriority` 统一改为失败落锁抛错（保留优先级业务冲突门禁不落锁）；
  - `packages/cli/src/multica-hook.ts` 与相关命令透传明确 `action` 标签，确保锁文件记录准确动作上下文。
- **验证**：更新并扩展 `packages/cli/test/multica.test.mjs`，验证核心与次级接口故障、配置损坏、CLI 缺失均触发落锁 + 预提交回滚（无文档仓提交/无残留分支或 worktree/PR 不转 Ready），且三类业务提示不落锁。

## T3：按动作前置重排（`cancel --mode delete`、`status` 自动合入、`change update --urgency`）

- **目标**：改造 3 处存在不可逆文档/分支副作用的命令顺序，确保 Multica 同步先于不可逆提交或删除执行，失败时本地与远端 Git 状态零破坏并落锁。
- **核心范围**：
  - `packages/core/src/publish.ts`：`deleteAndPublishTrail` 新增可选 `beforeCommit` 透传至 `publishDocScopes`；`commitAndPushSingleArchiveMerge` 新增可选 `beforeCommit?: (freshState: ChangeState) => void` 并在锁内一致性校验通过后、写入提交 `merged` 前调用，且透传 `MulticaSyncError` 不被吞错；
  - `packages/cli/src/commands/change/archive-cancel.ts` 与 `packages/cli/src/commands/topic.ts`：`change/topic cancel --mode delete`（含 Path A 已入库/草稿与 Path B）全部先删 Multica Issue 再删 Trail / 推文档仓 / 删分支；
  - `packages/cli/src/commands/status.ts`：`reconcileArchivedPrs` 通过 `beforeCommit` 先同步 Multica `done` 再写文档仓 `merged`，透传 `MulticaSyncError` 使当次 `cli status` 以退出码 `1` 报错；
  - `packages/cli/src/commands/change/update.ts`：`change update --urgency` 在 `beforeCommit` 与无 diff 分支均先更新/同步 Multica 再执行 `resetRemoteBranchCas`。
- **验证**：在 `packages/cli/test/multica.test.mjs` 补齐 3 类前置顺序端到端用例（验证失败时 Trail 未删、分支未重置/未删、`change.json` 仍为 `archived` 且已落锁，修复解锁后重试成功）。

## T4：Specs / 帮助文档 / Skill 参考同步与全仓回归验收

- **目标**：同步更新代码仓 Specs 与双语参考文档中的契约描述，完成全仓构建、类型检查、测试与 token 统计。
- **核心范围**：
  - 更新 `docs/project/specs/spec-trail/spec.md`、`docs/project/specs/spec-trail/cli-io.zh.md`、`docs/project/specs/spec-trail/cli-help.zh.md`；
  - 更新 `skills-src/spec-trail/references/setup.md`、`setup.zh.md` 中“失败仅告警不阻断”的过时表述，以及 `skills-src/spec-trail/SKILL.md`、`SKILL.zh.md` 顶部 `cli --help` 列表同步 `multica verify`（不在 `SKILL.md` 额外新增极端熔断规则正文）；
  - 运行 `pnpm build:skill && pnpm typecheck && pnpm test && pnpm token-report` 确认全绿且零偏差。
- **验证**：全仓测试套件通过、`cli --help` 与 `cli-help.zh.md` 一致、`pnpm token-report` 输出精确变化。
