# 决策摘要：工作台 PR 统计统一展示紧凑变更文件数

- **核心机制**：复用已落库缓存的 `PullRequestInfo.changedFiles`，将 `PrDiffStats` 的 `showFiles` 布尔开关收敛为 `variant: "compact" | "detailed"`（默认 `compact`）；紧凑态使用 `Files` 图标（`12px` / `size-3`）+ `12px` 等宽数字（`text-xs/none` + `text-box: trim-both cap alphabetic` 实现相对 `20px` 徽章行中线的零偏移垂直居中）直接呈现在 `+X -Y` 左侧，覆盖列表、看板、归档、Topic PR 与详情页历史 PR 行，详情页主 PR 卡保留 `detailed` 文字态（`N 个文件`）。
- **关键取舍与不做**：不改动服务端数据拉取与缓存结构；紧凑场景选用「图标 + 数字」而非文字以节省看板卡片与窄行宽度；不引入用户显示开关。
- **风险、不可逆影响与恢复**：纯前端展示层变更，无数据结构、接口契约或持久化影响；异常时可直接回退单组件提交。
- **待确认 / 默认假设**：无阻塞项，已按用户确认（全量展示 + 紧凑版）进入设计与实现。
