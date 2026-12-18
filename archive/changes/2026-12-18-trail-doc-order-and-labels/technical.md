# 技术方案：Trail 侧栏文档优先级与中文名配置

## 1. 端到端机制与数据流

```mermaid
flowchart LR
  subgraph Shared["共享纯逻辑 (apps/web/src/lib/trail-doc-rules.ts)"]
    D["DEFAULT_TRAIL_DOC_RULES (3 项)"]
    R["resolveTrailDocRules / orderTrailDocuments / trailDocLabel"]
    V["isValidTrailDocFilename / validateTrailDocRules"]
  end

  subgraph Server["服务端 (apps/web/src/server/)"]
    T["trails.ts: sortTrailDocuments"]
    PS["personal-sessions.ts: updatePreferences"]
    API["PATCH /api/session/preferences"]
  end

  subgraph Client["前端 (apps/web/src/components/)"]
    PC["personal-context.tsx: updatePreferences"]
    TD["trail-detail.tsx: 侧栏与顶栏实时排序/译名"]
    DLG["trail-doc-rules-dialog.tsx: 配置弹窗"]
  end

  D --> T
  R --> T
  V --> PS
  API --> PS
  DLG -->|"保存 rules[] / 恢复默认 null"| PC
  PC -->|"PATCH (带 X-OpenFolio-Revision)"| API
  API -->|"返回权威 preferences"| PC
  PC -->|"更新 session.workspace.preferences"| TD
  R --> TD
  V --> DLG
```

核心链路分三层：
1. **单一真源纯逻辑层（`apps/web/src/lib/trail-doc-rules.ts`）**：统一维护内置 3 项默认规则、校验限制常量、文件名校验、规则列表规范化/去重校验、生效规则解析、文档排序与显示名称解析，供服务端与前端共用，无 Node 专属依赖。
2. **服务端排序与偏好持久化**：
   - `apps/web/src/server/trails.ts` 删除硬编码的 `DOC_PRIORITY` 与 `KIND_SORT_RANK`，统一调用 `orderTrailDocuments(entries, DEFAULT_TRAIL_DOC_RULES)`；
   - `apps/web/src/server/personal-sessions.ts` 在 `preferencesSchema` 扩展按 `repoKey` 索引的可选 `trailDocRules`，并在 `updatePreferences` 中支持按仓库粒度的原子合并与 `null` 删除。
3. **前端实时呈现与配置弹窗**：
   - `apps/web/src/components/trail-detail.tsx` 基于当前 `data.projectId` 与 `personal.session?.workspace?.preferences.trailDocRules` 在渲染期派生排序结果与显示名（不引入镜像 state / `useEffect` 同步）；
   - 「文档」分区标题右侧提供轻量图标按钮，打开 `TrailDocRulesDialog` 编辑并保存，保存成功后以服务端返回的权威 `preferences` 立即刷新侧栏与顶栏当前文档名，无需重建 Git 快照。

## 2. 共享契约、数据模型与兼容性

### 2.1 `apps/web/src/lib/trail-doc-rules.ts` 契约

```ts
export type TrailDocRule = {
  file: string;
  label?: string;
};

export const MAX_TRAIL_DOC_RULES_PER_REPO = 50;
export const MAX_TRAIL_DOC_REPOS = 1000;
export const MAX_TRAIL_DOC_FILENAME_LENGTH = 255;
export const MAX_TRAIL_DOC_LABEL_LENGTH = 60;

export const DEFAULT_TRAIL_DOC_RULES: readonly TrailDocRule[] = [
  { file: "summary.md", label: "决策摘要" },
  { file: "acceptance.html", label: "验收报告" },
  { file: "acceptance.md", label: "验收结论" },
];
```

