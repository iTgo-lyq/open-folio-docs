# 一屏决策摘要：需求澄清定稿（待确认进入技术设计）

## 核心机制

- **双验收产物自动同步（仅 Change）**：Multica 同步同时识别 Change 第一层的 `acceptance.html` 与 `acceptance.md`（跳过空/纯空白文件）；存在哪个上传哪个，两者都存在时按 `acceptance.html` → `acceptance.md` 顺序一并上传，并附上各自 OpenFolio 在线直达链接与 Multica 附件卡片（已实测 BOE Multica 原生支持单次重复 `--attachment` 同时上传 `.html` + `.md` 并原位替换卡片）。
- **独立哈希幂等（存量零重传）**：`acceptance.html` 继续沿用现有 `spectrail_acceptance_sha` / `spectrail_acceptance_card`，`acceptance.md` 新增 `spectrail_acceptance_md_sha` / `spectrail_acceptance_md_card`；单文件改动仅重传改动文件，删除单文件仅移除对应卡片，全删除则移除 `### 验收报告` 区块。
- **相对路径媒体提示**：`acceptance.html` 保持现有相对资源扫描；`acceptance.md` 仅对相对路径图片/媒体嵌入（如 `![...](./assets/...)`）给非阻断提示，不对 `[...](./acceptance.html)` 等普通文档互链误报。

## 关键权衡与非目标

- **并存时一起上传而非严格二选一**：`acceptance.md`（总览与白盒评审结论）与 `acceptance.html`（黑盒可视化证据）内容互补，且最多两张附件卡片不显杂乱；已验证单次接口调用即可完成双附件上传。
- **固定文件名、不扩展 `multica.json`**：沿用 `acceptance.html` / `acceptance.md` 既有约定，零配置迁移成本。
- **不内联 `acceptance.md` 全文进描述**：仍以附件卡片 + OpenFolio 直达链接呈现，保持受管描述精炼；不扩展到 Topic / Spike。

## 风险、不可逆影响与恢复

- **无破坏性变更**：存量已同步 `acceptance.html` 的 Issue 沿用原 metadata 键，升级后不会触发无谓重传；如需回滚只需回退本次代码变更。
- **Multica Web 端 `.md` 预览体验**：已实测服务端放行 `.md` 附件上传与卡片改写；前端点击卡片后的渲染方式（在线预览 vs 下载）将在实现后的 BOE `folio-test` 端到端验收中一并确认。

## 待拍板决策 / 关键假设

- **确认开工范围**：以上“双文件独立按需上传（存在哪个传哪个、并存时一起上传）”方案是否定稿，可以直接进入技术设计与开发？
- **可选（Topic 归组）**：近期 Multica 协作相关改动已累计 5+ 个独立 Change，本次继续保持独立 Change（默认），还是希望新建一个 Topic 归组管理？
