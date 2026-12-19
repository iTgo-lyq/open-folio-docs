# 技术设计：Multica 任务状态自动流转与协作同步

## 1. 整体架构与数据流

所有 Multica 交互收敛在 `packages/core/src/multica/` 独立薄层中，主流程仅调用统一同步入口；未配置 `.spectrail/docs/multica.json` 时零外部进程调用、零行为变更。

```mermaid
flowchart TD
  A["SpecTrail CLI 生命周期命令<br/>doc publish / change stage|archive|rename|cancel<br/>topic cancel / spike start / status(merged)"] --> B{"存在 .spectrail/docs/multica.json ?"}
  B -->|否| C["静默跳过（零副作用）"]
  B -->|是| D["packages/core/src/multica/sync.ts<br/>校验配置 + 拓扑排序（Topic -> 父Change -> 子Change -> Spike）"]
  D --> E["client.ts<br/>execFileSync('multica', [...globalFlags, ...args])"]
  E --> F["Multica Server<br/>建单/查重/跨项目父子/blocked-by/状态/受管描述/PR/附件"]
  D -->|新建或认领回写| G["写回 *.json 的 multica 字段<br/>随当前 doc publish 同提交推送"]
  D -->|CLI 缺失/鉴权/网络/状态异常| H["收集 warnings[]<br/>降级提示，不阻断 Git 与文档交付"]
  G --> I["OpenFolio Web<br/>Zod Schema 放行 + Trail 详情页头部展示跳转链接"]
```

### 并发、事务与热路径边界

- **无全量扫描**：日常同步优先读取 `*.json` 中已持久化的 `multica.id`，仅当 `multica` 缺失时才按 `bindingProperty` 执行一次定向筛选查询（`multica issue list --project <id> --property "<prop>=<key>" --include-closed --output json`）。
- **单次提交原子性**：在 `publishDocScopes` 中引入可选 `beforeCommit` 回调（位于全部本地校验、媒体门禁与体积门禁通过之后、`git add` / `git commit` 之前）。当 `beforeCommit` 为本次待发布的 Trail 建单并回写 `*.json` 后，更新后的 `*.json` 直接纳入本次提交推送，不在发布后留下二次脏文件。
- **范围隔离与幂等**：`beforeCommit` 仅同步本次 `scopes` 命中的实体；若父对象尚未同步到 Multica，仅做一次只读 Custom Property 查询尝试解析父 Issue ID，**不修改**范围外父对象的 `*.json`，查不到时跳过本次 `--parent` 并输出告警。
- **防误触发与防重复写**：
  - 所有 `issue update` / `issue status` 一律带 `--no-start`；
  - 受管描述区块与远端当前内容字节一致时跳过写操作；
  - `acceptance.html` 依据内容 SHA-256 短哈希比对，内容未变时保留原位附件卡片、不重复上传；
  - 每次 `multica` CLI 调用设明确超时（默认 15s），不引入无限重试。

---

## 2. 共享契约与数据模型

### 2.1 文档仓配置：`.spectrail/docs/multica.json`

新增文档仓根目录可选配置文件（纳入 `scope.ts` 的 `multica` 白名单 scope，`doc publish --scope multica` 触发严格 Schema 校验）：

```ts
export const MULTICA_CONFIG_FILENAME = "multica.json";

export interface MulticaEntityConfig {
  /** Multica Project UUID（topic / change / spike 各自独立，严禁重复）。 */
  projectId: string;
  /** 可选：优先同步到受管描述正文的 Trail 第一层文档列表（按序命中首个非空文件）。 */
  summaryDocs?: string[];
  /** 可选：覆盖默认 SpecTrail 状态 -> Multica status key 映射。 */
  statusMap?: Record<string, string>;
}

export interface MulticaConfig {
  schemaVersion: 2;
  /** Multica 服务端地址（透传给 --server-url，禁含凭据）。 */
  serverUrl: string;
  /** 可选：Multica Web 前端地址（拼装跳转 URL，默认回退 serverUrl，禁含凭据）。 */
  webUrl?: string;
  /** Multica Workspace UUID（透传给 --workspace-id）。 */
  workspaceId: string;
  /** Multica Workspace Slug（拼装 <webUrl>/<workspaceSlug>/issues/<id>）。 */
  workspaceSlug: string;
  /** 可选：本机 multica CLI profile（透传给 --profile）。 */
  profile?: string;
  /** 工作区 Custom Property 名称或 UUID（不含 = < > ! ~）。 */
  bindingProperty: string;
  /** 按对象类型配置独立 Project（至少配置一项，已配置项的 projectId 必须两两不同）。 */
  projects: {
    topic?: MulticaEntityConfig;
    change?: MulticaEntityConfig;
    spike?: MulticaEntityConfig;
  };
}
```

