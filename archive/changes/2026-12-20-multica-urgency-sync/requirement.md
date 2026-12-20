# 需求说明：同步 Change 优先级（urgency）到 Multica

## 目标与背景

将 SpecTrail `Change` 的 `urgency`（优先级）与 Multica 原生 `priority` 字段双向同步：常规同步时若发现 Multica 与文档库已不一致，以 Multica 为准静默回写文档库，避免覆盖人工在看板上的调整；主动通过 CLI 修改优先级时先检测两边差异，不一致时返回警告并支持 `--force` 强制覆盖。

## 范围、行为变更与不做边界

### 1. 字段映射（5 态 1:1 双向无损映射）

| SpecTrail `change.json` (`urgency`) | Multica 原生 `priority` | 双向规则 |
| --- | --- | --- |
| `urgent` | `urgent` | 同名直通 |
| `high` | `high` | 同名直通 |
| `normal` | `medium` | 固定双向映射 |
| `low` | `low` | 同名直通 |
| 缺省（未设置 `urgency`） | `none` | Multica 为 `none` 时删除 `change.json` 的 `urgency` 字段 |

### 2. 首次建单同步（`!remote`）

- **现状 -> 目标**：创建 Multica Issue 时当前不传 `--priority` -> 若 `change.json` 已设置 `urgency`，通过 `--priority` 写入对应 Multica 值；未设置时不传（平台默认为 `none`）。

### 3. 常规同步静默回写（已有远端 Issue）

- **现状 -> 目标**：常规同步目前为纯单向（文档库 -> Multica），不读写 `priority` -> 在现有写/发布同步点（`doc publish`、`change stage` 含 `substage` 快路径、`change archive`、`change rename`、解归档回流）同步活跃或待归档 Change 时，若检测到 `remote.priority` 映射后的值与本地 `change.json` 的 `urgency` 不一致：
  - **以 Multica 为准静默更新 `change.json`**（设置对应枚举或删除 `urgency`），并纳入本次原子提交推送；
  - **不向 Multica 反向覆盖优先级**。
- **历史只读保护**：对已终结的归档 Change（`status` 为 `merged` 或 `cancelled`）不做回写，保持历史档案只读。

### 4. 主动 CLI 更新与冲突拦截（`cli change update --urgency`）

- **现状 -> 目标**：`cli change update --urgency` 当前仅修改本地 `change.json`，不联网、不提交 -> 行为调整如下：
  - **未配置 / 未绑定时保持原行为**：若未配置 `multica.json`、未启用 `projects.change`，或当前 Change 尚未绑定任何 Multica Issue（无 `multica.id` 且按绑定属性查不到），仅本地更新 `change.json`，不自动推送。
  - **已绑定且显式传入 `--urgency`（含传 `""` 清空）时**：先实时拉取 Multica 当前 `priority` 并与**修改前本地旧值**比对：
    - **已不一致且未传 `--force`**：拒绝修改本地与远端，返回非零退出码（`GATE_FAILED`）与明确警告（列出文档库当前值与 Multica 远端当前值），引导加 `--force` 强制以本次 CLI 参数覆盖 Multica，或执行 `doc publish` 接受 Multica 当前值。
    - **一致，或传入 `--force`**：立即通过 `multica issue update --priority <val> --no-start` 更新 Multica，并将更新后的 `change.json`（及同次 `update` 涉及的关联 JSON，如有）自动定向提交推送至文档仓（复用 `change stage --substage` 模式）。
    - **网络/认证不可达**：返回明确的可重试报错并中止（不悄悄仅改本地，防止下次 `doc publish` 被远端静默覆盖导致改动静默丢失）。

### 5. 接入文档更新（`setup.md` / `setup.zh.md`）

- 无需在 Multica 预建优先级标签，也无需在 `multica.json` 新增配置项。
- 在「开启看板卡片属性显示」建议中补充勾选 **Priority**，并更新同步机制说明（含 `urgency` ↔ `priority` 双向规则与冲突拦截）。

### 6. 不做边界（Non-Goals）

- 不同步 `types` 标签；
- 不扩展 `Topic` / `Spike` 的优先级字段；
- 不在 `cli status` 中拉取活跃 Change 的 Multica 优先级或执行静默回写；
- 不使用预建 Label 承载优先级，不新增顶层 CLI 命令，不新增 `multica.json` 配置字段；
- 不改写 OpenFolio Web 端 schema（`change.json` 仍沿用既有 `urgency` 字段）。

## 技术可行性与实现思路

