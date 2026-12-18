# 验收结论：工作台 PR 统计统一展示紧凑变更文件数

- **总体结论**：通过（含视觉细节二次修复与局部 3× 放大复验，待人工终验）
- **交付范围**：
  - [pr-diff-stats.tsx](../../../apps/web/src/components/pr-diff-stats.tsx)：以 `variant?: "compact" | "detailed"`（默认 `compact`）替代 `showFiles`；紧凑态采用清爽的 `Files` 图标（`11px`）+ 等宽数字，结合 `text-[11px]/none` 与 `[text-box:trim-both_cap_alphabetic]` 实现图标、数字与 `+X -Y` 的光学居中对齐；详情主卡采用 `text-xs/none` + `items-baseline` 保持 `N 个文件` 文字态。
  - [trail-detail.tsx](../../../apps/web/src/components/trail-detail.tsx)：主 PR 卡（`PullRequestCard`）切为 `variant="detailed"`，历史 PR 行沿用默认 `compact`。
  - [spec.md](../../../docs/project/specs/workbench/trails-tracking/spec.md)：同步更新 PR 变更统计展示契约。

## 独立审查与验收汇总

1. **自动化验证**：`pnpm typecheck`、`pnpm build:web`、`pnpm test`（46 项核心/CLI/插件测试 + 17 项 Web 测试，共 63 项）全部通过。
2. **独立前端代码复审**：结论 **Go**（0 个 P0/P1；复审指出的 1 项 P2：`leading-none` 位于 `text-[11px]`/`text-xs` 之前会被 `tailwind-merge` 覆盖，已改为 `text-[11px]/none` 与 `text-xs/none` 修复并重建复验）。
3. **独立黑盒局部放大复验（`re-verify`）**：结论 **Accepted（8 / 8 AC 通过，0 失败）**，详见完整图文报告 [acceptance.html](./acceptance.html)（含 9 张整页截图 + 13 张 3× 局部放大特写，全部已上传 R2 并核验加载正常）。
   - 在独立本地生产构建（`127.0.0.1:19685`，隔离数据目录）上实测关联视图、4 阶段看板（含 `1080px` 紧凑折行）、历史归档、Topic 批次 PR、详情页主 PR 卡及历史 PR 行。
   - 3× 特写实测确认 `Files`（`11×11`）图标与文件数、`+X -Y` 垂直中心偏差 `0.00 px`，`3px` / `6px` / `4px` 分组间距清晰，亮/暗主题与 `1440px` / `1080px` / `390px` 视口均 0 溢出、0 控制台报错；`0` 值、缺字段与悬停 tooltip 全部符合预期。

## 残余说明与待人工确认

- 浏览器实测覆盖 Linux Chromium 153（原生支持 CSS `text-box`）；未支持 `text-box` 的浏览器引擎自动回退到标准 `inline-flex items-center leading-none`。
- 请打开 [acceptance.html](./acceptance.html) 复核局部 3× 放大特写与整页效果，确认后我再执行归档、合入 `develop`、清理工作区并重启常驻 OpenFolio 服务。
