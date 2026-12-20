# 实施计划：对外产品官网与中英文 README 更新

按垂直切片顺序执行（`T1 -> T2 -> T3 -> T4`），每完成一个切片立即验证并提交可运行状态。

## 任务列表

### T1：构建生产级 `@open-folio/site` 官网应用并接入仓内脚本

- **交付内容**：
  - 创建 `apps/site`（`package.json`、`vite.config.ts`、`tsconfig.json`、`index.html`、`src/index.css`），通过 Vite `define` 从根 `package.json` 注入 `__APP_VERSION__`，配置 `base: "./"` 与完整中英/SEO 元信息；
  - 建立无死字段单源数据层（`src/data/meta.ts`、`src/data/site-copy.ts`、`src/data/workbench-demo.ts`）；
  - 实现完整 6 段式官网页面与 3 大模拟工作台视图、内部 `?capture=...` 渲染分支（公开界面零截图按钮、零 `SWR` 术语）；
  - 更新根 `package.json`（`dev:site`、`build:site`、`capture:site` 及 `typecheck` 纳入 `@open-folio/site`）与 `pnpm-lock.yaml`。
- **验证方式**：
  - `pnpm install --prefer-offline` 更新锁文件后校验 `pnpm install --frozen-lockfile`、`pnpm typecheck`、`pnpm build:site` 全绿；
  - 本地静态服务分别验证根路径与 `/open-folio/` 子路径加载正常。

### T2：接入 GitHub Pages 自动部署与 CI 构建校验

- **交付内容**：
  - 新增 `.github/workflows/pages.yml`（`master` 推送与手动触发构建并部署 `apps/site/dist` 至 GitHub Pages）；
  - 更新 `.github/workflows/ci.yml`，在 `Build` 步骤加入 `pnpm build:site`。
- **验证方式**：
  - 静态核查 YAML 语法、权限配置（`pages: write` / `id-token: write`）、Node 24 与 pnpm Corepack 环境与现有 workflow 一致，执行 `pnpm build:site` 校验产物目录。

### T3：实现可复现 README 截图脚本并上传 R2 正式配图

- **交付内容**：
  - 新增 `scripts/capture-site-screenshots.mjs`（基于 `apps/site/dist` 启随机端口原生 HTTP 静态服务，无头 Playwright 导出 3 视图 × 浅/深色 × 中/英 共 12 张 2x PNG 到临时目录）；
  - 运行 `pnpm capture:site` 导出全部 12 张截图，检查视觉质量后通过 `cli media upload --scope change/official-site-and-readme` 上传至 R2 并保留公开 URL 清单。
- **验证方式**：
  - `pnpm capture:site` 退出码为 0，12 张 PNG 尺寸清晰且无多余外框或截断；
  - R2 上传回读校验全部 12 条公开链接 HTTP 200，且代码仓与文档仓无任何二进制图片残留。

### T4：全面更新中英文 README 并接入官网入口与新配图

- **交付内容**：
  - 改写 `README.md` 与 `README.en.md`：统一「轻量、闭环的 AI Spec 工程方案」定位，顶部挂出 GitHub Pages 官网链接，补齐 `v1.11` 能力（Git Submodule 协同、Multica 生态扩展、Skill 门禁升级、OpenFolio 新特性），替换为 T3 生成的对应语言明暗双主题 R2 截图；
  - 更新 `docs/project/specs/ui-kit/spec.md`（补充 `apps/site` 作为 `@open-folio/ui` 消费方）。
- **验证方式**：
  - 核对中英文 README 章节、命令、相对文档路径与全部 R2 图片链接有效；
  - 运行 `pnpm typecheck` 与 `pnpm test` 全仓绿灯。

## 收口验证（Accept 阶段）

- 并行派发独立空白上下文 **代码评审（通用 + 前端专项）** 与 **黑盒验收（生成 `acceptance.html`）**，汇总结论写入 `acceptance.md` 后移交人工验收。
