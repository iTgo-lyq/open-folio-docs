# 一屏决策摘要：修复 Multica `edit-description` 协同文档序列化失配（`multica-edit-description-live-retry`）

## 核心机制

- **结构化解析 live 失败载荷（`packages/core/src/multica/client.ts`）**：从 `edit-description` 报错中以 JSON 字符串感知的外层扫描器 + 配对行尾校验提取 `issue_description_edit_failed` 的 live `content`、`actual_revision` 与 `failure.reason`（兼容多行 stderr 警告，不受前导括号或 `content` 内嵌文本/JSON 干扰），挂到 `MulticaCliError.descriptionEditFailure` 并确保 `notFound: false`。
- **受管区块有界自愈重试（`packages/core/src/multica/sync.ts`）**：局部 `edit-description` 命中该错误时，用服务端返回的 live `content` 重新 `spliceManagedBlock`：
  - live 受管区块已一致 → 直接成功免重发；
  - live 中存在唯一受管区块且未试过 → 用该 live 区块重试 `edit-description`（最多 2 次）；
  - live 中受管区块已被删除或出现多份完全一致重复块 → 仅在服务端错误体本身返回有效非负安全整数 `actual_revision` 时走一次带 `--description-base-revision` 的实时协同合并 `update`（绝不借用可能过期的 DB `remote.description_revision`）；缺 `actual_revision`、命中相同 `--old` 保护、重试耗尽或其他任意错误继续严格 fail-closed 落锁。
- **PR 链接源头减噪（`packages/core/src/multica/description.ts`）**：Change / Topic / 子模块 PR 统一渲染为显式 Markdown 链接（`[#<n>](url)`、`[!<n>](url)`、`[查看 PR](url)`），不再输出易被 TipTap 自动链接并转义 `_` 的裸 URL。

## 关键取舍与非目标

- **两层并行而非只改 PR 链接**：只改 PR 行无法覆盖 `summary.md` 内裸 URL/转义差异、存量 Issue 旧裸链接与实时协同编辑；以 live `content` 重试兜底 + PR 显式链接减噪，完整闭合。
- **绝不借用旧 DB revision 或无基线盲覆盖**：受管块被删/重复时仅采信服务端返回的 `actual_revision` 走 `--description-base-revision` 合并，缺失则诚实失败，避免 A→B→A 并发编辑被旧基线误回滚。
- **非目标**：不弱化 fail-closed 熔断器、不改附件上传路径、不新增环境变量。

## 风险、不可逆影响与恢复

- **零不可逆变更**：纯 `packages/core/src/multica/` 逻辑与 `cli.mjs` 产物改动，存量含裸 URL 的 Issue 下次同步自动自愈升级，随时可回滚。

## 待确认项 / 默认假设

- 独立设计与计划评审已完成（`Human review not needed`，已全部采纳 3 项必改意见：删除 `remote.description_revision` 回退防三方合并误回滚、修正 `notFound: false`、兼容多行 stderr 警告），现已直接进入 `handoff` 与 `execute` 落地实现。
