# 验收结论：Trail 侧栏文档优先级与中文名配置

- **交付分支**：`change/trail-doc-order-and-labels`（最新提交 `db35363`，已 rebase 至最新 `origin/develop` 并兼容匿名分享页 `useOptionalPersonal()` 无 `PersonalProvider` 场景）
- **PR**：[#12](https://github.com/iTgo-lyq/open-folio/pull/12)
- **总体结论**：**通过**（用户已确认验收通过并授权归档合入；通用白盒评审 `Go` + 前端专项评审 `Go` + 黑盒浏览器验收 `5/5 AC · 13/13 项全部通过`）

## 自动化验证

- `pnpm typecheck`（全仓 Core / CLI / Plugin / UI / Web 严格类型检查）通过；
- `pnpm test`（40 项 Core/CLI/Plugin 单测 + 12 项 Web 集成/持久化单测）全绿通过；
- `pnpm --filter @open-folio/web build`（Next.js 16.3.7 生产构建）通过。

## 独立白盒与前端专项代码评审

- **首轮发现并闭环**：
  - `CR-001 (P1)`：将配置弹窗打开状态与 `(connectionId, repoKey)` 作用域绑定并在渲染期失配重置、挂载 `key={currentRulesScope}`，同时在 `personal-context.tsx` 捕获 `WORKSPACE_CHANGED` 与跨标签 `switchConnection` 触发的 `SESSION_CHANGED` 后同步检测工作区漂移并通过顶层 `notice(...)` 提示并关闭旧弹窗，彻底消除跨仓 Back/Forward 及工作区往返切换后的弹窗僵尸重弹与静默吞错；
  - `CR-002 (P2)`：`personal-context.tsx` 中 `PATCH /api/session/preferences` 遇并发 `recover()` 时补齐一次 `await recover()` 收敛最新偏好；
  - `CR-003 (P2)`：`validateTrailDocRules` 直接复用 `isValidTrailDocFilename`，消除重复路径校验逻辑；
  - `CR-004 (P3)`：`reader.tsx` 将 `button[data-pane-action]` 检查提前至修饰键判断之前，确保 Cmd/Ctrl/Shift/Alt 点击时目录 Popover 正常关闭；
  - `FCR-001 ~ FCR-005 (P2)`：自定义状态 `Badge` 改为 `variant="accent"`、行操作按钮对齐 `size="icon"`（32px）并放宽桌面端操作列至 `100px`、移除 `<Input>` 冗余 `h-8`/`text-[13px]` 保持设计系统契约、`validateTrailDocRules` 返回 `field` 实现文件/名称精确 `aria-invalid` 标记。
- **复审结论**：通用白盒评审 **`Go`**，前端专项评审 **`Go`**。

## 独立黑盒浏览器验收

- 完整交互式验收报告与 R2 托管实测截图证据见 [acceptance.html](./acceptance.html)（所有截图均已通过 `cli media upload --rm` 上传至对象存储，未向文档仓合入二进制图片）。
- **结果摘要**：`5 / 5` 项 AC、`13 / 13` 项实测检查全部通过，零控制台/页面错误：
  - **AC-1**：默认严格按 3 项内置顺序（`决策摘要` → `验收报告` → `验收结论`）+ 其余文件纯按原文件名排序（移除类型分组）；悬浮 Tooltip 显示 `决策摘要 · summary.md`，收起态顶栏显示译名且 URL 保持 `?tdoc=summary.md`；Topic 不额外置顶 `overview.md`/`notes.md`。
  - **AC-2**：弹窗增删、改名、可选留空与上下调序保存后立即生效并跨整页刷新持久保留；自定义徽标（浅/深色 `accent`）、`32×32` 行按钮与 `Input` 排版及 `390px` 移动端卡片折行均零溢出。
  - **AC-3**：按仓库隔离与按工作区隔离均成立；工作区往返切换（`Alice -> Bob -> Alice`）与跨仓浏览器 Back/Forward 均不再出现弹窗僵尸重弹；真实跨标签 `switchConnection` 与 `409 WORKSPACE_CHANGED` 提交时关闭弹窗、弹出顶层失败 Toast 且不误写新工作区。
  - **AC-4**：「恢复默认」仅清除当前仓库覆盖并立即恢复内置 3 项默认，不影响其他仓库/工作区规则。
  - **AC-5**：客户端字段级 `aria-invalid` 与服务端 `400` 校验完整拦截非法输入；显式保存空列表 `[]` 不回退默认值；历史无 `trailDocRules` 的 `state.json` 平滑兼容。

## 人工验收关注点

- 请审阅 [acceptance.html](./acceptance.html) 中的桌面端（浅/深色）与 390px 移动端弹窗样式、以及默认 3 项译名文案（`决策摘要` / `验收报告` / `验收结论`）是否符合预期；确认通过后我将执行归档、合入 `develop` 并重启开发机常驻 OpenFolio 服务。
