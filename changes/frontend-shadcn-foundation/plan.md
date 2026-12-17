# 实施计划：OpenFolio 前端底座重构（Tailwind v4 + shadcn `base-nova` + `DESIGN.md`）

关联文档：[requirement.md](./requirement.md) · [technical.md](./technical.md)

## 交付目标

按“先锁定设计真源、共享组件底座与跨包编译链路 → 再按业务模块垂直迁移主应用 → 最后清零旧底座并同步 Specs”的顺序推进，保证每个中间提交仓库均可编译与测试，且 `apps/web` 组件导入路径一次到位不产生二次返工。

---

## 实施任务（串行顺序：`T1 -> T2 -> T3 -> T4`）

### T1：沉淀 `DESIGN.md`、搭建 Monorepo Tailwind v4 + shadcn (`base-nova`) 底座并升级 Showcase

- **交付成果**：
  1. 以 `/home/tiger/workspace/open-folio-v1` 为真源撰写仓库根路径 `DESIGN.md`（单一 YAML frontmatter、完整章节、`Do's and Don'ts`、`Known Gaps`）。
  2. 在 `packages/ui` 配置包自引用导出（`./globals.css`、`./components/*`、`./lib/*`、`./hooks/*`，暂留原 `.` 与 `./styles.css` 供尚未迁移页面编译）、Tailwind v4（`@tailwindcss/vite` 接入 `vite.config.ts`）、`packages/ui/components.json`（`base-nova` + `@open-folio/ui/*` 别名）、`lucide-react@0.577.0`、`packages/ui/src/styles/globals.css`（映射全部 `:root`/`.dark`/移动端纯黑/`--elevation-*`/`@theme inline`/`@utility type-*`/`.of-avatar-tint`），新建 `src/lib/utils.ts` 与 `src/lib/avatar-hue.ts`。
  3. 前置打通 `apps/web` Monorepo 消费配置：添加 `tailwindcss`/`@tailwindcss/postcss`/`postcss`、`apps/web/postcss.config.mjs` 与 `apps/web/components.json`，提前验证跨包 `@open-folio/ui/*` 解析与 Next.js 编译无阻。
  4. 通过 `pnpm dlx shadcn@latest add` 在 `packages/ui/src/components/ui/` 安装全部必需 `base-nova` 原语（`button`、`badge`、`toggle`、`toggle-group`、`field`、`input`、`textarea`、`label`、`switch`、`card`、`tabs`、`separator`、`collapsible`、`avatar`、`alert`、`toast`、`empty`、`spinner`、`skeleton`、`dialog`、`alert-dialog`、`sheet`、`popover`、`dropdown-menu`、`tooltip`；不安装未使用的 `select`），按 `DESIGN.md` 定制 `cva` variants、统一 32px/28px/36px 控件高度与玻璃/发丝质感，补充导出 `PopoverClose`。
  5. 按 `shadcn/design-system-page.md` 重写 `packages/ui/preview/` 为完整 Design System Showcase（组件均从 `@open-folio/ui/components/ui/<name>` 导入，`preview.css` 独享导入 `preview-states.css`，覆盖 Foundations 实时 `ColorPair` 对比度、全量组件 `StateMatrix` 与边界态、Do/Don't 对照、配方与暗色区块）。
- **验证方式**：
  - 分别运行 `pnpm dlx shadcn@latest info -c packages/ui --json` 与 `pnpm dlx shadcn@latest info -c apps/web --json` 验证 Monorepo 路径与 `base: "base"`/`style: "nova"`/`tailwindVersion: "v4"`；
  - `node .agents/skills/shadcn/scripts/showcase-coverage.mjs packages/ui/src/components/ui packages/ui/preview` 确认 0 缺失；
  - `pnpm typecheck`、`pnpm ui:build`、`pnpm build:web`、`pnpm test` 全部通过；
  - 浏览器实测 `pnpm ui:dev` Showcase：无控制台错误、`scrollY === 0`、375px & 1280px 无溢出、浅/深色切换与 `ColorPair` 对比度核查完成。

### T2：接入 `apps/web` `.dark` 主题 / 全局 Providers 并迁移 Shell 与个人工作台流

- **前置**：T1
- **交付成果**：
  1. 移除 `apps/web/src/app/layout.tsx` 中的 `import "@open-folio/ui/styles.css"`；重写 `apps/web/src/app/globals.css` 导入 `@open-folio/ui/globals.css`（T2–T3 暂附临时 `@import "@open-folio/ui/styles.css"` 供未迁移页面使用）、`@source "../"`、将原未分层 reset 移入 `@layer base` 并定义 `--bar-h`（52px / 移动端 50px）。
  2. 将 `apps/web/src/lib/theme.ts` 与 `src/components/theme.ts` 切换为 `.dark` 类（T2–T3 暂同步 `data-theme` 以保证未迁移页暗色可读，T4 删除）；在应用根部挂载 `TooltipProvider` 与 Base UI `Toaster`；移除 `WorkspaceProvider` 的 `message` 状态与 `toastTimer`，将 `notice(text)` 改为带空串关闭防护的 `toast.add` 薄封装。
  3. 全量迁移 `workspace.tsx`、`shell.tsx`（修复 `keydown` `useEffect` 依赖、链式 `render` 复合触发器、`DropdownMenuItem onClick`、`data-[popup-open]:`）、`account-login.tsx`、`personal-home.tsx`、`personal-forms.tsx`、`account-settings.tsx`（危险确认迁至 `AlertDialog`、焦点归还迁至 `initialFocus`/`finalFocus`、提示条迁至 `Alert`、空态迁至 `Empty`、按钮加载迁至 `Spinner` + `disabled`），均直接从 `@open-folio/ui/components/ui/*` 导入。
  4. 删除 `shell.module.css`、`personal.module.css`、`account-settings.module.css`。
