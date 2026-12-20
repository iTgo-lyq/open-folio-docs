# 验收结论：同步 Change 优先级（urgency）到 Multica

## 交付范围摘要

- **核心同步与模块拆分（`packages/core/src/multica/`）**：
  - `client.ts`：新增 5 态 `MulticaPriority`（`urgent` / `high` / `medium` / `low` / `none`）与 `isMulticaPriority`；`MulticaIssueDto` 按合法枚举可选解析 `priority`；`createMulticaIssue` 在非 `"none"` 时透传 `--priority`，`updateMulticaIssueFields` 按显式传入透传 `--priority`（均保留 `--no-start`）。
  - `config.ts`：新增 `urgencyToMulticaPriority` / `multicaPriorityToUrgency` 5 态 1:1 双向无损映射（`urgent↔urgent`、`high↔high`、`normal↔medium`、`low↔low`、`缺省↔none`）。
  - `urgency.ts`（评审期从 `sync.ts` 拆分）：收敛 `collectClaimedIssueIds`、`reconcileChangeUrgencyFromRemote`、`inspectMulticaChangeUrgencyBeforeUpdate`、`applyMulticaChangePriority` 与统一错误码转换 `toMulticaSpecTrailError`（`CONFIG_ERROR` / `PLATFORM_ERROR`）。
  - `sync.ts`：建单透传 `--priority`；常规写/发布同步点（`doc publish`、`change stage` 含 `substage` 快路径、`change archive`、`change rename`、解归档回流）在发写请求前静默将远端 `priority` 回写 `change.json`（跳过 `merged`/`cancelled` 终态及缺失 `priority` 响应）；`cli status` 保持只读不拉取/不回写活跃 Change。
- **CLI 主动更新与冲突拦截（`packages/cli/src/commands/change/update.ts` & `help.ts`）**：
  - 拆分 `planTargetBranchChange` 与 `resetRemoteBranchCas`，`syncParentAndDescendantLinks` 返回精确修改路径与关联 scope；
  - `cli change update --urgency`（含 `""` 清空）对已绑定 Change（含属性兜底匹配）实时比对远端当前值与本地旧值：不一致且无 `--force` 时抛 `GATE_FAILED` 警告中止（零副作用，空值命令显式带引号 `--urgency ""`）；已知绑定遇不可达 fail-closed 中止；
  - 一致或带 `--force` 时即时推送：有 diff 走 `publishDocScopes` 定向提交（`beforeCommit` 内先执行 `resetRemoteBranchCas` 再执行 `applyMulticaChangePriority`，混合参数或既有脏 `change.json` 复用 `syncMulticaEntities`），本地无 diff 但远端漂移时强刷远端不造空提交；首次写盘、关联写盘及 `beforeCommit` 全部纳入 `try` 备份与分支 CAS 回滚；未配置/未绑定保持纯本地更新。
- **文档、Specs 与分发产物**：
  - 更新 `skills-src/spec-trail/references/setup.{md,zh.md}`（补充 5 态双向同步说明与看板 Display 勾选 **Priority** 建议）；
  - 同步 `docs/project/specs/spec-trail/{spec.md,cli-help.zh.md,cli-io.zh.md}` 并重建 `.agents/skills/`（`cli.mjs` / `scripts/relay.mjs` / `references/setup.md`）。

## Token 变化报告（`o200k_base`）

- `skills-src/spec-trail/references/setup.md`：`3225 -> 3293`（`+68`）
- `skills-src/spec-trail/references/setup.zh.md`：`3745 -> 3829`（`+84`）
- `spec-trail` 分发包总计：`10473 tokens`（4 EN `.md`，`0 .zh.md`）| `cli.mjs=485.4 KB` | `scripts/relay.mjs=73.2 KB` | `plugin=164.7 KB`（零新增第三方依赖）

## 自动化验证

- `pnpm typecheck && pnpm build:skill && pnpm test`（提交 `886a010`）：全量退出码 `0`（core/cli/plugin `68/68` 通过，web `18/18` 通过）。
- 分支提交：`d67e769`（T1）→ `05a20e5`（T2）→ `4d84631`（T3）→ `886a010`（评审修复），Draft PR：[#37](https://github.com/iTgo-lyq/open-folio/pull/37)。

## 白盒代码审查结论

- **初审（`4d84631`）**：`No-Go`（发现 1 个阻塞 `P1` 顺序缺陷 `CR-001`、1 个 `P2` 模块体量建议 `CR-002`、2 个 `P3` `CR-003`/`CR-004`）。
- **复审（`886a010`）**：**`Go`**（全部问题已闭环，零直接回归）：
  - `CR-001`（P1）：`beforeCommit` 内调整为先 `resetRemoteBranchCas` 再 `applyMulticaChangePriority`，消除分支重置失败时远端 `priority` 被永久误改的脑裂风险；
  - `CR-002`（P2）：提取 `packages/core/src/multica/urgency.ts`（224 行），无循环依赖，`sync.ts` 瘦身约 198 行；
  - `CR-003`（P3）：将 `try {` 移至首次 `writeJsonClean` 与 `syncParentAndDescendantLinks` 之前，确保写盘异常触发完整备份恢复；
  - `CR-004`（P3）：补齐 `prio-unset` 建单省略 `--priority` 调用断言、`cancelled` 归档只读、`update-error` 分支 CAS 回滚及属性兜底绑定写回用例。

## 黑盒端到端自验结论

- **结论**：**有条件通过**（通过 `8` | 降级验证 `3` | 失败 `0` | 需人工 `0`）— 完整交互式报告见 [acceptance.html](./acceptance.html)。
- **复验（`886a010`）**：`10/10` 项全部通过（含 `REV-BOE-01 ~ 05` 与 `REV-SHIM-01 ~ 04`）：
  - 验证 `urgency.ts` 拆分后全链路无回归、属性兜底冲突拦截与 `--force` 写回 `boundRef`、`--parent` + `--urgency` 事件顺序（`issue get` → `git push --force-with-lease` → `issue update --no-start --priority` → `syncMulticaEntities`）、`issue update` 500 时远端分支与父子 JSON 全回滚、CAS 分支重置失败时零 `issue update` 调用。
- **BOE `folio-test` 测试空间记录与清理**：
  - 初验创建并验证 `FOLI-54`～`FOLI-58`，复验创建并验证 `FOLI-59`～`FOLI-63`（初验 `6/6`、复验 `7/7` 次真实 `issue update` 均携带 `--no-start`）；
  - 全部 10 条测试 Issue 已通过 `multica --profile boe-folio issue delete --yes` 删除，空间确认恢复为原始 5 条示例（`FOLI-31`～`FOLI-35`）。

## 残余风险

1. **检查与更新并发窗口**：`multica` CLI 无 `priority` 条件更新（CAS）参数，极端情况下 `issue get` 与 `issue update` 之间的并发人工修改会被本次主动 CLI 命令覆盖。
2. **属性兜底 `get` 瞬态失败回退**：`change.json` 缺少 `multica.id` 且单命中后的补查 `issue get` 失败时，回退使用列表 DTO；若列表 DTO 缺失 `priority` 则跳过当次冲突检测（已记录于 `technical.md` §3）。
3. **提交前校验/提交阶段失败**：若 `applyMulticaChangePriority` 已返回成功，但随后 `publishDocScopes` 在回写 JSON 二次校验或 `git commit` 失败，本地与分支会回滚而远端 `priority` 保留新值。