- **`isValidTrailDocFilename(raw: string): boolean`**：
  - `trimmed = raw.trim()` 非空、长度 `<= 255`、不含控制字符 `/[\x00-\x1f\x7f]/`、不含 `/` 或 `\`、不为 `.` 或 `..`。
- **`validateTrailDocRules(rows: readonly { file: string; label?: string }[])`**：
  - 返回 `{ ok: true; rules: TrailDocRule[] } | { ok: false; error: string; rowIndex?: number }`；
  - 校验条数 `<= 50`，每行 `file` 去除首尾空白后满足 `isValidTrailDocFilename` 且列表内不可重复（精确大小写匹配，与 Git `relPath` 一致）；
  - `label` 去除首尾空白后若为空则省略该字段；非空时校验长度 `<= 60` 且不含控制字符。
- **`resolveTrailDocRules(byRepo: Record<string, TrailDocRule[]> | undefined, repoKey: string | undefined)`**：
  - 返回 `{ rules: readonly TrailDocRule[]; isCustom: boolean }`；
  - **关键不变量**：仅用 `Object.prototype.hasOwnProperty.call(byRepo, repoKey)` 判断是否存在仓库级覆盖。当某仓库显式保存空数组 `[]` 时，返回 `{ rules: [], isCustom: true }`（全部文档按原文件名排序），绝不误回退为 `DEFAULT_TRAIL_DOC_RULES`；仅当该 `repoKey` 不存在时返回 `{ rules: DEFAULT_TRAIL_DOC_RULES, isCustom: false }`。
- **`orderTrailDocuments<T extends { relPath: string }>(entries: readonly T[], rules: readonly TrailDocRule[]): T[]`**：
  - 按 `rules` 索引置顶；均未命中时直接执行 `a.relPath.localeCompare(b.relPath)`，彻底移除 `KIND_SORT_RANK` 文件类型分组。
- **`trailDocLabel(relPath: string, rules: readonly TrailDocRule[]): { label: string; isMapped: boolean }`**：
  - 命中规则且 `rule.label` 非空时返回 `{ label: rule.label, isMapped: true }`；否则返回 `{ label: relPath, isMapped: false }`。

### 2.2 持久化 Schema 与 PATCH 语义（`apps/web/src/server/personal-sessions.ts`）

- **单条与列表 Schema（`trailDocRuleSchema` / `trailDocRulesListSchema`）**：
  - `trailDocRuleSchema`：严格对象 `z.object({ file: z.string(), label: z.string().optional() }).strict()`；
  - `trailDocRulesListSchema`：`z.array(trailDocRuleSchema).max(MAX_TRAIL_DOC_RULES_PER_REPO)`，通过 `superRefine` + `transform` 复用 `validateTrailDocRules` 校验并规范化（强制去除首尾空白、合法单层文件名、不含 `/` `\` `.` `..` 及控制字符、列表内 `file` 精确去重、`label` 空白省略且长度 `<= 60` 无控制字符），前后端校验口径完全一致。
- **落盘 Schema（`preferencesSchema`，用于 `personal/state.json` 校验）**：
  - 新增可选字段：
    ```ts
    trailDocRules: z
      .record(z.string().regex(/^[a-f0-9]{64}$/), trailDocRulesListSchema)
      .refine((v) => Object.keys(v).length <= MAX_TRAIL_DOC_REPOS)
      .optional(),
    ```
  - 历史 `personal/state.json` 缺少 `trailDocRules` 时完全向后兼容，无需数据迁移。
- **接口输入 Schema（`preferencesPatchSchema`，用于 `PATCH /api/session/preferences`）**：
  - 复用 `preferencesSchema` 其余字段，`trailDocRules` 允许每个 `repoKey` 对应 `trailDocRulesListSchema.nullable()`：
    - 传入 `TrailDocRule[]`（含 `[]`）：设置/替换该仓库的自定义规则；
    - 传入 `null`：删除该仓库的自定义覆盖（恢复内置默认）。
  - 在 `updatePreferences` 文件锁内对 `w.preferences.trailDocRules` 做按 `repoKey` 的原子合并，合并后校验总仓库键数 `<= MAX_TRAIL_DOC_REPOS`（超限返回 `400 INVALID_PARAMETER`）；若删除后映射表为空，则移除 `w.preferences.trailDocRules` 键以保持 `state.json` 整洁（按单仓库增量 PATCH 亦可确保请求体远低于 `readPersonalBody` 的 16 KiB 上限）。
- **导出类型**：导出 `WorkspacePreferencesPatch` 供 `personal-context.tsx` 使用，保持前后端契约一致。

### 2.3 前端状态流与交互设计

- **`apps/web/src/components/personal-context.tsx`**：
  - `updatePreferences(patch: WorkspacePreferencesPatch): Promise<WorkspacePreferences | undefined>` 改为读取 `PATCH /api/session/preferences` 返回的 `{ preferences }` 作为权威状态写入 `snapshot.current` 与 `setSession` 并返回该对象；若调用时 `!snapshot.current?.workspace` 则返回 `undefined`（保持 `railCollapsed` 等静默偏好兼容，交互弹窗则将 `!saved` 视为保存失败并提示，避免静默误报成功）；
  - 当服务端返回 `SESSION_CHANGED` 或 `WORKSPACE_CHANGED`（HTTP 409）时，调用非显式 **`await recover()`**（避免 `recover(true)` 清空 `session` 导致整页卸载并销毁弹窗草稿），随后**继续抛出错误**，使弹窗保留当前草稿并展示重试提示（已核查现有后台偏好调用方均带有 `.catch(...)` 处理）。
- **`apps/web/src/components/reader.tsx`**：
  - 在 `closePaneForLink` 中补充非导航动作选择器（`button[data-pane-action]`）：点击时关闭移动端/收起态的目录 `Popover`（`setSwitcherOpen(false)`），但不将 `paneNavigated.current` 置为 `true`，并通过 ref 标记让 `PopoverContent` 的 `finalFocus` 返回 `false`，避免 Popover 滞留在 `z-50` 弹窗之后或与 `Dialog` 争夺焦点。
- **`apps/web/src/components/trail-detail.tsx`**：
  - 从 `usePersonal()` 与 `useWorkspace()` 获取 `preferences.trailDocRules` 与 `data.projectId`，用 `useMemo` 派生 `{ rules, isCustom }` 与 `orderedDocuments`；
  - 左侧「文档」分区标题在 `trail.documents.length > 0` 时渲染为 `flex items-center justify-between` 行：左侧为 `文档`，右侧在 `personal.connection && data.projectId` 就绪时展示轻量 `Button`（`variant="ghost"`, `size="icon-xs"`, `data-pane-action=""`, `SlidersHorizontal` 图标 + `<Tooltip>`「配置文档排序与名称」）；
  - `TrailDocRulesDialog` 必须作为 `<Reader>` 的**同级兄弟节点**条件挂载（严禁放进 `pane` 内部，避免 `<aside>` 与移动端 `Popover` 双份挂载冲突）；
  - `PaneDocButton`：
    - `isMapped === true` 时，使用常规 `<Tooltip>` 包裹按钮，`<TooltipContent side="right">` 展示 `${label} · ${relPath}`（短中文名不会触发 `OverflowTooltip` 溢出条件，且显式 `side="right"` 避免默认 `"bottom"` 遮挡下一行侧栏项）；
    - `isMapped === false` 时，沿用 `<OverflowTooltip label={relPath} />`；
  - 顶栏当前文档标题 `currentLabel`（在移动端/收起态顶栏展示）：选中第一层文档时展示 `trailDocLabel(selectedDocEntry.relPath, rules).label`；URL `?tdoc=<relPath>` 始终保持原始文件名不变。
- **`apps/web/src/components/trail-doc-rules-dialog.tsx`**（新增独立内聚组件）：
  - 仅在弹窗打开时挂载，挂载时以当前生效的 `rules` 初始化带稳定递增 `id` 的草稿行（不以数组索引作 React `key`，无需 `useEffect` 同步）；
  - 复用 `@open-folio/ui` `Dialog`、`Button`、`Input`、`Alert`、`Tooltip`、`Spinner`，`DialogContent` 宽度设为 `w-[min(560px,calc(100vw-2rem))]`，在 `<= 560px` 窄屏下每行自动折行适配，确保 `390px` 移动端零横向溢出；
  - 弹窗头部展示当前仓库名及状态提示（使用内置默认 / 已为当前仓库自定义）；
  - 列表区支持编辑「文件名」与「显示名称（可选）」、上移（首行禁用）、下移（末行禁用）、删除；当列表为空（0 条）时显示清晰空态提示，允许显式保存空数组；
  - 「添加规则」按钮在达到 50 条上限时禁用，新增后自动聚焦新行文件名输入框；
  - 底部操作栏：
    - 左侧（仅 `isCustom === true` 时显示）：「恢复默认」按钮（调用 `updatePreferences({ trailDocRules: { [repoKey]: null } })`，成功后关闭弹窗并 `notice("已恢复默认文档排序")`）；
    - 右侧：「取消」+「保存」（点击保存先执行 `validateTrailDocRules`，失败时在弹窗内展示 `Alert` 并定位错误；通过后调用 `updatePreferences({ trailDocRules: { [repoKey]: normalizedRules } })`，成功后关闭弹窗并 `notice("已保存文档排序配置")`）。

## 3. 失败路径、并发与恢复

- **非法输入阻断**：前后端共用同一文件名与去重规则；客户端先拦截展示明确中文原因（如「第 2 行文件名不能为空」「文件名不能包含 `/` 或 `..`」「存在重复文件名 `summary.md`」），服务端 `preferencesPatchSchema` 二次兜底返回 `400 INVALID_PARAMETER`。
- **多标签并发编辑不同仓库**：服务端锁内按 `repoKey` 粒度合并 `trailDocRules`，A 标签保存仓库 A 不会覆盖 B 标签刚保存的仓库 B 规则。
- **会话变更 / Token 切换冲突**：遇 `409 SESSION_CHANGED` 时，弹窗保留当前草稿并展示重试提示，后台非显式 `recover()` 刷新会话以便重试；遇 `409 WORKSPACE_CHANGED` 或路由切换至其他仓库时，按 `(connectionId, repoKey)` 作用域自动关闭旧工作区/旧仓库弹窗并通过顶层 `notice(...)` 明确提示失败原因，杜绝僵尸重弹与跨仓误写。
- **异步卸载保护**：弹窗关闭或组件卸载时通过 ref/cancelled 守卫忽略过期异步回调，提交期间禁用表单操作按钮防重复提交。
- **恢复路径**：任一仓库的自定义覆盖均可通过弹窗「恢复默认」一键删除，回到内置 3 项默认规则。

## 4. 关键权衡

- **按仓库原子 PATCH（`Record<repoKey, TrailDocRule[] | null>`） vs 全量替换 Map**：后者实现略少几行，但多标签同时改不同仓库会互相覆盖；前者仅多一个 `preferencesPatchSchema` 与 10 行合并逻辑，既杜绝并发覆盖又保证磁盘 `state.json` 不落 `null` 与空对象。
- **有译名行使用常规 `Tooltip` vs 统一 `OverflowTooltip`**：`OverflowTooltip` 仅在文本发生截断溢出时弹出，4 字中文译名永不溢出，会导致用户无法悬停确认真实文件名；按 `isMapped` 分流完美解决该问题且不增加未映射文件的多余提示。
- **「恢复默认」直接生效并关闭 vs 仅重置表单草稿**：仅重置草稿再保存会把默认 3 项写死为该仓库的自定义副本，导致后续无法自动继承默认规则且多一步操作；仅在 `isCustom` 为真时直接清除覆盖并关闭，语义单一明确。

## 5. 验证策略

- **核心自动化测试（精简融入既有测试套件，遵循 `preferences.md`）**：
  1. `apps/web/test/trails-index.test.ts`：补充核心契约断言，覆盖内置默认 3 项排序（`summary.md` → `acceptance.html` → `acceptance.md` → 其余按原文件名排序且不再按类型分组）、`resolveTrailDocRules` 的空数组 `[]` 显式覆盖不回退、非法文件名/路径穿越/重复项校验；
  2. `apps/web/test/sessions-provider.test.ts`：补充持久化与并发边界用例，覆盖 `updatePreferences` 按仓库原子合并（修改仓库 A 不覆盖仓库 B）、传 `null` 删除覆盖并在清空后移除空 Map、拒绝非法文件名/重复文件名/超限条目、以及历史无 `trailDocRules` 的 `state.json` 兼容加载。
- **静态检查与构建**：`pnpm typecheck`、`pnpm test`、`pnpm --filter @open-folio/web build`。
- **独立双轨验收**：
  - 通用白盒代码评审 + 前端专项代码评审并行审计；
  - 独立黑盒验收 subagent 在真实运行中的生产构建实例上通过 Chrome 验证全部 5 条 AC（默认 3 项顺序与译名/侧栏 Tooltip/URL 及收起态或移动端 `currentLabel`、增删调序保存与刷新持久化、按仓库隔离、恢复默认、空列表/非法输入阻断，以及 1440px 桌面端、390px 移动端 Popover→Dialog 联动与深色模式外观），产出 `acceptance.html`。
