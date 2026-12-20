# 技术方案：对外产品官网与中英文 README 更新

## 1. 整体架构与模块边界

```mermaid
flowchart LR
  UI["packages/ui (@open-folio/ui)\nDESIGN.md Tokens + Base UI Primitives"] --> SITE["apps/site (@open-folio/site)\nVite 8 + React 19 + Tailwind v4"]
  PKG["根 package.json\n唯一版本真源"] -. "Vite define 注入 __APP_VERSION__" .-> SITE
  SITE --> DIST["apps/site/dist\n纯静态产物 (base: './')"]
  DIST --> PAGES[".github/workflows/pages.yml\nmaster 发布自动部署 GitHub Pages"]
  DIST --> CAP["scripts/capture-site-screenshots.mjs\n本地随机端口静态服务 + Playwright 2x 截图"]
  CAP --> R2["cli media upload -> Cloudflare R2"]
  R2 --> README["README.md / README.en.md\n明暗双主题 + 中英对应外链截图"]
```

### 关键设计决策（相较 Spike 探索代码的生产化重构）

Spike 分支仅作视觉与交互参考，正式实现在 `apps/site` 重新整理模块与数据边界，消除 Spike 中的原型冗余：

1. **单源数据与零死字段**：
   - Spike 中 `content.ts` 残留了 v2 废弃字段（`contrast`、`loop`、`architecture.codeRepoTitle`、`auxiliary.acceptanceTitle` 等），且部分文案硬编码在组件里；
   - 生产实现拆分为三个职责单一的数据模块：
     - `src/data/meta.ts`：仓库地址、官网地址、文档外链，以及通过 Vite `define` 从根 `package.json` 注入的 `__APP_VERSION__`（后续 `pnpm release:prepare` 升版时官网版本号自动同步，零手改漂移）；
     - `src/data/site-copy.ts`：完整中英双语文案（仅保留页面真实消费字段，严格 TypeScript 校验无死字段），覆盖全部组件文案（包括 IDE 插件演示项与 Prototypes 预览项，不散落在 TSX 中）；
     - `src/data/workbench-demo.ts`：三大模拟工作台视图的结构化演示数据（`acme/ledger-cloud` 脱敏示例），无 `SWR` 等底层实现术语。
2. **共享组件库消费纪律**：
   - `apps/site` 通过 `workspace:*` 消费 `@open-folio/ui`（`@import "@open-folio/ui/styles.css"`、`BrandMark`、`Badge`、`Button`、`Alert`、`Separator`、`ToggleGroup`、`TooltipProvider`、`avatarHueStyle`、`initialOf`、`cn`），**不修改 `packages/ui` 任何公共组件默认样式**，也不跨包引入 `apps/web` 的 Next.js 组件；
   - `apps/site/src/index.css` 仅定义落地页专属排版阶梯（`.site-hero-title` / `.site-h2` / `.site-lead`）、点阵背景、深色剧场区表面（`.site-theater*`）及轮播进度条动画，同时尊重 `prefers-reduced-motion: reduce`。
3. **纯净截图模式契约（内部专用）**：
   - URL 查询参数契约：`?capture=<trails-board|specs-reader|trail-overview>&theme=<light|dark>&lang=<zh|en>`；
   - 公开页面 **不提供任何进入截图模式的按钮或文案**；访问带有效 `capture` 参数的 URL 时，仅渲染居中 `max-w-[1200px]` 带 `data-capture-root="<target>"` 的单个模拟工作台画框（背景 `bg-window`，干净 `p-6` 留白），供截图脚本直接对 `[data-capture-root]` 节点 2x 截屏。
4. **状态归属与无障碍**：
   - 首屏轮播（`autoplay`）通过 `matchMedia("(prefers-reduced-motion: reduce)")` 初始化并在 CSS `animationEnd` 时推进下一视图，悬停容器暂停、用户点击胶囊或工作台内导航即关闭 `autoplay` 交还控制权；
   - 滚动驱动故事（`#loop`）使用单 `IntersectionObserver` 追踪当前激活步骤（支持点击步骤编号直接定位，移动端自动折叠为顺序内联展示），并在 `useEffect` 清理观察器；
   - 所有复制命令动作具备剪贴板失败兜底（不抛未捕获异常）和状态反馈；页面补充完整 `<title>`、`meta description`、Open Graph 元信息及语义化 `<header>/<main>/<section>/<footer>`。

## 2. 自动化截图脚本与 R2 托管方案

### `scripts/capture-site-screenshots.mjs`