**校验不变量（`validateMulticaConfig`，集中校验，无散落解析）**：
- 顶层与子对象严格白名单键检查（`checkAllowedKeys`）；
- `schemaVersion === 2`；
- `serverUrl` 与可选 `webUrl` 满足 `isValidHttpUrlNoCredentials`；
- `workspaceId` 非空，`workspaceSlug` 匹配 `/^[A-Za-z0-9][A-Za-z0-9_-]*$/`；
- `bindingProperty` 非空且不含 `=`, `<`, `>`, `!`, `~`；
- `projects` 至少配置 `topic`/`change`/`spike` 之一，且所有已配置 `projectId` **互不相同**；
- `summaryDocs` 每项须通过 `isSafeFirstLevelDocName`（最多 10 项、无重复）；
- `statusMap` 的 key 必须属于对应对象类型的合法状态键集合，value 匹配 `/^[a-z0-9][a-z0-9_-]*$/i`。

### 2.2 Trail 状态 JSON 扩展（`topic.json` / `change.json` / `spike.json`）

三类状态结构统一新增可选字段 `multica?: MulticaIssueRef`（同步更新 `packages/core/src/types.ts`、`packages/core/src/schema.ts`、`apps/web/src/lib/model.ts`、`apps/web/src/server/schema.ts`）：

```ts
export interface MulticaIssueRef {
  /** Multica Issue UUID */
  id: string;
  /** Multica 可读编号，如 "MUL-123" */
  identifier: string;
  /** Multica Web 详情页链接（<webUrl>/<workspaceSlug>/issues/<id>） */
  url: string;
}
```

- **向后兼容**：字段可选，历史未绑定 Trail 与未启用 Multica 的文档仓完全兼容，无需数据迁移；OpenFolio Web 侧同步放开 `.strict()` 校验后无缝读取。

### 2.3 默认状态 Key 映射与文档摘要默认优先级

| 对象类型 | 状态键（`statusMap` 键） | 触发条件 | 默认 Multica Status Key |
| --- | --- | --- | --- |
| **Topic** | `active` | `status === "active"` | `in_progress` |
| **Topic** | `archived` | `status === "archived"` | `done` |
| **Topic** | `cancelled` | `status === "cancelled"` | `cancelled` |
| **Change** | `discuss` | `active` + `discuss`（无 `substage`） | `discuss` |
| **Change** | `discuss_agent` | `active` + `discuss` + `substage: "agent"` | `discuss_in_progress` |
| **Change** | `execute_agent` | `active` + `execute` + `substage: "agent"` | `execute_in_progress` |
| **Change** | `accept_agent` | `active` + `accept` + `substage: "agent"` | `accept_in_progress` |
| **Change** | `accept` | `active` + `accept`（无 `substage`） | `accept` |
| **Change** | `archived` | `status === "archived"` | `pending_merge` |
| **Change** | `merged` | `status === "merged"` | `done` |
| **Change** | `execute` | `active` + `execute`（无 `substage`，疑似阻塞排末尾） | `execute` |
| **Change** | `cancelled` | `status === "cancelled"` | `cancelled` |
| **Spike** | `active` | `status === "active"` | `in_progress` |
| **Spike** | `settled` | `status === "settled"` | `done` |
| **Spike** | `dropped` | `status === "dropped"` | `cancelled` |

默认摘要文档优先列表（可在 `projects.<kind>.summaryDocs` 覆写）：
- **Change**：`["summary.md", "requirement.md"]`（不自动同步 `acceptance.md`）
- **Topic**：`["overview.md"]`（无论有无文档均在元信息中展示 `milestone`）
- **Spike**：`["notes.md"]`（若 `spike.json.summary` 非空则优先使用该字段，否则按 `summaryDocs` 回退）

