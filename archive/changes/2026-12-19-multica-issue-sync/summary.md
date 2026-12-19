# 一屏决策摘要：Multica 任务状态自动流转与协作同步

## 核心机制

- **零新命令、全自动钩子**：不新增任何顶层 CLI 子命令，复用 `doc publish`、`change stage/archive/cancel/rename`、`topic archive/cancel`、`spike start/archive` 与 `status`（PR 合入翻 `merged`）等现有检查点自动同步。
- **文档仓独立配置**：在 `.spectrail/docs/multica.json` 配置站点/工作区、绑定 Custom Property、三类对象（`Topic` / `Change` / `Spike`）彼此独立的 `projectId`、正文同步文件优先列表与可选状态映射覆写；未配置时完全静默跳过。
- **双写绑定与跨项目树**：同时写入 Multica Custom Property（看板筛选/防重兜底）与 Trail 状态 JSON（`multica: { id, identifier, url }`，免搜索且随发布单次提交推送）；三类对象按 SpecTrail 真实父子关系跨 Project 挂靠 `parent_issue_id`，`dependsOn` 同步为 `blocked-by`。
- **独立工作流与原生看板标签**：在 `setup` 中通过内联 `new_status` 创建独立 Change 工作流（绝不改动系统内置 `Default` 工作流），仅设 4 个自定义状态（`discuss` / `execute` / `accept` / `pending_merge`）加内置 `done`/`cancelled`；用原生 Label `Agent Working` 标记 `substage: "agent"`、`疑似阻塞` 标记非 `agent` 的 `execute`（不触碰人工标签）；日常同步不预检工作流，所有状态/字段变更带 `--no-start` 防循环唤醒。
- **受管描述、多 PR 与验收附件**：局部更新 TipTap 兼容的 `## SpecTrail` … `*Managed by SpecTrail*` 受管区块（默认 `Change` 按 `summary.md -> requirement.md -> 元信息` 兜底），不覆盖人类正文；`Change`/`Topic` 幂等关联单/多 PR（`Topic` 建单带 `--pr-auto-complete off`）；`acceptance.html` 原文件按原生 `issue metadata` 内容哈希幂等上传附件并附 OpenFolio 直达链接；OpenFolio 详情页头部同步展示 Multica 跳转链接。

## 关键取舍与不做边界

- **不做 `comment`/`comments` 与本地 `handoff` 命令**：已有 `multica-pure-agent-relay` 传话筒承载会话回传，避免重包装 CLI 与重复评论。
- **不做「从 Multica 已有 Issue 反向认领」**：该场景交由后续专门 Change 设计，本 Change 仅负责正向自动建单与同步。
- **不做多任务平台通用抽象**：代码收敛在 `packages/core/src/multica/` 薄层供下游按需替换，不虚构 `tracker.json` 通用框架。
- **不把 `acceptance.md` 全文灌入描述、不做 HTML 本地资源内联改写**：原文件直传 + OpenFolio 链接兜底，避免附件膨胀与改写风险。

## 风险、不可逆影响与回退路径

- **外部接口波动或工作流未配置**：所有 Multica 调用均为**非阻塞 best-effort**，CLI 缺失、未登录、网络超时或状态 Key 不存在时仅告警不阻断交付；修复配置后下次 `doc publish` 自动补齐。
- **`cancel --mode delete` 删单不可逆**：彻底删除 Change/Topic 时会同步调用 `multica issue delete` 删除对应 Issue；需留存平台讨论记录时应使用 `cancel --mode keep`（仅翻 `cancelled`）。
- **HTML 附件本地相对资源限制**：Multica 以隔离 `srcDoc` 预览 HTML，公开外链（CDN / R2）可正常渲染，但未外链化的本地相对路径图片会裂图；检测到时输出提示并由受管描述中的 OpenFolio 链接兜底。
- **Web Schema 兼容与回退**：`*.json` 新增可选 `multica` 字段，需同步发布 OpenFolio Web Schema 更新；如回退本功能，只需删除 `.spectrail/docs/multica.json` 即可完全停用同步。

## 待拍板决策 / 关键假设

- 无阻塞决策项。请确认以上需求范围与决策摘要是否符合预期；确认后我将进入技术方案设计（`technical.md`）与实施计划（`plan.md`）。
