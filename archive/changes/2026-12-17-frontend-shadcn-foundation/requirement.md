# 需求说明：重构 OpenFolio 前端底座为 Tailwind v4 + shadcn (Base UI) 与 `DESIGN.md` 体系

## 目标与背景

仓库已配置 `frontend-development`、`shadcn` 与 `frontend-design` 三套前端工程规范 skill，但当前 OpenFolio 前端（`packages/ui` + `apps/web`）仍停留在“无 Tailwind 运行时、手写 1,031 行 `.of-ui-*` CSS 与 8 个业务 CSS Modules、无 `DESIGN.md`、组件 API 分叉”的旧底座上，导致后续迭代无法直接使用 `shadcn` CLI 与新规范，且 v2 新实现的 `Trails` 页面偏离了 `open-folio-v1` 的完整视觉语言。

本次 Change 的直接技术目标：
1. 以隔壁 `open-folio-v1` 的完整视觉实现为真源，在仓库根目录沉淀规范的 `DESIGN.md`（修正控件高度对齐、排版阶梯与硬编码色值瑕疵）；
2. 将 `@open-folio/ui` 升级为标准的 **Tailwind CSS v4 + shadcn (`base-nova` / Base UI) + `cva` + `lucide-react`** 共享组件库，支持 `pnpm dlx shadcn@latest add` 开箱即用；
3. 将 `packages/ui/preview/` 升级为符合 `shadcn` 规范的 **OpenFolio Design System Showcase**；
4. 将 `apps/web` 全部业务页面与 8 个 CSS Modules 全量迁移至 Tailwind v4 语义类与标准 shadcn 原语，补齐 `Trails` 页面与 `open-folio-v1` 一致的完整视觉质感，并彻底移除 `.of-ui-*`、`--of-*` 与 `radix-ui` 旧底座。

---

## 范围、变更与非目标

### 纳入范围（Current -> Target）

1. **设计系统真源（新增）**
   - `无 DESIGN.md` -> 根路径新增 `DESIGN.md`（遵循 `frontend-development/references/design-md.md` 规范的 YAML frontmatter + 完整章节与 `Do's and Don'ts`），色彩、材质（玻璃浮层、0.5px 发丝描边、暖石窗底、陶土强调、移动端深色纯黑）、排版与页面节奏以 `/home/tiger/workspace/open-folio-v1` 为准，并统一控件高度（`h-8` 32px 默认、`h-7` 28px 小号、`h-9` 36px 大号）。
2. **共享组件库 `@open-folio/ui`（破坏性升级）**
   - `手写纯 CSS (.of-ui-* / --of-*) + radix-ui@1.6.7 + 非标准 API` -> **Tailwind CSS v4 + `@base-ui/react` (`base-nova`) + `cva` + `clsx`/`tailwind-merge` + `lucide-react` + 标准 shadcn 组件源码**。
   - 移除 `Button loading`/`variant="primary"|"danger"`、`IconButton`、`Badge tone`、`Menu*`、`SegmentedControl`、`EmptyState`、`TabbedCard` 等非标准分叉 API，统一为标准 shadcn 组合（`Button` + `Spinner`/`data-icon`、`Badge variant`、`DropdownMenu*`、`ToggleGroup*`、`Empty*`、`Alert*`、`Toast`/`Toaster`、`AlertDialog*`、`Dialog*`、`Sheet*`、`Popover*`、`Tabs*`、`Card*`、`Field*`、`Input`、`Textarea`、`Label`、`Switch`、`Separator`、`Collapsible*`、`Avatar*`、`Tooltip*`、`Skeleton`），保留域无关的 `BrandMark`、`hueOf` 与 `cn`。
   - 更新 `packages/ui/components.json` 并新增 `apps/web/components.json`，使 Monorepo 下 `pnpm dlx shadcn@latest info/add/docs` 完整可用。
   - 同步更新 `docs/project/specs/ui-kit/spec.md` 与 `packages/ui/README.md`，取代旧版“不依赖 Tailwind 运行时”契约。
3. **独立设计系统预览页 `packages/ui/preview/`（升级）**
   - `手写 preview.css 的 12 节示例页（暗色存在硬编码白底）` -> 符合 `shadcn/design-system-page.md` 规范的 **OpenFolio Design System Showcase**，涵盖 Foundations（实时 WCAG 对比度色彩对、色板、排版阶梯与中英混排示例、间距/圆角/层级与玻璃材质/动效与图标）、全部已安装组件的状态矩阵（固定 `default`/`hover`/`focus`/`active`/`disabled`/`loading`/`invalid`）与边界态、Do/Don't 对照、典型配方与微缩工作台示例，并通过 `showcase-coverage.mjs` 100% 覆盖校验。
