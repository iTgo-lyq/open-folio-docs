# 实现计划：CLI 默认工作台短链与显式只读分享

本计划基于 [requirement.md](./requirement.md) 与 [technical.md](./technical.md)，按端到端可独立验证的垂直切片拆分，顺序执行 `T1 -> T2 -> T3 -> T4`。

## 任务列表

### T1：Web 服务端短链隔离存储与无认证 CLI 建链接口（`POST /api/cli/links`）
- **交付成果**：
  - 提取 `apps/web/src/server/tracked-repositories.ts` 供 `sync-notify.ts` 与建链接口共用已跟踪仓库白名单匹配（零外部探活）。
  - 扩展 `apps/web/src/server/share-links.ts` 支持 `mode: "workbench"` 及 `prepareWorkbench` / `readWorkbench` / `has`，严格隔离 `/w/[id]` 与 `/s/[id]` 读取。
  - 新增 `POST /api/cli/links`（`apps/web/src/server/cli-links.ts` + 路由），实现参数校验（对齐 `isSafeFirstLevelDocName` 并拒绝 `__` 哨兵键）、分层限流（请求入口 + 永久新建文件令牌桶配额）、已跟踪仓库校验、内容哈希幂等签发（工作台 `/w/<id>` 与只读 `/s/<id>` + `/s/<id>/agent`），拒绝 `prototypes`。
- **验证方式**：
  - 新增覆盖 `ShareLinks` 隔离兼容与 `POST /api/cli/links` 正常/幂等命中/未跟踪不写盘/非法参数/限流的自动化测试，运行 `apps/web` 单测与 `pnpm typecheck` 通过。

### T2：Web 端工作台跳转重定向恢复（`/w/[id]`、`/open`、`POST /api/workbench-links/resolve`）
- **交付成果**：
  - 在 `apps/web/src/lib/share-link.ts` 增加工作台短链/长链路径与安全文档名校验；在 `apps/web/src/lib/trails-view.ts` 增强 `findTrail` 对已归档 `<kind>:active:<id>` 的同类型回退解析，并在 `TrailDetail` 加载授权快照后自动 `nav({ trail: trail.key }, true)` 规范化地址栏。
  - 抽取统一 Cookie 解析辅助并实现 `apps/web/src/server/workbench-links.ts`（`resolveWorkbenchLinkTarget`），经 `repositoryBindings()` 统一过滤 `untrackedRepositories`，不绕过权限读快照缓存，覆盖活跃连接命中、未登录、同账号其他连接切换与无权提示四类状态（`integrationBranch` 必填）。
  - 新增 `/w/[id]`、`/open` 服务端路由（已登录活跃连接命中时直接 HTTP 307 恢复标准工作台 URL `/?repo=...&m=trails&trail=...`，并在 `apps/web/next.config.ts` 为 `/w/:path*` 与 `/open` 配置 `X-Robots-Tag` 与 `Referrer-Policy`）、`POST /api/workbench-links/resolve` 鉴权接口（加入 `api.ts` revision 白名单）与 `<WorkbenchLinkPage>`（等待 `!personal.restoringConnection` 防登录后竞态；手动切连接后先 `reloadSession` 再 resolve；无连接引导去 `/?m=connections`；有连接刷新后等待 `discovery.state !== "running"` 再重查；绝不降级只读分享）。
- **验证方式**：
  - 新增 `workbench-links` 解析、归档 Trail 匹配、跨连接 `untrackedRepositories` 过滤与 `POST /api/workbench-links/resolve` 自动化测试，运行 `apps/web` 全量测试与 `pnpm build:web` 验证通过。

### T3：Core 异步短链解析、CLI `cli link` 替换与全出口（含 Multica）统一
- **交付成果**：
  - 重构 `packages/core/src/share.ts`（共用 `isReservedExampleHost`，不引入业务代码 mock 钩子），新增 `buildWorkbenchLongLink`、`resolveOpenfolioLink`（1.5s 短超时 + 子路径前缀保留 + 静默回退离线长链）与 `tryResolveRepoLink`（支持批次 `batchHint` 避免连续超时）。
  - 删除 `packages/cli/src/commands/share.ts`，新增 `packages/cli/src/commands/link.ts`（`cli link [--id] [--kind] [--doc] [--share] [--offline] [--json]`）并更新 `index.ts` 与 `help.ts`。
  - 统一 `change create`、`change rename`、`topic create`、`spike start`、`status [id]` 与 `packages/core/src/multica/sync.ts`（仅将 `syncMulticaEntities` 与 `syncMulticaChangeStatusFastPath` 升级为 `async` 并行解析链接，保持 `syncMulticaChangeMergedReadOnly` 同步）全部默认输出工作台短链（离线回退 `/open?...`），更新对应文本与 JSON 契约。
- **验证方式**：
  - 基于本地 HTTP stub server 覆盖在线工作台短链、在线只读短链、子路径部署、离线/超时/404 静默回退、旧 `cli share link` 移除及 Multica 同步链接，运行 `packages/core` 与 `packages/cli` 测试通过。

### T4：插件适配、Skill 源码构建、业务仓 Specs 同步与全链路验收
- **交付成果**：
  - 更新 `packages/plugin`（优先调用 `cli link --json`，仅对旧版业务仓 CLI 不识别 `link` 时降级 `cli share link --json`）及配套文档/文案。
  - 同步更新 `skills-src/spec-trail/`（中英文）与业务仓 Specs（`docs/project/specs/spec-trail/spec.md`、`cli-help.zh.md`、`cli-io.zh.md`、`plugin/spec.md`、`workbench/spec.md`），运行 `pnpm build:skill` 与 `pnpm token-report`。
  - 执行全仓 `pnpm typecheck`、`pnpm test`、`pnpm build:web`、独立代码审查（`code-review`）与黑盒验收（`blackbox-acceptance`），汇总结果至 `acceptance.md`。
- **验证方式**：
  - 全仓类型检查、测试、构建与 Skill 产物同步全绿；独立评审与真机浏览器端到端验收全部通过且证据落盘 `acceptance.md`。
