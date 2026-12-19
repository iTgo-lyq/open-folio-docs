# 技术设计：Multica 任务状态自动流转与协作同步

## 1. 整体架构与数据流

所有 Multica 交互收敛在 `packages/core/src/multica/` 独立薄层中，主流程仅调用统一同步入口；未配置 `.spectrail/docs/multica.json` 时零外部进程调用、零行为变更。

```mermaid
flowchart TD
  A["SpecTrail CLI 生命周期命令<br/>doc publish / change stage|archive|rename|cancel<br/>topic cancel / spike start / status(merged)"] --> B{"存在 .spectrail/docs/multica.json ?"}
  B -->|否| C["静默跳过（零副作用）"]
  B -->|是| D["packages/core/src/multica/sync.ts<br/>校验配置 + 拓扑排序（Topic -> 父Change -> 子Change -> Spike）"]
  D --> E["client.ts<br/>execFileSync('multica', [...globalFlags, ...args])"]
  E --> F["Multica Server<br/>建单/查重/跨项目父子/blocked-by/状态/受管描述/metadata/PR/附件"]
  D -->|新建或认领回写| G["写回 *.json 的 multica 字段<br/>beforeCommit 返回 modifiedPaths 纳入本次单提交"]
  D -->|CLI 缺失/鉴权/网络/状态异常| H["收集 warnings[]<br/>降级提示，不阻断 Git 与文档交付"]
  G --> I["OpenFolio Web<br/>Zod Schema 放行 + Trail 详情页头部展示跳转链接"]
```

### 并发、事务与热路径边界

- **无全量扫描**：日常同步优先读取 `*.json` 中已持久化的 `multica.id`，仅当 `multica` 缺失时才按 `bindingProperty` 执行一次定向筛选查询（`multica issue list --project <id> --property "<prop>=<key>" --output json`，活跃实体不带 `--include-closed` 避免匹配旧已取消单）。
- **单次提交原子性（`beforeCommit` 回写合入）**：在 `publishDocScopes`（并透传至 `autoCommitAndPush`、`moveAndPublishTrail`）中引入可选 `beforeCommit?: (matchedPaths: string[]) => Promise<{ modifiedPaths?: string[]; warnings?: string[] }>` 回调，在全部本地 Schema、原型、媒体门禁与体积门禁通过后、`git add` / `git commit` 前执行。当 `beforeCommit` 为本次待发布的 Trail 建单并回写 `*.json`（即使此前用户仅编辑了 `summary.md` 而 `change.json` 未脏），将 `modifiedPaths` 合并进 `matchedPaths` 并对新增 JSON 重新执行 `validateDocJsonFile` 后一并 `git add`/`git commit`，确保单次原子提交、零二次脏文件。
- **高频 `change stage` 状态/标签快路径与防草稿泄露**：`change stage --substage agent|none` 仅提交 `change.json`（`explicitPathPrefixes: [activeRec.relJsonPath]`）。当 `state.multica?.id` 已存在时，该检查点直接走**轻量快路径**（`getMulticaIssue` 检查当前状态与标签 → 按需 `issue status --no-start` 与 `issue label add|remove`），避免读取工作区未发布的本地 `summary.md` / `acceptance.html` 造成 OpenFolio 链接 404 泄露；仅当 `state.multica` 缺失或远端 404 时才回退完整建单同步。
- **范围隔离与部分项目配置**：`beforeCommit` 仅同步本次 `scopes` 命中的实体。若某实体类型的 `projects.<kind>` 未在 `multica.json` 中配置，则静默跳过该类型及其父引用查找（不产生噪音告警）；若父类型已配置但父对象尚未同步到 Multica，仅做一次只读 Custom Property 查询尝试解析父 Issue ID，**不修改**范围外父对象的 `*.json`，查不到时跳过本次 `--parent` 并输出告警。
- **配置损坏分级处理**：当 `multica.json` 本身在本次发布范围内（`--scope multica`）时，由 `validateDocJsonFile` 严格阻断发布（fail-fast）；发布其他无关 Trail 时若 `multica.json` 损坏，则仅降级告警跳过同步，绝不阻断正常交付。
- **防误触发与防重复写**：
  - 所有 `issue update` / `issue status` 一律带 `--no-start`；
  - 受管描述采用 TipTap/ProseMirror 100% 兼容的标准 Markdown 边界（`## SpecTrail` … `*Managed by SpecTrail*`），不依赖会被富文本编辑器保存时丢弃的 HTML 注释；内容字节一致时跳过写操作；
  - `acceptance.html` 的内容哈希与已上传卡片行存入 Multica 原生 `issue metadata`（`spectrail_acceptance_sha`、`spectrail_acceptance_card`），不受人工编辑描述影响，内容未变时零重复上传；
  - 每次 `multica` CLI 调用设明确超时（默认 15s），无 shell 拼接防注入。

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
  /** 仅 change：substage === "agent" 时挂载的原生 Label UUID（如 Agent Working）。 */
  agentLabelId?: string;
  /** 仅 change：active/execute 且 substage !== "agent" 时挂载的原生 Label UUID（如 疑似阻塞）。 */
  blockedLabelId?: string;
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
- `profile`（可选）非空且不含空白字符；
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

