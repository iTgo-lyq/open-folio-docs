# 需求说明：Multica 同步支持同时上传 `acceptance.html` 与 `acceptance.md` 验收产物

## 目标与背景

当前 SpecTrail 同步 Change 到 Multica Issue 时，仅检测 Trail 第一层的 `acceptance.html` 并作为附件上传。对于未运行黑盒 HTML 验收（仅产出 `acceptance.md` 的 CLI / 后端 / 文档类 Change），Multica Issue 中完全缺失 `### 验收报告` 区块与验收产物入口；即使两者并存，`acceptance.md`（统一验收结论、白盒评审结论与遗留项）也与 `acceptance.html`（黑盒可视化证据）内容互补，仅上传后者会遗漏总览结论。

目标：让 Multica 同步自动支持 Change 第一层的 `acceptance.html` 与 `acceptance.md` 两类验收文档——存在哪个上传哪个，两者都存在时按 `acceptance.html` → `acceptance.md` 顺序一并上传，并独立维护幂等哈希与 OpenFolio 直达链接。

## 范围、行为变更与非目标

### 行为变更（现状 -> 目标）

1. **验收文档发现范围（仅 Change）**：
   - **现状**：仅检查 Trail 第一层 `acceptance.html`。
   - **目标**：检查 Trail 第一层 `acceptance.html` 与 `acceptance.md`（跳过非普通文件与空/纯空白文件）；存在其一时同步该文件，两者均存在时按 `acceptance.html`、`acceptance.md` 顺序一并同步；两者均不存在时省略 `### 验收报告` 区块。
2. **受管描述 `### 验收报告` 区块**：
   - **现状**：仅展示 `acceptance.html` 的 OpenFolio 在线链接与 `!file[acceptance.html](...)` 卡片。
   - **目标**：按实际存在的验收文档列出对应的 OpenFolio 在线查看直达链接（复用 `share link --doc <filename>`）与 Multica 附件卡片（`!file[acceptance.html](...)`、`!file[acceptance.md](...)`）。
3. **独立增量上传与幂等缓存**：
   - **现状**：仅用 `spectrail_acceptance_sha` / `spectrail_acceptance_card` 缓存 `acceptance.html`。
   - **目标**：`acceptance.html` 继续沿用现有 `spectrail_acceptance_sha` / `spectrail_acceptance_card`（保障存量已同步 Issue 零重传）；`acceptance.md` 新增独立 metadata 键（`spectrail_acceptance_md_sha` / `spectrail_acceptance_md_card`）。
   - 仅当某个文件内容发生变化（或尚无已上传卡片）时才上传该文件，另一份未改动的文件复用缓存卡片不重传；两者同轮新增或变更时，在单次 `multica issue create` / `update` 中通过重复 `--attachment` 一次性上传并原位替换。
   - 任一文件被删除时仅移除对应链接与卡片，保留另一份；两者均删除时移除整段 `### 验收报告`。
4. **本地相对路径资源提示**：
   - `acceptance.html` 保持现有 HTML 相对路径资源（`src`/`href`）非阻断告警；
   - `acceptance.md` 仅扫描 Markdown/内嵌 HTML 相对路径图片与媒体引用（如 `![...](./assets/...)`、`<img src="./...">`），输出同类非阻断提示建议通过 OpenFolio 查看完整配图，**不对 `[...](./acceptance.html)`、`[...](./technical.md)` 等常规文档相对互链误报**。
5. **文档与 Specs 同步**：
   - 同步更新 `docs/project/specs/spec-trail/spec.md` 与 `skills-src/spec-trail/references/setup.{md,zh.md}`（并执行 `pnpm build:skill` 与 `pnpm token-report`）。

### 非目标（明确不做）

- **不修改 `multica.json` 配置结构**：固定识别 `acceptance.html` 与 `acceptance.md`（与 OpenFolio 默认验收文档规则保持一致），不新增自定义附件白名单配置项。
- **不将 `acceptance.md` 全文直接内联灌入 Issue 正文**：保持受管描述精炼，正文摘要仍按 `summaryDocs`（默认 `summary.md` → `requirement.md`）生成，`acceptance.md` 以附件卡片 + OpenFolio 直达链接形式呈现。
- **不扩展到 Topic / Spike**：仍仅对 `Change` 生效。
- **不做本地图片 base64 内联改写**：原文件直传，依赖对象存储外链（`mediaStorage`）与 OpenFolio 直达链接兜底。

## 技术可行性与实现思路

