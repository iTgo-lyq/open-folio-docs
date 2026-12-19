# 技术设计：Multica 传话筒接入纯血 Coding Agent 链路

## 1. 整体架构与端到端数据流

本 Change 在 `multica-issue-sync` 基线上实现「Multica 轻量传话筒 → `relay.mjs`（隔离薄脚本）+ 原生 `acpx`/`multica` → 本机纯血 Coding Agent」闭环，做到 **`cli.mjs` 与 `packages/core/src/multica/sync.ts` 零改动**、纯血 Agent 对 Multica 100% 无感。

```mermaid
flowchart TD
  U["用户 / 其他成员<br/>(Multica 任意项目 Issue 或 Chat)"] --> R["Multica 传话筒 Agent<br/>极简 3~5 行指令 → references/multica-relay.md"]
  R -->|"1. context（只读查配置与绑定态）"| S["scripts/relay.mjs<br/>（独立零依赖薄脚本，与 cli.mjs 隔离）"]
  R -->|"2. 提纯人话（最新消息置顶原样 + 附件/历史置后）"| P["./prompt.md"]
  R -->|"3. send（确保会话 + --no-wait + 短等 60s）"| S
  S -->|"acpx sessions ensure / prompt --no-wait"| A["acpx 0.27+<br/>(session: issue/chat-<id>-<relay_id>)"]
  A -->|"ACP 协议（cwd = 本地业务仓根目录）"| PA["本机纯血 Coding Agent<br/>(Antigravity / Codex / Claude 等)"]
  PA -->|"正常 SpecTrail 流程"| MS["multica-issue-sync<br/>自动建/同步 Topic/Change/Spike 单并写 *.json.multica"]
  S -->|"4. 盯 requestId 的 turn_result + 仅取 Text 块"| A
  S -->|"已完成 → 纯正文"| R
  S -->|"超时 running → 传话筒直调 multica wakeup + checkin"| R
  R -->|"5. link-trail（仅 Issue，语义命中关联 Trail）"| S
  S -->|"读 *.json.multica + --description-base-revision --no-start"| M["Multica 对话单描述末尾<br/>原生 [ID](mention://issue/uuid) 卡片"]
  R -->|"6. 原样输出纯血回复 + 传话筒自主判断 @"| U
```

### 模块边界与构建分发

| 层级 | 源码路径 | 分发产物 | 职责与隔离边界 |
| --- | --- | --- | --- |
| **薄脚本源码** | `packages/cli/src/relay/`（`index.ts`、`bindings.ts`、`acpx.ts`、`trails.ts`） | `.agents/skills/spec-trail/scripts/relay.mjs` | 独立 esbuild 入口，**不被 `packages/cli/src/index.ts` 引用**，`cli.mjs` 字节与命令面 0 变化；仅复用 `@open-folio/core` 的只读 `readMulticaConfig`（tree-shake 后无多余依赖） |
| **构建脚本** | `scripts/build-skill.mjs`、`.gitattributes` | `.agents/skills/spec-trail/scripts/relay.mjs` | 为 `spec-trail` 额外打包未混淆单文件 `scripts/relay.mjs`（`node20` / ESM / `0o755`），`.gitattributes` 标记 `linguist-generated=true` |
| **主 Skill 硬禁令** | `skills-src/spec-trail/SKILL.{md,zh.md}` | `.agents/skills/spec-trail/SKILL.md` | 仅新增 1 条约 40–55 EN tokens 的硬禁令：检测到 Multica 平台流程提示词注入时禁止走 SpecTrail 开发或改仓，仅允许只读问答 |
| **传话筒指引** | `skills-src/spec-trail/references/multica-relay.{md,zh.md}` | `.agents/skills/spec-trail/references/multica-relay.md` | 按需加载（本地常规 SpecTrail 会话零 token 成本）；定义透明嘴替、人话排版措辞、二维会话隔离、自主 `@` 与防乒乓、薄脚本调用与原生 `acpx`/`multica` 直调指南 |
| **接入文档** | `skills-src/spec-trail/references/setup.{md,zh.md}` | `.agents/skills/spec-trail/references/setup.md` | 新增第 5 节：安装配置 `acpx`、对接纯血引擎、极简传话筒指令模板及多传话筒按引擎分工配置示例 |