### 2.3 默认状态 Key 映射与文档摘要默认优先级

| 对象类型 | 状态键（`statusMap` 键） | 触发条件 | 默认 Multica Status Key |
| --- | --- | --- | --- |
| **Topic** | `active` | `status === "active"` | `in_progress` |
| **Topic** | `archived` | `status === "archived"` | `done` |
| **Topic** | `cancelled` | `status === "cancelled"` | `cancelled` |
| **Change** | `discuss` | `status === "active"` + `stage === "discuss"` | `discuss` |
| **Change** | `execute` | `status === "active"` + `stage === "execute"` | `execute` |
| **Change** | `accept` | `status === "active"` + `stage === "accept"` | `accept` |
| **Change** | `archived` | `status === "archived"` | `pending_merge` |
| **Change** | `merged` | `status === "merged"` | `done` |
| **Change** | `cancelled` | `status === "cancelled"` | `cancelled` |
| **Spike** | `active` | `status === "active"` | `in_progress` |
| **Spike** | `settled` | `status === "settled"` | `done` |
| **Spike** | `dropped` | `status === "dropped"` | `cancelled` |

Change 原生看板标签（仅 `projects.change` 支持，`agentLabelId` 与 `blockedLabelId` 不可相同，不触碰人工标签）：
- `agentLabelId`（`Agent Working`）：`status === "active" && substage === "agent"` 时挂载，否则移除；
- `blockedLabelId`（`疑似阻塞`）：`status === "active" && stage === "execute" && substage !== "agent"` 时挂载，否则移除。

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
| `client.ts` | 封装 `execFileSync("multica", ...)`（无 shell 拼接、统一注入 `--server-url` / `--workspace-id` / `--profile`、15s 超时、JSON 解析与错误归类），封装已核实的 CLI 精确参数契约 |
| `description.ts` | TipTap 兼容受管区块渲染（`## SpecTrail` … `*Managed by SpecTrail*`）、摘要读取与截断（30,000 字符上限）、`acceptance.html` SHA-256 哈希与相对路径本地资源扫描、原位替换/保留人类正文 |
| `sync.ts` | 统一编排器：`syncMulticaEntities`（拓扑排序、幂等查重/建单、跨项目 `--parent` 与 `--blocked-by` 增量同步、状态更新、受管描述与 `acceptance.html` 附件更新、PR 关联）、`syncMulticaStatusOnly`、`deleteMulticaIssue` |
| `index.ts` | 对外导出薄入口 |

### 3.2 已核实的 `multica` CLI 精确调用契约