- 复用 `packages/core/src/multica/client.ts`：`MulticaIssueDto` 补充解析 `priority`，`createMulticaIssue` / `updateMulticaIssueFields` 支持透传 `--priority`。
- 复用 `packages/core/src/multica/sync.ts`：`syncSingleEntity` 与 `syncMulticaChangeStatusFastPath` 补齐建单透传 `priority` 与已有单静默回写 `change.json`（纳入 `modifiedPaths` 同次提交）。
- 复用 `packages/cli/src/commands/change/update.ts` 与 `change stage --substage` 的定向提交推送模式（`publishDocScopes` + `explicitPathPrefixes` + 未提交失败回滚），所有 Multica 写操作继续携带 `--no-start` 防循环唤醒。
- 无需引入「上次同步基线快照」状态或第三方依赖。

## 已确认的澄清决策

1. **同步字段**：仅同步 `Change.urgency`，不涉及 `types`，不扩展到 `Topic` / `Spike`（用户确认）。
2. **载体形态**：映射为 Multica 原生 `priority` 字段（5 态 1:1 映射），不预建 Label、不增配 `multica.json`（用户确认）。
3. **缺省语义**：未设置 `urgency` ↔ Multica `none`；远端清空优先级时静默删除 `change.json` 的 `urgency`（用户确认 Q3=A）。
4. **主动更新与冲突判定**：`cli change update --urgency` 即时核对远端当前值与本地旧值——不一致默认警告拦截并支持 `--force`，一致或 `--force` 则即时更新 Multica 并自动定向提交推送 `change.json`（用户确认）。
5. **静默回写触发点**：仅现有写/发布同步点（`doc publish`、`change stage`、`change archive`、`change rename`、解归档回流）回写，`cli status` 保持只读不参与（用户确认 Q2=A）。
6. **组织方式**：作为独立 Change `multica-urgency-sync` 推进，不新建 Multica Topic（用户确认）。

## 验收标准

- **建单透传**：未绑定 Change（`urgency: "high"` / `urgency: "normal"` / 未设置）执行 `doc publish` -> 新建 Multica Issue 的 `priority` 分别为 `high` / `medium` / `none`。
- **常规同步静默回写（设置与清空）**：已绑定活跃 Change（本地 `urgency: "normal"`）在 Multica 侧手动改为 `urgent` 后执行 `doc publish`（或 `change stage --substage agent` / `change archive`）-> 本地 `change.json` 静默更新为 `urgency: "urgent"` 并纳入同次提交推送，Multica 保持 `urgent`；远端手动清空为 `none` 后再次同步 -> `change.json` 中 `urgency` 字段被静默删除并提交。
- **主动更新（一致时即时同步推送）**：已绑定 Change 本地与远端均为 `normal`/`medium`，执行 `cli change update --urgency urgent` -> Multica `priority` 即时更新为 `urgent`（带 `--no-start`），本地 `change.json` 更新并自动定向提交推送。
- **主动更新（不一致且无 `--force` 拦截）**：本地为 `normal`、远端已被人工改为 `urgent`，执行 `cli change update --urgency high` -> 返回非零退出码（`GATE_FAILED`）及明确警告（含两边当前值及 `--force` / `doc publish` 引导），本地 `change.json` 与 Multica 均未被修改。
- **主动更新（不一致但带 `--force` 覆盖）**：同上前提下执行 `cli change update --urgency high --force` -> Multica 强制更新为 `high`（带 `--no-start`），本地 `change.json` 更新为 `high` 并自动定向提交推送。
- **未配置 / 未绑定零回归**：未配置 `multica.json` 或未绑定 Issue 的 Change 执行 `cli change update --urgency high` -> 仅本地更新 `change.json`，不触发报错或自动推送。
- **Multica 不可达防护**：已绑定 Change 执行 `cli change update --urgency high` 但 Multica 网络/认证失败 -> 返回明确可重试报错并中止，不修改本地 `change.json`（防下次同步静默丢失）。
- **负向约束**：同步过程不修改 `types` 或人工标签；`cli status` 不拉取活跃 Change 的 `priority` 也不做回写；所有 Multica 更新命令均带 `--no-start`；已 `merged` / `cancelled` 的归档 Change 不做回写。

## 证据、冲突与参考

- **已核验事实**：通过 `multica 0.1.49` native 二进制与 BOE `folio-test` 真实接口实测确认，Multica 原生 `priority` 枚举为 `urgent` / `high` / `medium` / `low` / `none`，未指定时接口返回 `"priority": "none"`；`issue create` 与 `issue update` 均支持 `--priority`，且 `issue update` 支持 `--no-start`。
- **与旧决策差异**：前序 Change `2026-12-19-multica-issue-sync` 为纯单向同步（文档库 -> Multica）且仅同步状态/受管标签；本 Change 在 `urgency` ↔ `priority` 上引入受控双向语义（常规同步以 Multica 为准静默回写，主动 CLI 更新即时校验并支持 `--force`）。