---

## 2. 共享契约与数据模型

### 2.1 二维会话键与本地绑定文件

为彻底支持**多传话筒同入一 Issue** 并严格保证**单会话单引擎不切换**，会话键统一包含传话筒身份：

- Issue 会话：`issue-<issue_id>-<relay_id>`
- Chat 会话：`chat-<chat_id>-<relay_id>`
- 合法性校验正则：`SESSION_KEY_RE = /^[A-Za-z0-9][A-Za-z0-9._-]{0,127}$/`（禁止 `/`、`..`、空白字符，杜绝路径穿越）。
- 持久化目录：`path.join(os.homedir(), ".acpx", "multica-bindings", `${sessionKey}.json`)`（通过 `os.homedir()` 解析，天然独立于 Multica 临时工作区 GC，且自动化测试通过覆盖 `HOME` 即可零侵入隔离，无需暴露自定义环境变量）。
- 附件下载目录约定：`path.join(os.homedir(), ".acpx", "multica-attachments", sessionKey)`（严格位于业务仓 `cwd` 之外，杜绝污染业务仓 `git status`）。

```ts
export interface RelayBinding {
  schemaVersion: 1;
  sessionKey: string;
  /** 固定 acpx 引擎名（如 "antigravity" | "codex" | "claude"），创建后不可切换 */
  agent: string;
  /** 规范化后的目标业务仓绝对路径，创建后不可切换 */
  cwd: string;
  acpxRecordId: string | null;
  acpxSessionId: string | null;
  /** 最近一次发出 prompt 时 acpx --no-wait 返回的精确 requestId */
  pendingRequestId: string | null;
  /** 最近一次发活前 sessions show 的 messages.length（无事件日志时的回退基线） */
  baselineCount: number;
  /** 最近一次已完成并向用户回传的 messages.length */
  settledCount: number;
  /** 当前挂载的 Multica wakeup ID（无则为 null） */
  wakeupId: string | null;
  updatedAt: string;
}
```

**核心不变量**：
- **引擎与仓库锁定**：读取已有绑定文件后，若传入的 `--agent` 或规范化 `--cwd` 与已存值不一致，**直接显式报错退出（exit 1）**，绝不静默覆盖或切换引擎。
- **原子落盘**：所有写操作先写入同目录临时文件 `<sessionKey>.json.tmp-<pid>-<rand>`（权限 `0o600`），再 `renameSync` 原子替换目标文件。

### 2.2 `relay.mjs` 薄脚本命令契约（5 个正交原语）

统一输出单行/格式化 JSON 到 stdout，失败时输出 `{ "ok": false, "error": "..." }` 并返回非零退出码（不引入重型 CLI 框架，直接用轻量参数解析器）：

1. **`context --cwd <dir> --key <sessionKey> [--issue <issueId>]`**（只读探测）
   - 读取 `<sessionKey>` 绑定文件（不存在则 `binding: null`）；
   - 通过 `readMulticaConfig(join(cwd, ".spectrail/docs"))` 检测业务仓是否配置 `multica.json`（损坏时返回 `warning`，不报错阻断）；
   - 若传入 `--issue` 且 `multica.json` 有效，使用 `multica.json` 的全局参数调用 `multica issue get <issueId> --output json`（15s 超时，非阻塞降级）：
     - 若返回 404/异空间，`sameWorkspace: false`；
     - 若同空间，读取 `issue.properties` 中 `config.bindingProperty` 对应值，判定 `isTrailIssue: boolean`、`boundTrail: string | null`；
   - 返回：`{ ok: true, sessionKey, cwd, binding, attachmentsDir, multica: { configured, workspaceId?, bindingProperty?, warning? }, issue?: { id, identifier, sameWorkspace, isTrailIssue, boundTrail } }`。