基于本机 `multica 0.1.44` 及 `multica-ai/multica` 源码核实：
- **查询列表**：`multica issue list --project <projectId> --property "<prop>=<kind>/<id>" --output json`（解析 `{ issues: [...] }`；活跃实体不带 `--include-closed`，取消/删单兜底查找时带 `--include-closed`）；
- **获取详情**：`multica issue get <id> --output json`（解析 `id`, `identifier`, `title`, `description`, `description_revision`, `status`, `parent_issue_id`, `project_id`, `blocked_by[].id`, `metadata`）；
- **创建 Issue**：`multica issue create --project <projectId> --title <title> --status <key> --property "<prop>=<kind>/<id>" --description-file <tmp> --allow-external-file --output json`（可选 `--parent <parentId>`、`--blocked-by <id>`（可重复）、`--pr-auto-complete off`（Topic 固定）、`--attachment <absAcceptanceHtml>`；当传 `--attachment` 时，受管描述内**必须**包含 `[acceptance.html](<absAcceptanceHtml>)` 使 CLI 原位替换为文件卡片）；
- **更新字段**：`multica issue update <id> ... --no-start --output json`（变更父项时始终同传 `--project <selfProjectId>` 与 `--parent <parentId>`，清空父项传 `--parent ""`；变更阻塞依赖时只对属于 `store` 已知 SpecTrail 实体的旧 blocker 传 `--remove-blocked-by`，不误删人类在 Multica 手工添加的外部 blocker）；
- **纯改状态**：`multica issue status <id> <statusKey> --no-start --output json`；
- **更新自定义属性（仅 `change rename` 显式触发）**：`multica issue property set <id> --name <bindingProperty> --value "change/<newId>" --output json`；
- **读写 Metadata（用于 `acceptance.html` 幂等）**：`multica issue metadata set <id> --key <k> --type string --value <v> --output json`（读取直接复用 `issue get` 返回的 `metadata` 对象）；
- **局部改描述（无新附件且已有受管区块）**：`multica issue edit-description <id> --old-file <oldTmp> --new-file <newTmp> --output json`；
- **首次追加受管区块（无新附件且原描述无受管区块）**：独立调用 `multica issue update <id> --description-file <tmp> [--description-base-revision <rev>] --no-start --output json`（不与其他字段/附件混用，保持 live merge 语义）；
- **带新 `acceptance.html` 附件更新描述**：先取最新 `description`，拼接含 `[acceptance.html](<absAcceptanceHtml>)` 的新受管区块写临时文件，调用 `multica issue update <id> --description-file <tmp> --attachment <absAcceptanceHtml> --allow-external-file --no-start --output json`，随后从返回 `description` 中提取替换后的附件卡片行，写入 `issue metadata`（`spectrail_acceptance_sha`、`spectrail_acceptance_card`）；若 Trail 中 `acceptance.html` 已被移除，受管区块省略附件卡片（不保留过时卡片）；
- **PR 关联**：`multica issue pull-requests <id> --output json`（解析 `pull_requests[].html_url` / `url`），仅对未关联 PR 调用 `multica issue pull-requests link <id> <prUrl>`；
- **删除 Issue**：`multica issue delete <id> --yes --output json`。

### 3.3 全生命周期挂载点映射（CLI 侧统一辅助函数）

在 `packages/cli/src/multica-hook.ts` 提取统一辅助函数，供所有生命周期命令复用（统一构建 `beforeCommit` 回调并追加渲染 `warnings[]`）：

| CLI 命令 | 挂载时机 | 同步模式 |
| --- | --- | --- |
| `doc publish` | `publishDocScopes` 的 `beforeCommit` | 完整同步（拓扑序：Topic → 父 Change → 子 Change → Spike，回写 `*.json` 同次提交） |
| `change stage`（自动推送 `substage`） | `publishDocScopes` 的 `beforeCommit` | `state.multica?.id` 存在时走**纯状态快路径**（`issue status --no-start`），缺失/404 时回退完整同步并回写 `change.json`；同步刷新命令返回值中的 `change` |
| `change stage`（解归档） | `moveAndPublishTrail` 的 `beforeCommit` | 完整同步（更新活跃分享链接、恢复目标阶段状态） |
| `change archive` | `moveAndPublishTrail` 的 `beforeCommit` | 完整同步（状态 `pending_merge`、归档分享链接、PR 关联、最新 `acceptance.html`） |
| `change rename` | `moveAndPublishTrail` 的 `beforeCommit` | 完整同步 + 显式 `syncBindingProperty: true` 更新 Custom Property 为 `change/<newId>` |
| `change cancel --mode delete` | Path A 在 `deleteAndPublishTrail` **成功后**；Path B 在本地删目录后 | 调用 `deleteMulticaIssue`（`--yes`） |
| `topic cancel --mode delete` | 本地删目录后 | 调用 `deleteMulticaIssue`（`--yes`） |
| `spike start` | `autoCommitAndPush` 的 `beforeCommit` | 完整同步（建 Spike Issue、挂父 Change/Topic、写回 `spike.json.multica` 同次提交） |
| `status`（PR 已合入自动翻 `merged`） | `commitAndPushSingleArchiveMerge` 返回 `merged` 后 | 仅纯状态更新 `done`（若 `multica.id` 存在直接更新，否则仅只读查属性更新、**不写回** `change.json` 防止弄脏文档仓） |

