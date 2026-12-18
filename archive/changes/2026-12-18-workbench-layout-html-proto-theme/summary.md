# 一屏决策摘要：工作台大屏宽度适配、全幅 HTML 渲染与原型明暗双链接

- **Core Mechanism**
  - **大屏宽度适配**：`Reader` 正文（`prose`）在大屏按断点渐进放宽（`<1440px` 上限 `820px`、`1440px+` `920px`、`1720px+` `1080px`），`wide` 放宽至 `1280px`/`1440px`，`TrailsDirectory`（含 4 阶段看板）放宽至 `1280px`/`1480px`，`PersonalHome` 放宽至 `960px`/`1080px`。
  - **HTML 铺满与全局刷新联动**：`Reader` 新增 `bleed` 全幅无边距布局，`WorkspaceContext` 暴露手动刷新序号 `refreshVersion`；Trail 第一层 HTML、原型页 HTML、文档抽屉 HTML 统一去掉局部刷新按钮与外包层，随顶栏工作台刷新同步重载，并在右下角提供磨砂悬浮「在新标签页打开」按钮；原型页将视口切换与来源 Trail 入口收至顶栏（PC 铺满全幅，iPad/手机居中按设备宽度展示）。
  - **原型明暗双链接**：`prototypes.json`（保持 `schemaVersion: 2`）的 `viewports.pc/ipad/mobile` 支持单字符串或 `{ light, dark }` 成对配置，且 Trail 相对路径允许附带 `?query`/`#hash` 后缀；CLI 校验、服务端索引与工作台联动 `useTheme()` 自动随浅/深色切换。
- **Key Trade-offs & Non-Goals**
  - 采用渐进式大屏上限而非完全取消 `max-w`，兼顾大屏阅读舒展度与超宽屏行长可读性，不增加多余宽度开关。
  - 仅在用户主动点击工作台刷新按钮（或快照版本实际变化）时重载 HTML `<iframe>`，60 秒后台自动静默刷新在快照未变时不打断交互状态。
  - 双链接对象要求 `light` 与 `dark` 成对填写（单主题沿用字符串），避免半配置歧义。
  - 非目标：不包含分享功能与系统原型登记（留由 Change 2 `workbench-share-and-prototypes` 实现）。
- **Risks, Irreversible Impact & Recovery**
  - 无数据迁移或破坏性变更，单字符串旧配置完全兼容；`packages/core` 与 `apps/web` 双端 Schema 同步更新并重建 `.agents/skills/spec-trail/cli.mjs`；右下角悬浮按钮在移动端避让底部导航胶囊。
- **Decisions Needed / Key Assumptions**
  - 用户已确认全部决策，并明确授权 Change 1 免人工验收、完成自检后直接归档合入并重启常驻服务。
