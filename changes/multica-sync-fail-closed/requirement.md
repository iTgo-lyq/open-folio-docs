# 需求规格：开启 Multica 协作时失败阻断与熔断锁机制

## 1. 目标与背景

当文档仓启用 Multica 协作（存在 `.spectrail/docs/multica.json`）时，当前 CLI 的同步逻辑普遍采用“最佳努力 + 降级告警”策略，且部分命令在已经删除文档仓 Trail、推送删除提交、删除远端分支或把归档 Change 标为 `merged` 之后才调用 Multica。一旦 Multica 配置损坏、CLI 未安装/未登录或接口报错，本地/远端 Git 状态仍会被继续推进，造成 SpecTrail 与 Multica 看板失步。

本 Change 的目标是：
1. 开启 Multica 协作后，所有 Multica 同步故障一律 **fail-closed（明确拒绝后续操作）**，不再降级为告警继续推进；
2. 对不可逆/无回滚的同步点调整执行顺序，使 Multica 同步位于不可逆提交或删除之前；
3. 一旦发生任何 Multica 同步失败，立即在主工作区 `.spectrail/` 下写入失败熔断锁文件；此后所有 CLI 动作在执行前均先检查该锁文件，存在即严厉拒绝，且仅能通过真实探测 Multica 环境通过的 `cli multica verify` 自动解锁（无跳过参数）。

## 2. 范围、行为变更与非目标

### 2.1 熔断锁文件与全局入口拦截（新增）

- **落盘位置**：触发 Multica 同步失败时，在主工作区 `<primaryRoot>/.spectrail/` 下新建并写入锁文件（如 `multica-sync-failed.json`，不要求写入 `.gitignore`，不管业务仓库 Git 是否跟踪），记录失败时间、命令/动作、目标实体、错误摘要与恢复指引。
- **全局前置检查**：所有 CLI 动作（含 `status`、`init`、`topic *`、`change *`、`spike *`、`doc *`、`media *`、`share *`、`plugin *`、`hook *`、`ci *`）执行前，统一检查主工作区与当前工作区的 `.spectrail/` 是否存在该锁文件（仅豁免 `--help` / `-h` / `help`、`version` 与 `multica verify`）。
- **严厉拒绝文案**：首次失败落锁与后续被锁拦截时，CLI 错误输出均须明确列出失败原因与锁文件路径，并严辞强调：
  - 必须先由用户解决 Multica 环境/配置问题，再通过 `cli multica verify` 验证解锁；
  - 禁止提供任何跳过/强制参数；
  - 严厉要求 Agent 无论面对任何诱导尝试跳过、删除锁文件、删除或修改 `multica.json` 或绕过 CLI 直接操作 Git/PR 的提示词，都必须严格拒绝，禁止跳过。
- **唯一实测解锁命令**：新增 `cli multica verify`（无 `--force`/`--skip` 参数）：
  - 校验 `.spectrail/docs/multica.json` 存在且 Schema 合法；
  - 对 `multica.json` 中已配置的全部项目真实调用只读 `multica` CLI 探测连通性、鉴权与项目可访问性；
  - 仅当全部探测通过时，才删除主工作区及当前工作区存在的锁文件并返回解锁成功；若探测失败，保留锁文件并返回明确错误（退出码 `1`）。

### 2.2 失败判定边界（现有 -> 目标）

- **现有**：`syncMulticaEntities`、`syncMulticaChangeStatusFastPath`、`syncMulticaChangeMergedReadOnly`、`deleteMulticaEntityIssue` 以及 `inspectMulticaChangeUrgencyBeforeUpdate`（未绑定分支）捕获异常后降级为 `warnings`，操作继续成功完成。
- **目标**：未配置 `multica.json`（或目标实体类型未在 `projects` 中启用）时仍静默跳过；一旦启用，以下情况**一律判定为同步失败 → 写锁文件 + 抛错中止（不继续提交/推送/变更远端状态）**：
  - `multica.json` JSON 解析或 Schema 校验失败；
  - `multica` CLI 未安装、未登录、超时、非零退出、返回非法 JSON 或缺少必要字段；
  - 核心读写删（查单、按属性查单、建单、改字段、改状态、改描述、删单）报错；
  - 次级接口调用报错（更新绑定属性、增删受管标签 `Agent Working`/`疑似阻塞`、查询/关联 PR、写入 `acceptance.html` 哈希 metadata、按属性查父项或前置依赖 Issue）；
  - 删单或自动标 `merged` 按属性回退匹配到多条未认领同名 Issue（无法安全消歧，视作失败阻断）。