---

## 3. 核心同步机制与生命周期挂载点

### 3.1 `packages/core/src/multica/` 模块职责

| 模块 | 职责 |
| --- | --- |
| `config.ts` | `MULTICA_CONFIG_FILENAME` 常量、`validateMulticaConfig`、`readMulticaConfig`、默认状态映射与文档列表解析、Issue Web URL 拼装 |
| `client.ts` | 封装 `execFileSync("multica", ...)`（无 shell 拼接防注入、统一注入 `--server-url` / `--workspace-id` / `--profile`、15s 超时、JSON 解析与错误归类） |
| `description.ts` | 受管描述区块渲染（`<!-- spectrail:start -->...<!-- spectrail:end -->`）、摘要读取与长度上限截断（30,000 字符）、`acceptance.html` SHA-256 哈希与本地相对路径资源检测、受管区块原位替换与保留人类正文 |
| `sync.ts` | 统一编排器：`syncMulticaEntities`（拓扑排序、幂等查重/建单、跨项目 `--parent` 与 `--blocked-by` 增量同步、状态更新、受管描述与 `acceptance.html` 附件更新、PR 关联）与 `deleteMulticaIssue` |
| `index.ts` | 对外导出薄入口 |

### 3.2 关键操作细节

1. **幂等查找与自动建单（`ensureIssue`）**：
   - 绑定属性值统一为 `<kind>/<id>`（如 `change/multica-issue-sync`）；
   - 优先使用 `state.multica.id` 调用 `multica issue get <id> --output json` 获取最新描述与 `blocked_by`/`parent_issue_id`/`status`；若服务端返回 404（Issue 已被手工删除），视为失联并重新查重/建单覆盖 `state.multica`；
   - 当 `state.multica` 缺失时，按 `multica issue list --project <projectId> --property "<bindingProperty>=<kind>/<id>" --output json` 查找未关闭且未被同文档仓其他记录占用的匹配 Issue（防止历史归档复用同名 ID 错绑）；
   - 未命中时调用 `multica issue create`：
     - 必传 `--project <projectId>`、`--title <title>`、`--status <statusKey>`、`--property "<bindingProperty>=<kind>/<id>"`、`--description-file <tmp>`、`--allow-external-file`、`--output json`；
     - 可选传 `--parent <parentIssueId>`（跨项目挂靠：因显式传了 `--project`，Multica 保留子对象独立项目与工作流）；
     - `Change` 可选传 `--blocked-by <depIssueId>`（可重复）；
     - `Topic` 固定传 `--pr-auto-complete off`（防止前序批次 PR 合入提前将 Topic 标 `done`）；
     - 若存在 `acceptance.html`，一并传 `--attachment <absAcceptanceHtml>`；
   - 建单/命中后立即将 `{ id, identifier, url }` 写回 `*.json` 并更新内存中的 `store` 记录（供同批后续子项直接读取父 Issue ID）。

2. **增量更新（已有 Issue）**：
   - 计算字段差异，仅在确实变化时调用对应命令（零无意义写请求）：
     - `title` / `parent_issue_id` / `blocked_by`（差集算 `--blocked-by` 与 `--remove-blocked-by`）/ `status`：调用 `multica issue update <id> ... --no-start`（注：仅改状态时走 `multica issue status <id> <status> --no-start`，合并其他元数据改动时可统一走 `issue update --no-start`）；
     - `change rename` 导致绑定键值变更时：调用 `multica issue property set <id> <bindingProperty> "change/<newId>"`；
     - **受管描述与 `acceptance.html` 附件**：
       - 无 `acceptance.html` 或其 SHA-256 与受管区块中 `<!-- spectrail:acceptance-sha=<hash> -->` 一致：保留既有 `<!-- spectrail:acceptance-file:start -->...<!-- spectrail:acceptance-file:end -->` 片段；若新旧受管区块完全一致则跳过；若受管区块已存在则调用 `multica issue edit-description <id> --old-file ... --new-file ...`（安全保底人类并发编辑）；若原描述尚无受管标记，拼接到末尾并用 `issue update --description-file ... --description-base-revision <rev> --no-start` 写入；
       - `acceptance.html` 新增或哈希变更：先做相对路径引用扫描（匹配 `<img|script|link|source|video|audio` 的非 `http(s):`/`data:`/`#`/`//` 的 `src`/`href`），命中时追加提示警告；在受管区块放入 `[acceptance.html](<absPath>)`，拼接到远端最新 `description` 后写临时文件，调用 `multica issue update <id> --description-file <tmp> --attachment <absPath> --allow-external-file --no-start` 原位替换为新上传附件卡片。
     - **PR 关联**：
       - `Change` 有 `pr`（或 `Topic` 有 `prs`）时，先 `multica issue pull-requests <id> --output json` 检查已关联 URL 集合，仅对未关联的 PR 调用 `multica issue pull-requests link <id> <prUrl>`（幂等，若 PR 尚未在 Multica 同步则捕获告警不阻断）。

