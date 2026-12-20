# 验收报告：Git Submodule 协同交付一等支持

## 关联信息
- Change ID：`submodule-collaboration`
- 分支：`change/submodule-collaboration`（基于 `develop`）
- Draft PR：https://github.com/iTgo-lyq/open-folio/pull/35
- 提交记录：
  - `2e9f8ff` `feat(spec-trail,web): 一等支持 Git Submodule 协同交付`
  - `2b6fc86` `fix(spec-trail,web): address code review findings for submodule collaboration`
  - `d06e7f1` `refactor(spec-trail): enforce main-PR-first registration and keep Multica auto-complete`
  - `6b34105` `docs(spec-trail): move submodule pointer to status, add setup guide, and simplify submodules reference`
  - `3270e0e` `docs(spec-trail): inline submodule rule into SKILL.md and remove submodules reference`
  - `eef4b77` `docs(spec-trail): polish SKILL.md submodule phrasing`
- 变更规模：52 files changed, 5639 insertions(+), 623 deletions(-)（未提前升版根 `package.json`，保持 `1.10.0`）

## 实际变更范围
1. **核心层（`packages/core`）**
   - `workflow.json`、`change.json`、`topic.json`（保持 `schemaVersion: 2`）新增可选 `submodules`（`enabled` / `ignore` / `branches`）与 `submodulePrs` 严格 Schema。
   - 新增 `packages/core/src/submodules.ts`：受管子仓发现与 `.gitmodules` 离线解析（支持 `--blob <ref>:.gitmodules`）、跨协议仓库身份匹配（HTTPS/HTTP/SSH/SCP/相对路径，修复 `../../../` 越界逃逸）、1:1 递归目标分支解析、基于 `headRef` 的三点 `git diff --raw --no-renames -z` 改动判定、上游子仓分支懒创建与 `R`/`C` porcelain `-z` 脏检查。
   - 平台层 `platform/github.ts` 补齐 `mergeCommit.oid` 与可选 `repoCwd`；`publish.ts` 归档合入锁内增加精确 `path -> pr` URL 校验；`git.ts` `fetchBranch` 增加 `--no-recurse-submodules`。
2. **CLI 与守卫（`packages/cli`）**
   - `handoff` 白名单初始化受管子仓（复用主工作区 `.git/modules` via `--reference`）、对齐未改动子仓、创建本地 `change/<id>` 分支（不预推空分支，检查 checkout/reset 退出码）、安装 worktree 安全的共享 `pre-push` hook，并支持 `--ensure-submodule-base <path>` 懒创建上游子仓分支。
   - 新增 `cli change register-pr --submodule <path>` 与防误登校验（登记子仓 PR 前强校验主仓 `change.pr` 已登记）；新增 `cli change sync-submodules [--id <id>] [--push]`（`origin/<subTargetBranch>` 可达校验、对 `origin/<mainTargetBranch>` 防回退、已包含 `mergeCommit` 时跳过、锁外 `git push` 避免与 `pre-push` 自死锁）。
   - `stage --to accept` 与 `change archive` 放行已提前 `MERGED` 且 gitlink 对齐/包含 `mergeCommit` 的子仓 PR，其余 `OPEN` 子仓 PR 联动转 Ready（部分失败返回 exit code 2）；反归档遇任一已 `MERGED` 子仓 PR 硬阻断，否则联动退回 Draft；`change cancel --mode delete` 覆盖 `submodulePrs` 并传入 `repoCwd`。
   - `status` 展示主/子仓 PR 聚合状态、`sync-submodules` 提示（祖先感知，不误报）、主已合而子未合告警、全量 `MERGED` 终态门禁与清理提示。
   - `cli ci check-pr` 保持纯离线零网络，基于 `headRef` `.gitmodules` 与三点 diff fail-closed 校验改动子仓 PR 登记完整性。
3. **Multica 同步与 OpenFolio Web（`packages/core/src/multica`、`apps/web`）**
   - Multica 描述与同步覆盖 `submodulePrs`；Change 保持原生 `prAutoComplete` 行为（经核实 Multica 服务端 `pr_auto_complete.go` 仅在全部已关联 PR 均为 `merged` 时才触发流转），存在 `submodulePrs` 时 `syncPrLinksBestEffort` 强制先关联主仓 PR，主仓 PR 未登记或关联失败则跳过本次子仓 PR 关联；仅 Topic 继续固定 `prAutoComplete: "off"`。
   - OpenFolio Web 双端 Schema、`trails.ts` / `store.ts` / `agent-share.ts` 同步支持 `submodulePrs`；`github.ts` 按 `owner/repo` 分组查询跨仓 PR 并隔离单仓权限错误；详情页与目录列表展示子仓 PR 与 Topic `+N 子仓` 徽标，并修复 `defaultPullDiffUrl` 尾斜杠与看板无 PR 卡片伸缩。
4. **Skills 与 Specs（`skills-src/spec-trail/`、`docs/project/specs/`）**
   - 删除 `references/submodules.md` / `submodules.zh.md` 及对应分发产物；`SKILL.md` / `SKILL.zh.md` 仅内联一句话核心预期（其余靠 CLI 门禁与 `status` 按需待办，父子 Change/专属 Topic 下漏登子仓 PR 待办附带 `--ensure-submodule-base` 提示）。
   - `status` 移除顶部子模块协同开启提示（保留 JSON `workflow.submodules` 字段）。
   - `references/setup.md` / `setup.zh.md` 新增第 6 节：`.spectrail/workflow.json` 子模块配置、主仓离线 CI + 宿主联网校验、子仓保护分支/CI 与 Multica 接入说明。
   - 收紧 `references/archiving.md` / `archiving.zh.md`，同步构建 `.agents/skills/`。
   - 同步更新 `docs/project/specs/spec-trail/{spec.md,config-demos.md,cli-io.zh.md,cli-help.zh.md}`（43 个 `--help` 块字节级对齐）及 `docs/project/specs/workbench/trails-tracking/spec.md`。

