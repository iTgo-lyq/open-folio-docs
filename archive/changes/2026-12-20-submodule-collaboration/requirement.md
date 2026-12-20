# 需求说明：Git Submodule 协同交付一等支持

## 1. 背景与真实痛点

在包含多个高频协同代码子仓（以及受限凭证子仓）的宿主仓库中，当前 SpecTrail（v1.10.0）仅登记主仓单个 PR，虽然 `workspace-guard.ts` 已在 `accept` / `archive` 校验已检出子模块的干净度与推送可达性，但仍暴露出以下核心问题：

1. **子仓 PR 缺失与绕过审核**：无子仓 PR 登记、分支护栏与门禁，Agent/人工易在 detached HEAD 或本地直接操作并直推子仓 `develop`。
2. **主仓 PR 评审盲区**：主仓 diff 仅含一行 `Subproject commit` SHA；OpenFolio 与 Multica 仅能查看/同步主仓 PR。
3. **归档与合入顺序矛盾导致跨 Change 夹带**：并行 Change 过早将子仓合入子仓集成分支，先合主仓的 Change 会夹带其他未验收 Change 的子仓提交。
4. **收尾状态割裂**：`archive` / 反归档 / `status` 终态判定与清理提示均不感知子仓 PR 与子仓分支；且 `workspace-guard.ts` 对受限凭证子仓一视同仁会误阻断。

## 2. 已确认目标与范围

在保持 `schemaVersion: 2` 且对未启用子仓协同的存量仓库 **100% 向后兼容**的前提下，一次性交付 Core / CLI / Multica / OpenFolio Web / Skill 与 Specs：

1. **显式开关与排除配置**：`.spectrail/workflow.json` 新增可选 `submodules: { enabled: boolean; ignore?: string[]; branches?: Record<string, string> }`。`enabled !== true` 时不启用子仓协同门禁；`ignore` 列表同时被工作区守卫尊重（跳过受限凭证子仓）。
2. **`handoff` 联动与本地分支管控**：启用时 `change handoff` 按白名单（跳过 `ignore`）逐个初始化受管子仓（主工作区 `.git/modules/<name>` 存在时使用 `--reference` 复用本地对象）、在 worktree 内为受管子仓创建**本地** `change/<id>` 分支（不预推远端）、安装子仓 `pre-push` 护栏，并在主仓空分支快进后同步干净且无独有提交的受管子仓检出。
3. **主子仓目标分支 1:1 一致**：子仓 PR 目标分支跟随主仓递归目标分支（`change/<parent>` / `topic/<id>` / 子仓集成分支，后者按 `workflow.submodules.branches[path]` -> `.gitmodules` `branch` -> `workflow.integrationBranch`）。对于 `change/<parent>` / `topic/<id>` 上游分支采用**懒创建**（支持 `--ensure-submodule-base <path>`）。`topic.json` 同步支持 `submodulePrs?: Record<string, string[]>`。
4. **PR 登记与全生命周期门禁**：
   - `change register-pr` / `topic register-pr` 支持 `--submodule <path>`（Change 登记子仓 PR 前须先登记主仓 PR，保证主仓 PR 最先开启、最后合入），校验 PR URL 所属仓库与 `.gitmodules`（或主仓 `origin`）匹配，维护子仓 `previousPrs`。
   - `stage --to accept` 与 `change archive` 校验本 Change 实际改动的受管子仓（三点 diff `merge-base..HEAD` 排除同步目标分支带来的无关 gitlink 更新）：在同名分支 `change/<id>`、已推送、gitlink == 子仓 `HEAD`、已登记子仓 PR 且源/目标分支匹配。
   - `archive` 放行已提前 `MERGED` 且主仓 gitlink 已对齐 `mergeCommit`（或目标分支可达且含该提交）的子仓 PR（跳过其 Ready 切换并明示）；归档发布后联动将主仓 PR 与所有 `OPEN` 子仓 PR 转为 Ready。
   - 反归档 `stage --to execute|discuss` 前置校验主仓与全部 `submodulePrs`：任一子仓 PR 已 `MERGED` 硬阻断并输出恢复指引；均未合入时联动主仓与全部 `OPEN` 子仓 PR 退回 Draft 后移回 `changes/<id>/`。
   - 新增 `cli change sync-submodules [--id <id>] [--push]`：归档后全部已登记子仓 PR 均 `MERGED` 且主仓 PR 仍 `OPEN` 时，将已登记子仓 gitlink 刷至对应 PR 的 `mergeCommit`（防回退校验），仅提交这些 gitlink 路径，不触发 unarchive。
   - `rename` / `cancel --mode delete` / `update`（改挂）与 `topic archive` / `topic cancel --mode delete` 完整覆盖 `submodulePrs`。
   - `status` 展示主/子仓 PR 状态与中间态告警（子仓已合待刷 gitlink、主已合子未合异常）；全部 `MERGED` 后才自动翻 `merged`；清理待办附带子仓同名远端分支提示。
5. **纯离线 CI 门禁**：`cli ci check-pr` 保持零网络纯离线，基于三点 diff 判定改动受管子仓，校验 `change.json.submodulePrs` 登记完整性与仓库 URL 匹配。
6. **Multica 同步与 OpenFolio Web**：
   - Multica 同步全部子仓 PR URL 并在受管区块展示；Change 保持 Multica 原生 `prAutoComplete` 行为（Multica 仅在所有已关联 PR 全部 `merged` 时才翻 `done`），存在 `submodulePrs` 时强制先关联主仓 PR（未登记或关联失败则跳过本次子仓 PR 关联），确保主仓 PR 最后合入驱动完成；Topic 继续固定设 `prAutoComplete: "off"`。
   - OpenFolio Web Schema 放行新字段，`GitHubProvider.resolvePullRequests` 按 `owner/repo` 分组查询跨仓 PR，列表/详情/分享/增量缓存完整展示主仓与子仓 PR。
7. **Skill 与 Specs**：`SKILL.md` 仅内联一句核心子模块预期（其余靠 CLI 门禁与 `status` 按需待办）；接入配置与 CI 放入 `references/setup.md` 第 6 节（不单建 `references/submodules.md`）；同步更新 `references/archiving.md` 与本仓 Specs。

## 3. 非目标

- 不替代托管平台的分支保护配置（远端禁直推仍需宿主仓在平台侧开启保护分支）。
- 不把 `cli ci check-pr` 改为联网命令；子仓 gitlink 已合入子仓远端目标分支与祖先防回退检查仍由宿主仓联网 CI 承担。
- 不在 `change.json` 中固化 `archivedHeadSha` 锁定主仓提交。
- 不预建所有受管子仓的远端空分支，不自动删除子仓远端分支（仍需用户确认）。
- 开发期不修改根 `package.json` 版本号（按发版约定留待 `develop -> master` 前统一升版）。
