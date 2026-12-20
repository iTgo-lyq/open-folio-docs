# 打造对外产品官网并同步更新中英文 README

## 目标与背景

自 `v1.4` 更新 README 以来，OpenFolio & SpecTrail 已连续演进至 `v1.11.0`，新增 Git Submodule 一等协同交付、Multica 任务自动同步与纯血 Coding Agent 传话筒（Relay）、多项 Skill 质量门禁升级以及 OpenFolio 工作台增强，但现有 [README.md](../../../../README.md) 与 [README.en.md](../../../../README.en.md) 仍停留在旧阶段，且项目缺少独立的对外产品官网入口。

本次 Change 统一升级项目对外叙事与展示体系：
1. 在本仓新增独立纯静态产品官网 `apps/site`，以「轻量、闭环的 AI Spec 工程方案」为核心定位，通过真实组件渲染的交互工作台、目录结构对比与滚动式「1 个 Change、3 次人工拍板」体验让读者直接理解核心价值，并配置 GitHub Pages 自动部署；
2. 利用 `apps/site` 内置模拟工作台视图自动生成零脱敏 2x 明暗双主题中英截图并托管至 R2，同步刷新中英文 README，补齐 `v1.11` 能力全貌与官网入口。

## 范围、行为变更与明确不做

### 纳入范围

- **独立静态官网子包（`apps/site`）**：
  - 复用 `@open-folio/ui` 与根 `DESIGN.md` 语义 Token，零后端耦合、零外部数据库依赖；
  - 支持 **中文 / English** 一键切换与 **浅色 / 深色** 主题切换；
  - 核心章节严格沿定型 Spike v3 节奏收敛为 6 段：
    1. **首屏与实时工作台舞台**：方案 3 标题（「轻量、闭环的 AI Spec 工程方案。」/ `Lightweight, closed-loop specs for AI engineering.`）、直讲核心好处的副标题、支持 `Claude / AGY` 与 `Codex` 切换的深色终端一键安装胶囊、毛玻璃胶囊切换器（`.of-glass-capsule`）与 7 秒自动轮播的三大模拟工作台视图（Trails 四阶段看板 / Specs 能力阅读 / Trail 概览与只读分享；悬停暂停、点击接管、系统开启「减少动态效果」时关闭轮播）；
    2. **轻量对比（`#light`）**：直观对比「常见做法：过程文档混在代码仓只增不减」与「SpecTrail 双仓：代码仓只留现状 Specs，过程档案独立进文档仓」；
    3. **闭环故事（`#loop`）**：滚动驱动「一个 Change 走完，你只拍板 3 次」，左侧清晰区分「你（3 个拍板点）」与「Agent 与 CLI」，右侧吸顶展示真实产物（一屏决策摘要 → 隔离终端与 Draft PR → `acceptance.html` 黑盒验收报告 → `spec.md` 归档 diff）；
    4. **6 个工程 Skill 控制台（`#skills`）**：全幅深色对比带，展示 6 个 Skill（`spec-trail` 核心骨架 + 5 个可独立安装专项 Skill）与一键复制安装命令；
    5. **工具与生态集成（`#ecosystem`）**：IDE 原生任务插件（`@SpecTrail` 触发 → 内联卡片 → `@` 芯片上下文输入）、Prototypes 多视口（PC / iPad / Mobile）实时切换预览，以及 Multica 同步与 Relay、Cloudflare R2 媒体门禁、Git Submodule 多仓联动三项扩展能力；
    6. **适用边界、三步上手与收尾 CTA（`#quickstart`）**：诚实双栏适用边界、三步暗色代码上手引导、GitHub Star 与「给正在读此页的 AI Agent」彩蛋。
  - **内部纯净截图路由**：仅通过 URL 参数 `?capture=trails-board|specs-reader|trail-overview&theme=light|dark&lang=zh|en` 供自动化截图脚本调用，公开页面不暴露截图按钮或冗余操作提示词。
  - **文案红线**：不泄露 `SWR` 等底层实现细节，工作台模拟侧栏与真实 `apps/web` 保持一致仅呈现「已同步 / Synced」。
- **自动化部署与 CI 集成**：
  - 新增 `.github/workflows/pages.yml`，在推送 `master` 或手动触发时构建 `apps/site` 并发布至 GitHub Pages（目标地址 `https://itgo-lyq.github.io/open-folio/`）；
  - 根 `package.json` 新增 `dev:site`、`build:site`、`capture:site` 脚本，并将 `@open-folio/site` 纳入 `pnpm typecheck` 与 `.github/workflows/ci.yml`。
