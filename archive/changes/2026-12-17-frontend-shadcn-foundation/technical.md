# 技术设计：OpenFolio 前端底座重构（Tailwind v4 + shadcn `base-nova` + `DESIGN.md`）

## 1. 端到端架构与依赖流

重构后的前端视觉与样式数据流收敛为单一真源链路：

```text
/DESIGN.md (视觉真源：YAML tokens + 排版/材质/组件配方 + Do's & Don'ts)
        │
        ▼ 精确映射（保持 Hex/RGBA 原值，不擅自改色）
packages/ui/src/styles/globals.css
  ├── @import "tailwindcss" + "tw-animate-css" + "shadcn/tailwind.css"
  ├── @custom-variant dark (&:is(.dark *));
  ├── @source "../";                              (扫描 packages/ui 组件源码)
  ├── :root / .dark / @media (max-width:760px) .dark (语义、玻璃、控件底与 --elevation-* token)
  ├── @theme inline (色彩/圆角/字体/--shadow-* 引用 --elevation-*，避免自引用循环)
  └── @utility type-* (排版阶梯工具类，避免与 text-* 颜色冲突)
        │
        ├──▶ packages/ui/src/components/ui/*      (shadcn base-nova + cva 定制，包自引用 @open-folio/ui/*)
        │       └──▶ packages/ui/preview/         (Vite 8 + @tailwindcss/vite Showcase；仅 preview 独享 preview-states.css)
        │
        └──▶ apps/web/src/app/globals.css         (Next.js 16 + @tailwindcss/postcss)
                ├── @import "@open-folio/ui/styles.css"; (T1-T3 过渡期用 @open-folio/ui/globals.css，T4 收口为 styles.css)
                ├── @source "../";                (扫描 apps/web 源码)
                ├── @layer base                   (轻量文档根样式与 --bar-h 变量)
                └── @layer components             (.of-prose 正文排版 / .of-lightbox)
```

### Monorepo 路径、导出与 `components.json` 契约

为避免 `packages/ui` 内部 tsconfig 别名（`@ui/*`）泄漏到 `apps/web` 导致 Next.js `transpilePackages` 与 `tsc` 跨包解析失败，**`packages/ui` 统一使用包自引用 `@open-folio/ui/*`**（由 `package.json` `exports` 驱动，TS `moduleResolution: "bundler"`、Vite 8、Next.js 16 原生解析）：

- **`packages/ui/package.json` 最终导出与依赖**：
  - 最终 `exports`（T4 清零旧文件后）：
    - `"."`: `"./src/index.ts"`
    - `"./styles.css"`: `"./src/styles/globals.css"`
    - `"./components/*"`: `"./src/components/*"`
    - `"./lib/*"`: `"./src/lib/*"`
    - `"./hooks/*"`: `"./src/hooks/*"`
  - *T1–T3 分支内过渡导出*：T1 新增 `"./globals.css": "./src/styles/globals.css"` 与 `"./components/*"`, `"./lib/*"`, `"./hooks/*"`，暂留原 `"."` 与 `"./styles.css"` 供尚未迁移的页面编译；T4 删除旧文件与 `"./globals.css"`，将 `"./styles.css"` 指向 `"./src/styles/globals.css"`、将 `"."` 指向 `"./src/index.ts"`。
  - 运行依赖：`@base-ui/react`、`class-variance-authority`、`clsx`、`tailwind-merge`、`lucide-react`（固定 `"0.577.0"` 与 `apps/web/package.json` 对齐，避免双份依赖；T4 移除 `radix-ui`）。
  - 开发依赖新增：`tailwindcss`、`@tailwindcss/vite`、`tw-animate-css`、`shadcn`（按 `shadcn@latest init --base base --preset nova` 实际需求对齐）。
- **`packages/ui/vite.config.ts`**：在 `plugins` 中加入 `tailwindcss()`（来自 `@tailwindcss/vite`），确保 `pnpm ui:dev` / `pnpm ui:build` 原生编译 Tailwind v4 与包自引用导入。
- **`packages/ui/components.json`**：
  ```json
  {
    "$schema": "https://ui.shadcn.com/schema.json",
    "style": "base-nova",
    "rsc": true,
    "tsx": true,
    "tailwind": {
      "config": "",
      "css": "src/styles/globals.css",
      "baseColor": "stone",
      "cssVariables": true
    },
    "iconLibrary": "lucide",
    "aliases": {
      "components": "@open-folio/ui/components",
      "ui": "@open-folio/ui/components/ui",
      "utils": "@open-folio/ui/lib/utils",
      "lib": "@open-folio/ui/lib",
      "hooks": "@open-folio/ui/hooks"
    }
  }
  ```
