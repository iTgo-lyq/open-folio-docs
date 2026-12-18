# 需求文档：Trail 侧栏文档优先级与中文名配置

## 目标与背景

在 OpenFolio 工作台查看 Trail 详情时，常态下人真正主动阅读的核心过程产物主要是决策摘要与验收报告（`summary.md`、`acceptance.html`、`acceptance.md`），其余文档（如 `requirement.md`、`technical.md`、`plan.md` 等）多为 Agent 协作契约或按需溯源材料。

当前左侧「文档」列表硬编码了固定排序（将 `requirement.md`/`technical.md`/`plan.md` 排在验收报告之前，且其余文件按文件类型再按名称分组），且仅展示原始英文文件名。本次优化调整默认排序并新增按仓库隔离的可视化配置入口，让不同代码仓库可按需自定义高优置顶文件与可选固定中文名称。

## 范围、行为变化与非目标

### 行为变化（当前 → 目标）

1. **内置默认排序与译名规则**
   - **当前**：`apps/web/src/server/trails.ts` 硬编码按 Trail 类型区分的 `DOC_PRIORITY`（Change 为 `summary.md → requirement.md → technical.md → plan.md → acceptance.md → acceptance.html → ...`），其余文件先按 `KIND_SORT_RANK` 再按 `relPath` 排序；侧栏直接显示 `relPath`。
   - **目标**：全类型统一精简内置默认高优列表，仅包含 3 项：
     1. `summary.md` → `决策摘要`
     2. `acceptance.html` → `验收报告`
     3. `acceptance.md` → `验收结论`
   - 其余未命中高优列表的文件去掉 `KIND_SORT_RANK` 类型分组，一律按原始文件名 `relPath` 字典序排列并显示原始文件名。服务端默认排序与前端默认展示对齐同一套规则。

2. **按仓库隔离的个人配置持久化**
   - **当前**：不支持用户自定义 Trail 侧栏排序与显示名称。
   - **目标**：在 `workspace.preferences`（`OPENFOLIO_DATA_DIR/personal/state.json`，复用现有 `POST /api/session/preferences`）中新增按仓库稳定键（`repoKey`）隔离的可选配置映射；每个仓库保存一个有序规则列表（每项含必填 `file` 文件名与可选 `label` 显示名称）。
   - 未为当前仓库配置自定义规则时，自动沿用内置 3 项默认规则；用户点击「恢复默认」时清除当前仓库覆盖项。配置随当前登录账号跨设备同步。

3. **Trail 详情侧栏配置入口与展示**
   - **入口**：在 Trail 详情左侧栏「文档」分区标题右侧新增轻量图标按钮（悬浮提示「配置文档排序与名称」），点击打开配置弹窗。
   - **配置弹窗能力**：
     - 展示当前仓库生效的有序高优文件列表（首次打开未自定义时预填内置 3 项默认值方便直接微调）；
     - 每行支持编辑文件名、可选显示名称（留空则显示原文件名），支持上移/下移调序、删除单行；
     - 支持新增规则行与一键「恢复默认」；
     - 基础输入校验：文件名去除首尾空白后非空、不能含 `/` 或 `..`（仅针对第一层文件名）、列表内文件名不可重复，校验不通过时给出明确错误提示并阻止保存；
     - 保存成功后通过 `/api/session/preferences` 持久化，侧栏排序、显示名称与顶栏当前文档标题立即生效，无需刷新 Git 快照。
   - **展示与链接稳定性**：
     - 命中规则且填写了非空 `label` 时，侧栏与顶栏当前文档名展示该中文名称，鼠标悬浮 Tooltip 仍包含原始文件名（如 `决策摘要 · summary.md` 或保留原文件名），防止定位歧义；
     - URL 查询参数 `?tdoc=<relPath>` 始终保持原始文件名不变，不影响已有书签与链接。

### 明确非目标（Non-Goals）

- 不修改 `.spectrail/workflow.json`、`packages/core` 或 SpecTrail CLI。
- 不在内置默认列表中添加除上述 3 项以外的其他文件（如 `overview.md`、`notes.md`、`requirement.md`、`technical.md`、`plan.md`）。
- 不拆分侧栏「主文档 / 过程文档」二级分组，不改动 Trail 概览页结构与目录扫描边界（仍仅扫描第一层文件）。
- 不做团队级共享写回或跨账号下发（OpenFolio 为只读工作台，配置归个人账号偏好）。

## 技术可行性与实现思路

