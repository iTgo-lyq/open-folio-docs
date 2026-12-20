# 需求提纲：同步 Change 优先级（urgency）到 Multica

## 目标与背景

将 `Change` 的 `urgency`（优先级）与 Multica 看板双向对齐：常规同步时若发现 Multica 与文档库已不一致，以 Multica 为准静默回写文档库；主动通过 CLI 更新优先级时检测两边差异，不一致时返回警告并支持 `--force` 确认覆盖。

## 已确认的第一轮决策

- **同步范围**：仅同步 `Change` 的 `urgency` 字段，不涉及 `types`，也不扩展到 `Topic` 或 `Spike`。
- **主动更新与冲突判定**：在 `cli change update --urgency` 显式修改优先级时，直接连通 Multica 将「修改前本地旧值」与「Multica 远端当前值」比对：
  - 若旧值与远端已不一致，默认中止并返回警告（提示两边差异与 `--force` 覆盖参数）；
  - 若一致或带 `--force`，立即更新 Multica 并自动定向提交推送 `change.json`（复用 `change stage --substage` 模式）。
  - 后续常规同步只要发现两边不一致，一律视为 Multica 侧人工改动，以 Multica 为准静默回写 `change.json`。
- **组织方式**：作为独立 Change 推进，不新建 Multica Topic。

## 待确认的第二轮决策

- **载体形态**：映射为 Multica 原生 `priority` 字段，还是预建 Label 标签（若选 Label 需在 `setup` 中说明提前创建标签并在 `multica.json` 配置映射，并确认覆盖哪些档位）。
- **静默回写触发点**：仅常规写/发布同步点（`doc publish`、`change stage`、`change archive`、`change rename`），还是同时包含 `cli status`。
- **缺省 `urgency` 语义**：未设置 `urgency` 时视为无优先级（清空或无标签），还是等同 `normal` 主动写入默认值。
