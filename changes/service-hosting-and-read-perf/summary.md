# 决策摘要：开发机常驻服务托管与工作台共享读取性能优化

## 核心机制

- **开发机生产托管**：新增 `pnpm service:start|stop|restart|status|logs`，默认监听 `[::]:11117`（复用本机现有 Merlin 代理链接），跑 `next start` 生产模式并带健康探活；在 `AGENTS.md` 约定合入 `develop` 后执行 `pnpm service:restart`。
- **多用户共享单仓库实例**：仓库缓存目录改为按 `(repoKey, integrationBranch)` 共享一份 `repo.git`、`docs.git`、`blobs/` 与 `snapshots/`，后台刷新按仓库去重并在单绑定失权时自动切换其他有效绑定。
- **双仓解耦 + 浅拉取 + 增量历史**：代码仓仅做 `--depth=1` 浅拉取；代码仓与文档仓按各自 commit 独立缓存扫描结果不再互伤；文档仓 `readTrailHistory` 改为流式 `git log <lastDocCommit>..<docCommit>` 增量累加（force-push 自动回退全量），并增加 `snapshotId` 内存热缓存。

## 关键取舍与非目标

- **舍弃按 `workspaceId` 隔离缓存**：改用共享缓存换取多用户只更新一个仓库实例；但请求级权限校验和无文档仓权限时的剥离逻辑完全保留。
- **采用新缓存根目录直接重建**：不写旧 `repositories-v2/<workspaceId>/` 迁移兼容层；账号/Token 所在的 `personal/state.json` 原封不动。
- **非目标**：不做 Cloudflare Serverless 改造、不改 SpecTrail Trail JSON Schema、不加 git hook 自动拉代码重建。

## 风险、不可逆影响与恢复

- **低权限刷新污染风险（已设防护）**：仅有代码仓权限、无文档仓权限的用户触发刷新时，不得覆写共享快照里已有的有效文档仓数据，读取时仍按该用户权限剥离。
- **反向代理 Origin/Cookie 兼容**：需在真实 Merlin 代理链路下验证 `x-forwarded-proto` / `Host` 头与登录写操作，避免代理域名触发 403/400。
- **敏感信息红线**：Merlin 公开代理 URL 严禁写入代码、文档或日志。
- **回滚路径**：缓存目录切换仅影响可再生快照，不影响账号数据，回退代码即可恢复原行为。

## 待决事项 / 关键假设

- 当前无阻断待决项；按已确认共识（复用 `11117`、`service:restart` + 提示词、多用户共享单仓库实例）确认后即进入技术设计与实施。