- **已实测验证的关键前提**：已在 BOE `folio-test` 空间实测 `multica issue create --attachment <htmlPath> --attachment <mdPath>`，确认：
  1. Multica 服务端正常放行 `.md` 附件上传；
  2. 单次调用重复传入两个 `--attachment` 可同时上传并将受管描述内的 `!file[acceptance.html](...)` 与 `!file[acceptance.md](...)` 均原位改写为 `/api/attachments/.../download` 卡片。
- **核心改动机制**：复用 `packages/core/src/multica/` 现有薄层——`client.ts` 将单路径 `attachmentPath` 升级为多路径 `attachmentPaths`（重复 `--attachment`）；`description.ts` 泛化 `### 验收报告` 渲染与 Markdown 本地相对媒体引用扫描；`sync.ts` 对 `acceptance.html` 与 `acceptance.md` 按各自 metadata 键独立做 SHA-256 幂等判定与按需增量上传。改动集中、无破坏性迁移。

## 澄清决策记录

- **上传策略（并存时是否一起上传）**：讨论后倾向将 `acceptance.html` 与 `acceptance.md` **独立按需上传（并存时一起上传）**，而非严格二选一兜底——原因在于两文件在 SpecTrail 中分工互补（`acceptance.md` 承载总览与白盒评审结论，`acceptance.html` 承载黑盒实测证据），且已实测 Multica 单次多附件原位替换可用。待用户在设计定稿前最终确认。

## 验收标准

1. **仅存在 `acceptance.md`**：前置条件：Change Trail 无 `acceptance.html`、存在非空 `acceptance.md` → 动作：执行 `cli doc publish` → 预期：上传 `acceptance.md` 附件，受管描述包含 `### 验收报告`、OpenFolio `acceptance.md` 直达链接与 `!file[acceptance.md](...)` 卡片，且写入 `spectrail_acceptance_md_sha` / `spectrail_acceptance_md_card`；再次无改动发布时零重传。
2. **仅存在 `acceptance.html`（回归兼容）**：前置条件：Change Trail 仅有 `acceptance.html`（含存量已写入 `spectrail_acceptance_sha` / `spectrail_acceptance_card` 的 Issue）→ 动作：执行 `cli doc publish` → 预期：沿用旧 metadata 键命中缓存零重传，描述格式与既有行为保持兼容。
3. **两者同时存在（同轮首次上传与单边修改增量更新）**：
   - 前置条件：Change Trail 同时存在 `acceptance.html` 与 `acceptance.md` → 动作：首次发布 → 预期：单次 Issue 建单/更新调用携带两个 `--attachment`，受管描述按 `acceptance.html` → `acceptance.md` 顺序展示对应 OpenFolio 链接与两张附件卡片；
   - 动作：仅修改 `acceptance.md` 后再次发布 → 预期：仅重传 `acceptance.md`（不重传 `acceptance.html`），`acceptance.html` 卡片保持原位不变，`acceptance.md` 卡片更新为新附件。
4. **单文件与双文件删除清理**：前置条件：上述双附件 Issue → 动作：删除 `acceptance.html` 并发布 → 预期：受管描述仅移除 `acceptance.html` 链接与卡片，`acceptance.md` 保持原位且不重传；再删除 `acceptance.md` 并发布 → 预期：整段 `### 验收报告` 移除。
5. **本地相对路径告警与负向约束**：
   - 前置条件：`acceptance.md` 包含 `![shot](./assets/demo.png)` 与 `[报告](./acceptance.html)` → 动作：发布触发上传 → 预期：仅对 `./assets/demo.png` 输出本地相对路径提示，**不对** `./acceptance.html` 误报；
   - 负向约束：空文件/纯空白 `acceptance.md` 不触发上传；`change stage --substage` 快路径仍不读取未发布的本地 `acceptance.md`。
6. **真实 BOE `folio-test` 端到端验证**：在 BOE `folio-test` 验证单 `acceptance.md`、双文件同传、单文件更新幂等及删除清理全链路通过（并在验收记录中标明测试 Issue 标识与复现步骤）。

## 证据与参考

- **已验证代码事实**：`packages/core/src/multica/{client,description,sync}.ts`、`packages/cli/test/multica.test.mjs`。
- **已验证平台事实**：BOE `folio-test` 实测 `multica issue create --attachment acceptance.html --attachment acceptance.md` 成功上传双文件并原位改写两张 `!file[...]` 卡片（探针 Issue 已清理）。
- **相对前序设计变更**：更新 `2026-12-19-multica-issue-sync` 中“仅同步 `acceptance.html` 附件”的约定，继续保留“不把 `acceptance.md` 全文内联灌入 Issue 正文”的原则。
