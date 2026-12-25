# 一屏决策摘要：技术方案与执行计划定稿

## 核心机制

- **熔断锁与统一入口拦截（`core/multica/lock.ts` + `cli/index.ts`）**：任意 Multica 同步故障统一抛出 `MulticaSyncError` 并在主工作区写入 `.spectrail/multica-sync-failed.json`；`runCli` 入口（以及 `hook pre-push --submodule-cwd`）执行前循环检查主工作区、当前工作区与嵌套宿主仓是否存在锁文件，存在即抛 `MULTICA_BLOCKED`（退出码 `1`）并输出严辞禁止跳过警告；CLI 输出路径全部格式化为相对路径。
- **实测解锁（`cli multica verify`）**：仅豁免 `--help`/`version`/`multica verify`，不接受任何 `--force`/`--skip` 参数；尽力只读拉取文档仓后校验 `multica.json`，并通过 `multica project get <projectId> --output json`（严格校验 `id === projectId`）逐一真实探测所有已配置项目，全部通过后才删除锁文件。
- **全量 fail-closed 与 3 处前置重排**：`sync.ts` 与 `urgency.ts` 全量去除故障降级告警（同时简化 `syncMulticaChangeMergedReadOnly` / `deleteMulticaEntityIssue` 死 `warnings` 返回），保留三类非接口业务提示与既有 404 容忍；重排 `change/topic cancel --mode delete`（`deleteAndPublishTrail` 增 `beforeCommit`）、`cli status` 自动合入（`commitAndPushSingleArchiveMerge` 增 `beforeCommit` 并透传 `MulticaSyncError`）、`change update --urgency`（先同步 Multica 再重置远端分支）。

## 关键权衡与非目标

- **`project get` 替代 `issue list --project` 做健康探测**：避免不存在的 `projectId` 返回空列表退出 `0` 导致误解锁。
- **不改 `SKILL.md` 正文、不增 `ci check-pr` 锁文件专项检查**：按已确认决策将严辞拒绝放在 CLI 输出中，保持 Skill 与 CI 精简。
- **分 4 个垂直切片推进**：`T1` 熔断锁与 `multica verify` → `T2` 全量 fail-closed 与自动落锁 → `T3` 3 处前置重排 → `T4` Specs/帮助文档同步与全仓回归。

## 风险、不可逆影响与恢复

- **既有测试迁移**：`packages/cli/test/multica.test.mjs` 中既有“Multica 报错降级为告警继续成功”的旧断言需同步更新为 fail-closed + 锁文件 + `multica verify` 断言，并补充 `project get` 模拟与全场景覆盖。
- **独立设计评审已闭环**：评审提出的 4 项问题（`project get` 探测、相对路径输出、`urgency.ts` 上下文与 404/子模块去重细节、`update.ts` 早返回陷阱）与 dead-code 精简均已吸收修订，结论为 `Human review not needed`。

## 待拍板决策 / 关键假设

- 无阻断项；技术方案与执行计划已定稿，接下来直接 `handoff` 进入独立 worktree 推进实现与验证。
