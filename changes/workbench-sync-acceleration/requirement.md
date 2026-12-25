# 需求说明：工作台同步全链路提速与 CLI 推送主动刷新

> 探索依据：关联 Spike `workbench-sync-speed-limit`（[notes.md](../../spikes/workbench-sync-speed-limit/notes.md)）。

## 1. 目标与背景

- **问题**：OpenFolio 工作台当前单次文档同步需 **4.0–6.7 秒**（闲置 >5 分钟冷进入时因 4 次串行权限 REST + 2 次串行子进程 `git fetch` + 两遍全量 Markdown `remark` 解析），且服务端几乎无同步耗时与错误日志，问题定位困难；同时 CLI 推送文档仓后工作台不会主动感知，需等用户打开后重新拉取或等待 60 秒轮询。
- **目标**：
  1. **Phase 1 同步全链路提速与可观测性**：消除多余网络往返与全量重扫，将本地增量更新压至毫秒级、真实 GitHub 单次按需同步压至 1 RTT 量级，并补齐结构化同步耗时与错误摘要日志。
  2. **CLI 推送触发后台主动刷新**：OpenFolio 服务端提供免鉴权、带 QPS 限流（默认 1 QPS，命中静默返回）的刷新通知接口；SpecTrail CLI 在文档仓推送成功后，若配置了有效的 `openfolioUrl`（支持 `OPENFOLIO_URL` 覆盖），静默通知后台立即触发刷新，让用户进入工作台时大概率直接命中热内存快照。

## 2. 初步范围（待澄清确认）

### 2.1 OpenFolio 同步提速与可观测性（Phase 1）
- 结构化同步阶段耗时与错误摘要日志（输出至服务日志，不含任何凭据或敏感 URL）。
- 本地 O(变更文件数) 增量 Diff 与 Trail 索引，单遍轻量 Markdown 元数据提取，快照内存优先发布 + 异步落盘，以及定期轻量 `git gc --auto` 清理松散对象。
- GitHub 1-RTT 并发增量同步（HTTP/2 复用 + Compare API + Git blob SHA-1 密码学校验，失败/非文本/大文件/force-push 无缝回退 Git fetch；后台异步同步 `docs.git` 保障 `trail-files`/HTML 原型一致）；权限校验与数据拉取融合；PR GraphQL 解耦不阻塞文档展示。
- 刷新接口支持增量 Delta 返回与活跃文档正文内联，消除刷新后重复拉取全量快照与活跃正文的多余请求。

### 2.2 免鉴权刷新唤醒接口与 CLI 推送联动
- **服务端**：新增免鉴权唤醒接口，仅对已追踪绑定仓库触发后台刷新，按仓库维度 1 QPS 限流（并设全局保护上限），命中限流或仓库未追踪均静默返回（不在接口或 CLI 报错/提醒）。
- **CLI**：复用现有 `resolveEffectiveOpenfolioUrl`（`OPENFOLIO_URL` 环境变量/`.env` > `workflow.json.openfolioUrl`），在文档仓推送成功后以短超时 best-effort 通知后台；失败/超时/命中限流一律静默忽略，绝不阻断或拖慢 CLI 发布。

## 3. 待确认权衡项（讨论中）

- **Q1（已打开页面实时更新）**：CLI 推送唤醒后台刷新后，是否同步补前端轻量 SSE 推送（让已停留在页面上的标签页无需切回或等 60s 即自动无感更新），还是先保持现有 SWR + 60s 轮询？
- **Q2（CLI 触发范围）**：是否覆盖所有会向文档仓推送的 CLI 写命令（`doc publish`、`change stage/update/archive/rename/cancel`、`spike start`、`status` 自动合入），还是仅限 `cli doc publish`？
- **Q3（关联 Spike 收口）**：是否同步将探索 Spike `workbench-sync-speed-limit` 归档为 `settled` 并清理其分支与 worktree？
