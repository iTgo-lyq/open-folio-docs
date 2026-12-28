# 验收结论：`multica-acceptance-md-sync`

- **整体结论**：**PASS（建议进入归档与合入）**
- **Draft PR**：https://github.com/iTgo-lyq/open-folio/pull/55 （`change/multica-acceptance-md-sync` -> `develop`，最新提交 `e2578de`）

## 实际改动范围

- `packages/core/src/multica/client.ts`：`createMulticaIssue` 与 `updateMulticaIssueDescription` 将单路径 `attachmentPath` 升级为 `attachmentPaths`（过滤空串后重复传 `--attachment`，且仅在无待传附件时透传 `--description-base-revision`）。
- `packages/core/src/multica/description.ts`：新增 `ACCEPTANCE_MD_FILENAME`、`ACCEPTANCE_DOC_SPECS`（固定顺序 `acceptance.html` → `acceptance.md`）、`METADATA_KEY_ACCEPTANCE_MD_{SHA,CARD}`、`computeBufferSha256Short`、`findMarkdownLocalRelativeMediaRefs`、`extractUrlFromAcceptanceCard`；升级 `buildManagedDescriptionBlock` 支持多验收报告单行 OpenFolio 链接汇总（` · ` 分隔）与逐卡片渲染（修复无 `openfolioUrl` 时双空行）；升级 `extractUploadedAcceptanceCard` 严格限定于受管区块最后一个 `### 验收报告` 子区间及尾部回退（尾部按最新追加优先匹配），杜绝 `### 摘要` 误提取。
- `packages/core/src/multica/sync.ts`：替换为 `inspectAcceptanceDocs`（单次读盘、跳过非普通文件与空/纯空白文件）、抽出建单与更新共用的告警/元数据落盘辅助；按文件独立做 SHA-256 幂等缓存（`acceptance.html` 沿用旧键保证存量零重传，`acceptance.md` 用独立 `_md_` 键）；严格**先写 `card` 再写 `sha`**，卡片提取为空时输出非阻断提示并跳过缓存。
- `packages/core/test/core.test.mjs` & `packages/cli/test/multica.test.mjs`：补充纯逻辑边界单测与全生命周期 CLI 集成测试。
- `docs/project/specs/spec-trail/spec.md`、`skills-src/spec-trail/references/setup.{md,zh.md}` 及 `.agents/skills/spec-trail/` 构建产物：同步更新 Multica 双验收附件契约。

## 验证证据

### 1. 类型检查、构建与全仓自动化测试

- `pnpm typecheck`：全仓 6 个工程通过。
- `pnpm build:skill`：成功重建 `.agents/skills/spec-trail/`（`cli.mjs` 595.2 KB、`relay.mjs` 73.6 KB、`plugin/` 167.4 KB）。
- `pnpm test`（提交 `22b33c0` 全仓）与 `node --test packages/core/test/core.test.mjs packages/cli/test/multica.test.mjs`（最终提交 `e2578de`）：**全部通过**（`core` + `multica` 22/22、`web` 26/26）。

### 2. `skills-src/` Token 精确变化（`pnpm token-report` / `o200k_base`）

- `spec-trail/references/setup.md`：EN `3815 -> 3821`（**+6**），ZH `4469 -> 4475`（**+6**）
- `spec-trail` 小计：EN `11112 -> 11118`（**+6**），ZH `13124 -> 13130`（**+6**）
- 全仓分发 `DIST TOTAL`：`64655 -> 64661`（**+6**）

### 3. 真实 BOE `folio-test` 端到端实测

- **环境**：BOE `folio-test` 空间（`SpecTrail Changes` 项目，通过 `--profile boe-folio` 与主工作区 `.env` 连接），使用构建后的 `.agents/skills/spec-trail/cli.mjs`。
- **测试单 1（`FOLI-68`，探针后已删）**：验证 `multica issue create` 重复传 `--attachment acceptance.html --attachment acceptance.md` 单次调用同时上传并原位改写两张 `!file[...]` 卡片。
- **测试单 2（`FOLI-69`，验证后已删）**：在独立临时仓库配置 `openfolioUrl` 与 `multica.json`，依次执行：
  1. **Step A（仅 `acceptance.md` + 空 `acceptance.html` + 含假卡片的 `summary.md`）**：仅上传 `acceptance.md`，跳过空 HTML，正确忽略 `summary.md` 中的假卡片，并对 `![shot](./assets/shot.png)` 输出非阻断提示（`rev=0`）。
  2. **Step B（补齐 `acceptance.html` 并更新 `acceptance.md` 含 `[acceptance.html](./acceptance.html)`）**：单次更新同时上传两文件，未对文档互链 `./acceptance.html` 误报，受管描述按 `acceptance.html` → `acceptance.md` 顺序渲染 ` · ` OpenFolio 链接与两张卡片（`rev=1`）。
  3. **Step C（新增无关文件 `extra.md` 后重新 `doc publish`）**：**TipTap 往返零抖动**——`description_revision` 保持 `rev=1` 未递增，双附件零重传。
  4. **Step D（仅修改 `acceptance.md` 后发布）**：仅更新 `acceptance.md` 附件卡片，`acceptance.html` 卡片保持原值不重传（`rev=2`）。
  5. **Step E（仅删除 `acceptance.html` 后发布）**：仅移除 HTML 链接与卡片，`acceptance.md` 保持原位零重传（`rev=3`）。
  6. **Step F（再删除 `acceptance.md` 后发布）**：整段 `### 验收报告` 清理移除（`rev=4`）。

## 独立白盒代码评审结论

- **结论**：**Go**（0 `P0` / 0 `P1` / 2 `P2` / 1 `P3`）
- **处置明细**：
  - `CR-001`（P2，`description.ts` 尾部卡片回退应按时间顺序取最后一个匹配）：**已修复**（提交 `e2578de`，并补充 3 卡片追加回归断言）。
  - `CR-003`（P3，移除重构成死代码的 `computeFileSha256Short`）：**已清理**（提交 `e2578de`）。
  - `CR-002`（P2，`packages/core/src/multica/sync.ts` 累计 1,063 行建议后续拆出 `acceptance.ts` 等模块）：**留作后续独立重构项**，本次仅增净 +52 行且已封装内部验收辅助函数，不扩大本 PR 变更面。

## 残余风险与待人工确认项

- **残余低风险**：Markdown 相对媒体正则不解析 4 空格缩进代码块、引用式图片（`![alt][ref]`）及 `<img data-src="..." src="...">` 混合属性，仅影响非阻断提示，不阻断发布或落锁；若双大文件接近 20 MB 且网络较慢可能触发 15s CLI 超时（安全 fail-closed）。
- **人工验收确认**：请确认 PR [#55](https://github.com/iTgo-lyq/open-folio/pull/55) 改动与验收结果；确认通过后即可执行归档（`cli change archive`）并将 PR 转为 Ready 合入 `develop`。