## 自动化验证结果（基于 `3270e0e`）
- `pnpm typecheck`：通过（`packages/core`、`packages/cli`、`packages/plugin`、`@open-folio/ui`、`@open-folio/web` 全部 0 错误）。
- `pnpm test`：通过
  - Core / CLI / Plugin：`72 / 72` 通过（`fail: 0`）
    - 包含真实多 bare 仓 `submodule collaboration E2E`：覆盖 `handoff`、真实 `git push origin HEAD:refs/heads/develop` 触发共享 `pre-push` hook 拦截、登记子仓 PR 前须先登记主仓 PR、`archive`、提前 `MERGED` squash PR 直通 `execute -> accept -> archive`（跳过子仓 Ready 且 `status` 不误报 `sync-submodules`）、反归档、squash `sync-submodules`、纯离线 `ci check-pr` 与 `status`。
    - 包含 `Multica sync links main PR before submodulePrs and keeps Change prAutoComplete on`（覆盖主 PR `link` 失败时跳过子仓 PR 关联、重试成功后按 `[mainPr, subPr]` 顺序关联）。
    - 包含 `help hides hook/ci and version matches root package.json`（43 块对齐）。
  - Web（`@open-folio/web`）：`20 / 20` 通过（`fail: 0`），覆盖 `submodule collaboration schema & indexing`。
- `pnpm build:web`：`next build` 生产构建通过。

## Token 与产物体积变化
- Skill Token 统计（`pnpm token-report`，`gpt-tokenizer` / `o200k_base`，对比 `develop`；基于 `eef4b77`）：
  - `spec-trail/SKILL.md`：EN `2785 -> 2840 (+55)`，ZH `3421 -> 3485 (+64)`（较 `3270e0e` EN `-6` / ZH `-7`）
  - `spec-trail/references/archiving.md`：EN `731 -> 748 (+17)`，ZH `902 -> 924 (+22)`（较 `3270e0e` EN `-6` / ZH `-6`）
  - `spec-trail/references/setup.md`：EN `3225 -> 3586 (+361)`，ZH `3745 -> 4171 (+426)`（新增第 6 节接入与 CI 说明）
  - `spec-trail/references/submodules.md`：已删除
  - `spec-trail` 小计：EN `10156 -> 10589 (+433)`，ZH `11938 -> 12450 (+512)`（较 `3270e0e` EN `-12` / ZH `-13`）
  - `SOURCE TOTAL`：EN `26279 -> 26712 (+433)`，ZH `32423 -> 32935 (+512)`
  - `DIST TOTAL`：`63699 -> 64132 (+433)`
- CLI 产物体积（`.agents/skills/spec-trail/cli.mjs`）：`481,798 B (470.5 KB) -> 555,777 B (542.8 KB)`（`+73,979 B` / `+72.2 KB`）。

## 独立评审结论
- **设计评审（`tech-design`）**：初审 `Revise before coding` -> 修订 `technical.md` 与 `plan.md` 后进入开发（`8821ce5`）。
- **前端代码评审（独立干净上下文）**：`Go`（0 P0/P1；FCR-001..FCR-004 共 2 项 P2 与 2 项 P3 均已在 `2b6fc86` 修复）。
- **白盒代码评审（独立干净上下文）**：
  - `initial`：`No-Go`（4 P1 + 2 P2 + 1 P3，CR-001..CR-007）。
  - `verification`（针对 `2e9f8ff..2b6fc86`）：**`Go`**，CR-001..CR-007 全部 `Fixed`，无新增回归（含 `--no-recurse-submodules` 核查）。

## 残余风险与已知限制
1. 勿在主仓 PR 开启并关联到 Multica Issue 之前手动在子仓 PR 标题中写 Issue 编号并提前合入，否则 Multica 会因当时仅关联了已合入子仓 PR 而提前触发 `all_merged`。
2. `cli change sync-submodules` 涉及多个子仓顺序 checkout/更新时非原子事务；若中途某子仓失败需按错误提示处理后重跑（幂等跳过已对齐子仓）。
3. `handoff` 复用主仓 `.git/modules` 时使用 `--reference` 而非 `--dissociate`，主工作区移动或删除前需留意共享对象引用。
4. `cli.test.mjs` 第 10 步覆盖了提前 `MERGED` 对齐的 happy path，未单独新增“提前 `MERGED` 但 gitlink 未对齐”的独立端到端用例（已复用共享 `isGitlinkAlignedWithMergedCommit` 辅助逻辑）。
5. 本次未在真实浏览器中对移动端、深色模式与窄列看板卡片做人工视觉巡检；合入 `develop` 后请按 `AGENTS.md` 在主工作区执行 `pnpm service:restart`。
6. 双端严格 Schema（`packages/core` 与 `apps/web`）建议同步上线，以免旧版 OpenFolio 读取含 `submodulePrs` 的 Change 时报 `STATE_SCHEMA_INVALID`。
