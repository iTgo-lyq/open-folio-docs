# 一屏决策摘要：技术方案与实施计划定稿

## 核心机制

- **双验收产物统一建模（`description.ts` + `client.ts` + `sync.ts`）**：固定按 `acceptance.html` → `acceptance.md` 顺序扫描 Change 第一层非空普通文件；`client.ts` 升级为 `attachmentPaths` 重复 `--attachment` 支持单次调用双文件上传；`### 验收报告` 单行汇总 OpenFolio 在线链接（` · ` 分隔）并逐行输出附件卡片（单 `acceptance.html` 与现状逐字节一致，同时修复无 `openfolioUrl` 时的双空行）。
- **独立安全幂等缓存**：`acceptance.html` 沿用 `spectrail_acceptance_{sha,card}` 保障存量 Issue 零重传，`acceptance.md` 新增 `spectrail_acceptance_md_{sha,card}`；写入时严格**先写 `card` 再写 `sha`**（防止半写入留下 `(newSha, oldCard)` 脏缓存），`extractUploadedAcceptanceCard` 严格限定扫描 `### 验收报告` 子区间及尾部回退并排除旧卡片 URL（杜绝 `### 摘要` 误提取）。
- **相对媒体提示**：`acceptance.md` 仅扫描代码块外的 Markdown 图片与内嵌 HTML 媒体相对引用，不对 `[...](./acceptance.html)` 等普通文档互链误报。

## 关键权衡与非目标

- **平面双组 metadata 键 vs 单 JSON 键**：零迁移成本、兼容存量键名且契合 `multica issue metadata set --type string`。
- **分 2 个垂直切片推进**：`T1` 内核改造与自动化回归测试 → `T2` Specs/接入文档同步与 BOE `folio-test` 真实端到端验证。
- **不扩展 `multica.json`、不内联 `acceptance.md` 正文、不扩至 Topic/Spike**。

## 风险、不可逆影响与恢复

- **独立设计评审已闭环**：评审识别的 4 项问题（`card` 先于 `sha` 写入顺序、`### 摘要` 卡片提取隔离与旧 URL 排除、BOE 显式验证 `issue update` 单边替换与 TipTap 往返幂等、无 `openfolioUrl` 双空行与正则边界）已全部吸收修订，结论 `Human review not needed`。
- **无破坏性影响**：存量 Issue 零重传，随时可单提交回退。

## 待拍板决策 / 关键假设

- 无阻断项；技术方案与计划已定稿，接下来直接 `handoff` 进入独立 worktree 开始实现与验证。