4. **主应用 `apps/web` 全量迁移与视觉对齐（破坏性样式迁移）**
   - `8 个 CSS Modules (~2,800 行) + 未分层 globals.css reset + html[data-theme="dark"] + 手搓 toast/banner/card` -> **Tailwind CSS v4 + `.dark` 主题类 + `TooltipProvider` / Base UI `Toaster` + 标准 shadcn 组件与语义工具类**。
   - 删除全部 8 个业务 CSS Modules（`shell`、`personal`、`account-settings`、`reader`、`specs`、`trails`、`document`、`trail-collaborators`），仅在 `apps/web/src/app/globals.css` 的 `@layer components` 保留 Markdown 正文阅读排版（`.of-prose`）与全屏 Lightbox 适配样式。
   - **修复 `Trails` 残缺视觉**：恢复 `open-folio-v1` 页面骨架（顶栏 `52px` 留白、`26px/680` 页首、无框发丝线列表、轻量 `7px` 圆角筛选标签、软底白卡看板、细线详情关系行与阶段流，去除粗边框盒套盒与全大写 section 标题）。
   - **清理顺带小缺陷**：修正 `shell.tsx` 快捷键 `useEffect` 缺依赖数组问题；保留既有 URL 查询路由、`PersonalProvider`/`WorkspaceProvider` 状态与缓存模型、Mermaid 沙箱渲染器与 `localStorage["openfolio.theme"]` 键名不破坏现有功能与用户主题偏好。

### 明确的非目标（Non-Goals）

- **不重新设计产品视觉方向**：不更改 OpenFolio 的暖石底、白内容面、陶土强调与玻璃浮层品牌气质。
- **不新增业务功能或改动服务端/数据契约**：不修改 `/api/*` 接口、Git 快照采集、鉴权/会话模型、Specs/Trails 数据模型或 SpecTrail CLI 逻辑。
- **不引入外部状态管理或请求库**：不引入 Redux / Zustand / TanStack Query；不重构 `PersonalProvider`、`WorkspaceProvider`、`ReadingCache` 的核心数据流。
- **不保留旧版 `.of-ui-*` / `--of-*` / `radix-ui` 兼容层**：接受一次性破坏性重构，不携带双轨样式或过渡 shim 合入主干。
- **不将 `open-folio-v1` 中 v2 已废弃的业务模块搬回**（如 v1 的 `Prototypes` 独立导航、自定义视图管理器、分享短链等，仅提取其视觉语言与排版纪律）。

---

## 技术可行性与实现路径

- **Tailwind v4 + Next.js 16 + Vite 8 共存**：`packages/ui` 使用 `@tailwindcss/vite` 编译 Showcase，并在 `packages/ui/src/styles/globals.css` 中通过 `@source "../";` 声明包内扫描范围；`apps/web` 使用 `@tailwindcss/postcss` 并导入 `@open-folio/ui/styles.css` + `@source "../";`，经 `transpilePackages: ["@open-folio/ui"]` 编译源码，无须引入额外构建工具链。
- **主题映射与 `.dark` 切换**：将 `open-folio-v1` 的全部 `--of-*` 语义色、玻璃材质、多层投影、发丝描边、圆角与动效映射至 shadcn 标准 `:root`/`.dark` 变量与自定义扩展变量，并注册到 `@theme inline` 与 `@theme`；`themeScript` 与 `useTheme()` 改为读写 `html.classList` 的 `dark` 类，保留 `openfolio.theme` 键名与系统主题监听。
- **分片平滑落地**：先在 `packages/ui/src/components/ui/` 与 `packages/ui/src/styles/globals.css` 建立完整新底座并完成 Showcase 验收，再按“Shell 与账号/仓库页 → Specs 与阅读器 → Trails 与旧底座清理”垂直迁移 `apps/web`，每一步提交后仓库均可构建与测试，最终合并前彻底删除全部旧文件与 `radix-ui` 依赖。

---

## 澄清决策记录

| 议题 | 最终决策 | 关键理由 |
| --- | --- | --- |
| Q1 底座技术栈 | 直接切换到 skill 推荐的最佳技术栈（Tailwind CSS v4 + `cva` + 标准 shadcn） | 让后续迭代可直接跑通 `shadcn` CLI 与三套新 skill，避免手工翻译样式的长期摩擦 |
| Q2 视觉方向与真源 | 不重新设计，保留现有风格；提取 `DESIGN.md` 以隔壁 `open-folio-v1` 完整实现为准 | `open-folio` v2 仅保留了部分样式且 `Trails` 偏离较多，v1 才是完整设计语言真源 |
| Q3 底层原语与 API | 选 A：`base-nova`（Base UI `@base-ui/react`）+ `.dark` + `lucide-react` + 全面对齐标准 shadcn API | 对齐 `shadcn` skill 默认主栈，趁前端组件数少一次清掉非标准 API 分叉 |
| Q4 `apps/web` 迁移范围 | 选 A：全量迁移全部 8 个 CSS Modules，不保留 `--of-*` / `.of-ui-*` 双轨兼容层 | `apps/web` 约 12 个视图文件，一次迁移彻底解决未分层 reset 与 `:global` 穿透冲突 |
| Q5 `packages/ui/preview` | 选 A：升级为符合 `shadcn/design-system-page.md` 的 Design System Showcase | 提供活体对比度、状态矩阵与 Do/Don't 验收页，保障 `DESIGN.md` 与组件库长期不漂移 |
| SpecTrail 归属 | 挂在活跃 Topic `openfolio-service` 下作为单 Change 推进 | 方向与细节已在 `discuss` 阶段全部收敛，无需按规模拆父子 Change |