- **`apps/web/components.json`**：
  ```json
  {
    "$schema": "https://ui.shadcn.com/schema.json",
    "style": "base-nova",
    "rsc": true,
    "tsx": true,
    "tailwind": {
      "config": "",
      "css": "../../packages/ui/src/styles/globals.css",
      "baseColor": "stone",
      "cssVariables": true
    },
    "iconLibrary": "lucide",
    "aliases": {
      "components": "@/components",
      "ui": "@open-folio/ui/components/ui",
      "utils": "@open-folio/ui/lib/utils",
      "lib": "@/lib",
      "hooks": "@/hooks"
    }
  }
  ```
- **统一消费端导入约定**：`apps/web` 与 `packages/ui/preview` 均从 `@open-folio/ui/components/ui/<name>` 导入 shadcn 原语（同时满足 `apps/web/components.json`、`showcase-coverage.mjs` 正则 `/\/ui\/${name}["']/` 与按需加载，T2–T3 迁移的文件在 T4 无需二次改 import），工具与品牌资产从 `@open-folio/ui/lib/utils`、`@open-folio/ui/lib/avatar-hue`、`@open-folio/ui/components/brand-mark` 导入；`packages/ui/src/index.ts` 仅作为公共汇总入口。
- **`apps/web/postcss.config.mjs`**：导出 `{ plugins: { "@tailwindcss/postcss": {} } }`；`apps/web/package.json` `devDependencies` 添加 `tailwindcss`、`@tailwindcss/postcss`、`postcss`；`apps/web/next.config.ts` 保持 `transpilePackages: ["@open-folio/ui"]`。

---

## 2. `DESIGN.md` 与样式 Token 映射契约

以 `open-folio-v1` 为真源提取 `/DESIGN.md`，遵循 `frontend-development/references/design-md.md` 规范。

### 2.1 语义色彩映射（保留原始 Hex / RGBA，不转为 OKLCH）

