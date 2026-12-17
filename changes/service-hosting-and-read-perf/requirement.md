# 需求规格：开发机常驻服务托管与工作台共享读取性能优化

## 目标与背景

- 将 OpenFolio Web（`apps/web`）长期托管在当前 Merlin Devbox 开发机上，通过本机现有 `11117` 端口的 Merlin 代理稳定对外服务，并提供清晰的构建重启脚本与合并 `develop` 后的重启约定。
- 消除当前工作台数据读取与刷新的四类结构性性能瓶颈：多用户按 `workspaceId` 重复克隆/刷同一仓库、代码仓与文档仓 commit 耦合触发相互全量重扫、代码仓全历史抓取，以及文档仓每次全量 `git log` 缓冲解析与静默丢历史风险。

## 范围、行为变化与非目标

### 1. 开发机常驻生产服务托管（`service:*`）
- **监听配置（现状 -> 目标）**：`apps/web/package.json` 写死 `127.0.0.1:10681` -> 生产服务脚本默认监听 `::`（兼容 Merlin IPv6 代理与本机 IPv4 访问）与端口 `11117`，并支持通过集中配置/环境变量（如 `OPENFOLIO_HOST` / `OPENFOLIO_PORT` / `OPENFOLIO_DATA_DIR`）覆盖。
- **生命周期命令**：在根 `package.json` 与 `scripts/` 提供 `service:start`、`service:stop`、`service:restart`、`service:status`、`service:logs`（均跑 `next start` 生产模式，`service:restart` 默认重新 `build:web` 并平滑切换进程、等待健康探活通过后返回；支持跳过 build 的显式参数以便纯重启排查）。
- **运维约定**：在 `AGENTS.md`（及相应 Specs）中补充明确提示词：合入 `develop` 后须在主工作区执行 `pnpm service:restart` 重建并重启常驻服务；不通过 git hook 自动阻塞拉代码。
- **Merlin 暴露与安全边界**：沿用本机端口 `11117` 现有活跃 Merlin 链接；**禁止**将任何公开代理 URL 写入仓库代码、文档、脚本或服务日志。

### 2. 多用户共享仓库实例与读取/刷新性能优化
- **多用户共享单仓库实例（现状 -> 目标）**：
  - 现状：缓存按 `OPENFOLIO_DATA_DIR/repositories-v2/<workspaceId>/<sourceKey>/` 隔离，N 个用户接入同一仓库会维护 N 份 bare Git 与快照，并跑 N 遍后台刷新。
  - 目标：改为按仓库与分支键 `sourceKey = hash([repoKey, integrationBranch])` 共享单一实例（一份 `repo.git`、一份 `docs.git`、一份 `blobs/`、`snapshots/` 与增量历史缓存）；后台刷新按 `(repoKey, integrationBranch)` 去重，单实例维护候选工作台绑定并在 Token 失效/失权时自动切换到其他仍具权限的绑定。
  - **权限隔离不降级**：每次读取或刷新仍按当前请求用户的个人 Token 校验代码仓与文档仓权限；无文档仓权限的用户读取时经 `authorizedSnapshot` 剥离文档仓内容，且**无文档仓权限的用户触发刷新时不得将共享快照中已有的有效文档仓数据覆写清空**。
  - **缓存目录升级策略**：采用新的共享缓存根目录（如 `repositories-v3/<sourceKey>/`），直接重建临时 Git/快照缓存，不承载旧 `repositories-v2/<workspaceId>/` 兼容迁移层；`personal/state.json`（账号、会话、Token、偏好）与 `discovery/` 保持 100% 兼容不受影响。
- **双仓采集彻底解耦（现状 -> 目标）**：
  - 现状：`codeCommit` 或 `docCommit` 任一变化即同时重扫代码仓与文档仓。
  - 目标：代码仓按 `(codeCommit, specsPath, scanFingerprint)`、文档仓按 `(docRepoKey, docBranch, docCommit, scanFingerprint)` 独立复用上次扫描产物与磁盘 `blobs/`；仅对实际发生 commit 变化的仓库执行 Git 扫描，最后在内存合并重建 `Snapshot` 与 Specs/Trails 关联索引。
- **代码仓浅抓取**：代码仓仅读取目标分支最新 tree，抓取改用 `--depth=1` 浅拉取，不再下载代码仓全量提交历史。
- **文档仓 `readTrailHistory` 增量与流式化**：
  - 持久化已解析的文档仓历史聚合状态与对应 `docCommit`；后续刷新仅执行 `git log <lastDocCommit>..<docCommit>` 增量累加（若 `lastDocCommit` 不再是新提交祖先如 force-push，自动回退全量重算）。
  - 用流式子进程解析替代 64 MB 整块 stdout 缓冲；解析失败时显式报错/记录诊断，不再静默吞错导致全部创建者/协作者消失。
- **热快照内存缓存**：按不可变 `snapshotId` 在进程内缓存近期读取的 `Snapshot` 对象（`checkedAt` 原地轻更新时同步刷新缓存项），避免高频工作台/文档读取重复读盘与 `JSON.parse`。

### 显式非目标（Non-Goals）
- 不改造为 Cloudflare Workers / 无服务器架构，不替换为平台 HTTP API 抓取。
- 不修改 SpecTrail v2 文档仓 Schema（`topic.json` / `change.json` / `spike.json` 仍不新增 `createdAt`/`creator` 字段）。
- 不新增 git `post-merge` hook 或后台自动 `git pull && build` 守护。
- 不提供多机分布式部署或跨机器共享存储（仍为开发机单实例模型）。