---

## 4. OpenFolio Web 变更设计

- `apps/web/src/lib/model.ts`：新增 `MulticaIssueRef`，为 `TopicState`、`ChangeState`、`SpikeState` 增加可选 `multica?: MulticaIssueRef`。
- `apps/web/src/server/schema.ts`：新增 `multicaIssueRefSchema`（strict 校验 `id`/`identifier`/`url`，`url` 禁内嵌凭据），接入三类严格 Zod Schema。
- `apps/web/src/components/trail-detail.tsx`：在 `TrailOverview` 头部元信息行中，当 `trail.state?.multica` 存在时渲染紧凑的外部链接徽章（`<a href={multica.url} target="_blank" rel="noopener noreferrer">` + `ExternalLink` 图标 + `multica.identifier`），Topic / Change / Spike 三类自动共享展示，匿名分享模式下同样可用。

---

## 5. `setup` 接入文档与 Skill 维护

- 在 `skills-src/spec-trail/references/setup.md` 与 `setup.zh.md` 新增独立章节「可选：接入 Multica 任务同步」：
  - 给出 Custom Property 创建命令（`multica property create --name "SpecTrail" --type text`）、通过 `multica workflow create --steps-file` 内联 `new_status` 创建独立 Change 工作流（绝不改动内置 `Default` 工作流，含 4 个自定义状态 `discuss`/`execute`/`accept`/`pending_merge` 加内置 `done`/`cancelled`）、状态展示名/描述中文更新与 2 个原生看板标签（`Agent Working` / `疑似阻塞`）创建命令，并明确初始状态不配自动派发 handoff 的约束；
  - 给出 `.spectrail/docs/multica.json` 完整配置示例（统一使用脱敏通用域名 `https://multica.example.com`）与 `cli doc publish --scope multica` 发布步骤。
- 在 `skills-src/spec-trail/SKILL.md` / `SKILL.zh.md` 仅用 1 行简短补充说明存在 `multica.json` 时发布与终态命令会自动同步（严控 token 增量），不新增命令列表。

---

## 6. 验证策略

1. **核心与 CLI 自动化测试（系统级 Fake `multica` 二进制）**：
   - 在临时目录构造假 `multica` 可执行脚本并置于子进程 `PATH` 首位（零业务代码 mock 分支），严格模拟真实 `multica 0.1.44` 参数契约与 JSON 响应格式，验证：
     - `multica.json` 校验（三类 `projectId` 冲突阻断、`--scope multica` fail-fast、发布无关 Trail 时损坏配置降级告警、缺失时零调用）；
     - 完整生命周期：`Topic` + 父/子 `Change`（含 `dependsOn` + 人工外部 blocker 保留）+ `Spike` 跨项目建单与父子挂靠（含 `--project` + `--parent` 与 `--parent ""` 清空）、仅改 `summary.md` 时 `change.json` 回写纳入单次提交；
     - 摘要文件优先级回退（`requirement.md -> summary.md`）、TipTap 兼容受管区块（`## SpecTrail` … `*Managed by SpecTrail*`）更新与区块外人类正文保留；
     - `change stage --substage agent|none` 状态快路径（1 次调用且不泄露未提交草稿）、`execute` 疑似阻塞态、`change rename` 属性更新、`change archive` + `status` 合入翻 `done`（不弄脏文档仓）、Topic 多 PR 关联与 `--pr-auto-complete off`；
     - `acceptance.html` 附件在 `create`/`update` 原位卡片替换、基于 `issue metadata` 哈希幂等跳过、内容更新后替换、移除后清理卡片及本地相对路径告警；
     - `cancel --mode keep`（翻 `cancelled`）与 `cancel --mode delete`（`--yes` 删单，Path A 在发布后删）；
     - `multica` 缺失/报错时非阻塞降级。
2. **OpenFolio Web 自动化测试与构建**：`pnpm typecheck`、`pnpm test`、`pnpm build:web`、`pnpm build:skill`、`pnpm token-report`。
3. **真实 BOE Multica 测试空间端到端黑盒验收**：在用户提供的 BOE 测试空间完成真实环境建单、跨项目父子、状态流转、受管描述与人类编辑保留、`acceptance.html` 附件预览、删单与 OpenFolio Web 详情页链接验收（若本机 BOE 凭据过期则明确提示登录或标记 Human Required，绝不将 BOE 地址写入代码或文档）。