| OpenFolio 视觉语义（来源：`open-folio-v1`） | Light (`:root`) | Dark (`.dark`) | shadcn / 扩展 CSS 变量 |
| --- | --- | --- | --- |
| 工作台窗口底（承载侧栏） | `#f1f1ee` | `#131313`（≤760px: `#000000`） | `--window` / `--sidebar` |
| 主内容圆角工作面 / 卡片底 | `#ffffff` | `#1c1c1e`（≤760px: `#000000`） | `--background` / `--card` |
| 浅暖辅助面（看板列/代码块/表头/提示框） | `#f8f8f6` | `#19191b`（≤760px: `#0e0e0f`） | `--surface-subtle` |
| 柔和容器底（分段槽/中性标签） | `#efefec` | `#2a2a2d`（≤760px: `#1f1f21`） | `--muted` / `--secondary` |
| 抬升激活面（Tab/分段选中项/胶囊激活项） | `#ffffff` | `#2c2c2f`（≤760px: `#1c1c1e`） | `--surface-raised` |
| 轮廓控件底 / 悬停底（`Button outline`） | `#ffffff` / `#f8f8f6` | `#2a2a2d` / `#343437` | `--control-bg` / `--control-hover` |
| 浮层底（对话框实底 / 玻璃弹层底） | `#ffffff` / `rgba(250,250,248,0.6)` | `#232326` / `rgba(42,42,46,0.62)` | `--popover` / `--glass` |
| 主文字 / 标题 | `#1d1d1b` | `#ececea` | `--foreground` / `--card-foreground` / `--popover-foreground` |
| 次级正文 | `#55554f` | `#ababa5` | `--foreground-secondary` |
| 弱辅助文字 / 占位符 | `#85857e` | `#8a8a84` | `--muted-foreground` |
| 极弱分隔文字 | `#b4b4ad` | `#5c5c58` | `--foreground-subtle` |
| 陶土主强调填充 / 前景 | `#a8502c` / `#ffffff` | `#e8926b` / `#23130b` | `--primary` / `--primary-foreground` |
| 主强调悬停 / 文本链接 / 柔底 / 细线 | `#94451f` / `#94451f` / `rgba(168,80,44,0.1)` / `rgba(168,80,44,0.34)` | `#f1a886` / `#f1a886` / `rgba(232,146,107,0.15)` / `rgba(241,168,134,0.4)` | `--primary-hover` / `--primary-text` / `--primary-soft` / `--primary-line` |
| 交互态填充（hover / selected / press） | `rgba(30,30,24,0.045)` / `0.065` / `0.085` | `rgba(255,255,255,0.05)` / `0.075` / `0.09` | `--accent` / `--fill-selected` / `--fill-press` |
| 边框（常规 / 强对比输入边） | `rgba(30,30,24,0.085)` / `rgba(30,30,24,0.14)` | `rgba(255,255,255,0.075)` / `rgba(255,255,255,0.13)` | `--border` / `--input` |
| 焦点环 | `#a8502c` | `#e8926b` | `--ring` |
| 状态色：成功 / 警告 / 危险（前景 + 柔底） | `#1c6f4a`+`rgba(28,111,74,0.1)` / `#9a5c06`+`rgba(204,133,18,0.13)` / `#c4372c`+`rgba(196,55,44,0.09)` | `#5ccb94`+`rgba(92,203,148,0.13)` / `#e7ad4c`+`rgba(231,173,76,0.14)` / `#ff7b6e`+`rgba(255,123,110,0.13)` | `--success`/`--success-soft`、`--warning`/`--warning-soft`、`--destructive`/`--destructive-soft` |
| Tooltip 对比底/字 | `#1f1f1d` / `#f4f4f2` | `#3a3a3e` / `#f4f4f2` | `--tooltip` / `--tooltip-foreground` |
| 玻璃与遮罩（强玻璃/内高光/外边线/顶栏/抽屉/遮罩） | 保持 v1 精确 rgba 与 `blur(24px) saturate(1.8)` | 保持 v1 精确 rgba | `--glass-strong`、`--glass-edge`、`--glass-line`、`--bar-glass`、`--sheet-glass`、`--scrim` |

> **对比度核查要点**：Showcase 的 `ColorPair` 对全部配对做实时 WCAG 测量；`--muted-foreground` (`#85857e`) 在 `#ffffff` 上对比度约 3.7:1（仅用于次要元信息与图标，不得用于正文），将在 `DESIGN.md` `Colors` 与 `Known Gaps` 中明确标注。

### 2.2 几何、高度、投影、排版与布局变量

- **圆角（`@theme inline` 钉死）**：`--radius-sm: 6px`、`--radius-md: 8px`、`--radius-lg: 8px`、`--radius-xl: 12px`、`--radius-2xl: 14px`、`--radius-3xl: 16px`、`--radius-4xl: 9999px`。
- **统一控件高度（联动对齐）**：`default = h-8 (32px)`、`sm = h-7 (28px)`、`lg = h-9 (36px)`；Icon 按钮 `size-8` / `size-7 (icon-sm)` / `size-6 (icon-xs)`。
- **暗色联动投影（规避 CSS 变量自引用循环）**：
  - 在 `:root` 与 `.dark` 分别定义 `--elevation-xs`、`--elevation-surface`、`--elevation-pop`、`--elevation-capsule`（精确还原 `open-folio-v1` 多层投影）；
  - 在 `@theme inline` 中映射：`--shadow-xs: var(--elevation-xs); --shadow-surface: var(--elevation-surface); --shadow-pop: var(--elevation-pop); --shadow-capsule: var(--elevation-capsule);`。