## 技术可行性与核心思路

- **常驻服务**：复用现有 Next.js 生产构建（`apps/web`）与 `writer.lock` 单实例保护；通过独立 Node 运维脚本管理 PID 文件、日志目录（位于 `OPENFOLIO_DATA_DIR/service/`）、`pnpm build:web`、绑定 `::` 启动 `next start` 与 HTTP 探活（校验 `[::1]:11117` 可达），避免直接把 `nohup` 逻辑散落在 shell 里。
- **共享实例与权限安全**：`RepositoryPermissions` 与 `SnapshotStore.authorizedSnapshot` 已支持按调用方 `WorkspaceLease` 动态鉴权与文档仓剥离；将 `SnapshotStore` 的 `cacheIdentity` 改为共享 `sourceKey` 并在刷新时保护已有文档仓快照不被低权限调用方清空，即可在保持权限边界严密的前提下消除 N 倍重复抓取。
- **双仓解耦与增量历史**：在共享仓库缓存目录中持久化轻量的双仓采集状态与 `trail-history.json`；代码仓 `fetchBranch` 使用 `--depth=1`，文档仓 `readTrailHistory` 改用 `spawn` 流式消费 `git log` 并支持 `base..head` 增量合并。

## 澄清决策记录

1. **监听端口与 Merlin 代理**：复用本机 `11117` 端口及现有活跃 Merlin 公开链接（同时支持环境变量覆盖 `HOST`/`PORT`），与 `.spectrail/workflow.json` 的 `openfolioUrl` 对齐；公开 URL 不入库、不打日志。
2. **合入 `develop` 后重启策略**：采用显式一键命令（`pnpm service:restart`）+ `AGENTS.md` 运维提示词约束，不加 git hook 或后台自动拉代码重建。
3. **多用户缓存共享策略**：不按 `workspaceId` 隔离仓库缓存，多用户共享单一仓库实例与去重后台刷新；仅缓存与抓取共享，请求级权限校验与文档仓剥离保持按用户严格执行。

## 验收标准

1. **常驻服务启停与 Merlin 代理可达**：
   - 前置：端口 `11117` 空闲。操作：运行 `pnpm service:start`（及改动后的 `pnpm service:restart`）。预期：完成生产构建并在后台启动服务，监听 `[::]:11117`，本机 `http://[::1]:11117` 与 `http://127.0.0.1:11117` 健康检查均返回 200，`pnpm service:status` 显示运行中且 PID 有效，Merlin 代理可正常打开并完成登录/工作台加载（无 `/_next/*` 水合失败或 `Origin` 误拒）。
   - 操作：运行 `pnpm service:stop`。预期：优雅停止服务进程并清理 PID 状态，端口释放。
   - 负向约束：仓库代码、Specs、文档与运行日志中均不包含 Merlin 公开代理 URL。
2. **多用户共享单仓库实例与权限边界**：
   - 前置：两个不同账号/工作台（A 与 B）均接入同一仓库 `(repoKey, integrationBranch)`。操作：A 刷新仓库后，B 打开该仓库并触发后台刷新扫描。预期：磁盘仅存在一份共享缓存目录（`repo.git`/`docs.git`/`snapshots/`），B 直接命中最新共享快照，后台刷新对同一 `(repoKey, branch)` 仅执行 1 次抓取；A 的 Token 失效后，后台刷新可自动切用 B 的有效绑定继续同步。
   - 权限负向约束：当用户 B 仅有代码仓权限、无文档仓权限时，(a) B 读取工作台与文档接口不得看到任何文档仓文件/Trails；(b) B 触发刷新后，用户 A 仍可正常看到完整的文档仓 Trails（共享快照中的有效文档仓数据不被低权限用户清空）。
3. **双仓解耦、浅拉取与增量 `readTrailHistory`**：
   - 仅代码仓新增提交（`docCommit` 不变）时刷新：只重扫代码仓 Specs 并重建关联索引，不触发文档仓 `scanTree` 与 `readTrailHistory`；反之仅文档仓新增提交（`codeCommit` 不变）时刷新：不触发代码仓 `scanTree`。
   - 代码仓 bare repo 抓取使用 `--depth=1`（历史深度为 1）。
   - 文档仓连续追加新提交时，`readTrailHistory` 仅增量扫描 `lastDocCommit..docCommit` 且产生的 `createdAt` / `creator` / `collaborators` 与全量扫描结果一致；文档仓发生 force-push / 非祖先重写时自动回退全量重算并得到准确结果；流式解析不依赖 64 MB 整块缓冲，且失败时不静默返回空结果覆盖旧历史。
4. **热快照内存缓存与账号数据零破坏**：
   - 连续多次读取同一 `snapshotId` 的工作台/文档接口时命中内存缓存；无 commit 变化的刷新更新 `checkedAt` 后，后续读取可见最新 `checkedAt`；新快照发布后自动切换。
   - 升级后既有 `personal/state.json` 账号、会话与 Token 绑定无需重新登录即可直接使用。

## 核查事实与参考

- **已核查环境**：本机为 Merlin Devbox 2.0（`ARNOLD_TRIAL_ID=414085546`），`merlin-cli` 已安装；端口 `11117` 已有活跃 Merlin 代理链接指向本机 IPv6 地址，当前端口空闲。
- **已核查代码与 Spec**：`docs/project/specs/workbench/spec.md` 原约定缓存目录按 `repositories-v2/<workspaceId>/<sourceKey>/` 隔离；本次经用户确认改为按仓库共享单实例（保持请求级权限校验与文档仓剥离），归档时须同步更新该 Spec。
