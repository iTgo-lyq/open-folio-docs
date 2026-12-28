# 技术方案：Multica 同步支持 `acceptance.html` 与 `acceptance.md` 双验收产物

## 1. 端到端机制与数据流

```mermaid
flowchart TD
  A["Change Trail 目录 (rec.absDir)"] --> B["inspectAcceptanceDocs(rec)<br/>按序扫描 acceptance.html, acceptance.md<br/>单次读盘、跳过非普通文件与空/纯空白文件"]
  B --> C{"逐项检查 remote.metadata"}
  C -- "sha 匹配且 card 非空" --> D["复用缓存 card (不重传)"]
  C -- "新文件或 sha 变化" --> E["占位 !file[filename](absPath)<br/>加入 docsToUpload<br/>按格式扫描本地相对媒体并告警"]
  D --> F["buildManagedDescriptionBlock<br/>渲染 ### 验收报告 (OpenFolio 链接 + 卡片)"]
  E --> F
  F --> G{"docsToUpload 非空?"}
  G -- 是 --> H["单次 issue create / update<br/>重复 --attachment 传入全部变更文件<br/>(省略 --description-base-revision)"]
  H --> I["限定从 ### 验收报告 区块提取卡片<br/>先写 card 再写 sha 提交缓存"]
  G -- 否 --> J{"spliced.changed?"}
  J -- 是 --> K["edit-description / base-revision 实时协同合并"]
  J -- 否 --> L["无描述写操作"]
```

- **仅对 `Change` 生效**：`Topic` / `Spike` 仍返回空列表，不生成 `### 验收报告`。
- **保持既有热路径与防草稿泄露边界**：`change stage --substage` 仍走 `syncMulticaChangeStatusFastPath`，不读取未发布的本地 `acceptance.html` / `acceptance.md`；`packages/cli/src/multica-hook.ts` 的 `deriveTargetsFromMatchedPaths` 已按 `changes/<id>/*` 归属推导目标，无需修改即可捕获 `acceptance.md` 的新增、修改与删除。

## 2. 共享契约、数据模型与兼容性

### 2.1 `packages/core/src/multica/description.ts`

- **常量与验收产物描述符（固定顺序：`acceptance.html` → `acceptance.md`）**：
  ```ts
  export const ACCEPTANCE_HTML_FILENAME = "acceptance.html";
  export const ACCEPTANCE_MD_FILENAME = "acceptance.md";
  export const METADATA_KEY_ACCEPTANCE_SHA = "spectrail_acceptance_sha";
  export const METADATA_KEY_ACCEPTANCE_CARD = "spectrail_acceptance_card";
  export const METADATA_KEY_ACCEPTANCE_MD_SHA = "spectrail_acceptance_md_sha";
  export const METADATA_KEY_ACCEPTANCE_MD_CARD = "spectrail_acceptance_md_card";

  export interface AcceptanceDocSpec {
    readonly filename: typeof ACCEPTANCE_HTML_FILENAME | typeof ACCEPTANCE_MD_FILENAME;
    readonly format: "html" | "markdown";
    readonly shaMetadataKey: string;
    readonly cardMetadataKey: string;
  }

  export const ACCEPTANCE_DOC_SPECS: readonly AcceptanceDocSpec[] = [
    {
      filename: ACCEPTANCE_HTML_FILENAME,
      format: "html",
      shaMetadataKey: METADATA_KEY_ACCEPTANCE_SHA,
      cardMetadataKey: METADATA_KEY_ACCEPTANCE_CARD,
    },
    {
      filename: ACCEPTANCE_MD_FILENAME,
      format: "markdown",
      shaMetadataKey: METADATA_KEY_ACCEPTANCE_MD_SHA,
      cardMetadataKey: METADATA_KEY_ACCEPTANCE_MD_CARD,
    },
  ];
  ```
- **存量零重传兼容**：`acceptance.html` 完整保留原有 `spectrail_acceptance_sha` / `spectrail_acceptance_card` 键名与渲染文本；仅在 `acceptance.md` 存在时才启用新增的 `spectrail_acceptance_md_sha` / `spectrail_acceptance_md_card`。不修改 `multica.json` Schema。
- **哈希辅助**：抽出 `computeBufferSha256Short(bytes: Buffer): string`（前 16 位 hex），`computeFileSha256Short(absPath)` 复用之，使 `inspectAcceptanceDocs` 单次读取字节后同时完成非空判定与 SHA-256 计算，避免重复读盘与 TOCTOU。
- **受管描述输入契约**：`buildManagedDescriptionBlock` 仅由 `sync.ts` 调用，直接将原单文件字段（`acceptanceHtmlOpenfolioUrl` / `acceptanceAttachmentLine`）替换为：
  ```ts
  export interface AcceptanceReportRenderItem {
    filename: string;
    openfolioUrl?: string | null;
    attachmentLine?: string | null;
  }
  // ManagedDescriptionInput 中替换为：
  acceptanceReports?: ReadonlyArray<AcceptanceReportRenderItem>;
  ```
