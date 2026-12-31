# 技术设计：Multica `edit-description` Live 协同文档重试与 PR 链接规范化

## 1. 端到端机制与数据流

```mermaid
flowchart TD
  A["syncSingleEntity Step 3b (docsToUpload = 0, spliced.changed = true)"] --> B{"spliced.existingBlock?"}
  B -- "null (DB 无受管块)" --> U0["updateMulticaIssueDescription (baseRevision = remote.description_revision)"]
  B -- "有受管块" --> E1["editMulticaIssueDescription(old = currentOldBlock, new = newManagedBlock)"]
  E1 -- "成功" --> OK["完成描述同步"]
  E1 -- "非 issue_description_edit_failed 错误" --> FAIL["抛出 MulticaCliError -> fail-closed 落锁"]
  E1 -- "issue_description_edit_failed (含 live content + actual_revision)" --> R{"retries < 2?"}
  R -- "否" --> FAIL
  R -- "是" --> S["liveSpliced = spliceManagedBlock(failure.content, newManagedBlock)"]
  S --> C{"liveSpliced.changed?"}
  C -- "false (live 已对齐)" --> OK
  C -- "true" --> Q{"liveBlock 存在 且 在 live content 中精确出现 1 次?"}
  Q -- "否 (被删或重复 ambiguous)" --> REV{"有效 baseRevision = actual_revision ?? remote.description_revision?"}
  REV -- "有" --> U1["updateMulticaIssueDescription(liveSpliced.fullDescription, baseRevision)"]
  REV -- "无" --> FAIL
  Q -- "是" --> DUP{"attemptedOldTexts.has(liveBlock)?"}
  DUP -- "是 (防死循环)" --> FAIL
  DUP -- "否" --> NEXT["currentOldBlock = liveBlock; retries++"] --> E1
```

## 2. 模块边界与关键契约

### 2.1 CLI 错误解析层：`packages/core/src/multica/client.ts`

保持职责单一：`sync.ts` 不接触原始 CLI stderr 文本，由 `client.ts` 统一解析结构化错误载荷。

- **新增导出接口**：
  ```ts
  export interface MulticaDescriptionEditFailure {
    readonly code: "issue_description_edit_failed";
    readonly content: string;
    readonly actualRevision: number | null;
    readonly reason: string | null;
  }
  ```
- **扩展 `MulticaCliErrorInfo` 与 `MulticaCliError`**：
  - 增加可选只读字段 `descriptionEditFailure?: MulticaDescriptionEditFailure`，不改变既有 `message`、`notInstalled`、`notFound` 语义。
- **新增导出纯函数 `parseMulticaDescriptionEditFailure(detail: string): MulticaDescriptionEditFailure | null`**：
  - 快速短路：若 `!detail.includes("issue_description_edit_failed")`，直接返回 `null`。
  - **外层 JSON 安全提取算法**（防止 `content` 自身包含 `)`、`{...}` 或嵌套 `{"code":"issue_description_edit_failed"}` 干扰）：
    1. 从左向右扫描 `detail`，遇到 `detail[i] === "{"` 且位于字符串开头或紧跟 `(` / 空白字符时，启动 JSON 字符串感知的大括号平衡扫描器（追踪 `inString` / `escaped` 状态，忽略字符串内部的 `{`、`}`、`(`、`)`）；
    2. 当深度归零于 `end` 且尾部 `detail.slice(end + 1).trim()` 仅为 `""` 或 `")"` 时，对 `detail.slice(i, end + 1)` 执行 `JSON.parse`；
    3. 校验解析结果为非数组对象、`code === "issue_description_edit_failed"` 且 `typeof content === "string"`（允许空字符串 `""`，对应 live 描述被清空）；
    4. `actualRevision` 仅接受非负安全整数（`Number.isInteger(v) && v >= 0`），否则 `null`；`reason` 取 `failure?.reason` 字符串，否则 `null`；
    5. 首次匹配即返回（从左向右扫描保证优先命中外层服务端载荷，而非 `content` 内部嵌字）。
- **`classifyCliError`**：当 `detail` 触发 `parseMulticaDescriptionEditFailure(detail)` 非空时附挂到 `MulticaCliError.descriptionEditFailure`。

### 2.2 同步重试层：`packages/core/src/multica/sync.ts`

在 `sync.ts` 提取内部纯函数 `countSubstringOccurrences(haystack: string, needle: string): number` 与 `syncManagedDescriptionIncremental(...)`：

- 仅作用于 `docsToUpload.length === 0 && spliced.changed && spliced.existingBlock` 分支（无附件上传时的局部更新路径）。
- 常量 `MAX_LIVE_EDIT_RETRIES = 2`（不暴露 ENV，遵循技术偏好）。
- 使用 `attemptedOldTexts = new Set<string>()` 记录已发送过的 `--old` 文本，杜绝同一失配文本反复重试。
- `countSubstringOccurrences` 使用非重叠 `indexOf` 计数（遇空字符串直接返回 `0`），当且仅当计数为 `1` 时才走 `edit-description` 重试；为 `0`（不应发生，防异常）或 `> 1`（`ambiguous`）或 `liveSpliced.existingBlock === null`（受管块在 live 中被移除）时，仅在 `baseRevision = failure.actualRevision ?? remote.description_revision` 为非负整数时调用一次 `updateMulticaIssueDescription(..., { baseRevision, cwd })`；若 `baseRevision` 缺失则拒绝无基线盲覆盖，直接抛出原 `MulticaCliError`。
- `updateMulticaIssueDescription` 回退执行若本身失败（如并发冲突、网络/权限错），直接向外抛出进入既有 fail-closed 熔断逻辑，不做二次盲重试。