- **布局变量**：在 `apps/web/src/app/globals.css` `:root`（及 `Shell`）定义 `--bar-h: 52px`（`@media (max-width: 760px)` 下 `50px`），避免删除 `shell.module.css` 后各页面 `pt-[var(--bar-h)]` 失效。
- **字体与 `type-*` 排版工具类**：保留系统无衬线 `--font-sans` 与等宽 `--font-mono`；在 `packages/ui/src/styles/globals.css` 定义 `@utility type-page-title`、`type-doc-h1`、`type-section`、`type-card-title`、`type-body`、`type-prose`、`type-caption`、`type-mono`。
- **暗色响应的按名取色头像**：`packages/ui/src/lib/avatar-hue.ts` 导出 `hueOf(name)` 与 `avatarHueStyle(name)`（**仅返回 `{ "--avatar-hue": hueOf(name) } as CSSProperties`**，不内联写死颜色）；明暗 HSL 色值与方形字标渐变定义在 `packages/ui/src/styles/globals.css` 的 `.of-avatar-tint` / `.of-avatar-square`（含 `.dark` 规则），确保切换 `.dark` 时无需 React 重渲染即实时生效。
- **Showcase 状态固定样式隔离**：`preview-states.css`（`@custom-variant hover/focus-visible/active`）仅由 `packages/ui/preview/preview.css` 在 `@import "../src/styles/globals.css";` 之后引入，绝不进入 `packages/ui/src/styles/globals.css` 或 `apps/web` 生产构建。

---

## 3. 共享组件库契约与 Base UI 行为映射

### 3.1 `packages/ui/src/components/ui/` 组件清单（按需安装，零闲置组件）

| 分类 | 文件 | `DESIGN.md` 关键定制 |
| --- | --- | --- |
| Actions | `button.tsx`, `badge.tsx`, `toggle.tsx`, `toggle-group.tsx` | `Button` 统一 `h-8`/`h-7`/`h-9`，`outline` 使用 `--control-bg`/`--control-hover` + `shadow-xs`，`default` 保留陶土微高光与按下微沉；`Badge` 新增 `accent`/`success`/`warning`/`danger` 柔底语义 variant；`ToggleGroup` 复用 v1 分段槽质感 |
| Inputs | `field.tsx`, `input.tsx`, `textarea.tsx`, `label.tsx`, `switch.tsx` | `Input`/`Textarea` 统一 `h-8`、发丝描边与陶土焦点环；`Switch` 选中态采用 `--primary`（暂不安装零调用方的 `select.tsx`，未来需要时直接 `shadcn add select`） |
| Layout & Nav | `card.tsx`, `tabs.tsx`, `separator.tsx`, `collapsible.tsx` | `Card` 柔和表面影与发丝边界；`TabsList` 支持 `default`（分段槽）与 `line`（陶土底线） |
| Data Display | `avatar.tsx` | 标准 `Avatar`/`AvatarImage`/`AvatarFallback`，配合 `avatarHueStyle` + `.of-avatar-tint`/`.of-avatar-square` |
| Feedback | `alert.tsx`, `toast.tsx`, `empty.tsx`, `spinner.tsx`, `skeleton.tsx` | `Alert` 扩展 `warning`/`success` 柔色无框提示卡；`toast.tsx` 采用 Base UI 原生 `ToastProvider` + `Toaster` + `toast` 管理器（毛玻璃底部浮层） |
| Overlays | `dialog.tsx`, `alert-dialog.tsx`, `sheet.tsx`, `popover.tsx`, `dropdown-menu.tsx`, `tooltip.tsx` | `Popover`/`DropdownMenu`/`Sheet` 使用玻璃材质 token；`Dialog`/`AlertDialog` 实底大圆角 + 模糊遮罩；`Popover` 补充导出 `PopoverClose`；`Tooltip` 使用全局 `TooltipProvider` |

### 3.2 旧 API 与 Radix -> Base UI 行为契约对照