- **`### 验收报告` 渲染格式**：
  - 过滤出 `openfolioUrl || attachmentLine` 非空的项；无有效项时省略整段 `### 验收报告`。
  - 统一先推入 `""`, `"### 验收报告"`，再将存在的段落（可选的 `- **OpenFolio 在线查看**：[acceptance.html](...)` / ` · ` 合并行 + 各 `attachmentLine`）逐段以单个 `""` 分隔输出：
    - 有 `openfolioUrl` 且仅 `acceptance.html` 时与原输出**逐字节一致**（不触发存量 Issue 描述变更）；
    - 无 `openfolioUrl` 时也不会在标题与首张卡片之间产生多余双空行（避免 TipTap 规范化导致反复描述更新）。
- **本地相对路径资源扫描**：
  - 抽取共享外部/特殊协议判定 `isExternalOrSpecialRef(raw)`（先 `.toLowerCase()` 再跳过 `http://`、`https://`、`//`、`data:`、`#`、`mailto:`、`javascript:`、`blob:`）。
  - HTML 继续使用 `findLocalRelativeAssetRefs(html)`（扫描 `<img|script|link|source|video|audio>` 的 `src`/`href`）。
  - 新增 `findMarkdownLocalRelativeMediaRefs(markdown)`：
    1. 先剥离围栏代码块（`` ``` `` / `~~~`）与单行反引号成对行内代码（`` /(`+)[^\n]*?\1/g ``，避免孤立反引号吞噬后续正文）；
    2. 扫描 Markdown 图片语法 `!\[[^\]]*\]\(\s*(?:<([^>\n]+)>|([^\s)]+))(?:\s+["'(][^)\n]*)?\s*\)`（允许 URL 后无标题尾随空白）；
    3. 扫描内嵌原始 HTML 媒体标签 `<(?:img|video|audio|source)\b[^>]*?\bsrc\s*=\s*(?:"([^"]+)"|'([^']+)')`；
    4. 刻意不扫描普通 `[text](url)` 链接或 `<a href>`，避免对 `[acceptance.html](./acceptance.html)`、`[technical.md](./technical.md)` 产生误报。
- **卡片提取隔离（防摘要误提取与旧卡片污染）**：
  - `extractUploadedAcceptanceCard` 首先在 `findManagedBlock(description)` 内查找**最后一个** `^### 验收报告[ \t]*\r?$` 标题并仅扫描该子区间；仅当未命中时，回退扫描受管区块 `endIndex` 之后的尾部文本（Multica 未内联附件的追加位置），**绝不扫描** `### 摘要` 或受管区块上方的人类正文。
  - 新增轻量辅助 `extractUrlFromAcceptanceCard(card)`，便于 Step 3b 更新时把旧缓存卡片的 URL 也加入 `excludeUrls`，防止旧 URL 被误提取。

### 2.2 `packages/core/src/multica/client.ts`

- `CreateMulticaIssueParams` 将 `attachmentPath?: string` 替换为 `attachmentPaths?: readonly string[]`，过滤空串后循环追加 `--attachment <path>`。
- `updateMulticaIssueDescription` 将 `options.attachmentPath?: string` 替换为 `options.attachmentPaths?: readonly string[]`：
  - 先过滤空串得到 `attachmentPaths`，仅在 `attachmentPaths.length === 0` 时透传 `--description-base-revision`（遵循 Multica CLI 实时合并约束）；
  - 非空时循环追加多个 `--attachment <path>`，单次调用完成全部待传附件上传与原位替换。

### 2.3 `packages/core/src/multica/sync.ts`

