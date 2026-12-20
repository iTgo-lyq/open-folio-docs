# 验收结论：打造对外产品官网并同步更新中英文 README

- **代码 PR**：[#41](https://github.com/iTgo-lyq/open-folio/pull/41)（分支 `change/official-site-and-readme` → `develop`，提交 `456d8c8`）
- **交互式黑盒验收报告**：[./acceptance.html](./acceptance.html)
- **综合结论**：**有条件通过（Conditionally Accepted）**——全部阻断项清零，待人工确认即可执行归档并准备合入。

## 1. 实际交付范围

- **独立静态官网（`apps/site`）**：基于 Vite 8 + React 19 + Tailwind v4 直接消费 `@open-folio/ui` 与 `DESIGN.md` 语义 Token，构建期从根 `package.json` 注入版本，`base: "./"` 兼容 `/open-folio/` 子路径与自定义域名；落地中英双语、浅/深色、7 秒自动轮播交互工作台（悬停/焦点暂停同步）、双仓目录对比、滚动式「1 个 Change、3 次拍板」闭环故事、深色 6 Skill 控制台、IDE 插件/Prototypes/团队扩展与三步上手，以及内部 `?capture=...` 截图路由（公开页面零 `SWR`、零内部截图按钮）。
- **部署与 CI 门禁**：新增 `.github/workflows/pages.yml`（全量固定 Node 24 官方 Action Commit SHA，`environment: github-pages`，限制仅 `master` 触发部署）；`.github/workflows/ci.yml` 增加 `pnpm build:site`；根 `package.json` 新增 `dev:site`、`build:site`、`capture:site` 并将 `@open-folio/site` 纳入 `pnpm typecheck`。
- **自动截图流水线与 R2 配图**：新增 `scripts/capture-site-screenshots.mjs`（原生随机端口静态服务 + 无头 Playwright），生成并上传 12 张 2x 明暗双主题中英工作台截图至 R2（零二进制入库）。
- **中英文 README 与 Spec 同步**：改写 `README.md` 与 `README.en.md`（统一「轻量、闭环的 AI Spec 工程方案」定位、挂出官网入口、补齐 `v1.11` 能力与对应语言新配图）；更新 `docs/project/specs/ui-kit/spec.md` 登记 `apps/site` 消费方。

## 2. 自动化门禁与实测证据

- `pnpm install --frozen-lockfile`、`pnpm typecheck`（全仓 6 个包）、`pnpm ui:build`、`pnpm build:site`（303ms）全部通过；
- `pnpm test` 全量通过（Core / CLI / Plugin 74/74 + Web 20/20）；
- `pnpm capture:site --skip-build` 稳定导出 12 张 2x PNG 并干净退出，全部 12 条 R2 公开 URL 实测返回 HTTP 200 `image/png`。

## 3. 独立评审与黑盒验收汇总

| 验证轨道 | 结论 | 关键闭环记录 |
| :--- | :---: | :--- |
| **通用白盒代码评审**（独立 Agent） | **Go** | 初审发现 1 项 `P1`（Pages Action 需升 Node 24 版本 `v6.0.0 / v5.0.1 / v5.0.1`）、1 项 `P2`（截图脚本关闭资源隔离）与 1 项 `P3`（死字段），均在 `456d8c8` 修复并复审通过。 |
| **前端专项代码评审**（独立 Agent） | **Go** | 初审发现 2 项 `P1`（`Button` 图标契约与轮播悬停/焦点状态机同步）与 7 项 `P2`（`Alert variant="warning"`、`.site-theater` 语义 Token、WCAG AA 对比度、`Avatar`/`ToggleGroup` 复用、Specs 窄屏表格滚动、双语文案一致性、去除死按钮），均在 `456d8c8` 修复并复审通过。 |
| **黑盒实测验收**（独立 Agent） | **有条件通过** | 初验拦截 2 项局部特写视觉缺陷（390px 移动端 `#quickstart` 复制按钮遮挡注释、1440px 英文 Hero `specs` 折 3 行）与 3 项细节，均在 `456d8c8` 修复复验通过；4/5 AC 全通过，1 项降级（`AC-5`：本地 `/open-folio/` 子路径实测通过，真实 GitHub Pages 首次部署需合入 `master` 后验证）。详见 [./acceptance.html](./acceptance.html)。 |

## 4. 遗留项与人工确认前置

- **GitHub Pages 仓库开关（发版前外部前置）**：仓库当前 `has_pages: false`，合入 `master` 发布官网前需在 GitHub `Settings → Pages` 将 Source 设为 **GitHub Actions**（不阻塞本 PR 合入 `develop`）。
- **低优可选记录（非阻塞）**：前端复审记录 1 项 `P3`（`.site-theater` 内次级复制按钮在浅色模式下 hover 时 `--fill-press` 未在深色作用域覆写），如需顺手补齐可随时微调。
- **已归档 Spike 清理待确认**：前置探索分支 `spike/official-site-prototype` 与 worktree `../open-folio-worktrees/spike-official-site-prototype` 尚未删除，待确认后清理。
