# 一屏决策摘要：打造对外产品官网并同步更新中英文 README

- **代码 PR**：[#41](https://github.com/iTgo-lyq/open-folio/pull/41)（Draft，待人工验收通过后归档转 Ready）
- **验收证据**：[acceptance.md](./acceptance.md) · [acceptance.html](./acceptance.html)

## Core Mechanism（核心机制）

- 在 Monorepo 新增纯静态子包 `apps/site`（Vite 8 + React 19 + Tailwind v4），复用 `@open-folio/ui` 与 `DESIGN.md` 语义 Token，构建期从根 `package.json` 自动注入版本号，`base: "./"` 兼容 `/open-folio/` 子路径与自定义域名；
- 官网围绕「轻量、闭环的 AI Spec 工程方案」呈现 6 个核心段落：首屏 7 秒自动轮播交互工作台（悬停/焦点暂停同步）→ 双仓目录对比 → 滚动式「1 个 Change、3 次拍板」闭环故事 → 深色 6 Skill 控制台 → IDE 插件/Prototypes/扩展 → 适用边界与三步上手；
- 通过内部 `?capture=<view>&theme=<light|dark>&lang=<zh|en>` 路由与 `scripts/capture-site-screenshots.mjs` 自动导出并上传 12 张 2x 零脱敏明暗双语截图至 R2，同步改写 `README.md` 与 `README.en.md`；新增 Node 24 兼容的 `.github/workflows/pages.yml`（仅 `master` 部署）并在 `ci.yml` 加入 `pnpm build:site`。

## Key Trade-offs & Non-Goals（关键取舍与明确不做）

- **聚焦单页产品落地页**：详尽接入与 CLI 文档继续导流至 GitHub，避免与 `skills-src/` 产生双源漂移；
- **组件边界停在 `@open-folio/ui`**：不修改 `packages/ui` 默认行为、不耦合 `apps/web` 运行时页面；
- **截图脚本按需本地运行**：不进 CI 门禁，避免 CI 下载浏览器；本次不提前升版（发版前统一 `pnpm release:prepare`）。

## Risks, Irreversible Impact & Recovery（风险、不可逆影响与恢复）

- **低风险可逆**：全部为新增静态应用、脚本、Workflow 与 README/Spec 更新，无数据库或业务状态变更，回滚 PR 即可完全恢复；
- **GitHub Pages 外部前置**：仓库当前 `has_pages: false`，首次合入 `master` 发版前需在 GitHub `Settings → Pages` 将 Source 设为 **GitHub Actions**（不阻塞合入 `develop`）。

## Decisions Needed / Key Assumptions（待拍板 / 当前假设）

- 三路独立验证已全部通过（通用白盒评审 `Go`、前端专项评审 `Go`、黑盒复验 `有条件通过` 0 失败）；
- **待你确认**：(1) 是否验收通过并执行 `archive` 将 PR #41 转为 Ready；(2) 是否顺手清理已归档的探索分支 `spike/official-site-prototype` 与 worktree `../open-folio-worktrees/spike-official-site-prototype`。