---

## 验收标准

1. **视觉真源与 `DESIGN.md` 合规**
   - 存在根文件 `DESIGN.md`，包含符合规范的单一顶层 YAML frontmatter 与有序章节（含 `## Do's and Don'ts`、`## Known Gaps`），无重复顶层 key 与损坏的 `@path` 引用；
   - `DESIGN.md` 的色值、暖石/纯白/陶土/玻璃材质、0.5px 发丝线、移动端深色纯黑与页面排版规则与 `open-folio-v1` 一致，控件高度统一（默认 32px / 小号 28px / 大号 36px）。
2. **shadcn Monorepo CLI 与组件库契约**
   - 在 `packages/ui` 与 `apps/web` 运行 `pnpm dlx shadcn@latest info --json` 均能正确解析 `base: "base"`、`style: "nova"`、`tailwindVersion: "v4"`、`iconLibrary: "lucide"` 及目标路径；
   - `packages/ui/package.json` 已移除 `radix-ui`，仓库内不存在残留的 `.of-ui-*` 类、`--of-*` CSS 变量、业务 `*.module.css` 文件或 `asChild` 混用；
   - `docs/project/specs/ui-kit/spec.md` 与 `packages/ui/README.md` 已同步更新为新契约。
3. **Design System Showcase 验收**
   - `pnpm ui:build` 通过，`node .agents/skills/shadcn/scripts/showcase-coverage.mjs packages/ui/src/components/ui packages/ui/preview` 输出 0 个未覆盖组件；
   - 浏览器访问 Showcase（`pnpm ui:dev`）：无控制台错误、首屏位于 `scrollY === 0`、375px 与 1280px 均无横向溢出、浅/深色切换正常、`ColorPair` 实时显示对比度且任何低于 4.5:1 的组合均被显式识别与处理/记录、状态矩阵正确展示固定态。
4. **`apps/web` 全量迁移与视觉/交互回归**
   - `pnpm typecheck`、`pnpm ui:build`、`pnpm build:web`、`pnpm test` 全部通过；
   - 浏览器在 1280px 与 375px、浅色与深色模式下逐模块验收：登录/注册页、我的仓库（空态/列表/提示条/添加仓库弹窗）、账号与 Token（列表/菜单/重命名与删除确认 `AlertDialog`）、Specs 阅读页（三栏布局、树目录、Markdown/表格/代码/Mermaid 图表、Lightbox、右侧 TOC、阅读设置、原文抽屉）、Trails（进行中关联视图、桌面四阶段看板、筛选菜单与 7px 轻量 chip、历史归档、Trail 详情页与无顶栏遮挡）；
   - 主题切换（浅/深色切换、刷新不闪烁、兼容已有 `localStorage["openfolio.theme"]` 值）与 Toast 提示（Base UI `Toaster`）工作正常，Mermaid 图表随主题切换重渲染；
   - **负向约束**：不得在业务调用处出现 raw Tailwind 调色板类（如 `bg-blue-500`）、消费侧 `dark:` 颜色补丁、`space-x/y-*`、手动 `z-*` 覆盖浮层组件、或用 `className` 覆写共享组件颜色/字号语义；
   - 提交前完成由独立空上下文子代理执行的 `frontend-development` 代码评审门禁并取得 `Go` 结论。

---

## 证据、冲突与参考来源

- **已核实冲突（将由本次 Change 正式取代）**：[docs/project/specs/ui-kit/spec.md](../../../../docs/project/specs/ui-kit/spec.md) 当前规定 `@open-folio/ui` “使用 `of-ui-` 类名前缀与 `--of-*` CSS 变量……不依赖 Tailwind 运行时工具类”，本次已获用户确认打破该约定并在归档前同步更新 Spec。
- **视觉真源参考（本地已核查，2026-12-17）**：
  - `/home/tiger/workspace/open-folio-v1/packages/ui/src/styles.css`
  - `/home/tiger/workspace/open-folio-v1/src/components/shell.module.css`
  - `/home/tiger/workspace/open-folio-v1/src/components/personal.module.css`
  - `/home/tiger/workspace/open-folio-v1/src/components/change-directory.module.css`
  - `/home/tiger/workspace/open-folio-v1/src/components/reader.module.css`
  - `/home/tiger/workspace/open-folio-v1/src/components/change-reading.module.css`
  - `/home/tiger/workspace/open-folio-v1/src/components/change-materials.module.css`
  - `/home/tiger/workspace/open-folio-v1/src/components/archive-timeline.module.css`
  - `/home/tiger/workspace/open-folio-v1/src/components/prototypes.module.css`
- **技能规范参考**：`.agents/skills/frontend-development/`、`.agents/skills/shadcn/`。