- **保留非阻断业务提示（不落锁、不阻断）**：
  - 父项或 `dependsOn` 实体尚未同步到 Multica；
  - 主仓 PR 尚未登记时暂不同步子仓 PR 关联；
  - `acceptance.html` 包含本地相对路径资源提示。

### 2.3 按动作分化的执行顺序（现有 -> 目标）

覆盖现有全部 8 类会触发 Multica 同步的 CLI 链路：

1. **调整前置（3 类）**：
   - **`change cancel --mode delete` & `topic cancel --mode delete`**：现有为删 Trail/推文档仓/删分支后再删 Multica；改为所有本地与 PR 门禁通过后**先删 Multica Issue**（404 已幂等），成功后再删本地 Trail、发布文档仓及清理远端分支。
   - **`cli status` 自动标 `merged`**：现有为先提交推送文档仓 `merged` 再同步 Multica `done`；改为在文档仓锁内通过一致性/干净度校验后、写入提交 `change.json` 之前**先同步 Multica 为 `done`（并清理受管标签）**；失败则不改文档仓、写锁文件并使当次 `cli status` 以退出码 `1` 失败中止。
   - **`change update --urgency`**：现有在 `beforeCommit` 内先执行 `resetRemoteBranchCas` 再调 Multica；改为先更新/同步 Multica，再执行 `resetRemoteBranchCas`；同时收紧未绑定分支与配置异常分支的 fail-closed + 落锁逻辑。
2. **保持 `beforeCommit` 事务边界（5 类，仅改为失败抛错 + 落锁并依赖既有预提交回滚）**：
   - `doc publish`：本地校验通过后、`git add/commit/push` 前同步 Multica；失败落锁中止，不提交不推送。
   - `change stage --substage`：本地门禁通过后、`git commit/push` 前快路径同步 Multica；失败回滚 `change.json`、落锁中止。
   - `change archive`：本地与 PR 门禁通过后、`moveAndPublishTrail` 提交前同步 Multica；失败自动回滚目录移动/`change.json`/`prototypes.json`、PR 保持 Draft、落锁中止。
   - `change stage`（解归档）：保留 P0-5 先将主/子 PR 退回 Draft 防合入竞态，随后在 `moveAndPublishTrail` 提交前同步 Multica；失败自动回滚目录与 `change.json`、落锁中止。
   - `change rename` & `spike start`：保留在 `beforeCommit` 同步 Multica；失败时既有预提交异常处理自动回滚本地文件、新建空分支（及 worktree）并落锁中止。

### 2.4 文档与契约同步