2. **`send --cwd <dir> --agent <agent> --key <sessionKey> --file <promptFile> [--wait <seconds>] [--interval-ms <ms>]`**
   - 默认 `--wait 60`（秒，允许 `0` 表示纯发活不等待），`--interval-ms 2000`；
   - 校验绑定锁（`agent`/`cwd` 不一致即报错）→ 调用 `acpx --cwd <cwd> --format json <agent> sessions ensure --name <key>` → 读 `sessions show --format json <key>` 记录 `baselineCount`；
   - 调用 `acpx --cwd <cwd> --approve-all --ttl 0 --format json <agent> -s <key> --no-wait -f <promptFile>`，解析返回的 `{ action: "prompt_queued", acpxRecordId, requestId }`；
   - 原子落盘绑定文件（写入 `pendingRequestId: requestId`、`baselineCount`、`acpxRecordId`、`acpxSessionId`）；
   - 在 `--wait` 窗口内轮询（复用下方统一完工判定逻辑）：
     - 完工 → 原子清 `pendingRequestId: null`、更新 `settledCount`，返回 `{ ok: true, state: "completed", requestId, stopReason, reply, binding }`；
     - 异常/取消/进程死亡 → 原子清 `pendingRequestId: null`，返回 `{ ok: true, state: "failed" | "cancelled" | "dead", requestId, error, status, binding }`；
     - 超时仍在运行 → 返回 `{ ok: true, state: "running", requestId, elapsedMs, status, binding }`（由传话筒决定挂 `wakeup`）。

3. **`poll --cwd <dir> --key <sessionKey> [--agent <agent>]`**（供 `wakeup` 巡检单次调用）
   - 从绑定文件读取 `agent`、`cwd`（校验一致）、`pendingRequestId`、`baselineCount`、`wakeupId`；
   - 若 `pendingRequestId` 为空，返回 `{ ok: true, state: "idle", binding }`；
   - 执行一次统一完工判定：
     - 完工 → 更新绑定文件并返回 `{ ok: true, state: "completed", requestId, stopReason, reply, binding }`；
     - `failed` / `cancelled` / `dead` → 更新绑定文件并返回对应错误态；
     - 仍在运行 → 返回 `{ ok: true, state: "running", requestId, status, binding }`（传话筒据此调用 `multica ... wakeup checkin`）。

4. **`set-wakeup --key <sessionKey> (--wakeup-id <id> | --clear)`**
   - 原子更新已有绑定文件中的 `wakeupId`，返回 `{ ok: true, binding }`；绑定文件不存在时报错退出。

5. **`link-trail --cwd <dir> --issue <convIssueId> --trail <kind/id>`**
   - 校验 `--trail` 匹配 `/^(topic|change|spike)\/[A-Za-z0-9._-]+$/`；
   - 读取 `<cwd>/.spectrail/docs/multica.json`：未配置时返回 `{ ok: true, action: "skipped", reason: "multica_not_configured" }`；
   - 按 `kind/id` 定位 Trail JSON（先查活跃目录 `<kind-plural>/<id>/<kind>.json`，再查 `archive/<kind-plural>/*-<id>/<kind>.json` 取最新归档）→ 读取 `state.multica: { id, identifier, url }`；若缺失则返回 `{ ok: true, action: "skipped", reason: "trail_not_synced" }`；
   - 调用 `multica`（带 `multica.json` 全局标志）读取当前对话 Issue `convIssueId`：
     - 404/不在同一 Workspace → `{ ok: true, action: "skipped", reason: "different_workspace_or_not_found" }`；
     - `convIssue.id === trail.multica.id`（自引用）或 `convIssue.properties[bindingProperty]` 已匹配该 Trail → `{ ok: true, action: "skipped", reason: "self_issue" }`；
   - 检查 `convIssue.description` 是否已包含 `mention://issue/${trail.multica.id}`：已存在则幂等返回 `{ ok: true, action: "already_linked", trailIssue: trail.multica }`；
   - 构造追加行：`- [${trail.multica.identifier}](mention://issue/${trail.multica.id}) · \`${trailRef}\``，以轻量区段 `## Related Trails`（若已有 `## Related Trails` 或 `## 关联任务` 标题则直接在其列表末尾追加，否则在描述末尾空行后新建该区段）生成新描述，写入临时文件，调用：
     `multica ... issue update <convIssue.id> --description-file <tmp> --description-base-revision <rev> --allow-external-file --no-start --output json`
   - 若更新因并发版本冲突或网络失败，返回 `{ ok: true, action: "failed_non_blocking", warning: "..." }`（绝不阻断传话筒向用户输出纯血回复）。