| 旧用法（Radix / 自定义） | 新标准用法（Base UI `base-nova`） |
| --- | --- |
| `<Button variant="primary" loading={busy}>` / `variant="default"` / `variant="danger"` | `<Button disabled={busy}>{busy && <Spinner data-icon="inline-start" />}...</Button>` / `variant="outline"` / `variant="destructive"` |
| `<IconButton aria-label="关闭" tooltip><X /></IconButton>` | `<Tooltip><TooltipTrigger render={<Button variant="ghost" size="icon-sm" aria-label="关闭"><X /></Button>} /><TooltipContent>关闭</TooltipContent></Tooltip>` |
| 复合触发器（`Tooltip` + `MenuTrigger` / `PopoverTrigger`，见 `shell.tsx:408`、`reader.tsx:321`） | Base UI 链式 `render`：`<TooltipTrigger render={<DropdownMenuTrigger render={<Button ... />} />} />`（禁止中间包裹元素） |
| `<Badge tone="success">` | `<Badge variant="success">` |
| `<Menu>` + `<MenuItem onSelect={...}>` + `onSelect={(e) => e.preventDefault()}` | `<DropdownMenu>` + `<DropdownMenuGroup>` + `<DropdownMenuItem onClick={...}>`；多选保持打开用 `<DropdownMenuCheckboxItem closeOnClick={false}>` |
| `<SegmentedControl value={v} onValueChange={fn} />` | `<ToggleGroup value={[v]} onValueChange={(next) => next[0] && fn(next[0])}>`（Base UI 数组值契约） |
| `<EmptyState title="..." icon={...} action={...}>` | `<Empty><EmptyHeader><EmptyMedia variant="icon">...</EmptyMedia><EmptyTitle>...</EmptyTitle><EmptyDescription>...</EmptyDescription></EmptyHeader><EmptyContent>...</EmptyContent></Empty>` |
| 焦点管理：`onOpenAutoFocus` / `onCloseAutoFocus`（`personal-forms.tsx:50`、`account-settings.tsx:307`、`reader.tsx:266,278,408`、`reading-document.tsx:76,135,138`） | 迁移至 Base UI `Popup` 的 **`initialFocus`** 与 **`finalFocus`**（支持 `boolean \| RefObject \| (() => HTMLElement \| null \| boolean)`）：如 `account-settings.tsx` 菜单触发弹窗时传 `finalFocus={false}` 避免菜单抢回焦点、弹窗关闭通过 `finalFocus={triggerRef}` 归还焦点；`reader.tsx` 目录弹层与 TOC 抽屉用 `initialFocus` 聚焦 `[aria-current]`、用 `finalFocus` 按跳转意图聚焦正文或返回触发按钮 |
| 浮层打开态属性与可用高度变量（`[data-state="open"]`、`--radix-popper-available-height`） | Base UI 触发器使用 **`data-[popup-open]:`**（弹层用 `data-[open]:`），最大高度使用 **`--available-height`** |
| `DocumentImage` 全屏 Lightbox（`document.tsx:94`）与 `SheetBody` | `<DialogContent showCloseButton={false} className="of-lightbox ...">` 避免与 `yarl` 工具栏出现双关闭按钮；原 `SheetBody` 直接用 `<div className="flex-1 min-h-0 overflow-auto px-5 pb-6 pt-1.5">` 组合 |
| `WorkspaceProvider` `message` + `toastTimer` + `Shell` `.toast` | 删除 `message` 状态与 `toastTimer` ref；`notice(text)` 保留外部签名并改为薄包装：维护 `activeToastId` ref，空字符串（如 `account-settings.tsx:107` `notice("")`）时关闭当前 toast 且绝不弹出空白提示，非空时调用 `toast.add({ title: text })` |
| `PersonalDialog` 危险确认弹窗 / `.banner` / `.diagBox` | `AlertDialog`（保留表单弹窗用 `Dialog` + `DialogHeader`/`DialogTitle`/`DialogDescription`/`DialogFooter`） / `<Alert variant="warning" \| "destructive">` |

---

## 4. `apps/web` 主题、过渡契约与视觉对齐细节

1. **主题切换（`.dark` 类）与 T2–T3 中间态安全**：
   - `apps/web/src/lib/theme.ts` 保留 `THEME_STORAGE_KEY = "openfolio.theme"`；`themeScript` 与 `setTheme()` 改为切换 `document.documentElement.classList.toggle("dark", theme === "dark")`；`readTheme()` 与 `useTheme()` 监听 `attributeFilter: ["class"]`。
   - *T2–T3 过渡期*：为保证尚未迁移的 Specs/Trails 页面在分支中间提交里暗色模式不破损，T2 移除 `apps/web/src/app/layout.tsx` 中的 `import "@open-folio/ui/styles.css"`，改为在 `apps/web/src/app/globals.css` 中顺序导入 `@open-folio/ui/globals.css` 与临时 `@open-folio/ui/styles.css`（旧 reset 已移入 `@layer base` 不干扰 Tailwind utilities），且 `themeScript`/`setTheme` 在 T2–T3 暂同步写 `data-theme`；**T4 彻底删除临时 `styles.css` 导入与 `data-theme` 同步代码**，最终零双轨残留。