- **执行流程**：
  1. 校验 `apps/site/dist/index.html` 存在（默认支持 `--skip-build`，否则先执行 `pnpm --filter @open-folio/site build`）；
  2. 使用 Node 原生 `http.createServer` 在 `127.0.0.1:0`（系统随机空闲端口，零端口冲突）直接托管 `apps/site/dist` 静态文件（零额外依赖、无 `vite preview` 子进程残留风险）；
  3. 动态解析 Playwright（依次尝试本地 `playwright` 与全局 `npm root -g` 下的 `playwright`，缺失时明确报错提示安装命令而非静默降级）；
  4. 启动无头 Chromium（`viewport: 1440×900`，`deviceScaleFactor: 2`，`reducedMotion: "reduce"` 关闭脉冲动画确保截图完全确定性），遍历 3 视图 × 2 主题 × 2 语言共 12 组组合：
     - `trails-board-{light|dark}-{zh|en}.png`
     - `specs-reader-{light|dark}-{zh|en}.png`
     - `trail-overview-{light|dark}-{zh|en}.png`
  5. 输出至 `--out <dir>`（默认 `os.tmpdir()/open-folio-site-shots`），退出时通过 `finally` 保证关闭浏览器与 HTTP 服务，最后打印生成文件列表与可直接复制的 `cli media upload` 命令（不自动删文件、不把二进制写进仓库）。

## 3. GitHub Pages 与 CI 集成

- **根 `package.json`**：
  - 新增 `"dev:site": "pnpm --filter @open-folio/site dev"`、`"build:site": "pnpm --filter @open-folio/site build"`、`"capture:site": "node scripts/capture-site-screenshots.mjs"`；
  - `typecheck` 末尾追加 `&& pnpm --filter @open-folio/site typecheck`。
- **`.github/workflows/ci.yml`**：
  - 将 `Build UI and Web workbench` 步骤扩展为 `pnpm ui:build && pnpm build:web && pnpm build:site`，确保每个 PR 都验证官网编译无回归。
- **`.github/workflows/pages.yml`**：
  - 触发条件：`push` 到 `master` 分支 + `workflow_dispatch`；
  - 权限：`contents: read`、`pages: write`、`id-token: write`；并发组 `pages-deploy`（`cancel-in-progress: false`）；
  - 步骤：`checkout` → `setup-node` (Node 24) → `corepack enable` → `pnpm install --frozen-lockfile` → `pnpm build:site` → `actions/configure-pages@v5` → `actions/upload-pages-artifact@v3`（`path: apps/site/dist`）→ `actions/deploy-pages@v4`。
  - **外部前置说明**：当前 GitHub 仓库 `has_pages: false`，首次合入 `master` 发布官网前需在 GitHub 仓库 Settings → Pages 将 Source 设为 **GitHub Actions**（无需阻塞代码合入 `develop`，合入 `master` 发版前开启即可）。

## 4. 中英文 README 结构同步

- `README.md` 与 `README.en.md` 保持镜像双语结构：
  1. 顶部增加官网入口链接（`https://itgo-lyq.github.io/open-folio/`）与「轻量、闭环的 AI Spec 工程方案」主定位；
  2. 精炼阐述「为什么更轻（双仓分离、过程不污染 PR、单文件 CLI、零外部数据库）」与「为什么闭环（1 个 Change 3 次人工拍板、独立评审与实测、归档同步 Specs）」；
  3. 更新核心组成与能力演进：6 个可拆装 Skill、SpecTrail 工作流/CLI/插件（含 Git Submodule 一等协同与归档冲突回流、验收前脏状态检查、插件点击 share link 跳转与自动更新提醒）、OpenFolio 工作台（含 PR 变更文件数与增减行统计、后台静默刷新、原型匿名分享与外链图片）、以及「团队协同与生态扩展」独立小节（Multica 自动同步与按项目隔离的纯血 Coding Agent 传话筒、Cloudflare R2 静态媒体门禁、可扩展适配层）；
  4. 替换三大工作台预览为本仓自动生成的 2x 零脱敏 R2 配图（`README.md` 引用 `*-zh.png`，`README.en.md` 引用 `*-en.png`，均通过 `<picture>` 自动适配明暗主题）。

## 5. 风险、失败路径与验证策略

- **风险 1（GitHub Pages 路径前缀）**：项目页挂载在 `/open-folio/` 子路径，若静态资源使用根绝对路径 `/assets/...` 会 404。通过 Vite `base: "./"` 规避，并用本地子路径静态服务实测验证 `/open-folio/` 访问正常。
- **风险 2（Playwright 环境依赖）**：截图脚本仅在开发者/Agent 本地按需刷新 README 配图时执行，不进入 CI `pnpm test` 门禁（避免 CI 安装重型浏览器），且缺失 Playwright 时显式报出可执行安装命令。
- **风险 3（R2 重复上传防覆盖）**：使用当前 Change 作用域 `change/official-site-and-readme` 上传 12 张新截图，若二次重跑采用 `cli media update` 覆盖，不留死链。
- **验证策略**：
  1. 自动化门禁：`pnpm typecheck`、`pnpm build:site`、`pnpm test`；
  2. 真实环境验证：本地启动静态服务（含 `/open-folio/` 子路径与根路径），运行独立前端代码评审（`frontend-development/references/code-review.md`）与独立黑盒验收（`blackbox-acceptance` 覆盖桌面/移动、中/英、明/暗、自动轮播、滚动故事、Skill 切换、IDE 插件与 Prototypes 交互、零 `SWR` 与零内部按钮负向约束），产出 `acceptance.html`；
  3. 截图与链接校验：运行 `pnpm capture:site` 导出全部 12 张截图，上传 R2 并校验全部图片 URL 返回 HTTP 200 及 README 内链有效。