---

## 3. 核心机制、故障路径与并发控制

### 3.1 精准完工判定与纯正文提取（根治 2 轮卡死与思考泄露）

实测 `acpx 0.27.1` 已核实两个关键行为：`sessions history --limit 4` 的 `count` 恒受限于 4，而 `prompt --no-wait --format json` 返回精确 `requestId`，且 `sessions show --format json` 同时提供 `eventLog.active_path`（NDJSON 日志）与结构化 `messages[]`。

```mermaid
flowchart LR
  A["读 sessions show --format json"] --> B{"eventLog.active_path<br/>存在？"}
  B -->|是| C["扫描日志中<br/>type=turn_result &<br/>request_id=pendingRequestId"]
  C -->|未找到| D["查 acpx status<br/>alive -> running / dead -> dead"]
  C -->|status=failed/cancelled| E["立即返回 failed/cancelled"]
  C -->|status=completed| F["按 User.id === requestId<br/>取紧邻 Agent 消息<br/>（若 checkpoint 延迟则短等 ≤3s）"]
  B -->|否（兼容无日志环境）| G["匹配 User.id === requestId 后继 Agent<br/>或 messages.length >= baseline+2"]
  F --> H["仅提取 Agent.content 中<br/>typeof block.Text === 'string'"]
  G --> H
```

- **彻底杜绝多步工具调用误判完工**：纯血 Agent 在一轮内先输出一句过渡 `Text` 再调工具耗时 30 秒时，`stream.ndjson` 尚未写入 `turn_result`，脚本严格返回 `running` 直到真正 `end_turn`。
- **日志轮转安全**：若 `eventLog.segment_count > 1` 且当前 `active_path` 未命中 `request_id`，同步检查最近 1 个相邻段文件；只读尾段避免全量扫描旧日志。
- **纯正文提取**：只收集 `Agent.content` 数组中含 `Text` 字符串字段的块（跳过 `Thinking`、`ToolUse` 等对象），修剪首尾空白后拼接；若纯血该轮仅调用工具未输出任何文本块，返回空字符串及 `emptyReply: true` 供传话筒明确提示（不误拿上一轮回复）。
- **排队并发保护**：若上一轮尚在运行中（`pendingRequestId` 非空）用户又发新消息并触发 `send`，`acpx --no-wait` 会顺序排队并返回新的 `requestId`，绑定文件切换跟踪最新 `requestId`（同时 `poll`/`send` 仅以目标 `requestId` 的 `turn_result` 为准，绝不会错拿上一轮旧回复）。

### 3.2 传话措辞、自主 `@` 与安全边界

- **传话措辞模板**（写入 `references/multica-relay.{md,zh.md}`）：
  - **第一段置顶**：最新触发消息原文原样透传（不加「用户说：……」壳子）；无附件/无补充上下文时全文仅此一段；
  - **后半段按需分区**（无则整段省略，且主体尽量保留原文）：`### 附件（已下载到本地，请直接读取）`（列出 `~/.acpx/multica-attachments/<sessionKey>/...` 绝对路径）、`### 补充上下文 / 引用的历史讨论`（保留发言人区分与核心原文）；**不附加**多余的「关联背景」样板段。
- **自主 `@` 与防乒乓**：
  - 纯血不感知 Multica 多人/多 Agent 上下文；是否需要 `@` 人类成员或 `[@Name](mention://agent/<id>)` 唤醒其他 Agent，由传话筒结合 Multica 现场自主判断；
  - 防乒乓规则：仅在有明确转交任务或用户要求拉人时才使用 `mention://agent/<id>`；若本轮触发者为其他 Agent 且内容无明确新工作任务（如致谢/确认/纯状态播报），直接静默结束不回 `@`。