2. **Markdown 正文与 Lightbox**：`apps/web/src/app/globals.css` 的 `@layer components` 仅保留 `.of-prose`（含大字号 `.of-prose-lg`，忠实还原 `open-folio-v1/src/components/reader.module.css` 排版）与 `.of-lightbox`。
3. **Trails 恢复 `open-folio-v1` 视觉语法**：
   - 统一采用目录页壳层 `pt-[var(--bar-h)]` + `max-w-[1120px] mx-auto px-10 pb-24` + `type-page-title` 页首；
   - 关联视图与归档采用无框 `0.5px` 发丝列表与轻悬浮 `rounded-[10px]` 行，Topic 分组用轻盈分组头与 0.5px 内描边容器替代 `1px` 粗边框灰头大卡片，移除 `uppercase` section 标题；
   - 筛选芯片采用 `rounded-sm` (`6px`) `bg-fill-selected` 无边框样式；桌面四阶段看板采用 `bg-surface-subtle rounded-xl p-2.5` 软底列 + 纯白 `bg-card shadow-xs hover:shadow-pop` 卡片；`TrailDetail` 概览复用 v1 的 `30px` 标题、圆点连线 `stage-flow`、`Alert` 诊断块与 `0.5px` 底线关系行。
4. **安全、失败路径与回滚**：
   - 保持 `localStorage` 不可用时的安全降级、`next.config.ts` 安全头、`/diagram-renderer` 严格 CSP、`safeEmbedUrl()`、`ReactMarkdown skipHtml` 等全部安全边界；
   - 迁移 `shell.tsx` 时修复快捷键 `useEffect` 缺依赖数组问题；
   - 纯前端样式与组件重构，不涉及持久化数据或后端协议变更，任意阶段均可通过 Git 直接回退。

---

## 5. 关键权衡与被否决方案

- **否决：在 `packages/ui` 保留 `@ui/*` 别名或 `--of-*`/`.of-ui-*` 兼容层** — `@ui/*` 会破坏跨包类型检查与构建，兼容层会造成长期双轨；采用 `@open-folio/ui/*` 包自引用 + 新路径隔离并在 T4 一次性删除旧文件最干净。
- **否决：提前安装零调用方的 `select.tsx`** — `apps/web` 无调用点，推迟至真实表单需要时再 `shadcn add select`。
- **否决：引入 `next-themes` 或将 Showcase 合并进 `apps/web`** — 现有 38 行主题脚本 + `useSyncExternalStore` 零依赖且完美适配 Mermaid 联动；独立 Vite Showcase 保持无后端独立校验能力且不增大生产应用体积。

---

## 6. 验证策略

| 验证维度 | 具体命令 / 检查方式 |
| --- | --- |
| 静态类型与构建 | `pnpm typecheck`、`pnpm ui:build`、`pnpm build:web`、`pnpm test` |
| `DESIGN.md` 规范校验 | 校验单一 YAML frontmatter、无重复键、无断链 `@path`；环境允许时运行 `pnpm dlx @google/design.md lint DESIGN.md` |
| shadcn Monorepo CLI | 分别在 `packages/ui` 与 `apps/web` 运行 `pnpm dlx shadcn@latest info --json` 验证配置与跨包路径 |
| Showcase 覆盖率 | `node .agents/skills/shadcn/scripts/showcase-coverage.mjs packages/ui/src/components/ui packages/ui/preview` 输出 0 缺失 |
| 残留与规范扫描 | 确认零 `.of-ui-`、零 `--of-`、零业务 `*.module.css`、零 `radix-ui`、零 `asChild`、零 `data-theme`、零 `space-x/y-`、零原始调色板色 |
| 真实浏览器验收 | 启动 `pnpm ui:dev` (10683) 与 `pnpm dev:web` (10681)，在 1280px & 375px、浅色 & 深色下实测所有页面、键盘焦点流（菜单→弹窗/目录弹层/TOC 抽屉）、Toast 与 Showcase（`scrollY === 0`、无溢出、无控制台错误、`ColorPair` 对比度核查） |
| 独立代码评审门禁 | 提交前派发空上下文独立子代理按 `.agents/skills/frontend-development/references/code-review.md` 执行评审并达成 `Go` |
