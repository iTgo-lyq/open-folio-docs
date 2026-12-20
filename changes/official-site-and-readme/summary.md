# 一屏决策摘要：打造对外产品官网并同步更新中英文 README

## Core Mechanism（核心机制）

- 在 Monorepo 新增纯静态子包 `apps/site`（Vite 8 + React 19 + Tailwind v4），直接复用 `@open-folio/ui` 与 `DESIGN.md` 语义 Token，构建期从根 `package.json` 自动注入版本号，`base: "./"` 兼容子路径与自定义域名；
- 官网落地 Spike v3 定型结构：首屏「轻量、闭环的 AI Spec 工程方案」+ 7 秒自动轮播交互工作台 → 双仓目录轻量对比 → 滚动式「1 个 Change、3 次拍板」闭环故事 → 深色 6 Skill 控制台 → IDE 插件/原型/团队扩展 → 适用边界与三步上手；
- 通过内部 `?capture=<view>&theme=<light|dark>&lang=<zh|en>` 路由配合 `scripts/capture-site-screenshots.mjs`（随机端口静态服务 + Playwright）自动导出 12 张 2x 零脱敏明暗双语截图并上传 R2，同步刷新 `README.md` 与 `README.en.md`；新增 `.github/workflows/pages.yml` 自动部署 GitHub Pages，并将 `pnpm build:site` 接入 CI。

## Key Trade-offs & Non-Goals（关键取舍与明确不做）

- **单页产品落地页而非多页文档站**：深度接入与 CLI 文档继续导流至 GitHub，避免与 `skills-src/` 产生双源漂移；
- **组件复用停在 `@open-folio/ui` 层面**：不跨包耦合 `apps/web` 的 Next.js 运行时页面，保持 `apps/site` 零服务端依赖；
- **截图脚本不进 CI 门禁**：避免给 CI 引入重型浏览器下载，按需在本地执行 `pnpm capture:site` 刷新配图；
- **本次不提前升版**：遵循发版前统一 `pnpm release:prepare` 约定。

## Risks, Irreversible Impact & Recovery（风险、不可逆影响与恢复）

- **无数据库/状态结构变更**：全部为新增静态应用、脚本、CI workflow 与 README 文档，风险极低；异常时直接回滚 PR 即可完全恢复；
- **GitHub Pages 首次启用前置**：仓库当前 `has_pages: false`，代码合入 `master` 发版前需在 GitHub Settings → Pages 将 Source 切为 **GitHub Actions**，否则 Pages workflow 首次部署会提示未启用（不影响 CI 或 `develop` 合入）。

## Decisions Needed / Key Assumptions（待拍板 / 当前假设）

- 无阻塞决策；全部视觉方向、主标题（方案 3）、双语及 Multica 展示权重均已由用户确认，正在完成独立设计评审后直接进入隔离 Worktree 实施。
