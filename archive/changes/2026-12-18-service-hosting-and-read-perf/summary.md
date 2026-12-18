# 决策摘要：开发机常驻服务托管与工作台共享读取性能优化

## 核心机制

- **开发机生产托管**：新增 `pnpm service:start|stop|restart|status|logs`，直接托管 `next/dist/bin/next` 生产进程，默认监听 `[::]:11117`（复用本机现有 Merlin 代理链接），通过交替双槽 `.next-service-a/b`（配独立 gitignored `tsconfigPath`）实现构建失败不中断服务且不污染 `git status`，并做 IPv6/IPv4 双栈探活；在 `AGENTS.md` 约定合入 `develop` 后执行 `pnpm service:restart`。
- **多用户共享单仓库实例**：切换至 `repositories-v3/<sourceKey>/` 共享一份 `repo.git`、`docs.git`、`blobs/`、`snapshots/` 与 `trail-history.json`；引入 `RefreshOutcome.docStatus` 驱动后台刷新按 `(repoKey, branch)` 去重与多绑定故障切换，并严格隔离跨用户私有错误与低权限在途刷新。
- **双仓解耦 + 浅拉取 + 流式增量历史 + 热缓存**：`GitReader` 收敛为纯 Git 原语、`SnapshotStore` 编排按各自 commit 独立复用（代码仓 `--depth=1` 浅拉取、文档仓 `Buffer` `0x1e` 流式 `git log <last>..<head>` 增量累加并取消静默吞错），叠加有界 `snapshotId` 内存热缓存。

## 关键取舍与非目标

- **缓存共享但权限不放松**：舍弃按 `workspaceId` 隔离本地仓库目录，换取多用户只更新一个仓库实例；请求级权限校验、文档仓剥离与跨用户错误隔离完整保留。
- **采用新缓存根目录直接重建**：不写旧 `repositories-v2/<workspaceId>/` 迁移兼容层；`personal/state.json` 账号与 Token 原封不动。
- **非目标**：不做 Cloudflare Serverless 改造、不改 SpecTrail Trail JSON Schema、不加 git hook 自动拉代码重建。

## 风险、不可逆影响与恢复

- **低权限刷新污染与并发串扰（已设防护）**：低权限调用方刷新时以 `docStatus: "preserved-denied"` 保留共享有效文档数据且跳过 PR 重查，不设为后台首选绑定；调用方私有认证错误不写入共享 `errorMap` 且不透传给其他并发等待者。
- **Merlin 反向代理兼容**：统一支持多级 `x-forwarded-proto` 头，并在实机 Merlin 代理链路实测 `Host` / 登录写操作。
- **敏感信息红线**：Merlin 公开代理 URL 严禁写入代码、文档或日志。
- **回滚路径**：`repositories-v3/` 与 `.next-service-*` 均为可再生产物，不影响账号数据，回退代码即可恢复原行为。

## 待决事项 / 关键假设

- 草稿 PR：https://github.com/iTgo-lyq/open-folio/pull/7 （提交 `7a051cb`）；白盒复审 `Go`、黑盒实机验收通过（见 `acceptance.md` 与 `acceptance.html`），待你验收确认后同步 Specs、归档并由你拍板合入 `develop` 及重启主工作区常驻服务。
