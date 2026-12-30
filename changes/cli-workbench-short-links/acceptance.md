# 验收总览：CLI 默认工作台短链与显式只读分享

- **Change**：`cli-workbench-short-links`（分支：`change/cli-workbench-short-links` -> `develop`，HEAD：`2e51327`）
- **PR**：https://github.com/iTgo-lyq/open-folio/pull/58（Draft）
- **黑盒真机验收报告**：[acceptance.html](./acceptance.html)（已覆盖 `2e51327`，**6/6 AC 全部通过，0 失败**）

## 实际改动范围

1. **Web 服务端与前端跳转恢复（`apps/web`）**
   - 抽取 `apps/web/src/server/tracked-repositories.ts` 供 `sync-notify.ts` 与建链接口共用已跟踪仓库匹配（零外网探活）。
   - 扩展 `apps/web/src/server/share-links.ts` 支持 `mode: "workbench"` 及 `prepareWorkbench` / `readWorkbench` / `has`，与 `/s/<shortId>` 严格哈希隔离且 100% 向后兼容旧只读短链。
   - 新增无认证 `POST /api/cli/links`（仅放行已跟踪仓库、分层入口限流 + 按规范 `repoKey` 计数的永久新建令牌桶配额、幂等命中不耗配额、拒绝 `prototypes` 与 `__` 哨兵 `tdoc`）。
   - 新增 `/w/[id]`、`/open`（`next.config.ts` 统一加 `X-Robots-Tag: noindex, nofollow` 与 `Referrer-Policy: no-referrer`）、鉴权接口 `POST /api/workbench-links/resolve`（已加入 `api.ts` revision 白名单）与 `<WorkbenchLinkPage>`：已登录且活跃连接命中直接 HTTP 307 恢复 `/?repo=...&m=trails&trail=...`；未登录渲染 `<AccountLogin />`（`/w/[id]` 零服务端目标泄露）并在登录与单连接自动恢复完成后自动跳转；跨连接引导切换；未命中仓库引导全量重扫目录或管理连接；绝不降级匿名只读分享。
   - 增强 `findTrail` 与 `TrailDetail` 对已归档 `<kind>:active:<id>` 的同 `kind` 回退匹配与 `replaceState` 规范化。
2. **Core / CLI / Multica（`packages/core`、`packages/cli`）**
   - 重构 `packages/core/src/share.ts` 新增 `buildWorkbenchLongLink`、`resolveOpenfolioLink`（1.5s 短超时、子路径前缀保留、离线/超时/404 静默回退）与 `tryResolveRepoLink`（支持批次 `batchHint`），与 `notify.ts` 共用 `isReservedExampleHost`。
   - 删除 `cli share link`，新增 `cli link [--id] [--kind] [--doc] [--share] [--offline] [--json]`；统一 `change create/rename`、`topic create`、`spike start`、`status [id]` 与 `packages/core/src/multica/sync.ts`（仅 `syncMulticaEntities` 与 `syncMulticaChangeStatusFastPath` 升级为 `async`，保持 `syncMulticaChangeMergedReadOnly` 同步）默认输出工作台链接。
3. **插件、Skill 与业务仓 Specs（`packages/plugin`、`skills-src`、`.agents/skills`、`docs/project/specs`、`apps/site`）**
   - 插件 `resolve_trail_share_link` 升级为优先调用 `cli link --json`，仅对旧版业务仓 CLI 不识别 `link` 时单次回退 `cli share link --json`。
   - 同步更新 `skills-src/spec-trail/`（并重建 `.agents/skills/`）、业务仓 5 份 Specs 与官网插件文案。

## 自动化验证与 Token 报告

- **全仓类型检查**：`pnpm typecheck` 通过（0 错误）。
- **全仓测试**：Core、CLI（19/19，含全部 44 条 `--help` 字节级比对）、Multica、Plugin（含旧仓兼容降级）、Web（29/29，含短链隔离、限流变体 URL、跨连接与 `untrackedRepositories` 过滤）全部通过。
- **生产构建**：`pnpm build:web` 与 `pnpm build:skill` 全部通过。
- **Skills Token 变化（`pnpm token-report`，`o200k_base`，相对 `develop`）**：
  - `skills-src/spec-trail/SKILL.md`：EN `2914 -> 2926`（`+12` tokens），ZH `3580 -> 3602`（`+22` tokens）
  - 分发总计（`DIST TOTAL`）：`64746 -> 64758`（`+12` tokens）；`cli.mjs` `595.2 KB -> 599.6 KB`；`plugin` `167.4 KB -> 168.6 KB`

## 独立代码评审结论

1. **独立白盒代码评审（`code-review`）**：**Go**
   - 首轮（`00bf146`）发现 3 项 P1（`WorkbenchLinkPage` 刷新目录闭包早退、登录后 resolve 失败卡死 loading、单连接自动恢复被 SSR 基线跳过）、2 项 P2（`cli-links` URL 变体限流键规范化、`spec-trail/spec.md` 第 91 行残留 `share`）与 1 项 P3（未使用的 `workbenchLongPath`）；全部在 `731ab92` 根治修复并通过复审（`Go`，无回归）。
2. **独立前端代码评审（`frontend-development`）**：两轮审校全部缺陷均已定点修复
   - 首轮（`00bf146`）提出 FCR-001–FCR-006（同上 3 项 P1 + `resolveNow` 取消/序列守卫、无效 `/open` 跳过挂载 `PersonalProvider`、`site-copy.ts` 文案对齐），在 `731ab92` 修复；
   - 复审确认 FCR-001/003/004/005/006 全部解决，并指出 `handleRediscover` 传 `rediscover(true)` 在已完成目录下不会重扫新仓库（FCR-002 残余）与 `handleSwitch` 提前更新 `lastResolvedEpoch`（FCR-007）；已在 `2e51327` 完成 2 行精准修复并通过实机网络时序黑盒复验（确认发出 `{"retry": false}` 全量扫描并在扫描完成 3ms 后重查 resolve）。

## 黑盒真机验收结论

- 详细截图、网络证据与 6 项 AC 逐条验证记录见 **[acceptance.html](./acceptance.html)**（15 张 R2 截图均已视觉巡检且零二进制残留于文档仓）。
- **结论**：**验收通过（6/6 AC Passed，0 Failed，0 Blocking）**。

## 残余说明（不阻塞交付）

- 多连接真实双 GitHub PAT 在线切换受限于本机仅配单一 PAT，已由 Web 自动化测试 `workbench-links.test.ts` 完整覆盖（含 `untrackedRepositories` 过滤与跨账号隔离）。
- Multica 外部写单已通过本地 `multica` CLI shim 端到端验证描述块与离线回退链接，未向外部空间写入测试脏单。
- `POST /api/cli/links` 限流器为进程内内存态，与单实例托管架构及 `POST /api/sync/notify` 一致。
