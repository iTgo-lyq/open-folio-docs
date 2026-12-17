# 执行与验证记录

## 实际交付范围

1. **设计真源（`DESIGN.md`）**：基于 `open-folio-v1` 提取并建立仓库根 [`DESIGN.md`](../../../../DESIGN.md)，包含完整 YAML frontmatter 与 11 个标准章节（暖石窗底 `#f1f1ee`、纯白圆角工作面 `#ffffff`、陶土强调 `#a8502c`/`#e8926b`、0.5px 发丝线、毛玻璃浮层、移动深色 `#000000` OLED 底面、32/28/36px 控件高度与 `type-*` 排版阶梯）。
2. **共享组件库底座（`packages/ui`）**：
   - 接入 Tailwind CSS v4（`@tailwindcss/vite`）、`cva`、`clsx`、`tailwind-merge`、`lucide-react@0.577.0` 与 shadcn `base-nova`（`@base-ui/react`）；删除 `radix-ui` 与旧 `.of-ui-*`/`--of-*` 实现及冗余 `cn` 依赖。
   - 建立 `packages/ui/components.json` 与 `apps/web/components.json` Monorepo 协同配置。
   - 在 `packages/ui/src/styles/globals.css`（导出为 `@open-folio/ui/styles.css`）实现全部语义 Token、`:root`/`.dark`/移动 OLED 映射、`@theme inline`、`@utility type-*` 与 `.of-glass*`/`.of-scrim`/`.of-avatar-*`。
   - 通过 shadcn CLI 安装并按 `DESIGN.md` 适配 25 个 `base-nova` 组件（`alert`、`alert-dialog`、`avatar`、`badge`、`button`、`card`、`collapsible`、`dialog`、`dropdown-menu`、`empty`、`field`、`input`、`label`、`popover`、`separator`、`sheet`、`skeleton`、`spinner`、`switch`、`tabs`、`textarea`、`toast`、`toggle`、`toggle-group`、`tooltip`）。
   - 将 `packages/ui/preview/` 升级为完整 Design System Showcase（Foundations、实时 WCAG `ColorPair`、`StateMatrix`、25/25 组件覆盖、Do & Don't 与浅/局部暗色工作台配方）。
3. **主应用全量迁移（`apps/web`）**：
   - 接入 `@tailwindcss/postcss` 与 `@import "@open-folio/ui/styles.css"` + `@source "../"`；切换 `<html class="dark">` 主题真源并保留 `openfolio.theme` 存储键。
   - 全局接入 `<TooltipProvider>` + `<Toaster>`，移除 `WorkspaceContext` 手写 `message`/`toastTimer`，保留 `notice("")` 仅关闭不弹出空白 Toast 契约。
   - 迁移全部前端页面与组件（`Shell`、`AccountLogin`、`PersonalHome`、`PersonalForms`、`AccountSettings`、`Reader`、`ReadingDocument`、`Document`、`MermaidDiagram`、`Specs`、`TrailsDirectory`、`TrailDetail`、`TrailCollaborators`），彻底删除全部 8 个 `*.module.css` 文件，在 `apps/web/src/app/globals.css` 仅保留 `@layer components` 下的 `.of-prose` 与 `.of-lightbox`。
   - 恢复 Trails 相对 `open-folio-v1` 的视觉语法：补齐 `pt-[var(--bar-h)]` 顶栏让位、`type-page-title` 26px 标题、无框 0.5px 发丝线列表、`rounded-sm` 无边框筛选 Chip、`bg-surface-subtle` 看板列与白色轻投影卡片、无全大写眉标。
4. **文档与 Spec 同步**：更新 `docs/project/specs/ui-kit/spec.md` 与 `packages/ui/README.md`。

## 验证结果

| 校验项 | 命令 / 方式 | 结果 |
| --- | --- | --- |
| UI 包类型检查与 Vite 构建 | `pnpm ui:build` | 通过（`index-*.css` 79.53 kB，`index-*.js` 548.47 kB） |
| Web 类型检查 | `pnpm --filter @open-folio/web typecheck` | 通过（0 错误） |
| Web 生产构建 | `pnpm build:web` | 通过（Next.js 16.3.7 Turbopack 全路由编译成功） |
| Web 单元测试 | `pnpm --filter @open-folio/web test` | 通过（6/6 pass） |
| Showcase 组件覆盖率 | `node .agents/skills/shadcn/scripts/showcase-coverage.mjs packages/ui/src/components/ui packages/ui/preview` | 通过（`25/25 components shown.`） |
| shadcn Monorepo 诊断 | `pnpm dlx shadcn@latest info -c packages/ui --json` & `-c apps/web --json` | 通过（双包均解析 `base-nova` / `v4` / `lucide` / 25 组件） |
| 静态残留扫描 | 检查 `.of-ui-`、`--of-`、`radix-ui`、`asChild`、`data-theme`、`*.module.css`、`space-x/y-`、`dark:` | 全部 0 命中 |
| 浏览器验收 — Showcase (`10683`) | Headless Chrome：1280px & 375px × 浅/深色 | 通过（`scrollY: 0`、`overflowX: false`、移动暗色 `#000000`、0 console/page 错误） |
| 浏览器验收 — `apps/web` (`10681`) | Headless Chrome：登录→注册→仓库页→`Dialog`→账号菜单切 `.dark`→刷新持久化→`AccountSettings`→`AlertDialog`→375px 移动暗色 | 通过（`overflowX: false`、`.dark` 持久化且无 `data-theme`、移动暗色 `#000000`、0 console/page 错误） |
| 独立前端 Code Review Gate | `frontend-development/references/code-review.md`（Round 1 `initial` → 修复 10 项 → Round 2 `verification`） | 通过（最终 Verdict: **`Go`**，详见 `review.md`） |

### 实时 WCAG 对比度记录（Showcase `ColorPair` 实测）

- **深色模式（`.dark`）**：全部 12 组色彩对均达到 **AA/AAA（4.90:1 – 15.71:1）**。
- **浅色模式（`:root`）**：9/12 组达到 AA/AAA（4.69:1 – 16.88:1）；其余 3 组为忠实继承自 `open-folio-v1` 的辅助色/柔底徽章色，均高于 3.0:1（无 Fail）：
  - `background / muted-foreground`：`3.71`（AA Large，仅用于元数据/时间戳，多句正文已统一使用 `foreground-secondary` 7.50 AAA）
  - `warning-soft / warning`：`4.18`（AA Large）
  - `destructive-soft / destructive`：`4.15`（AA Large）

### 基线无关项说明

- 根仓库 `pnpm typecheck` 在 `packages/plugin/src/codex.ts` 与 `packages/plugin/src/server.ts` 存在与本次改动无关的基线预存类型错误（`@modelcontextprotocol/server@2.5.0` 与 `@modelcontextprotocol/ext-apps@2.0.4` 版本类型不匹配，共 9 处）。本次变更严格限定在前端范围内，未触碰 `packages/plugin`。
