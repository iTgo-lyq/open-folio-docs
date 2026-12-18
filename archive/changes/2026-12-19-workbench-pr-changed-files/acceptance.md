# 验收结论：工作台 PR 统计统一展示紧凑变更文件数

- **总体结论**：通过（含 `PrDiffStats` 偶数 `12px` 对齐与 `PrPill` PR 徽标文字垂直居中修复，4 轮独立复验全部通过，待人工终验）
- **交付范围**：
  - [pr-diff-stats.tsx](../../../apps/web/src/components/pr-diff-stats.tsx)：以 `variant?: "compact" | "detailed"`（默认 `compact`）替代 `showFiles`；紧凑态采用偶数标准尺寸 `text-xs/none`（`12px`）+ `Files` 图标（`size-3` = `12px`）与 `[text-box:trim-both_cap_alphabetic]`；详情主卡采用 `text-xs/none` + `items-baseline` 保持 `N 个文件` 文字态。
  - [trails-directory.tsx](../../../apps/web/src/components/trails-directory.tsx)：`PrPill` 内 `font-mono` PR 徽标补齐 `leading-none` 与 `[text-box:trim-both_cap_alphabetic]`，消除等宽字体在 `20px` 胶囊内上飘的问题。
  - [trail-detail.tsx](../../../apps/web/src/components/trail-detail.tsx)：主 PR 卡（`PullRequestCard`）切为 `variant="detailed"`，历史 PR 行沿用默认 `compact`。
  - [spec.md](../../../docs/project/specs/workbench/trails-tracking/spec.md)：同步更新 PR 变更统计展示契约。

## 独立审查与验收汇总

1. **自动化验证**：`pnpm typecheck`、`pnpm build:web`、`pnpm test`（46 项核心/CLI/插件测试 + 17 项 Web 测试，共 63 项）全部通过。
2. **独立前端代码审查**：结论 **Go**（前期 P2 `leading-none` 覆盖问题已用 `text-xs/none` 修复）。
3. **独立黑盒局部放大复验（`re-verify` v4）**：结论 **Accepted（8 / 8 AC 通过，0 失败）**，详见完整图文报告 [acceptance.html](./acceptance.html)（含 4 张 5× 超特写、12 张 3× 特写及整页上下文，全部 26 张 R2 截图 HTTP 200 验证通过）。
   - 在独立本地生产构建（`127.0.0.1:19688`，隔离数据目录）上覆盖关联视图、Topic 批次 PR、4 阶段看板（含 `1080px` 紧凑折行）与历史归档列表，实测全部 96 个 `PrPill` 实例。
   - 5× / 3× 特写确认 `Open`、`Merged`、`Draft`、`Closed` 四态胶囊内顶/底留白完全对称（`6.05 px`），`p` / `g` 下伸部无裁切，徽标内 4 个元素与右侧 `PrDiffStats` 垂直中线偏差均为 `0.00 px`；0 溢出、0 控制台报错。

## 残余说明与待人工确认

- 浏览器实测覆盖 Linux Chromium 158（原生支持 CSS `text-box`）；未支持 `text-box` 的浏览器引擎自动回退到标准 `inline-flex items-center leading-none`。
- 请打开 [acceptance.html](./acceptance.html) 复核最新的 5× / 3× 特写，确认满意后我再执行归档、合入 `develop`、清理临时工作区并重启常驻 OpenFolio 服务。