3. **全生命周期挂载点映射**：

| CLI 命令 | 挂载时机 | 同步动作 |
| --- | --- | --- |
| `doc publish` | `publishDocScopes` 的 `beforeCommit`（校验通过后、提交前） | 对本次发布命中的 `topic`/`change`/`spike` 实体执行拓扑序 `syncMulticaEntities`（含自动建单回写 `*.json` 并纳入本次提交） |
| `change stage`（自动推送 `substage` / 解归档） | `publishDocScopes` / `moveAndPublishTrail` 的 `beforeCommit` | 同步最新阶段与 `substage` 状态（`discuss_in_progress` / `execute_in_progress` / `execute` / `accept_in_progress` / `accept`） |
| `change archive` | `moveAndPublishTrail` 的 `beforeCommit`（发布归档前） | 同步状态 `pending_merge`、更新归档分享链接、关联 PR、同步最新 `acceptance.html` |
| `change rename` | `moveAndPublishTrail` 的 `beforeCommit` | 更新 Custom Property 为 `change/<newId>`、更新标题与新分支/分享链接 |
| `change cancel --mode delete` | Path A（自动发布删除后）& Path B（本地删目录后） | 若原 `change.json` 含 `multica.id`（或按属性查到），调用 `deleteMulticaIssue` |
| `topic cancel --mode delete` | 本地删目录后 | 同上，调用 `deleteMulticaIssue` |
| `spike start` | `autoCommitAndPush` 的 `beforeCommit` | 创建 Spike Issue、挂靠所属 Change/Topic 父 Issue、写回 `spike.json.multica` 随本次发布推送 |
| `status`（PR 已合入自动翻 `merged`） | `commitAndPushSingleArchiveMerge` 返回 `merged` 后 | 同步对应 Change Issue 状态为 `done`（若已由 Multica PR 自动合入翻为 `done` 则直接 no-op） |

> 注：`topic archive`、`topic cancel --mode keep`、`change cancel --mode keep`、`spike archive` 均为本地改动后由用户执行 `doc publish` 发布，因此自然由 `doc publish` 统一完成同步与提交，避免重复触发。

---

## 4. OpenFolio Web 变更设计

- `apps/web/src/lib/model.ts`：新增 `MulticaIssueRef`，为 `TopicState`、`ChangeState`、`SpikeState` 增加可选 `multica?: MulticaIssueRef`。
- `apps/web/src/server/schema.ts`：新增 `multicaIssueRefSchema`（strict 校验 `id`/`identifier`/`url`，其中 `url` 走 `httpUrl` 且禁止内嵌凭据），接入三类严格 Zod Schema。
- `apps/web/src/components/trail-detail.tsx`：在 `TrailOverview` 头部元信息行中，当 `trail.state?.multica` 存在时渲染紧凑的外部链接徽章（`<a href={multica.url} target="_blank" rel="noopener noreferrer">` + `ExternalLink` 图标 + `multica.identifier`），Topic / Change / Spike 三类自动共享展示，且在匿名分享模式下同样可用。

---

## 5. `setup` 接入文档与 Skill 维护