### 2.3 受管描述渲染层：`packages/core/src/multica/description.ts`

新增导出纯函数 `formatPrMarkdownLink(url: string): string`：

- 输入去除首尾空白 `trimmed = url.trim()`；
- 匹配 `/\/pull\/(\d+)(?:[/?#].*)?$/i` → `[#${m[1]}](${trimmed})`；
- 匹配 `/\/merge_requests\/(\d+)(?:[/?#].*)?$/i` → `[!${m[1]}](${trimmed})`；
- 其他 URL → `[查看 PR](${trimmed})`（展示文本不含 `_` 与裸 URL，不触发 TipTap 自动链接改写）。

在 `buildManagedDescriptionBlock` 中将 4 处 PR 元信息统一改用 `formatPrMarkdownLink`：
- `topic.prs`：`topic.prs.map(formatPrMarkdownLink).join("、")`
- `topic.submodulePrs`：`urls.map(formatPrMarkdownLink).join("、")`
- `ch.pr`：`formatPrMarkdownLink(ch.pr)`
- `ch.submodulePrs`：`formatPrMarkdownLink(sub.pr)`

存量 Issue 描述中仍是裸 URL 的旧块无需单独迁移：下次同步触发 `edit-description` 失配后，由 §2.2 自动用 live `content` 中的旧块替换成新链接格式，一次性自愈。

### 2.4 Specs 同步：`docs/project/specs/spec-trail/spec.md`

在 §3 `multica.json` 段落补充两句精确契约：
- 局部 `edit-description` 遇 `issue_description_edit_failed`（附带 live `content`）时，以 live `content` 重新定位受管块有界重试（最多 2 次；已一致则跳过；若 live 中受管块缺失或重复且具备有效 revision，回退一次带 `--description-base-revision` 的实时协同合并更新；其余错误与重试耗尽继续严格 fail-closed 落锁）。
- 受管区块中 PR / 批次 PR / 子模块 PR 渲染为显式 Markdown 链接（`#<n>` / `!<n>` / `查看 PR`）。

## 3. 关键取舍与风险

- **为什么不只改 PR 链接格式，必须加 `edit-description` live 重试？**
  - 只把 PR 行改成显式链接能减少最常见的 `/merge_requests/` 下划线失配，但无法覆盖 `summary.md` 内任意裸 URL、下划线、斜体/表格等 TipTap 往返序列化差异，也无法自愈线上已含裸 URL 的存量 Issue，更无法处理人类刚在界面编辑完尚未落库的 live 差异。两者组合既从源头减噪，又从机制上彻底闭合。
- **为什么不直接在 `edit-description` 失败时无条件改调无 `baseRevision` 的 `issue update`？**
  - 不带 `--description-base-revision` 的 `issue update` 会覆盖整个描述，在人类并发编辑时有丢失正文风险；优先用 live `content` 做局部 `edit-description` 零侵入人类文本，仅在受管块被删/重复时带服务端 `actual_revision` 走 Multica 实时协同合并路径，无有效 revision 则诚实失败。
- **为什么不在 `sync.ts` 中调整 Step 3a（状态更新）与 Step 3b（描述更新）的顺序？**
  - 描述更新自愈后两步在同一同步事务内一并完成；盲目调整既有调用顺序可能引入无必要的行为漂移与存量测试耦合。

## 4. 验证策略

- **单元测试（`packages/core/test/core.test.mjs`）**：
  - `parseMulticaDescriptionEditFailure`：真实 Multica stderr 包装格式（含前导括号 `(with more context...)`、`content` 内含 Markdown 链接括号与嵌套 `{"code":"issue_description_edit_failed"}`）、裸 JSON、空 `content`、`actual_revision` 缺失/非法与非目标错误；
  - `formatPrMarkdownLink` 与 `buildManagedDescriptionBlock`：GitHub `#n`、GitLab/Codebase `!n`、含 query/hash、通用 URL 兜底及 Topic/Change/子模块 PR 渲染。
- **端到端假 `multica` CLI 回归测试（`packages/cli/test/multica.test.mjs`）**：
  - 模拟 DB `description`（`issue get`）与 live TipTap `liveDescription`（`edit-description`）分离：
    1. TipTap 裸 URL 下划线转义失配 → 自动重试成功、保留块外人类文本、无熔断锁；
    2. live 块已与目标一致 → 不重发直接成功；
    3. live 块被删或重复出现 → 带 `actual_revision` 走 `issue update --description-base-revision` 成功；缺 revision 时拒绝盲覆盖并落锁；
    4. 重试耗尽（连续 3 次不同 live 内容）、同 `--old` 防死循环、500 非匹配错误 → 均严格 fail-closed 写入 `.spectrail/multica-sync-failed.json`。
- **全仓构建校验**：`pnpm build:skill`（零漂移）、`pnpm typecheck`、`pnpm test`。