- 将 `inspectAcceptanceHtml` 替换为 `inspectAcceptanceDocs(rec)`，返回 `InspectedAcceptanceDoc[]`（含 `spec`、`absPath`、`sha`、`relativeAssetRefs`）。
- 抽出内部小辅助函数统一建单（Step 2）与更新（Step 3b）共用的：相对路径告警文案生成、单文件分享链接构建、以及上传后卡片提取与 metadata 落盘，消除两处重复逻辑与漂移风险。
- 建单路径（Step 2）：全部已检出 `acceptanceDocs` 走一次 `createMulticaIssue(..., { attachmentPaths })`，随后逐项提取卡片并落盘 metadata。
- 更新路径（Step 3b）：逐项比对 `remoteMeta[spec.shaMetadataKey] === doc.sha && remoteMeta[spec.cardMetadataKey]`：
  - 命中缓存：复用 `remoteCard`，不加入 `docsToUpload`；
  - 缺失或变更：生成本地占位 `!file[<filename>](<absPath>)` 加入 `docsToUpload` 并按需输出相对路径媒体提示；
  - 仅当 `docsToUpload.length > 0` 时调用带 `attachmentPaths` 的 `updateMulticaIssueDescription`，且提取卡片时排除 `[shareUrl, doc.absPath, previousCardUrl]`，仅回写本次 `docsToUpload` 对应文件的 metadata；否则走既有 `editMulticaIssueDescription` / `baseRevision` 实时协同路径。

## 3. 失败路径、幂等性与恢复

- **先写 `card` 再写 `sha`（防半写入缓存损坏）**：`persistAcceptanceMetadata` 仅在成功提取到非空 `card` 时落盘，且**严格先写 `cardMetadataKey`，再写 `shaMetadataKey`**（以 `sha` 作为提交标记）。若两次写入之间接口报错落锁，解锁重试时 `remoteSha !== newSha` 会自动重传并修复双键，绝不会出现 `(newSha, oldCard)` 永久回滚旧卡片的静默损坏。
- **卡片提取异常可观测**：若本次上传后 `extractUploadedAcceptanceCard` 返回 `null`，跳过缓存写入并输出一条非阻断警告提示未能识别改写卡片（避免静默陷入每次发布重复上传）。
- **Fail-closed 熔断不变**：`createMulticaIssue`、`updateMulticaIssueDescription` 与 `setMulticaIssueMetadata` 的任何 CLI/接口异常均继续走既有 `recordAndThrowMulticaFailure` 落盘熔断锁；本地相对路径媒体提示与上述卡片提取提示均不落锁。
- **删除与重加幂等**：删除单文件时仅从 `### 验收报告` 移除对应链接与卡片，保留另一份文件且不重传；若后续以相同内容重新添加，可继续命中已上传附件卡片避免重复上传；内容变更则自动触发新上传并原位替换。

## 4. 关键权衡与已验证前提

- **沿用旧键 + 新增 `_md_` 键 vs 迁移为单 JSON metadata**：选择保留旧键名并新增 `spectrail_acceptance_md_sha` / `spectrail_acceptance_md_card`——零 schema 迁移、100% 兼容存量 Issue 且符合 Multica `issue metadata set --type string` 的平面键值用法。
- **已验证与待验证外部前提**：已在 BOE `folio-test` 实测 `multica issue create --attachment acceptance.html --attachment acceptance.md` 放行 `.md` 并原位改写双卡片；T2 的 BOE 实测将进一步显式验证 `issue update` 单边替换（仅改 `acceptance.md` 保留 `acceptance.html` 卡片）以及双文件上传后无改动重复发布的 TipTap 往返幂等性（零描述改写）。

## 5. 验证策略

- **跨模块主流程测试（`packages/cli/test/multica.test.mjs`）**：
  - 覆盖仅 `acceptance.md`、仅 `acceptance.html`（含存量键名零重传）、两者首次同传（单次调用传两个 `--attachment`）、仅改单文件增量更新、删除单文件保留另一份、全删除移除整段、空/纯空白文件忽略、`acceptance.md` 本地相对图片告警且不对 `./acceptance.html` 误报、以及 `substage` 快路径不泄露未发布 `acceptance.md`。
- **高价值纯逻辑边界测试（`packages/core/test/core.test.mjs`）**：
  - 聚焦端到端较难穷举的纯函数边界：`findMarkdownLocalRelativeMediaRefs`（围栏/单行行内代码屏蔽、普通文档链接不误报、大小写协议、尾随空白与 HTML 媒体标签）与 `extractUploadedAcceptanceCard`（`### 摘要` 隔离、仅匹配 `### 验收报告` 与尾部回退、旧 URL 排除）及无 `openfolioUrl` 渲染无多余空行。
- **文档与产物检查**：`pnpm typecheck && pnpm build:skill && pnpm test` 与 `pnpm token-report` 精确核对 Skill token 变化。
- **真实 BOE `folio-test` 端到端验证**：通过构建后的 `cli.mjs` 在隔离临时仓对接 BOE `folio-test` 完整验证单 `.md`、双文件同传、无改动重复发布 TipTap 往返零变更、单文件 `issue update` 增量更新与删除清理，记录测试 Issue 标识并清理测试数据。
