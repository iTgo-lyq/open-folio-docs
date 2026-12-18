# 一屏决策摘要：Trail 侧栏文档优先级与中文名配置

- **Core Mechanism**
  - **精简内置默认规则（仅 3 项）**：全局内置默认高优列表收敛为 `summary.md`（决策摘要）→ `acceptance.html`（验收报告）→ `acceptance.md`（验收结论）；其余所有第一层文件去掉类型分组（`KIND_SORT_RANK`），统一按原始文件名排序并显示原文件名，前后端共用同一排序规则。
  - **按仓库隔离的可视化配置**：在 Trail 详情左侧「文档」标题旁新增轻量配置按钮与弹窗，支持针对当前仓库增删高优文件、填写可选显示名称、上下调整顺序与一键「恢复默认」。
  - **个人偏好持久化**：配置按 `repoKey` 存入当前账号 `workspace.preferences`（复用 `/api/session/preferences`），保存即刻生效且跨设备同步；URL `?tdoc=<relPath>` 保持原文件名不变，侧栏悬浮 Tooltip 保留原文件名防歧义。
- **Key Trade-offs & Non-Goals**
  - 配置放个人偏好而非 `.spectrail/workflow.json` 或 `config.json`：不污染核心工作流 Schema、不改 CLI、无老版本 CLI 兼容问题，支持按仓库实时热改。
  - 仅内置 3 项默认规则，不预置 `overview.md`/`notes.md`/`requirement.md`/`technical.md`/`plan.md`；需要时由用户按仓库在弹窗中按需添加。
  - 非目标：不拆分侧栏二级分组、不改动 Trail 概览页、不做团队级写回共享。
- **Risks, Irreversible Impact & Recovery**
  - `personal/state.json` 的 `preferencesSchema` 仅追加可选字段，100% 向后兼容既有账号数据；校验约束文件名不含路径穿越、无重复且限制条目上限，点击「恢复默认」即可一键回退该仓库配置。
- **Decisions Needed / Key Assumptions**
  - 需求、技术方案与实施计划已收敛并通过独立设计评审（无阻断项），直接交接至隔离工作区 `change/trail-doc-order-and-labels` 实施。