- **验证方式**：
  - `pnpm typecheck`、`pnpm build:web`、`pnpm test` 全部通过；
  - 浏览器实测 `pnpm dev:web`（1280px & 375px、浅/深色）：登录/注册、侧栏展开与玻璃胶囊收起、顶栏同步弹层、浅/深色切换与刷新无闪烁、Base UI Toast 弹出与空串清理、我的仓库、账号与 Token 设置、`AlertDialog` 与菜单→弹窗键盘焦点归还。

### T3：迁移 Specs 阅读与文档渲染链路

- **前置**：T2
- **交付成果**：
  1. 在 `apps/web/src/app/globals.css` 的 `@layer components` 落地 `.of-prose`（含 `.of-prose-lg`，对齐 `open-folio-v1` 阅读排版）与 `.of-lightbox` 全屏容器。
  2. 全量迁移 `reader.tsx`（三栏阅读器、`--available-height`、毛玻璃目录弹层与 TOC 抽屉的 `initialFocus`/`finalFocus`、阅读设置 `ToggleGroup` 数组值与 `Switch`）、`reading-document.tsx`（原文抽屉与 `DocumentSheet` 焦点归还）、`document.tsx`（`Empty`、`Source`、`DocumentImage` `<DialogContent showCloseButton={false} className="of-lightbox">`、`Markdown`）、`specs.tsx`（能力目录树与相关 Trails 反向链接）、`mermaid-diagram.tsx`（验证 `.dark` 联动）。
  3. 删除 `reader.module.css`、`specs.module.css`、`document.module.css`。
- **验证方式**：
  - `pnpm typecheck`、`pnpm build:web`、`pnpm test` 全部通过；
  - 浏览器实测 Specs 页面（1280px & 375px、浅/深色）：三栏折叠与专注阅读、字号切换、Markdown/表格/代码块/Mermaid 图表与主题同步、全屏 Lightbox（无双关闭按钮）、右侧 TOC 高亮与焦点跳转、原文抽屉与相关 Trails 跳转。

### T4：迁移 Trails（对齐 `open-folio-v1` 视觉）、清零旧底座并同步 Specs 与评审闭环

- **前置**：T3
- **交付成果**：
  1. 全量迁移 `trails-directory.tsx`、`trail-detail.tsx`、`trail-collaborators.tsx`：恢复 `open-folio-v1` 页面骨架（`pt-[var(--bar-h)]`、`max-w-[1120px]`、`type-page-title` 页首、无框 0.5px 发丝列表、6px 无边框筛选 chip、软底白卡四阶段看板、v1 风格详情阶段流与关系行、`Alert` 诊断块、`DropdownMenuCheckboxItem closeOnClick={false}`、`PopoverClose`），删除 `trails.module.css` 与 `trail-collaborators.module.css`。
  2. 彻底清零旧底座：删除 `packages/ui` 旧手写源码（原 `src/index.tsx`、`src/styles.css`、`src/utils.ts` 及原 `src/components/*.tsx` 中已替换文件）、移除 `radix-ui` 依赖、收口 `packages/ui/src/index.ts` 与 `package.json` `exports`（`"./styles.css": "./src/styles/globals.css"`，移除临时 `"./globals.css"`）；在 `apps/web/src/app/globals.css` 改为 `@import "@open-folio/ui/styles.css";` 并移除临时 `data-theme` 同步与多余 `*.module.css` 类型声明。
  3. 同步更新 `docs/project/specs/ui-kit/spec.md` 与 `packages/ui/README.md` 为新的 Tailwind v4 + `base-nova` + `DESIGN.md` 契约。
- **验证方式**：
  - 静态扫描确认仓库零残留 `.of-ui-`、`--of-`、业务 `*.module.css`、`radix-ui`、`asChild`、`data-theme`、`space-x/y-` 与原始调色板色；
  - 运行全量校验：`pnpm typecheck`、`pnpm ui:build`、`pnpm build:web`、`pnpm test`、`showcase-coverage.mjs`；
  - 浏览器端到端验收 Trails 与全站（1280px & 375px、浅/深色）并记录实测结果到 `execution.md`；
  - 派发独立空上下文子代理执行 `frontend-development/references/code-review.md` 评审门禁，修复全部阻塞项直至 `Go`。

---

## 端到端收尾验收

- 执行完成后在 Change 工作区打开 Draft PR 并登记到 `change.json`，补齐 `execution.md`（范围、验证命令/结果、对比度发现与已知限制），推进至 `accept` 等待人工验收后归档。
