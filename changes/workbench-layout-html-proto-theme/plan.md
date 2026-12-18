# 实施计划：工作台大屏宽度适配、全幅 HTML 渲染与原型明暗双链接

关联文档：[requirement.md](./requirement.md)、[technical.md](./technical.md)。

## 任务拆分（垂直切片，按序执行 `T1 -> T2 -> T3`）

### T1：原型 `light/dark` 双链接与 Trail 查询后缀契约（CLI + 服务端 + 测试）
- **目标**：在 `packages/core` 与 `apps/web` 同步落地 `PrototypeViewportTarget = string | { light, dark }` 与 Trail 相对路径 `?query`/`#hash` 支持，保持 `schemaVersion: 2` 向后兼容。
- **范围**：
  - `packages/core` 类型、`schema.ts`（URL 长度校验与安全相对目标拆分）、`prototypes.ts`（Schema 校验、文件存在性校验与 `JSON.stringify` 脏边签名）；
  - `apps/web` 模型类型与共享工具（`lib/model.ts`）、`server/schema.ts`、`server/prototypes.ts` 索引与按主题错误映射、`server/git.ts`（`SCAN_FINGERPRINT` 升至 `spectrail-v2-scan-3`）；
  - 补充核心与服务端单测，重建 `.agents/skills/spec-trail/cli.mjs` 并更新 Specs（`spec-trail/spec.md`、`config-demos.md`、`workbench/spec.md`）。
- **验证**：`pnpm --filter @open-folio/core test`、`pnpm --filter @open-folio/web test`、`pnpm typecheck` 全绿。

### T2：大屏内容宽度适配与全幅 HTML / 全局刷新联动 / 原型明暗自动切换
- **目标**：完成前端大屏宽度放宽、三处 HTML 全幅渲染 + 右下角悬浮新标签打开 + 工作台刷新联动，以及原型页顶栏收拢控件与 `useTheme()` 实时双主题切换。
- **范围**：
  - `context.tsx`：`refreshVersion` 与支持 `?query`/`#hash` 的 `trailFileUrl`；
  - `reader.tsx`：大屏响应式宽度、`grid-rows-[minmax(0,1fr)]` 与 `layout="bleed"` 全幅模式；
  - `trails-directory.tsx`、`personal-home.tsx`、`DESIGN.md`：大屏宽度适配与设计规范同步；
  - `floating-open-link.tsx`、`trail-detail.tsx`、`prototypes.tsx`（含窄屏顶栏折叠、`refreshVersion` 透传、父级状态提升与 `loadedSrc`）、`reading-document.tsx`（含 `overflow-hidden` 与 `max-md` 对齐）：全幅 HTML、悬浮打开按钮、去除局部刷新并联动全局刷新、原型明暗双链接随主题切换。
- **验证**：`pnpm typecheck`、`pnpm --filter @open-folio/web build` 通过，本地起服核验核心渲染无报错。

### T3：独立代码评审、黑盒验收与归档合入
- **目标**：完成独立白盒评审与独立黑盒浏览器验收，修复问题后同步 Specs、归档并合入 `develop`，在主工作区重启 OpenFolio 常驻服务。
- **范围**：
  - 派发独立 `code-review` + `frontend-development` 评审子 Agent 并闭环全部实质意见；
  - 派发独立 `blackbox-acceptance` 子 Agent 实测大屏/窄屏/全幅 HTML/全局刷新/明暗双链接并生成 `acceptance.html`；
  - 按 `spec-trail` 流程归档、更新 PR 并合入 `develop`，主工作区快进后执行 `pnpm service:restart` 验证双栈探活。
