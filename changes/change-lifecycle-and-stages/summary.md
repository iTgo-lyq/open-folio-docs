# 一屏决策摘要

## 核心机制
- **新需求早登记**：在 `spec-trail` Skill 中明确——出现明显迭代意图即先 `cli change create`，把精简梗概写入 `requirement.md` 并发布，不等需求完全澄清；方向大偏移时主动更新或改名。
- **未变更分支重命名与干净删除**：新增 `cli change rename --id <old> --to <new> [--title]`，限定在业务分支无任何变更（无独有提交、无 worktree、无 PR）且 ID 未被其他 Change / Spike / 原型引用时，原子迁移 Trail 目录、更新引用、切换远端空分支并自动发布；同时增强 `cli change cancel --mode delete`，在分支无变更时一并清理空远端分支并发布。
- **轻量 `substage`（`Agent 主理中`）**：保持现有 4 阶段（讨论 / 执行 / 验收 / 待合入）不变，在 `change.json` 增加可选 `substage?: "agent"`，由 `cli change stage --substage agent|none` 切换（跨阶段未显式指定或归档/取消时自动清除），工作台、插件与 `cli status` 统一展示 `Agent 主理中` 标识；Skill 明确仅在真正高强度自主任务（如方案设计自审、成段开发、独立评审与黑盒自测）前开启，交还人工即清除。

## 关键取舍与不做项
- **不做 6 阶段拆分，也不细分子场景枚举**：`substage` 只表达单一信号「Agent 主理中」，看板维持 4 列、工作台不新增筛选控件，避免状态膨胀与频繁切换成本。
- **已开工或已被引用的 Change 不支持重命名**：有代码提交、worktree、PR 或被其他对象引用时直接阻断，避免破坏开发现场、PR 追溯与历史链接。
- **不改人工验收后的补审提醒**：维持 `code-review` Skill 现有规则，本次不额外加码。

## 风险、不可逆影响与恢复
- **零历史数据迁移**：`substage` 为可选字段（无值即省略），全部现有活跃与归档 `change.json` 天然兼容。
- **远端分支与文档仓跨仓一致性**：`rename` 与 `cancel --mode delete` 均先做全部离线/引用/提交校验，再使用 CAS 操作远端空分支并配合文档仓原子发布；任一步失败保留清晰报错与回滚逻辑，绝不盲删含提交分支。
- **授权底线不变**：`cancel --mode delete` 虽支持自动删空分支，但 Agent 发起前仍必须获用户明确确认。

## 待拍板项 / 关键假设
- **默认假设 1**：`cli change cancel --mode delete` 在确认业务分支无任何提交/worktree/PR 时，一并自动删掉空远端分支并发布文档仓（已有提交或 worktree 时仍只删 Trail 并提示人工清理）。
- **默认假设 2**：如果一个 Change 挂在父 Change 下（有 `parent`），只要它自身没被其他对象引用且分支无变更，允许 `rename` 并自动同步更新父项的 `children` 列表；状态文案统一用 **`Agent 主理中`**。
- 如以上理解与默认假设均无异议，确认后我将立即进入技术方案设计与独立方案评审。
