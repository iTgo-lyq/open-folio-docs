# 一屏决策摘要：分享页与工作台首屏打开自动后台刷新（SWR）

- **Draft PR**：[PR #25](https://github.com/iTgo-lyq/open-folio/pull/25) · **验收汇总**：[acceptance.md](./acceptance.md) · **黑盒报告**：[acceptance.html](./acceptance.html)

## Core Mechanism

- 三个 Web 入口（Trail 分享、原型分享、登录态工作台）首屏先渲染本地缓存快照，页面可见时紧接着后台静默触发一次自动刷新（SWR），有新快照时无感更新。
- 分享详情/索引 API 新增 `refreshed: boolean` 字段，明确告知前端这次响应是否已执行实时刷新；冷启动已刷新后遇到 `SHARE_SOURCE_UNAVAILABLE` 直接跳过二次抓取。
- 新增轻量共享 Hook `useRefreshCycle`（含 `initialPhase` 阶段守卫与 effect 同步 refs），统一编排首屏加载、紧随 SWR、60 秒可见轮询、切回标签页刷新和卸载/切换取消。

## Key Trade-offs & Non-Goals

- **用服务端 `refreshed` 标记替代前端猜时间戳**：避免时钟漂移或冷启动二次拉取。
- **不强制重载未变化 iframe**：自动后台刷新不递增 `refreshVersion`，仅在快照 ID 真实变化时切换内容。
- **不改动 Agent 文本分享与服务端后台轮询周期**：`/agent` 继续缓存优先（可显式 `?refresh=1`），后台活跃 1 分钟 / 空闲 5 分钟策略保持不变。

## Risks, Irreversible Impact & Recovery

- 无持久化结构变更或迁移，仅新增一个向后兼容的可选布尔响应字段。
- 复用现有服务端单飞去重（`pendingMap`）和快速路径，多标签页并发打开不会放大 Git 抓取。
- 隐藏标签页不立即触发 SWR，首屏失败不触发重试风暴；回滚代码即可完全恢复。

## Decisions Needed / Key Assumptions

- 无阻塞决策；当前已停在 `accept` 阶段等待人工验收（验收通过后再归档、合入 PR 并重启 11117 常驻服务）。