- **数据模型与校验**：在 `apps/web/src/lib/` 抽离共享的默认规则常量与排序/显示名解析纯函数，供服务端与前端共用；在 `apps/web/src/server/personal-sessions.ts` 的 `preferencesSchema` 增加可选的按 `repoKey` 索引的配置字段（完全向后兼容已有 `personal/state.json`，限制单仓条目数与总仓库数上限防膨胀）。
- **服务端对齐**：`apps/web/src/server/trails.ts` 的 `sortTrailDocuments` 改为使用同一内置 3 项优先级 + 剩余文件纯 `relPath.localeCompare` 排序（删除 `KIND_SORT_RANK`），使冷启动与无个人偏好场景（如未来只读分享）开箱即保持一致顺序。
- **前端渲染与弹窗**：`apps/web/src/components/trail-detail.tsx` 读取当前仓库有效规则（自定义优先，否则内置默认）实时计算排序后的文档列表与显示名；点击「文档」标题旁按钮打开基于 `@open-folio/ui` `Dialog` 的配置弹层，保存时调用 `personal.savePreferences`（沿用现有 `X-OpenFolio-Revision` 并发保护）。
- **Specs 同步**：归档前同步更新 `docs/project/specs/workbench/trails-tracking/spec.md` 与 `docs/project/specs/workbench/spec.md`（若涉及偏好边界说明）。

## 澄清决策记录

1. **配置入口与存储方式**：采用工作台内可视化配置入口，持久化在个人账号 `workspace.preferences`（复用 `/api/session/preferences`），不改动 `workflow.json` 或 `config.json`。
2. **「工作区」粒度**：按单个代码仓库（`repoKey`）隔离，未配置时回退内置默认规则。
3. **内置默认列表**：严格仅内置 3 项：`summary.md`（决策摘要）→ `acceptance.html`（验收报告）→ `acceptance.md`（验收结论），不额外添加 `overview.md`、`notes.md` 或过程文档；其余文件统一按原文件名排序。
4. **入口位置与交互**：放在 Trail 详情左侧「文档」标题旁轻量图标按钮，弹窗内单列表维护「文件名 + 可选显示名 + 上下调序 + 增删 + 恢复默认」。
5. **Change 归属**：新建独立 Change `trail-doc-order-and-labels`，关联现有 Topic `openfolio-service`。

## 验收标准

1. **默认排序与译名（无自定义配置）**
   - 前置：打开任意包含 `summary.md`、`acceptance.html`、`acceptance.md`、`plan.md`、`requirement.md`、`technical.md` 的 Change Trail，当前仓库未保存过自定义规则。
   - 预期：左侧「文档」顺序严格为「决策摘要」→「验收报告」→「验收结论」→ `plan.md` → `requirement.md` → `technical.md`（剩余文件纯按原文件名排序，不再按 markdown/html/json 类型分组）；选中「决策摘要」时顶栏当前文档名显示「决策摘要」，URL 仍为 `?tdoc=summary.md`，侧栏悬浮 Tooltip 可见 `summary.md`。
2. **新增、编辑、排序与可选显示名**
   - 前置：点击侧栏「文档」标题旁配置按钮打开弹窗。
   - 动作：新增一条 `technical.md`（显示名填「技术方案」）、一条 `plan.md`（显示名留空），将 `acceptance.md` 上移到 `acceptance.html` 之前，保存。
   - 预期：弹窗关闭后侧栏立即更新顺序为「决策摘要」→「验收结论」→「验收报告」→「技术方案」→ `plan.md` → `requirement.md`；刷新整个页面后自定义排序与名称仍持久保留。
3. **按仓库隔离**
   - 前置：已在仓库 A 保存自定义排序规则。
   - 动作：切换到仓库 B 查看 Trail 详情。
   - 预期：仓库 B 不受仓库 A 规则影响，仍使用内置 3 项默认规则（或仓库 B 自身规则）。
4. **恢复默认**
   - 前置：仓库 A 已有自定义配置。
   - 动作：打开配置弹窗点击「恢复默认」并保存（或直接生效）。
   - 预期：仓库 A 的自定义覆盖被清除，侧栏立即恢复为内置 3 项默认排序与译名，刷新后保持默认态。
5. **边界与负向约束**
   - 输入空文件名、含 `/` 或 `..` 的路径、或重复文件名时，客户端拦截保存并展示清晰提示，不写入非法数据；服务端 `preferencesSchema` 同样拒绝非法结构并返回 `400`。
   - 列表清空保存（0 条高优规则）时，所有文档均按原始文件名排序并显示原始文件名，不回退误覆盖。
   - 不影响已有未配置该字段的历史 `personal/state.json` 读取与会话恢复；不破坏 `?tdoc=<relPath>` 深链与移动端点选抽屉展示。