- **外部命令与安全**：
  - 全部外部调用统一使用 `execFileSync`（无 shell 拼接防注入），超时控制：`acpx` 元数据命令 15s、`multica` 命令 15s；
  - 所有文档、示例、配置统一使用 `https://multica.example.com` 等脱敏占位，严禁写入内部/BOE 地址、Merlin 代理 URL 或凭据。

---

## 4. 关键取舍与被拒方案

| 议题 | 采用方案 | 被拒方案及原因 |
| --- | --- | --- |
| 对话单与 Trail 关联 | 对话单描述末尾写原生 `[ID](mention://issue/uuid)` 弱关联卡片 | 拒绝「`--multica-issue` 反向绑定」与「`parent_issue_id` 强挂」：前者污染纯血 CLI 且引入跨项目迁移/双认领竞态；后者仅支持单父，会与 `multica-issue-sync` 的 `Topic ← Change ← 子 Change ← Spike` 树冲突 |
| 脚本封装深度 | 独立零依赖薄脚本 `scripts/relay.mjs`（5 个确定性原语），保留原生 `acpx`/`multica` 透明直调 | 拒绝纯提示词手拼命令（实测存在 `limit=4` 卡死、思考文本泄露与 JSON 写坏）与全包黑盒脚本（丧失 `acpx steer`/`cancel`/`watch` 灵活性） |
| 完工判定信号 | `requestId` + `stream.ndjson` `turn_result` + `sessions show --format json` | 拒绝 `sessions history --limit 4`（超过 2 轮永远卡死）与仅看 `messages.length`（多步工具调用中途会提前误判完工） |
| 增量评论同步 | 复用 Multica Daemon 原生增量/合并评论提示 | 拒绝在绑定文件自建 `lastSeenCommentId` 游标，避免重复造轮子 |

---

## 5. 验证策略

1. **自动化系统级测试（`packages/cli/test/relay.test.mjs`，零业务代码 mock 钩子）**：
   - 构造隔离 `HOME` 与置于 `PATH` 首位的假 `acpx` / `multica` 可执行脚本，系统级验证：
     - `send` / `poll` 连续 ≥ 4 轮对话完工（验证突破 `limit=4`）、多步工具调用在 `turn_result` 写入前保持 `running`、只提取 `Text` 块 100% 剔除 `Thinking`/`ToolUse`、`failed`/`cancelled`/`dead` 准确报错、引擎/`cwd` 锁拒绝篡改、原子写入绑定 JSON、`set-wakeup` 增删；
     - 多传话筒同入一 Issue（`issue-1-neon` vs `issue-1-codex`）绑定与会话完全隔离；
     - `context` 与 `link-trail`：有/无 `multica.json`、`isTrailIssue` 识别与跳过自引用、跨 Workspace 跳过、未发布 Trail 跳过、首次追加与重复调用幂等去重、保留人工正文、并发 `--description-base-revision` 冲突非阻塞降级；
     - 确认 `.agents/skills/spec-trail/cli.mjs` 产物与 `packages/cli` 现有全部测试零回归。
2. **构建、类型与 Token 预算门禁**：
   - `pnpm typecheck`、`pnpm build:skill`、`pnpm test`、`pnpm token-report`（确认主 `SKILL.md` 增量约 40–60 EN tokens，`.agents/skills/` 不含 `*.zh.md`）。
3. **真实 BOE `folio-test` 端到端黑盒验收**：
   - 在 BOE `folio-test` 空间配置 2 个传话筒（指向测试仓与不同引擎），真实验证：≥ 4 轮多轮对话与无思考泄露、双传话筒同入一 Issue 隔离、图片附件下载不污染业务仓 `git status`、推动新建/推进 Trail 后对话单描述自动出现原生 `IssueMentionCard` 弱关联卡片、超 60s 长任务挂 `wakeup` 静默 `checkin` 并自动回传、`acpx cancel` 取消任务。
