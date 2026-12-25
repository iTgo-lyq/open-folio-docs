# 验收记录：开启 Multica 协作时失败阻断与熔断锁机制

## 交付范围

- **核心熔断锁与实测解锁**（`@open-folio/core` + `@open-folio/cli`）：
  - `packages/core/src/types.ts` 新增 `MULTICA_BLOCKED` 错误码；
  - `packages/core/src/multica/lock.ts` 实现 `MulticaSyncError`、主工作区 `.spectrail/multica-sync-failed.json` 读写、跨主工作区/sibling worktree/嵌套子模块锁检测、symlink 安全相对路径格式化与严辞禁止跳过提示；
  - `packages/core/src/multica/client.ts` 与 `verify.ts` 实现基于 `multica project get <projectId> --output json`（严格校验 `id === projectId`）的只读实时探测；
  - `packages/cli/src/commands/multica.ts`、`index.ts`、`commands/hook.ts`、`help.ts` 接入全局入口前置锁拦截（含 `hook pre-push --submodule-cwd`，仅豁免 `--help`/`version`/`multica verify`）及无跳过参数的 `cli multica verify`。
- **全量 fail-closed 同步与 3 处前置重排**：
  - `packages/core/src/multica/sync.ts` 与 `urgency.ts` 移除配置异常与全接口报错的告警降级，统一落锁抛错，保留 3 类非接口业务提示与既有 404 容忍；
  - `packages/core/src/publish.ts` 扩展 `deleteAndPublishTrail` 与 `commitAndPushSingleArchiveMerge` 支持 `beforeCommit` 并透传 `MulticaSyncError`；
  - 重排 `change/topic cancel --mode delete`、`cli status` 自动标 `merged`、`change update --urgency` 远端分支重置顺序，使 Multica 同步位于不可逆提交/删除/分支重置之前。
- **契约与文档同步**：
  - 同步更新 `docs/project/specs/spec-trail/spec.md`、`cli-io.zh.md`、`cli-help.zh.md`；
  - 更新 `skills-src/spec-trail/references/setup.md` / `setup.zh.md` 及 `SKILL.md` / `SKILL.zh.md` 顶层 `--help` 列表（不在 `SKILL.md` 正文增加极端场景防诱导规则），并重新构建 `.agents/skills/spec-trail/` 产物。
- **`skills-src/` Token 变化（`gpt-tokenizer` / `o200k_base`）**：
  - `spec-trail/SKILL.md`：EN `2883 -> 2889`（`+6`），ZH `3548 -> 3554`（`+6`）
  - `spec-trail/references/setup.md`：EN `3777 -> 3815`（`+38`），ZH `4410 -> 4469`（`+59`）
  - `spec-trail` 小计：EN `11043 -> 11087`（`+44`），ZH `13033 -> 13098`（`+65`）
  - 全仓 `SOURCE TOTAL`：EN `27166 -> 27210`（`+44`），ZH `33518 -> 33583`（`+65`）；`DIST TOTAL`：`64586 -> 64630`（`+44`）。

## 自动化验证

- `pnpm typecheck`：全仓 6 个 workspace 包全部通过。
- `pnpm test`：core / cli / plugin 共 `81/81` 通过（含 7 组 Multica 端到端与回归用例、`45/45` `--help` 逐字节契约校验），`@open-folio/web` 共 `26/26` 通过。

## 独立白盒代码评审结论

- **初审**：`No-Go`（发现 2 项 P1：`CR-001` 快路径标签 404 误回退全量同步、`CR-002` symlink 工作区相对路径计算漂移；1 项 P2：`CR-003` 测试覆盖与 fake 分支清理）。
- **复核（`verification`）**：**Go** — 3 项问题均已从根因修复并补齐回归用例，重建 `cli.mjs` 同步无回归。
- **残余低风险（可接受）**：锁文件直写未采用临时文件 rename（即使半写损坏仍 fail-closed 严格阻断）；`cli status` 批量合入多条时若第 2 条 Multica 失败，第 1 条已合入变更的静默 OpenFolio 通知由后台刷新兜底。

## 独立黑盒验收结论

- **结论**：**Accepted（验收通过）** — 完整交互式实测报告见 [acceptance.html](./acceptance.html)。
- **覆盖概况**：
  - 6/6 验收标准（AC-1 至 AC-6）及修复后 2/2 定向复验项全部通过（0 失败 / 0 降级 / 0 待人工项）。
  - **BOE `folio-test` 真实环境实测**（使用本机 `multica 0.1.49` 对接 BOE 空间，验证并清理临时 Issue `FOLI-64`、`FOLI-65`、`FOLI-66`、`FOLI-67`）：完整验证真实无效 `projectId` 拦截落锁、锁文件阻断 `status`/`hook pre-push`、无跳过参数 `cli multica verify` 拒绝失败/删配置并仅在全部项目实测通过后自动解锁、全生命周期与 3 类非阻断提示、以及快路径无效标签 UUID 404 立即 fail-closed。
  - **独立黑盒隔离套件**（28/28 通过）：覆盖未配置零回归、全部失败类型与次级接口、3 处前置重排、5 类 `beforeCommit` 回滚、跨主工作区/sibling worktree/2 层嵌套子模块/symlink 路径规范化与局部成功幂等重试。
