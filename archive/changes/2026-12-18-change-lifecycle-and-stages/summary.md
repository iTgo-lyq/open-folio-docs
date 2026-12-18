# 一屏决策摘要

## 核心机制
- **新需求早登记**：在 `spec-trail` Skill（中英双语）明确——出现明显迭代意图即先 `cli change create`，把精简梗概写入 `requirement.md` 并发布，不等需求完全澄清；方向大偏移时主动更新、改名或取消。
- **未变更分支重命名与干净删除**：
  - 新增 `cli change rename --id <old> --to <new> [--title]`：仅在活跃 Change 的业务分支无任何变更（无独有提交、无 worktree、无 PR）且 ID 未被其他 Change / Spike / 原型引用时，先做离线校验与文档仓预检，再 CAS 建新远端分支、通过 `moveAndPublishTrail` 原子迁移发布文档仓，最后 CAS 清理旧空分支；
  - 增强 `cli change cancel --mode delete`：在业务分支无变更时通过同文件系统备份的 `deleteAndPublishTrail` 原子删除发布并 CAS 清理空远端/本地分支；纯本地未发布新建草稿直接清理且不误推无关提交；已有提交或 worktree 时保持现有安全行为。
- **轻量 `substage`（`Agent 主理中`）**：保持现有 4 阶段不变，在 `change.json` 增加可选 `substage?: "agent"`（仅 `active` 合法），由 `cli change stage --substage agent|none` 切换（跨阶段未显式指定或归档/取消时自动清除），在 `cli status`、OpenFolio 工作台（列表、4 列看板、详情徽标与阶段条）及 SpecTrail 插件（Antigravity / Codex）统一展示 `Agent 主理中`。

## 关键取舍与不做项
- **不做 6 阶段拆分，也不细分子场景枚举**：`substage` 只表达单一信号「Agent 主理中」，看板维持 4 列、不新增工作台筛选控件。
- **已开工或已被引用的 Change 禁止重命名**：仅允许同步更新活跃父 Change 的 `children`（含刚新建未发布子 Change 的精准放行），归档父项或任意入边引用一律阻断。
- **人工验收收敛后补审维持现状**：保留 `code-review` Skill 现有规则，本次不改。

## 风险、不可逆影响与恢复
- **零历史数据迁移**：`substage` 为可选字段（无值省略），现有活跃与归档 `change.json` 天然兼容。
- **防跨仓脑裂与误删**：以文档仓 `HEAD` SHA 严格区分「提交前失败（回滚远端新分支/还原同盘 `.git` 临时备份）」与「本地已提交仅推送失败（保留新分支并返回退出码 2 引导补推）」；远端与本地空分支均使用 CAS（`--force-with-lease` / `git update-ref -d ... <sha>`）防并发误删。
- **授权底线不变**：`cancel --mode delete` 调用前仍须获用户明确确认。

## 待拍板项 / 关键假设
- 独立方案评审结论为 `Human review not needed`，全部评审意见（跨仓提交/推送脑裂保护、同盘备份防 `EXDEV`、未发布子项改名/删除放行、`rename` 离线 Schema 与媒体门禁预检）已悉数合入技术方案，无阻断待拍板项，可直接 `handoff` 进入实施。
