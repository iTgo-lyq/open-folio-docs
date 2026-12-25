# 一屏决策摘要：工作台同步全链路提速与 CLI 推送主动刷新

> Change：`workbench-sync-acceleration`（已关联探索 Spike `workbench-sync-speed-limit`）
> 详细文档：[requirement.md](./requirement.md) · [technical.md](./technical.md) · [plan.md](./plan.md)

## 核心机制

- **结构化同步可观测**：新增单行脱敏同步日志（触发源、模式、总耗时与分阶段耗时、脱敏 Git `stderr`），彻底消除同步黑盒，严禁输出任何凭据或反代域名。
- **1-RTT 并发增量拉取 + 本地 O(变更文件) 索引**：
  - 在 `RepositoryProvider` 扩展可选增量接口，GitHub 复用原生 Keep-Alive `fetch` 并发执行「代码仓 `If-None-Match 304` + 文档仓 `compare`（带 `304` 零配额与 Git blob SHA-1 密码学校验）+ 已知活跃 PR」；非单非 merge 提交、二进制/大文件、SHA 失配或非 GitHub 平台自动回退 Git `diff-tree` 增量扫描；
  - 引入单遍轻量 `fastInspectMarkdown` 并消除二次 AST 解析，本地增量耗时从 ~1.4s 压至 ~2–5 ms；1-RTT 后以独立受管 `credentialLease` + 串行合并锁后台补齐 `docs.git`，静态文件代理按需等待确保 HTML 原型不丢帧；
  - `POST /refresh` 支持无状态 `sinceSnapshot` + `activeDocIds` 增量 Delta 返回与活跃文档正文内联（~492 KB -> ~1.5–3 KB），省去刷新后重复全量拉取。
- **免鉴权唤醒接口 + CLI 推送联动**：
  - 新增 `POST /api/sync/notify`（免鉴权、强制 JSON 防跨站表单、仅匹配已追踪仓库、单目标 1 QPS + 匹配后全局 10 QPS、有界内存），命中限流与未追踪统一静默返回 `202`；
  - SpecTrail CLI 在所有文档仓推送成功并释放本地锁后，按 `OPENFOLIO_URL > workflow.openfolioUrl` 以 1.5s 短超时静默唤醒后台（示例域名/本地测试仓/超时/失败均静默跳过，`cli status` 批量合入合并通知 1 次）。

## 关键权衡与非目标

- **不做前端 SSE 长连接**：维持现有进入/切回刷新 + 60s 轮询（配合 CLI 主动唤醒后台与 1.5 KB Delta，切回即热内存命中）。
- **不手写第二套 `node:http2` 传输栈**：直接复用 Node 24 原生 `fetch`（undici Keep-Alive），避免重复维护流控/代理/限流冷却并保持测试与生产传输一致。
- **不维护有状态 Delta 环形缓存**：采用内存 LRU=8 快照 + 纯函数 `diffSnapshots` 按需算差，天然支持跨多次提交跳跃且无状态同步风险。
- **不引入外部缓存/KV 与 schema 迁移**：Git 仍为唯一数据真源，现有快照/配置 schema 零破坏。

## 风险、不可逆影响与恢复

- **数据一致性风险（低）**：Compare 路径受 Git blob SHA-1 字节级校验、仅单非 merge 提交更新历史与全量回退路径兜底；若发生任何异常可无缝回退 Git 增量/全量扫描。
- **权限与多租户风险（受控）**：`markReadVerified` 仅记账实际发请求工作台（每 30 分钟仍完整复核 `repositoryId`/`archived`）；并发合并等待方回补权限校验；无文档权或失权/复权切换强制回退 `full` 脱敏投影；后台 `docs.git` 补齐使用独立 `credentialLease`，Token 撤销即刻中止。
- **无不可逆数据变更**：不改持久化 schema，回滚代码即可恢复原行为。

## 待拍板事项 / 关键假设

- 无阻塞决策项（已按你确认的全部推荐项收敛，且已完成两轮独立设计审查并闭环所有发现）。**等待你确认批准进入 `execute` 阶段开始编码实现。**
