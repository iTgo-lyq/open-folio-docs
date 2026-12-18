# 实施计划：恢复工作台与 CLI 只读分享能力并补充系统原型

关联文档：[requirement.md](./requirement.md)、[technical.md](./technical.md)。

## 任务拆分（垂直切片，按序执行 `T1 -> T2 -> T3 -> T4 -> T5`）

### T1：后端只读分享引擎、短链存储、匿名 HTML 代理与 Agent 文本接口
- **目标**：在 `apps/web` 完成统一 Trail（Topic / Change / Spike）匿名分享全套服务端能力与安全测试。
- **范围**：
  - `apps/web/src/lib/share-link.ts`、`apps/web/src/lib/shared-trail.ts`：分享目标、稳定阅读定位（`tdoc`/`anchor`/`raw`）与路径构造工具；
  - `apps/web/src/server/trail-files.ts`：抽离共享 MIME 表与路径段校验（供 `repository-api.ts` 与 `share-api.ts` 共用）；
  - `apps/web/src/server/providers/registry.ts`：新增 `parseRepositoryUrl` 供平台无关仓库解析；
  - `apps/web/src/server/store.ts`：暴露 `assertDocumentsAccess(snapshot)` 与不可变快照按 ID 读取支持；
  - `apps/web/src/server/share-links.ts`：内容哈希不可变短链持久存储（`share-links/<id>.json`）；
  - `apps/web/src/server/shared-source.ts`：多工作台已绑定来源匹配（跳过停追/归档）与双仓读权故障切换；
  - `apps/web/src/server/shared-trail.ts`：单 Trail 白名单投影（含 Topic/Change/Spike 轻量关联摘要）；
  - `apps/web/src/server/agent-share.ts`：Agent `text/plain` Markdown 渲染（含 512 KiB 阈值与链接改写）；
  - `apps/web/src/server/share-api.ts`、`apps/web/src/app/api/share-links/route.ts`、`apps/web/src/app/api/shared-trails/[...segments]/route.ts`、`apps/web/src/app/share/agent/route.ts`、`apps/web/src/app/s/[id]/agent/route.ts`、`apps/web/next.config.ts`；
  - 新增 `apps/web/test/shares.test.ts` 端到端覆盖全部后端分享路径与越权防线。
- **验证**：`pnpm --filter @open-folio/web test` 与 `pnpm --filter @open-folio/web typecheck` 全绿。

### T2：前端分享弹层、公开阅读壳层与匿名分享页（复用 TrailDetail）
- **目标**：恢复工作台「分享」弹层与 `/share`、`/s/[id]` 匿名只读阅读页，复用 `TrailDetail` 与 `DocumentSheet` 继承全幅 HTML 与大屏体验。
- **范围**：
  - `apps/web/src/components/api.ts`：为 `/api/share-links` 自动附加 `X-OpenFolio-Revision`；
  - `apps/web/src/components/context.tsx`：导出 `WorkspaceContext` 并补齐 `sharing`、`spacePath`、`repositoryWebUrl`、`sharedRelations`；
  - `apps/web/src/components/share-manager.tsx`：工作台顶栏「分享」弹层（网页短链 + Agent 文本短链复制与打开）；
  - `apps/web/src/components/public-shell.tsx`、`apps/web/src/components/shared-context.tsx`、`apps/web/src/components/shared-trail-page.tsx`；
  - `apps/web/src/components/trail-detail.tsx`：接入 `ShareManager`（非分享态）与只读分享态关联展示适配；
  - `apps/web/src/app/share/page.tsx`、`apps/web/src/app/s/[id]/page.tsx`。
- **验证**：`pnpm typecheck` 与 `pnpm --filter @open-folio/web build` 通过。

### T3：SpecTrail CLI 分享命令、默认提示、Specs 与 Skill 分发同步
- **目标**：提供离线 `cli share link` 命令，并在 `change create` / `topic create` / `spike start` / `status <id>` 输出分享链接，同步更新文档与打包产物。
- **范围**：
  - `packages/core/src/share.ts` & `packages/core/src/index.ts`；
  - `packages/cli/src/commands/share.ts`、`index.ts`、`help.ts`、`commands/change/create.ts`、`commands/topic.ts`、`commands/spike.ts`、`commands/status.ts`、`commands/status-render.ts`；
  - 补充 `packages/core/test/core.test.mjs` 与 `packages/cli/test/cli.test.mjs` 分享单测；
  - 更新 `skills/spec-trail/{SKILL.md,SKILL.zh.md}`、`docs/project/specs/spec-trail/{spec.md,cli-help.zh.md,cli-io.zh.md}`、`docs/project/specs/workbench/spec.md`，执行 `pnpm token-report` 与 `pnpm build:skill`。
- **验证**：`pnpm typecheck` 与 `pnpm test` 全绿。

### T4：捕获当前 OpenFolio 系统多端明暗原型、上传 R2 并登记 `prototypes.json`
- **目标**：在隔离生产实例中实拍 OpenFolio 核心页面 PC + Mobile × `light`/`dark` 截图，通过 `cli media upload --rm` 上传至 R2 后在 `.spectrail/docs/prototypes.json` 分组登记，激活「原型」工作台。
- **范围**：
  - 启动隔离生产实例实拍核心页面（登录/Token、我的仓库、Specs 阅读、Trails 关联视图与看板、Trail 详情、分享弹层、匿名只读分享页）；
  - `cli media upload --scope change/workbench-share-and-prototypes --rm` 上传截图至 R2；
  - 编写 `.spectrail/docs/prototypes.json` 并通过 `cli doc publish --scope prototypes` 校验发布。
- **验证**：`cli doc publish --scope prototypes` 校验零错误，在浏览器打开「原型」页验证分组网格、视口切换与 `light`/`dark` 自动切换。

### T5：独立白盒评审、前端专项评审与黑盒浏览器验收
- **目标**：并行派发独立白盒评审、前端专项评审与黑盒验收子 Agent，修复全部发现并复验通过，产出 `acceptance.md` 与 `acceptance.html`（截图走 R2 外链），交付用户确认后归档合入。
