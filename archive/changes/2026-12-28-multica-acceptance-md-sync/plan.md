# 实施计划：`multica-acceptance-md-sync`

依据 [requirement.md](./requirement.md) 与 [technical.md](./technical.md)（已吸收独立设计评审修订），按顺序执行 2 个垂直切片（每个切片均可独立验证并提交）：

## T1：实现 Multica 双验收产物同步内核与自动化回归测试

- **交付目标**：支持 Change 第一层 `acceptance.html` 与 `acceptance.md` 独立按需上传（存在哪个传哪个、并存时按 `acceptance.html` → `acceptance.md` 顺序单次调用一并上传）、独立 metadata 哈希幂等（存量 `acceptance.html` 零重传、`card` 先于 `sha` 原子提交顺序）、`### 验收报告` 隔离卡片提取与旧 URL 排除、空文件忽略、以及 Markdown 本地相对媒体引用非阻断提示（不误报文档互链）。
- **主要改动范围**：
  - `packages/core/src/multica/client.ts`：建单与描述更新支持 `attachmentPaths` 重复 `--attachment`（过滤空串后决定 `--description-base-revision`）；
  - `packages/core/src/multica/description.ts`：定义 `ACCEPTANCE_DOC_SPECS` 与 `_md_` metadata 键、单次字节哈希辅助、`### 验收报告` 多文档渲染（消除无 `openfolioUrl` 双空行）、`findMarkdownLocalRelativeMediaRefs`、以及限定 `### 验收报告` 与尾部回退的 `extractUploadedAcceptanceCard`；
  - `packages/core/src/multica/sync.ts`：切换为 `inspectAcceptanceDocs`、抽出建单/更新共享验收处理辅助、逐文件独立缓存判定、单次多附件上传及“先 `card` 后 `sha`”配对 metadata 回写（卡片提取为空时输出非阻断警告）；
  - `packages/cli/test/multica.test.mjs`：覆盖全生命周期跨模块场景（单 `.md`、单 `.html` 回归、双文件同传、单文件修改增量重传、单/全删除清理、空文件忽略、相对媒体告警与 `substage` 快路径防泄露）；
  - `packages/core/test/core.test.mjs`：仅补充纯逻辑高价值边界（Markdown 媒体扫描过滤与 `### 摘要` 隔离卡片提取）。
- **验证方式**：`pnpm typecheck && pnpm build:skill && pnpm test` 全部通过。

## T2：同步 Specs 与 Skill 文档，并完成真实 BOE `folio-test` 端到端验证

- **前置依赖**：T1
- **交付目标**：同步更新契约 Specs 与中英文接入文档，重建分发产物并核对 token 变化，同时在 BOE `folio-test` 实测真实环境全链路通过。
- **主要改动范围**：
  - `docs/project/specs/spec-trail/spec.md`：更新 Multica 同步契约中的验收附件说明；
  - `skills-src/spec-trail/references/setup.{md,zh.md}`：同步更新 Multica 验收附件说明并运行 `pnpm build:skill` 与 `pnpm token-report`。
- **验证方式**：
  - 全仓 `pnpm typecheck && pnpm test` 绿灯，`pnpm token-report` 核对精确变化；
  - 在 BOE `folio-test` 用构建后的 `cli.mjs` 实测单 `.md` 上传、双文件同传、双文件上传后无改动重复发布 TipTap 往返零描述变更、单边修改 `acceptance.md` 的 `issue update` 增量替换（保留 `acceptance.html` 卡片）及删除清理全流程，记录测试 Issue 标识与复现步骤后清理测试数据。
