# 决策摘要

- **核心机制**：`updateMulticaIssueDescription` 去掉 `--no-start` 并允许传递 `--description-base-revision 0`（仅当 `Number.isInteger(baseRevision) && baseRevision >= 0` 且无 `--attachment`），使纯描述更新直接命中 Multica 实时协同合并路径，避免绕道直写 DB 后触发 409 `reconcile` 双份拼接。
- **关键取舍与非目标**：状态/字段更新仍保留 `--no-start` 防循环唤醒；不强行将 `link-trail` 改为依赖正文锚点的 `edit-description`；不改动历史已重复的 Issue 描述，也不修改 Multica 服务端。
- **风险与恢复**：Multica `WillEnqueueRun` 仅在建单、改负责人或从 parked 状态转出时触发，纯描述更新移除 `--no-start` 不会唤醒 Agent；如遇问题可直接回退本提交。
- **待确认 / 关键假设**：用户已明确授权直接完成上游归档、合入与发布 `master`，无需额外人工验收。
