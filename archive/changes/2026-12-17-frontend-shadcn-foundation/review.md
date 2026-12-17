# Independent Frontend Code Review Record

本记录汇总 Change `frontend-shadcn-foundation` 的独立空上下文前端 Code Review（遵循 `.agents/skills/frontend-development/references/code-review.md`）。

## Round 1 — `initial` (`No-Go`)

发现 5 项 P1 与 5 项 P2 问题，均已有明确契约或本地规则依据：

- **FCR-001 (`P1`, `DS-005` / `FAR-008`)**：`apps/web/src/components/account-settings.tsx` 中 `DropdownMenu` → `Dialog`/`AlertDialog` 焦点交接缺少 `finalFocus` 抑制，且条件卸载前清空 `copyTrigger.current` 导致关闭后焦点回落到 `document.body`；取消按钮直接 `setEditing(null)` 等绕过统一关闭清理导致错误信息残留。
- **FCR-002 (`P1`, `FRP-002`)**：`apps/web/src/components/document.tsx` 的 `Markdown` 在渲染体内联创建 `components` 映射对象，导致 `WorkspaceContext` 更新（目录锚点、60s 后台刷新等）时强制重挂 `<MermaidDiagram>` 与 `<DocumentImage>` Lightbox。
- **FCR-003 (`P1`, `DS-006`)**：`account-login.tsx`、`personal-forms.tsx`、`account-settings.tsx` 的 `<Field>` 缺少 `data-disabled={busy || undefined}`，且 `account-confirm`、`binding-label` 与 `RepositoryCheck` 输入缺少配对 `data-invalid`/`aria-invalid`。
- **FCR-004 (`P1`, `DS-005`)**：`packages/ui/src/components/ui/toggle-group.tsx` 解构出 `orientation` 后未透传给 `<ToggleGroupPrimitive>`。
- **FCR-005 (`P1`, `DS-005` / `DS-003`)**：`apps/web/src/components/trail-detail.tsx` 返回按钮图标使用 `size={16}` 且未标记 `data-icon="inline-start"`，并在调用方覆盖颜色类。
- **FCR-006 (`P2`, `FRP-007` / `AGENTS.md`)**：`packages/ui` 同时引入 `clsx`+`tailwind-merge` 与声明 `node >= 22` 的独立 `cn` 包，造成运行时重复并与仓库 Node 20+ 约定冲突。
- **FCR-007 (`P2`, `DS-001`)**：`reader.tsx` 工具栏按钮（32px vs 28px）、`trails-directory.tsx` 筛选栏控件高度（32px vs 28px）不齐；`AccountLogin` 卡片圆角/按钮高度与 `DESIGN.md` 不一致；部分多句说明段落使用 `text-muted-foreground`。
- **FCR-008 (`P2`, `DS-002`)**：`trails-directory.tsx` 与 `trail-detail.tsx` 多处手写标签/PR/Spike 胶囊而非复用 `<Badge>`（含 `render` 链接/按钮组合）。
- **FCR-009 (`P2`, `DS-003`)**：`account-login.tsx`、`document.tsx`、`recipes.tsx` 存在调用方 `className` 覆盖共享原语字号/颜色。
- **FCR-010 (`P2`, `FAR-006`)**：`reader.tsx` 目录 Sheet 导航时重复触发 `focusHeading()` 且依赖闭包 `anchor`。

## Round 2 — `verification` (`Go`)

全部 10 项问题（`FCR-001`–`FCR-010`）经独立空上下文复审确认均已修复且无直接回归，结论为 **`Go`**。

### Residual Risks（非阻断）

- `apps/web/public/mermaid-renderer.js` 运行于独立 `sandbox="allow-scripts"` iframe，其内置配色镜像在未来调整 `DESIGN.md` 主色时需手工同步（已在 `DESIGN.md` `Known Gaps` 中登记）。
- `apps/web/src/components/shell.tsx` 沿用原有 `railCollapsed` 本地乐观状态镜像模式（本次非目标范围，未改动业务状态流）。
- `apps/web/src/components/reader.tsx` 的 `focusHeading()` 在 `Sheet` `finalFocus` 回调中经 `requestAnimationFrame` 执行；如在极端慢速设备下 `240ms` 退场期间外部 inert 清理滞后，可后续按需改为监听关闭动画完成。
