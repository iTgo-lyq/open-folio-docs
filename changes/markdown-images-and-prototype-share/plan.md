# 实施计划：Markdown 支持外部 HTTPS 图片渲染与原型模块匿名分享

参考 [requirement.md](./requirement.md) 与 [technical.md](./technical.md)，拆分为 2 个垂直交付切片串行推进（每步实现、验证并保持仓库可运行）：

## T1：Markdown 外部 HTTPS 图片安全渲染与回归验证
- **交付目标**：Specs、Trail 正文、`DocumentSheet` 与匿名 Trail 分享页支持合法外部 `https://` 图片直连渲染（`no-referrer`）、Lightbox 放大与加载失败优雅降级；非法协议与含凭据 URL 仍拦截；Agent 文本分享保持原样输出。
- **验证**：新增 `resolveExternalHttpsImageUrl` 与 `agent-share` 外链图片单元测试，运行 `pnpm typecheck` 与 `pnpm --filter @open-folio/web test`。

## T2：「原型」模块匿名只读分享端到端闭环（短链、脱敏代理与前端复用）
- **交付目标**：
  - 扩展 `ShareTarget` / `ShareLinks` / `readSharedTarget` / `POST /api/share-links` 支持 `kind: "prototypes"` 持久短链，并在 `/s/<id>/agent` 显式拒绝原型短链（`404`）。
  - 实现 `projectPrototypes` 白名单脱敏投影、`resolveSharedPrototypeFile` 细粒度静态资源白名单、`/api/shared-prototypes/[...segments]`（`index` 与 `trail-files`）及 `next.config.ts` `X-Frame-Options` 豁免。
  - 实现 `PrototypeShareManager`、`SharedPrototypesProvider`、`SharedPrototypesPage`、`/s/[id]` 路由分流与 `Prototypes` 分享态适配（分组/叶子顶栏分享按钮、匿名目录切换、视口/明暗切换、HTML 全幅渲染与同步刷新）。
- **验证**：在 `apps/web/test/shares.test.ts` 补齐原型短链创建、脱敏投影、静态代理安全边界（越权/路径穿越/md与状态JSON拦截/快照过期/失权）与 `/agent` 404 测试；执行全仓 `pnpm typecheck`、`pnpm test`、`pnpm build:web` 及独立评审与黑盒验收。
