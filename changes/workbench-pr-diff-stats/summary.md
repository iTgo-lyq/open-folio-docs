# 一屏决策摘要：工作台展示 GitHub PR 代码变更增减行数

- **核心机制**
  - `GitHubProvider.resolvePullRequests` 改为按 50 条/批调用 GitHub GraphQL（`POST /graphql`），一次请求直接拉齐 PR 状态与 `additions` / `deletions` / `changedFiles`，消除 REST 列表接口缺字段与 N+1 问题；限流冷却复用统一的 `GitHubCooldown.recordLimit`。
  - 新增业务共享组件 `PrDiffStats`（严格使用 `DESIGN.md` 的 `text-success` / `text-destructive` 语义色），在 Trails 关联视图、Topic 批次 PR、4 阶段看板卡片、历史归档列表以及 Trail 详情页 PR 卡/历史 PR 行统一展示紧凑 `+X -Y`（悬停提示文件数），所有窄列容器支持优雅换行。
- **关键取舍与不做项**
  - 直接用 GraphQL 替换旧 REST 列表 + 逐条回退双路径，删除死代码，不维护双套取数逻辑。
  - 仅覆盖 OpenFolio Web 控制台，不改终端 `cli status`；不在无统计字段时伪造 `+0 -0`；不侵入 `packages/ui` 通用组件。
- **风险、不可逆影响与恢复**
  - 无数据结构或持久化不兼容变化；现有快照快路径已做整包哈希比对，补齐统计字段后首次刷新自动生效。
  - 需 GitHub Token 具备 `Pull requests: Read` 权限（工作台默认 Token 创建链接已包含）；权限不足或单条 PR 缺失时仅单条/本批降级为 `unknown` 提示，不阻断快照刷新。
- **待拍板项 / 关键假设**
  - 无阻断未决项；技术方案与计划已通过独立评审（`Human review not needed`），直接移交独立 worktree 执行。
