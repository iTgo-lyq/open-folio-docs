# 实施计划：Trail 侧栏文档优先级与中文名配置

对应需求：[requirement.md](./requirement.md) · 技术方案：[technical.md](./technical.md)

## 交付目标

将 Trail 详情侧栏默认文档优先级收敛为 3 项固定规则（`summary.md` → `acceptance.html` → `acceptance.md`，其余纯按文件名排序），并提供按仓库隔离的可视化配置弹窗与个人偏好持久化能力。

## 任务切片

### T1：共享规则模块、服务端默认排序对齐与个人偏好按仓库持久化

- **交付成果**：
  - 新增 `apps/web/src/lib/trail-doc-rules.ts`，实现内置 3 项默认规则常量、文件名与规则列表校验、`resolveTrailDocRules`、`orderTrailDocuments`、`trailDocLabel`；
  - 更新 `apps/web/src/server/trails.ts`，移除硬编码 `DOC_PRIORITY` 与 `KIND_SORT_RANK`，统一复用 `orderTrailDocuments(..., DEFAULT_TRAIL_DOC_RULES)`；
  - 更新 `apps/web/src/server/personal-sessions.ts`，在 `preferencesSchema` 与 `preferencesPatchSchema` 中扩展按 `repoKey` 隔离的 `trailDocRules`（`trailDocRulesListSchema` 复用 `validateTrailDocRules` 严格校验与规范化，支持 `TrailDocRule[] | null` 锁内原子合并与空 Map 清理），并导出 `WorkspacePreferencesPatch`；
  - 更新 `apps/web/src/components/personal-context.tsx`，使 `updatePreferences` 返回服务端权威 `preferences`（`Promise<WorkspacePreferences | undefined>`），并在 `SESSION_CHANGED` / `WORKSPACE_CHANGED` 时调用非显式 `await recover()` 后继续抛错，保留弹窗草稿；
  - 在既有 `apps/web/test/trails-index.test.ts` 与 `apps/web/test/sessions-provider.test.ts` 补充核心跨模块与持久化边界断言。
- **验证标准**：
  - `pnpm typecheck` 与 `pnpm --filter @open-folio/web test` 全绿通过，覆盖 3 项默认排序、移除类型分组、显式 `[]` 不回退、多仓库合并互不覆盖、`null` 删除与非法输入拒绝。

### T2：Trail 详情侧栏实时排序/中文名展示与可视化配置弹窗

- **交付成果**：
  - 新增 `apps/web/src/components/trail-doc-rules-dialog.tsx`，基于 `@open-folio/ui` 实现当前仓库高优文档排序与可选显示名配置弹窗（支持增删、上下调序、空列表保存、输入校验、恢复默认、非静默失败处理、桌面与 390px 移动端及深色主题适配）；
  - 更新 `apps/web/src/components/reader.tsx`，在 `closePaneForLink` 中支持 `button[data-pane-action]` 关闭移动端/收起态目录 `Popover` 且不抢占焦点，确保弹窗平滑打开；
  - 更新 `apps/web/src/components/trail-detail.tsx`，在「文档」分区标题右侧接入带 `data-pane-action` 的轻量配置按钮并将 `TrailDocRulesDialog` 挂载为 `<Reader>` 同级节点，侧栏列表与顶栏当前文档名实时应用生效规则（已映射文件通过 `Tooltip side="right"` 展示 `${label} · ${relPath}`，未映射文件沿用 `OverflowTooltip`，URL `?tdoc` 保持原文件名）；
  - 同步更新 `docs/project/specs/workbench/trails-tracking/spec.md`（归档前核对一致）。
- **验证标准**：
  - `pnpm typecheck`、`pnpm test`、`pnpm --filter @open-folio/web build` 全部通过；
  - 完成独立白盒代码评审 + 前端专项代码评审闭环，以及独立黑盒浏览器验收（覆盖全部 5 条 AC、移动端 390px 与深色模式，产出 `acceptance.html` 与 `acceptance.md`）。

## 端到端验收

按 `T1 -> T2` 顺序执行并保持每次提交可运行；全部任务完成后在生产模式构建实例上完成独立白盒评审、前端专项评审与黑盒浏览器验收，汇总证据至 `acceptance.md` 与 `acceptance.html` 后交付人工验收。
