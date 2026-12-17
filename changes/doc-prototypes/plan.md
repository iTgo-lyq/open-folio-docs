# Implementation Plan: doc-prototypes

按纵向可验证切片推进，每个切片完成后均保证类型检查、构建与对应测试通过。

## Task 1: Core、CLI 原型支持、Trail 体积门禁与 Skill 提示

- **目标**：打通 `prototypes.json` Schema 与本地校验、`workflow.json` `maxTrailSizeMb`、`cli doc publish --scope prototypes`、归档/解归档/取消自动同步与阻断，以及 `skills/spec-trail/` 第一层资料提示。
- **涉及模块**：
  - `packages/core/src/types.ts`、`packages/core/src/schema.ts`：新增 `maxTrailSizeMb` 及 `prototypes.json` 类型定义。
  - `packages/core/src/prototypes.ts`（新建）：`prototypes.json` 校验、Trail 路径解析、文件存在性校验、引用查询与 ID 改写、Trail 目录体积统计。
  - `packages/core/src/scope.ts`、`packages/core/src/publish.ts`、`packages/core/src/index.ts`：支持 `prototypes` scope、统一规范键并按原始引用签名差异构建 `prototypes` 关联边、在发布前与 `rebaseOntoRemote` 中执行 schema/文件/体积校验、`moveAndPublishTrail` 与 `autoCommitAndPush` 透传 `maxTrailSizeMb` 并支持事务性 `extraFileRewrites`（纳入 `explicitPrefixes` 与按脏状态安全回滚）。
  - `packages/cli/src/commands/doc.ts`、`packages/cli/src/commands/change/archive-cancel.ts`、`packages/cli/src/commands/change/handoff-stage.ts`、`packages/cli/src/commands/spike.ts`、`packages/cli/src/help.ts`：全链路透传 `maxTrailSizeMb`、畸形 `prototypes.json` 诚实失败、解归档前先完成原型与体积门禁再切 PR 草稿、归档/取消同步与按 `relDir` 精确删除前阻断。
  - `skills/spec-trail/SKILL.md`、`skills/spec-trail/SKILL.zh.md`：补充 Trail 第一层资料约定一句话提示，执行 `pnpm build:skill` 与 `pnpm token-report`。
- **验证方式**：
  - 运行 `packages/core` 与 `packages/cli` 定向测试，覆盖 schema 校验、超限拦截、`--scope prototypes`、归档/解归档/取消联动与删前阻断。
  - 运行 `pnpm build:skill` 与 `pnpm token-report` 核对产物与 token 变化。

## Task 2: OpenFolio 服务端 bare Git 静态文件代理、原型索引与 Trail 第一层索引

- **目标**：在 OpenFolio 服务端实现无工作区检出的路径鉴权 `trail-files` 静态文件代理、`prototypes.json` 解析与校验、Trail 第一层全量文件（含 `.html` 与不可预览类型）索引。
- **涉及模块**：
  - `apps/web/src/lib/model.ts`、`apps/web/src/server/schema.ts`：抽离共享 `parseTrailDocPath`、扩展 `WorkflowConfig.maxTrailSizeMb`、`DocumentRef["kind"]`（新增 `"html"`）、`PrototypesIndex` 与 `Snapshot.prototypes`。
  - `apps/web/src/server/prototypes.ts`（新建）：`indexPrototypes` 解析 `prototypes.json`（兼容超限 `readable: false` 诊断）、校验节点与路径、构建 `trailPrototypes` 反向索引。
  - `apps/web/src/server/git.ts`、`apps/web/src/server/trails.ts`、`apps/web/src/server/store.ts`：新增无 `mkdtemp` 纯只读流式 `readBareBlob`（隔离 Git 环境、`--literal-pathspecs`、`core.hooksPath=/dev/null`、保留 `422 LIMIT_EXCEEDED`、不触碰 `docs.git/config`、`HEAD` 跳过内容读取）、升级 `scanFingerprint`、扩展 `scanTree` 第一层全量索引（`.html` 校验 `<= 25MB`）与 `allBlobPaths`、`hasReadableBlobs`/预算兼容、`store.document()` `kind` 守卫、`indexTrails` 仅收第一层主资料（第一层图片并行收录 `trailDocs` 与 `assets`）、集成 `indexPrototypes` 与 `withoutDocuments` 脱敏、新增 `SnapshotStore.readTrailFile`（严格校验文档仓权限）。
  - `apps/web/src/server/repository-api.ts`、`apps/web/next.config.ts`：新增 `/api/repositories/[key]/trail-files/[ctx]/[snapshot]/[trailScope]/[...filePath]` 路由处理（`[ctx]` 1024B 上限 + base64url 字符集与 `r/f` 成对校验 + 逐段拒绝 `/` 穿越 + 单一设置 `X-Frame-Options: SAMEORIGIN` 与 `CSP: frame-ancestors 'self'`），`next.config.ts` 仅排除 `trail-files` 的 `DENY` 并通过 `next build` 验证。
- **验证方式**：
  - 运行 `apps/web` 服务端单元测试，验证 `trail-files` 正常读取与相对路径资源、权限隔离、路径穿越/目录/符号链接拒绝、第一层索引与 `prototypes.json` 索引。
  - 运行 `pnpm typecheck`。

## Task 3: OpenFolio 前端「原型」页面与 Trail 详情 HTML 渲染

- **目标**：在前端交付条件第 4 导航位「原型」（递归树 + 分组 CSS 缩放 mini `<iframe>` 网格 + 单原型多视口预览与来源跳转），并升级 Trail 详情页支持全部第一层资料、HTML 渲染与关联原型入口。
- **涉及模块**：
  - `apps/web/src/components/context.tsx`、`apps/web/src/components/shell.tsx`、`apps/web/src/components/workspace.tsx`、`apps/web/src/components/reader.tsx`：新增 `prototypes` 模块、条件第 4 导航位（桌面/收起态/移动端）、扩展 `Shell` `reading` 与 `SyncStatus` 兼容 `prototypes`、扩展 `Reader` `layout="canvas"` 与 `readingControls`、集中式 `useDocument` `kind` 守卫（跳过 watch+read 并重置状态）、UTF-8 安全 `trailFileUrl` 与互清参数的 `openPrototype`/`openTrail`。
  - `apps/web/src/components/prototypes.tsx`（新建）：递归树、分组多状态总览网格（CSS 缩放 mini `<iframe>`、`referrerPolicy="no-referrer"`）、单原型多视口舞台（本地图片与 HTML 统一走 `trailFileUrl`、PC 满宽 / iPad / 手机切换、来源 Trail 跳转、新标签页打开、图片缩放）。
  - `apps/web/src/components/trail-detail.tsx`、`apps/web/src/components/reading-document.tsx`：升级左侧第一层资料列表与图标、`Reader.ready` 与 `layout="canvas"` 兼容、HTML 宽幅 `<iframe>` 渲染、第一层图片经 `trailFileUrl` 预览、不可预览提示、`DocumentSheet` 校验 `readable` 并兼容 Trail HTML 与不可预览链接、概览页「关联原型」区块。
- **验证方式**：
  - 运行 `pnpm typecheck` 与 `pnpm build:web`。
  - 运行代码评审（后端/Core/CLI + 前端双维度独立 clean-context 评审）并修复发现项。
  - 运行端到端黑盒验收（独立 clean-context subagent 在真实浏览器核验关键用户路径），生成 `acceptance.html` 并汇总至 `acceptance.md`，最后推进至 `accept` 阶段等待人工验收。