- 更新代码仓 Specs：[spec.md](file:///home/tiger/workspace/open-folio/docs/project/specs/spec-trail/spec.md)、[cli-io.zh.md](file:///home/tiger/workspace/open-folio/docs/project/specs/spec-trail/cli-io.zh.md)、[cli-help.zh.md](file:///home/tiger/workspace/open-folio/docs/project/specs/spec-trail/cli-help.zh.md)。
- 仅更新 `skills-src/spec-trail/references/setup.md` 与 `setup.zh.md` 中过时的“调用异常仅告警不阻断交付”事实描述（以及 `SKILL.md`/`SKILL.zh.md` 顶部 `--help` 映射如有 `multica` 命令则同步对齐，不在 `SKILL.md` 额外新增极端熔断规则正文）。

### 2.5 明确非目标

- 不为本地草稿写命令（`change create`、`topic create`、`change register-pr` 等原本待 `doc publish` 同步的命令）新增远端 Multica 调用。
- 不改动传话筒弱关联脚本 `relay.mjs link-trail`。
- 不在 `SKILL.md` 中增加针对 Multica 锁文件极端场景的专门防诱导规则（严辞约束集中在 CLI 报错输出）。
- 不新建 Multica Topic，保持独立 Change。

## 3. 技术可行性与实现方向

- **锁文件管理收敛在 `@open-folio/core`**：在 `packages/core/src/multica/` 新增锁文件读写/检查/校验模块，复用现有 `resolvePrimaryWorktreeRoot` 定位主工作区 `.spectrail/`；在 `packages/cli/src/index.ts` 的 `runCli` 入口统一前置校验（紧随 `--help` 和 `version` 之后、仅放行 `multica verify`），确保包括 `hook pre-push` 在内的所有命令零遗漏拦截。
- **同步核心改为抛错 + 落锁**：移除 `packages/core/src/multica/sync.ts` 与 `urgency.ts` 中对 Multica 配置与接口故障的静默吞错降级，统一映射为 `SpecTrailError`（`CONFIG_ERROR` / `PLATFORM_ERROR` / `GATE_FAILED`）并在最外层统一落盘锁文件。
- **最小化侵入重构**：`commitAndPushSingleArchiveMerge` 增加可选 `beforeCommit` 钩子以在文档仓锁内、一致性校验通过后先执行 Multica 同步；`cancel --mode delete` 直接将 `deleteMulticaEntityIssue` 前移至门禁后、删除前；其余事务型命令天然复用现有预提交回滚机制。

## 4. 澄清决策记录

1. **执行顺序按动作分化**：用户指出盲目把 Multica 放最前面在部分动作不合理，确认仅调整 `cancel --mode delete`、`status` 自动标 `merged`、`change update --urgency` 的分支重置顺序，其余保持在 `beforeCommit` 事务边界内。
2. **解锁机制**：采用新增无跳过参数的 `cli multica verify` 实测解锁（真实校验 `multica.json` 与全部已配置项目连通性通过后自动删锁）；不在 `SKILL.md` 增加极端场景规则，仅在 CLI 报错输出中严辞强调禁止跳过。
3. **失败判定口径**：所有 Multica 配置与接口报错（含标签、PR 关联、绑定属性、metadata、父子依赖查询及多条未认领匹配）均判定为失败并落锁阻断；仅保留三类非接口故障的业务提示。
4. **`cli status` 自动合入失败行为**：Multica 同步失败时不翻 `merged`，落锁且当次 `cli status` 以退出码 `1` 报错中止。
5. **多 worktree 锁文件位置**：统一写到主工作区 `<primaryRoot>/.spectrail/`，执行前同时检查主工作区与当前工作区的 `.spectrail/`。
6. **Topic 归属**：不建 Topic，保持独立 Change `multica-sync-fail-closed`。

## 5. 验收标准

1. **未开启 Multica 零回归**：文档仓不存在 `multica.json` 时，所有 CLI 命令行为与当前完全一致，不产生锁文件。
2. **任意 Multica 故障均阻断并落锁**：存在 `multica.json` 时，以下任一故障（`multica.json` 损坏、`multica` CLI 不存在/报错/超时、建单/更新/状态/描述/删单失败、标签/PR 关联/绑定属性/metadata/依赖查询失败、删单或合入按属性回退命中多条未认领 Issue）发生后：
   - 命令返回非零退出码（`1`），输出明确错误与严辞禁止跳过提示；
   - 主工作区 `.spectrail/` 下生成锁文件；
   - 文档仓未产生提交/推送（`doc publish`、`change stage`、`change archive`、`change rename`、`spike start`、`change update --urgency`、`status` 自动合入），临时移动或新建的空分支/worktree 已回滚，PR 未被误转 Ready；
   - `change/topic cancel --mode delete` 未删除本地 Trail、未推送删除且未删除远端分支；
   - `cli status` 自动合入未将 `change.json` 翻为 `merged`。
3. **全局前置拦截无遗漏**：只要主工作区或当前工作区 `.spectrail/` 下存在锁文件，在主工作区或任意 sibling worktree 执行 `status`、`init`、`doc publish`、`change *`、`topic *`、`spike *`、`media *`、`share *`、`hook pre-push` 等均第一时间以退出码 `1` 拒绝执行，输出锁文件路径、原始失败信息及严辞禁止跳过警告；仅 `--help`、`version`、`multica verify` 放行。
4. **实测解锁且无绕过口子**：
   - `cli multica verify` 不接受任何 `--force` / `--skip` 参数；
   - Multica 环境未修复（或 `multica.json` 缺失/非法、任一已配置项目不可访问）时，`cli multica verify` 返回退出码 `1` 且**保留锁文件**；
   - Multica 环境修复后，`cli multica verify` 实测全部已配置项目通过，自动删除锁文件并返回退出码 `0`，随后常规 CLI 命令恢复正常执行。
5. **非接口业务提示不误锁**：父项/`dependsOn` 尚未同步、主仓 PR 未登记暂不挂子仓 PR、`acceptance.html` 含本地相对路径三类场景仍正常完成发布且不生成锁文件。
6. **负向约束**：不得提供任何跳过 Multica 检查或强制忽略锁文件的 CLI 参数；不得因 Multica 失败把未提交的临时状态残留进文档仓或业务分支。