- 在 `skills-src/spec-trail/references/setup.md` 与 `setup.zh.md` 新增独立章节「可选：接入 Multica 任务同步」：
  - 给出三类项目的工作流与自定义状态创建命令（`multica issue-status create --key ...`、`multica workflow create --steps-file ...`、`multica project workflow set ...`），明确 `Change` 看板列序（`discuss` → `discuss_in_progress` → `execute_in_progress` → `accept_in_progress` → `accept` → `pending_merge` → `done` → `execute` → `cancelled`）及初始状态不配自动派发 handoff 的约束；
  - 给出 `.spectrail/docs/multica.json` 完整配置示例（全部使用脱敏通用域名 `https://multica.example.com`）与 `cli doc publish --scope multica` 发布步骤。
- 在 `skills-src/spec-trail/SKILL.md` / `SKILL.zh.md` 仅用 1 行简短补充说明存在 `multica.json` 时发布与终态命令会自动同步（严控 token 增量），不新增命令列表。

---

## 6. 失败路径、边界风险与恢复

| 场景 | 处理策略 | 恢复路径 |
| --- | --- | --- |
| `multica` 未安装 / 未登录 / 网络超时 | 捕获并记录告警，CLI 退出码仍为 0，文档仓与代码交付正常完成 | 修复环境后下次 `doc publish` 自动补建/补同步 |
| 目标项目未配置约定工作流状态 key | `multica` 返回 unknown status 错误，转为清晰告警提示对照 `setup.md` 配置工作流 | 按 `setup.md` 配好工作流后下次发布自动同步到位 |
| 并发 `doc publish` 触发自动 rebase 重试 | `beforeCommit` 仅在首次提交前执行一次，rebase 重试阶段不再重复调用 Multica | 无重复建单/重复上传风险 |
| `doc publish` 在 `beforeCommit` 建单后本地提交/推送失败 | `*.json` 已有 `multica` 绑定或 Multica 已有带 Custom Property 的 Issue | 下次重试 `doc publish` 直接命中已有 Issue 幂等更新，不重复建单 |
| `change cancel --mode delete` 删除了 Issue 但用户未推送文档仓 | 文档仓目录已本地删除，再次 `doc publish` 发布删除即可 | 删除操作不可逆；如需保留历史应使用 `--mode keep` |
| `acceptance.html` 含本地相对资源 | 原文件直传，同时输出告警提示通过 OpenFolio 链接查看完整报告 | 启用 `mediaStorage` 外链化媒体后重新 `doc publish` 即可自动刷新附件 |

---

## 7. 验证策略

1. **核心与 CLI 自动化测试（系统级 Fake `multica` 二进制）**：
   - 在临时目录构造假 `multica` 可执行脚本并置于子进程 `PATH` 首位（零业务代码 mock 分支），记录全部调用参数并返回真实结构 JSON，验证：
     - `multica.json` 校验（三类 `projectId` 冲突拦截、非法 URL/statusMap 拦截、缺失时静默零调用）；
     - 完整生命周期：`Topic` + 父/子 `Change`（含 `dependsOn`）+ `Spike` 跨项目建单与父子挂靠、`*.json` 单次提交回写、摘要文件优先级回退（`requirement.md -> summary.md`）与区块外人工正文保留；
     - `substage: "agent"` 流转、`execute` 疑似阻塞态、`change rename` 属性更新、`change archive` + `status` 合入翻 `done`、Topic 多 PR 关联与 `--pr-auto-complete off`；
     - `acceptance.html` 附件上传、内容未变时幂等跳过、内容修改后原位更新与本地相对路径提示；
     - `cancel --mode keep`（翻 `cancelled`）与 `cancel --mode delete`（删单）；
     - `multica` 缺失/报错时非阻塞降级。
2. **OpenFolio Web 自动化测试与类型检查**：
   - `pnpm typecheck`、`pnpm test`、`pnpm build:web`、`pnpm build:skill`、`pnpm token-report`；
   - Web Schema 测试验证含 `multica` 字段的 `topic.json` / `change.json` / `spike.json` 解析通过与非法 URL 拒绝。
3. **真实 BOE Multica 测试空间端到端黑盒验收**：
   - 在用户提供的 BOE 测试空间搭建三类项目工作流与 Custom Property，用临时测试仓库跑通完整建单、跨项目父子、状态流转、摘要/人类正文保留、`acceptance.html` 附件预览、删除与 OpenFolio Web 详情页链接渲染，生成 `acceptance.html` 报告（严禁将 BOE 地址写入仓库代码或文档）。
