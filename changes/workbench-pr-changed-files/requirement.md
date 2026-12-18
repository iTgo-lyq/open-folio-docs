# 需求与设计说明：工作台 PR 统计统一展示紧凑变更文件数

## 背景与目标

工作台目前已拉取并缓存 GitHub PR 的 `changedFiles` 字段，但仅在 Trail 详情页主 PR 卡直接展示 `N 个文件`，而在列表、看板、归档、Topic 批次 PR 及详情页历史 PR 行仅展示增减行数（`+X -Y`），文件数需鼠标悬停才能看到。

本次优化在所有展示 PR 增减行数的位置统一直接呈现变更文件数，并在紧凑场景采用「图标 + 数字」样式，方便一眼评估变更规模而不挤占卡片与列表空间。

## 变更范围与交互规范

1. **展示范围（全覆盖）**：
   - `apps/web/src/components/pr-diff-stats.tsx`：将 `PrDiffStats` 的 `showFiles?: boolean` 替换为显式变体 `variant?: "compact" | "detailed"`（默认 `"compact"`），两类变体在 `changedFiles !== undefined` 时均直接渲染文件数：
     - `compact`（默认）：`text-[11px] leading-none`，文件数以 `text-muted-foreground` 包裹 `Files` 图标（`size-[11px] shrink-0`，`aria-hidden="true"`）与等宽数字（`inline-flex items-center gap-[3px] font-mono tabular-nums text-muted-foreground`），数字与 `+X -Y` 均通过 `[text-box:trim-both_cap_alphabetic]` 与图标和相邻徽章实现光学垂直居中对齐，外层 `gap-1.5`，行数内部 `gap-1`。
     - `detailed`：`items-baseline gap-2.5 text-xs leading-none`，保留 `N 个文件` 文字（`tabular-nums text-muted-foreground`）+ `+X -Y` 样式，用于空间充裕的 Trail 详情页主 PR 卡。
   - `apps/web/src/components/trails-directory.tsx`（`PrPill`）：复用默认 `compact` 变体，自动覆盖关联视图活跃/已结束 Change 行、Topic 批次 PR、4 阶段看板卡片及历史归档列表。
   - `apps/web/src/components/trail-detail.tsx`：
     - 主 PR 卡（`PullRequestCard`）：切换为 `<PrDiffStats pr={pr} variant="detailed" />`。
     - 历史 PR 行（`previousPrs`）：复用默认 `compact` 变体。
   - `docs/project/specs/workbench/trails-tracking/spec.md`：同步更新 PR 统计展示描述（由「悬停附带文件数」更新为直接展示紧凑文件数，详情主卡展示完整文件数）。

2. **边界与无障碍行为**：
   - `changedFiles === undefined` 时不渲染文件数图标或占位，仅展示可用字段；全部统计字段均缺失时返回 `null`。
   - `changedFiles === 0` 时正常渲染 `0`（与 `+0 -0` 一致）。
   - 保留完整 `title` 与 `aria-label`（`变更 N 个文件，+X / -Y 行`），图标标记 `aria-hidden="true"`。
   - `PrDiffStats` 保持 `shrink-0 whitespace-nowrap`，在窄视口与看板卡片中作为整体折行，不出现图标与数字拆行。

## 不在范围内

- 不改动 GitHub GraphQL 查询、服务端缓存策略或 `PullRequestInfo` 数据结构（`changedFiles` 均已就绪）。
- 不新增筛选、排序或用户自定义开关。

## 验证标准

- `pnpm typecheck` 与 `pnpm build:web`、`pnpm test` 全部通过。
- 真实浏览器验证（亮色 + 暗色模式，桌面端 + 窄屏）：
  - 关联视图、4 阶段看板卡片、历史归档列表、Topic 批次 PR、详情页主 PR 卡及历史 PR 行均正确展示文件数与 `+X -Y`，无折行错位、截断或对比度问题。
  - 悬停 tooltip 保持完整中文摘要，缺统计字段 PR 不渲染空占位。
