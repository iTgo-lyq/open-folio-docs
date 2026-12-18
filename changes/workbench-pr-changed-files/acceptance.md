# 验收结论：工作台 PR 统计统一展示紧凑变更文件数

- **总体结论**：通过（已升级至偶数 `12px` 标准尺寸并完成 3× 局部放大终验，待人工终验）
- **交付范围**：
  - [pr-diff-stats.tsx](../../../apps/web/src/components/pr-diff-stats.tsx)：以 `variant?: "compact" | "detailed"`（默认 `compact`）替代 `showFiles`；紧凑态采用偶数标准尺寸 `text-xs/none`（`12px`）+ `Files` 图标（`size-3` = `12px`）与 `[text-box:trim-both_cap_alphabetic]`，消除 `11px` 奇数高度在 `20px` 徽章行内的半像素上偏，实现图标、数字、`+X -Y` 与相邻 `h-5` PR 徽章及阶段圆点的精确居中；详情主卡采用 `text-xs/none` + `items-baseline` 保持 `N 个文件` 文字态。
  - [trail-detail.tsx](../../../apps/web/src/components/trail-detail.tsx)：主 PR 卡（`PullRequestCard`）切为 `variant="detailed"`，历史 PR 行沿用默认 `compact`。
  - [spec.md](../../../docs/project/specs/workbench/trails-tracking/spec.md)：同步更新 PR 变更统计展示契约。

## 独立审查与验收汇总

1. **自动化验证**：`pnpm typecheck`、`pnpm build:web`、`pnpm test`（46 项核心/CLI/插件测试 + 17 项 Web 测试，共 63 项）全部通过。
2. **独立前端代码复审**：结论 **Go**（前期 P2 `leading-none` 覆盖问题已用 `text-xs/none` 彻底修复）。
3. **独立黑盒局部放大复验（`re-verify` v3）**：结论 **Accepted（8 / 8 AC 通过，0 失败）**，详见完整图文报告 [acceptance.html](./acceptance.html)（含 9 张整页截图 + 14 张 3× 局部放大特写，23 张全部上传 R2 并核验加载正常）。
   - 在独立本地生产构建（`127.0.0.1:19686`，隔离数据目录）上覆盖关联视图、4 阶段看板（含 `1080px` 紧凑折行）、历史归档、Topic 批次 PR、详情页主 PR 卡及历史 PR 行。
   - 3× 特写实测确认 `Files`（`12×12`）、文件数、`+X -Y` 与相邻 `h-5`（`20px`）PR 徽章、阶段圆点垂直中心差 `0.00 px`；亮/暗主题与 `1440px` / `1080px` / `390px` 视口均 0 溢出、0 控制台报错；`0` 值、缺字段与悬停 tooltip 全部符合预期。

## 残余说明与待人工确认

- 浏览器实测覆盖 Linux Chromium 158（原生支持 CSS `text-box`）；未支持 `text-box` 的浏览器引擎自动回退到标准 `inline-flex items-center text-xs/none`。
- 请打开 [acceptance.html](./acceptance.html) 复核最新的 3× 局部特写，确认满意后我再执行归档、合入 `develop`、清理临时工作区并重启常驻 OpenFolio 服务。