- **可复现的 README 自动截图流水线**：
  - 新增 `scripts/capture-site-screenshots.mjs`，基于已构建的 `apps/site/dist` 起本地随机端口静态服务，用 Playwright 无头 Chromium 导出 3 大视图 × 明暗主题 × 中英双语共 12 张 2x PNG 到临时目录（不污染仓库），经 `cli media upload` 上传至 R2。
- **中英文 README 全面更新**：
  - 改写 `README.md` 与 `README.en.md`：统一为「轻量、闭环的 AI Spec 工程方案」主叙事，挂出官网入口，补全 `v1.11` 核心演进（Submodule 协同、Multica 作为生态协同扩展、Skill 质量门禁升级、OpenFolio 工作台新特性），并替换为本仓自动生成的 2x 明暗双主题截图（中文 README 配中文图、英文 README 配英文图）。

### 明确不做（Non-Goals）

- 不建设站内多页文档站（详尽接入与 CLI 参考继续导流至 GitHub `setup.md` / `multica-relay.md` / 插件说明，避免双源文档漂移）；
- 不修改 `apps/web` 生产逻辑或从 `apps/web` 跨包引入耦合运行时上下文的页面组件；
- 不在本 Change 提前升级根 `package.json` 版本号（遵循 `AGENTS.md` 发版前统一 `pnpm release:prepare` 约定）；
- 不把截图 PNG 提交进代码仓或文档仓 Git 历史（一律托管至 R2 引用公开外链）。

## 已确认的澄清决策

- **部署与落点（Q1）**：本仓独立静态子包 `apps/site` + GitHub Actions 自动部署至 GitHub Pages（`master` 发布）。
- **内容边界与语言（Q2/Q3）**：聚焦高质感产品落地页，官网与 README 均支持中 / 英双语。
- **Multica 权重（Q4）**：作为「生态协同扩展」适度呈现，主叙事保持工具中立的轻量 Spec 闭环。
- **交付与截图机制（Q5 + 用户补充）**：官网与 README 在同一 Change 协同交付；使用 `apps/site` 内置高保真模拟工作台统一生成零脱敏截图供 README 使用，直接消费 `@open-folio/ui` 保持零后端耦合。
- **视觉与文案定稿（Spike v1→v3 迭代确认）**：采用方案 3 主标题；彻底去除 `SWR` 等技术细节词与内部截图按钮；采用目录对比 + 3 次拍板滚动叙事 + 7 秒自动轮播工作台 + 深色 Skill 控制台节奏。

## 验收标准

1. **官网静态构建与质量门禁**：执行 `pnpm typecheck` 与 `pnpm build:site` 全部通过，无 TypeScript 或构建告警；`apps/site/dist` 为纯静态产物且使用相对路径资源引用（兼容 `/open-folio/` 子路径与根域名）。
2. **官网实景交互与视觉检查**：
   - 在桌面（1440×900）与移动端（390×844）、中文与英文、浅色与深色模式下打开官网，均无控制台错误、无页面异常、无横向溢出；
   - 首屏工作台 7 秒自动轮播切换视图，鼠标悬停暂停、点击胶囊接管并停止轮播，`prefers-reduced-motion: reduce` 下不自动轮播；
   - 滚动至 `#loop` 四个阶段时右侧吸顶产物正确对应切换（一屏决策摘要 / 终端与 Draft PR / `acceptance.html` / `spec.md` diff）；
   - 深色 Skill 区切换 `Claude / AGY` 与 `Codex` 及选中不同 Skill 时安装命令同步更新；IDE 插件点击「@ 附加」更新底部上下文芯片；Prototypes 切换 `PC / iPad / Mobile` 实时缩放预览框；
   - 公开页面不出现 `SWR` 字样、不出现「纯净截图画框」等内部工具按钮，且不泄露任何开发机代理地址。
3. **纯净截图导出与 R2 托管**：运行 `pnpm capture:site` 可无人工干预导出 3 视图 × 浅/深色 × 中/英 共 12 张 2x PNG（无导航栏与外部按钮），上传至 R2 后全部公开 URL 可正常访问（HTTP 200）。
4. **中英文 README 一致性**：`README.md` 与 `README.en.md` 均包含官网入口、与官网一致的「轻量、闭环 AI Spec 方案」定位、`v1.11` 新增能力（Submodule、Multica 生态扩展、Skill 门禁与工作台升级）及对应语言的浅/深色 `<picture>` R2 配图，无断链或失效锚点。
5. **CI 与 Pages Workflow 合规**：`.github/workflows/ci.yml` 包含 `pnpm build:site` 校验；`.github/workflows/pages.yml` 使用官方 GitHub Pages Actions 正确配置 `pages: write` / `id-token: write` 权限并仅在 `master` 推送或手动触发时部署。
