# 技术设计：Multica 传话筒接入纯血 Coding Agent 链路

## 1. 整体架构与端到端数据流

本 Change 在 `multica-issue-sync` 基线上实现「Multica 轻量传话筒 → `relay.mjs`（隔离薄脚本）+ 原生 `acpx`/`multica` → 本机纯血 Coding Agent」闭环，做到 **`cli.mjs` 与 `packages/core/src/multica/sync.ts` 零改动**、纯血 Agent 对 Multica 100% 无感。

```mermaid
flowchart TD
  U["用户 / 其他成员<br/>(Multica 任意项目 Issue 或 Chat)"] --> R["Multica 传话筒 Agent<br/>极简 3~5 行指令 → references/multica-relay.md"]
  R -->|"1. context（只读查配置与绑定态）"| S["scripts/relay.mjs<br/>（独立零依赖薄脚本，与 cli.mjs 隔离）"]
  R -->|"2. 提纯人话（最新消息置顶原样 + 附件/历史置后）"| P["./prompt.md"]
  R -->|"3. send（确保会话 + --no-wait + 增量读日志短等 900s）"| S
  S -->|"acpx sessions ensure / prompt --no-wait -f absPath"| A["acpx 0.27+<br/>(session: issue/chat-<id>-<relay_id>)"]
  A -->|"ACP 协议（cwd = 本地业务仓根目录）"| PA["本机纯血 Coding Agent<br/>(Antigravity / Codex / Claude 等)"]
  PA -->|"正常 SpecTrail 流程"| MS["multica-issue-sync<br/>自动建/同步 Topic/Change/Spike 单并写 *.json.multica"]
  S -->|"4. 统一增量状态机读 stream.ndjson 等 turn_result / 过程段"| A
  S -->|"interim → poll --wait 900 原地续等"| R
  S -->|"已完成 → 最后一段收尾正文"| R
  S -->|"超时 running → 传话筒直调 multica wakeup (Issue 静默退避) + checkin"| R
  R -->|"5. link-trail（仅非 Trail 对话单，语义命中关联 Trail）"| S
  S -->|"读 *.json.multica + --description-base-revision --no-start"| M["Multica 对话单描述末尾<br/>原生 [ID](mention://issue/uuid) 卡片"]
  R -->|"6. 原样输出纯血回复 + 传话筒自主判断 @"| U
```

### 模块边界与构建分发

| 层级 | 源码路径 | 分发产物 | 职责与隔离边界 |
| --- | --- | --- | --- |
| **薄脚本源码** | `packages/cli/src/relay/`（`index.ts`、`bindings.ts`、`acpx.ts`、`trails.ts`、`wakeup.ts`） | `.agents/skills/spec-trail/scripts/relay.mjs` | 独立 esbuild 入口，**不被 `packages/cli/src/index.ts` 引用**，`cli.mjs` 字节与命令面 0 变化；复用 `@open-folio/core` 的 `readMulticaConfig`、`updateMulticaIssueDescription`、`listMulticaIssuesByProperty`、`buildMulticaIssueUrl`（esbuild tree-shake 掉无关模块，零修改 `sync.ts`/`client.ts`） |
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

- **二维键自动推导（`--relay-id`）**：传话筒在 Multica 任务工作目录传 `--relay-id <relay_id>`，`bindings.ts` 按 `./.multica/daemon_task_context.json` → `./.managed_env.json` → `../.managed_env.json` 顺序读取 `issue_id` / `chat_session_id`，确定性推导 `issue-<issue_id>-<relay_id>` 或 `chat-<chat_session_id>-<relay_id>`；缺失、损坏、歧义或与 `--key` 冲突时显式报错（exit 1）并提示回退 `--key` / `--issue`。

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
  /** acpx session 对应的事件日志路径（首次 sessions show 获取并缓存，避免轮询热路径反复 spawn sessions show） */
  eventLogPath: string | null;
  /** 最近一次发出 prompt 时 acpx --no-wait 返回的精确 requestId */
  pendingRequestId: string | null;
  /** 当前挂载的 Multica wakeup ID（无则为 null） */
  wakeupId: string | null;
  /** 当前 pending 轮次已执行的 wakeup 巡检次数（用于 Issue 程序化阶梯退避） */
  wakeupPollCount?: number;
  /** 当前已同步到远端 Issue wakeup 的轮询间隔（如 "3m" | "5m" | "10m"） */
  wakeupEvery?: string | null;
  /** 当前 pending 轮次已透出的已落定过程段数量（防重复透出） */
  deliveredInterimCount?: number;
  updatedAt: string;
}
```

**核心不变量**：
- **引擎与仓库锁定**：读取已有绑定文件后，若传入的 `--agent` 或规范化 `--cwd` 与已存值不一致，**直接显式报错退出（exit 1）**，绝不静默覆盖或切换引擎。
- **原子落盘**：所有写操作先写入同目录临时文件 `<sessionKey>.json.tmp-<pid>-<rand>`（权限 `0o600`），再 `renameSync` 原子替换目标文件。

### 2.2 `relay.mjs` 薄脚本命令契约（5 个正交原语）

统一输出 JSON 到 stdout，失败时输出 `{ "ok": false, "error": "..." }` 并返回非零退出码（无重型 CLI 框架，采用轻量参数解析器）：

1. **`context --cwd <dir> (--relay-id <relayId> | --key <sessionKey>) [--issue <issueId>]`**（只读探测）
   - 读取 `<sessionKey>` 绑定文件（不存在则 `binding: null`）；`--relay-id` 模式下若为 Issue 上下文则自动推导 `issueId`；
   - 通过 `readMulticaConfig(join(cwd, ".spectrail/docs"))` 检测业务仓是否配置 `multica.json`（损坏时返回 `warning`，不报错阻断）；
   - 若存在 `issueId` 且 `multica.json` 有效，使用 `multica.json` 的全局参数调用 `multica issue get <issueId> --resolve-properties --output json`（15s 超时，非阻塞降级）：
     - 若返回 404/异空间，`sameWorkspace: false`；
     - 若同空间，遍历 `--resolve-properties` 返回的 `properties` 行数组（每行含 `property_id`、`name`、`type`、`value`、`display`），按 `row.property_id === bindingProperty || row.name.toLowerCase() === bindingProperty.toLowerCase()` 命中并取非空字符串 `value`/`display`，判定 `isTrailIssue: boolean`、`boundTrail: string | null`；
   - 返回：`{ ok: true, sessionKey, taskContext?, cwd, binding, attachmentsDir, multica: { configured, workspaceId?, bindingProperty?, warning? }, issue?: { id, identifier, sameWorkspace, isTrailIssue, boundTrail } }`。

2. **`send --cwd <dir> --agent <agent> (--relay-id <relayId> | --key <sessionKey>) --file <promptFile> [--wait 900] [--interval-ms 2000] [--interim-debounce-ms 1500]`**
   - 默认 `--wait 900`（15 分钟，允许 `0` 表示纯发活不等待），`--interval-ms 2000`，`--interim-debounce-ms 1500`；
   - **路径解析（必做）**：先基于 `relay.mjs` 自身的 `process.cwd()` 将 `--file` 解析为绝对路径 `absPromptFile = path.resolve(promptFile)` 并校验文件存在，再透传 `-f <absPromptFile>` 给 `acpx`（防止 `acpx` 将相对路径 `./prompt.md` 按 `--cwd` 业务仓解析而 ENOENT）；
   - 校验绑定锁（`agent`/`cwd` 不一致即报错）→ 调用 `acpx --cwd <cwd> --format json <agent> sessions ensure --name <key>`（冷启动超时 ≥ 65s，兼容 `acpx` 60s 启动窗口；同时兼容 `sessions ensure` 返回的 `acpxSessionId` 与 `sessions show` 的 `acpSessionId`）；
   - 若绑定文件尚未缓存 `eventLogPath`（或 `acpxRecordId` 变化），调用一次 `acpx --cwd <cwd> --format json <agent> sessions show <key>` 获取 `eventLog.active_path`（无则按标准路径 `join(homedir(), ".acpx", "sessions", `${acpxRecordId}.stream.ndjson`)` 推导）；
   - 若此前已有 `pendingRequestId`，记录 `supersededRequestId`（方便返回提示，新 `requestId` 成为跟踪目标）；
   - 调用 `acpx --cwd <cwd> --approve-all --ttl 0 --format json <agent> -s <key> --no-wait -f <absPromptFile>`（超时 ≥ 65s），解析返回的 `{ action: "prompt_queued", acpxRecordId, requestId }`；
   - 原子落盘绑定文件（更新 `pendingRequestId: requestId`、`acpxRecordId`、`acpxSessionId`、`eventLogPath`，重置 `wakeupPollCount: 0` 与 `deliveredInterimCount: 0`；若 `existing.wakeupId` 非空则保留 `wakeupEvery` 以便下轮 `poll` 重置远端间隔回 `3m`）；
   - 在 `--wait` 窗口内通过 `waitForTurn` 增量读日志轮询（见 §3.1）：
     - 完工 → 先提取最后一段收尾正文（`reply`），再原子清 `pendingRequestId: null` / `wakeupPollCount: 0` / `wakeupEvery: null` / `deliveredInterimCount: 0`，返回 `{ ok: true, state: "completed", requestId, stopReason, reply, emptyReply?, supersededRequestId?, binding }`；
     - 过程段落定且经过 debounce 仍未完工 → 原子更新 `deliveredInterimCount` 并返回 `{ ok: true, state: "interim", requestId, interimReply, deliveredInterimCount, recentTool?, elapsedMs, nextAction: "continue_poll_wait", binding }`（由传话筒在同回合调 `poll --wait 900` 原地续等）；
     - 异常/取消/非存活退出 → 原子清 `pendingRequestId: null` 并返回 `{ ok: true, state: "failed" | "cancelled" | "dead", requestId, error, status, binding }`；
     - 超时仍在运行 → 返回 `{ ok: true, state: "running", requestId, elapsedMs, status, binding }`（由传话筒挂 `wakeup`，Issue 静默不发评论）。

3. **`poll --cwd <dir> (--relay-id <relayId> | --key <sessionKey>) [--agent <agent>] [--issue <issueId>] [--wait 0] [--interval-ms 2000] [--interim-debounce-ms 1500]`**
   - 从绑定文件读取 `agent`、`cwd`（校验一致）、`pendingRequestId`、`eventLogPath`、`wakeupId`；
   - 若 `pendingRequestId` 为空，返回 `{ ok: true, state: "idle", binding }`；
   - **同回合续等模式（`--wait > 0`）**：复用 `waitForTurn`（增量游标初始化含一次 `.stream.1.ndjson` 补读），透出 `interim` 或等待终态，**不触碰 `wakeupPollCount` 与退避逻辑**；
   - **唤醒巡检模式（默认 `--wait 0`）**：读日志 → 未完工再查 `acpx status` → 若非 `alive` 复读一次日志防竞态：
     - 完工 / `failed` / `cancelled` / `dead` → 清理状态并返回终态；
     - 仍在运行（`status === "alive"`）→ 保持 `state: "running"`（可选附带新增 `interimReply` 与 `recentTool`）；若存在 `issueId` 与 `wakeupId`，调用 `wakeup.ts` 执行 **fail-open** 程序化阶梯退避（`3m → 3m → 5m → 5m → 10m*N`，仅继承当轮合法 `MULTICA_CLI_PATH` / `MULTICA_*` 环境在任务目录执行 `issue wakeup get` + `update`，完整保留 `expires_at` / `parent_comment_id` / `agent_id` / `max_fires` / `on_timeout` / `instruction`，并在 fallback instruction 中保留 `--issue`）。

4. **`set-wakeup (--relay-id <relayId> | --key <sessionKey>) (--wakeup-id <id> [--every 3m] | --clear)`**
   - 原子更新已有绑定文件中的 `wakeupId`、`wakeupPollCount: 0` 与 `wakeupEvery`（`--clear` 时置 `null`，挂载时默认 `"3m"`），返回 `{ ok: true, binding }`。

5. **`link-trail --cwd <dir> [--issue <convIssueId>] --trail <kind/id>`**
   - `--issue` 在 Issue 任务目录中自动从上下文文件推导（Chat 上下文下省略则显式报错）；
   - 校验 `--trail` 匹配 `/^(topic|change|spike)\/[A-Za-z0-9._-]+$/`；
   - 读取 `<cwd>/.spectrail/docs/multica.json`：未配置时返回 `{ ok: true, action: "skipped", reason: "multica_not_configured" }`；
   - 按 `kind/id` 定位 Trail JSON：先查活跃目录 `<kind-plural>/<id>/<kind>.json`，再查 `archive/<kind-plural>/` 下匹配 `/^\d{4}-\d{2}-\d{2}-<escapedId>$/`（按目录名降序取最新归档，与 `packages/core/src/store.ts` 保持一致）→ 读取 `state.multica: { id, identifier, url }`；若缺失则返回 `{ ok: true, action: "skipped", reason: "trail_not_synced" }`；
   - 调用 `multica`（带 `multica.json` 全局标志）执行 `issue get <convIssueId> --resolve-properties --output json`：
     - 404/不在同一 Workspace → `{ ok: true, action: "skipped", reason: "different_workspace_or_not_found" }`；
     - `convIssue.id === trail.multica.id`（自引用）或 `convIssue` 自身已绑定任何 SpecTrail 属性（`boundTrail !== null`，避免向 `multica-issue-sync` 受管 Trail 单写入 `## Related Trails`）→ `{ ok: true, action: "skipped", reason: "trail_issue" }`；
   - 检查 `convIssue.description` 是否已包含 `mention://issue/${trail.multica.id}`：已存在则幂等返回 `{ ok: true, action: "already_linked", trailIssue: trail.multica }`；
   - 构造追加行：`- [${trail.multica.identifier}](mention://issue/${trail.multica.id}) · \`${trailRef}\``，在 `## Related Trails`（若已有 `## Related Trails` 或 `## 关联任务` 标题则直接在其列表末尾追加，否则在描述末尾空行后新建 `## Related Trails`）生成新描述，复用 `packages/core/src/multica/client.ts` 的 `updateMulticaIssueDescription`（内部已统一使用临时文件 + `--allow-external-file` + `--description-base-revision` + `--no-start`）；
   - 若更新因并发版本冲突或网络失败，返回 `{ ok: true, action: "failed_non_blocking", warning: "..." }`（绝不阻断传话筒向用户输出纯血回复）。

---

## 3. 核心机制、故障路径与并发控制

### 3.1 高效精准完工判定与纯正文提取

实测 `acpx 0.27.1` 已确认：`prompt --no-wait --format json` 返回精确 `requestId`，事件日志 `<acpxRecordId>.stream.ndjson` 无条件初始化并在每轮结束写入 `type: "turn_result"`，且轮转段固定命名为 `<acpxRecordId>.stream.1.ndjson`（`segment_count` 默认值即 5，不能据此判断是否有轮转）。

```mermaid
flowchart LR
  A["增量读取 eventLogPath<br/>(按 byte offset 仅读新增行;<br/>未命中且 .stream.1.ndjson 存在则补查)"] --> B{"命中 request_id 的<br/>turn_result ?"}
  B -->|未命中| C["检查进程状态<br/>(等待循环末尾/低频调 acpx status)"]
  C -->|status === alive| D["继续等待 / 返回 running"]
  C -->|status !== alive<br/>dead/idle/no-session| E["复读一次日志防竞态<br/>仍未命中 -> 清 pending 返回 dead"]
  B -->|status=failed/cancelled| F["清 pending 返回 failed/cancelled"]
  B -->|status=completed| G["单次调用 sessions show --format json<br/>(maxBuffer 32 MiB; checkpoint 延迟短等 ≤3s)"]
  G --> H["定位 User.id === requestId<br/>提取本轮全部 Agent.content[Text]"]
```

- **热路径零重复重扫（统一增量状态机）**：`acpx.ts` 仅保留唯一增量日志解析器（`TurnJournalAccumulator` + `feedTurnJournalLines`），`JournalCursor` 在 `waitForTurn` 期间严格按字节偏移增量推进（使用 `bytesRead` 与 `StringDecoder("utf8")`，仅在文件截断/轮转或 `poll --wait` 初始化时读取一次 `.stream.1.ndjson`），同时维护 `settledSegments`、`currentBuf`、`recentTool` 与 `turnResult`，全程不重复重扫整个日志也不反复 spawn `sessions show`。
- **不保留猜测性回退**：删除 `messages.length >= baseline + 2` 猜测回退，以 `turn_result` 为唯一权威完工信号（彻底杜绝多步工具调用中途早判完工；若事件日志缺失/不可读则明确报错失败，符合「诚实失败」原则）。
- **状态机完备覆盖（防无限 wakeup）**：仅 `acpx status` 返回 `"alive"` 视为 `running`；当返回 `"dead"` / `"idle"` / `"no-session"` 且复读一次日志仍无 `turn_result` 时，立即清理 `pendingRequestId` 并返回终态 `dead`（附原始 `status` 与 `summary`），彻底杜绝会话被关闭或空转退出后 `wakeup` 无限轮询。
- **分段提取与收尾正文**：事件流以 `tool_call`、`tool_call_update`、`agent_thought_chunk`、`usage_update`、`session/prompt`（mid-turn steer）、`turn_result` 或下一个 `turn_started` 为落定分隔符，运行中通过 `state: "interim"` 与 `poll --wait` 透出过程段；终态 `extractReplyFromJournal` 优先无损返回 `settledSegments` 的最后一段收尾正文（绕开 `acpx sessions show` 8,000 字符截断），仅在日志缺失正文块时单次调用 `sessions show --format json`（`maxBuffer: 32 MiB`）回退提取（跳过 `Thinking` / `ToolUse`）。若纯血该轮仅调用工具未输出任何 `Text` 块，返回 `reply: ""` 与 `emptyReply: true`。
- **唤醒清理契约**：在 `references/multica-relay.md` 明确规定：无论 `send` 还是 `poll` 返回任意终态（`completed` / `failed` / `cancelled` / `dead`），只要 `binding.wakeupId` 非空，传话筒须顺手清理该 `wakeup` 并执行 `relay.mjs set-wakeup --relay-id <id> --clear`；再次进入 `state: "running"` 且 `binding.wakeupId` 已非空时须先删旧再建新，防止双 wakeup 并发轮询。

### 3.2 超时分级与安全边界

- **分级超时与缓冲区**：
  - `acpx sessions ensure` 与 `acpx prompt --no-wait`：超时 `70_000 ms`（覆盖 `acpx` 60s 队列 owner 冷启动窗口）；
  - `acpx status`、`acpx sessions show`、`multica` CLI：超时 `15_000 ms`；
  - `acpx sessions show --format json`：`maxBuffer: 32 * 1024 * 1024`（32 MiB，防长会话溢出 Node 默认 1 MiB）。
- **无 shell 拼接**：全部外部命令使用 `execFileSync`，参数数组直传，严禁拼接 shell 字符串。
- **脱敏红线**：所有源码、文档、示例与测试夹具统一使用 `https://multica.example.com` 等通用占位，严禁写入内部/BOE 站点地址、Merlin 代理 URL 或私密凭据。

---

## 4. 关键取舍与被拒方案

| 议题 | 采用方案 | 被拒方案及原因 |
| --- | --- | --- |
| 对话单与 Trail 关联 | 对话单描述末尾写原生 `[ID](mention://issue/uuid)` 弱关联卡片 | 拒绝「`--multica-issue` 反向绑定」与「`parent_issue_id` 强挂」：前者污染纯血 CLI 且引入跨项目迁移/双认领竞态；后者仅支持单父，会与 `multica-issue-sync` 树冲突 |
| 脚本封装深度 | 独立零依赖薄脚本 `scripts/relay.mjs`（5 个确定性原语），保留原生 `acpx`/`multica` 透明直调 | 拒绝纯提示词手拼命令（存在 `limit=4` 卡死、思考文本泄露与 JSON 写坏）与全包黑盒脚本（丧失 `acpx steer`/`cancel`/`watch` 灵活性） |
| 完工判定信号 | 增量读 `stream.ndjson` 盯 `requestId` 的 `turn_result` + 完工后单次 `sessions show` | 拒绝 `sessions history --limit 4`（超过 2 轮卡死）、`messages.length >= baseline+2` 回退（多步工具中途早判）以及循环内反复 spawn `sessions show`（热路径 O(N) 放大） |
| 增量评论同步 | 复用 Multica Daemon 原生增量/合并评论提示 | 拒绝在绑定文件自建 `lastSeenCommentId` 游标，避免重复造轮子 |

---

## 5. 验证策略

1. **自动化系统级测试（`packages/cli/test/relay.test.mjs`，零业务代码 mock 钩子）**：
   - 构造隔离 `HOME` 与置于 `PATH` 首位的假 `acpx` / `multica` 可执行脚本，系统级验证：
     - `send` / `poll`：相对路径 `--file ./prompt.md` 按传话筒 CWD 解析而非业务仓 `--cwd`、连续 ≥ 4 轮对话完工、多步工具调用在 `turn_result` 写入前保持 `running`、日志轮转至 `.stream.1.ndjson` 时命中、只提取 `Text` 块 100% 剔除 `Thinking`/`ToolUse`（含 `steer` 后多段 `Agent` 消息）、`failed`/`cancelled` 与 `status` 返回 `dead`/`idle`/`no-session` 准确清 `pendingRequestId` 返回终态、引擎/`cwd` 锁拒绝篡改、原子写入绑定 JSON、`set-wakeup` 增删；
     - 多传话筒同入一 Issue（`issue-1-neon` vs `issue-1-codex`）绑定与会话完全隔离；
     - `context` 与 `link-trail`：`multica issue get --resolve-properties` 行数组解析（按名称与按 UUID）、有/无 `multica.json`、`isTrailIssue` 识别并跳过对任意已绑定 Trail 单写 `## Related Trails`、归档日期目录严格正则防后缀误匹配、跨 Workspace 跳过、未发布 Trail 跳过、首次追加与重复调用幂等去重、保留人工正文、并发 `--description-base-revision` 冲突非阻塞降级；
     - 校验 `pnpm build:skill` 产出的 `cli.mjs` 不包含任何 `relay` 模块代码且现有 `packages/cli` 全量测试零回归。
2. **构建、类型与 Token 预算门禁**：
   - `pnpm typecheck`、`pnpm build:skill`、`pnpm test`、`pnpm token-report`（确认主 `SKILL.md` 增量约 40–60 EN tokens，`.agents/skills/` 不含 `*.zh.md`）。
3. **真实 BOE `folio-test` 端到端黑盒验收**：
   - 在 BOE `folio-test` 空间配置 2 个传话筒（指向测试仓与不同引擎），真实验证：≥ 4 轮多轮对话与无思考泄露、双传话筒同入一 Issue 隔离、图片附件下载不污染业务仓 `git status`、推动新建/推进 Trail 后对话单描述自动出现原生 `IssueMentionCard` 弱关联卡片、超 180s 长任务挂 `wakeup` 静默 `checkin` 并自动回传、`acpx cancel` 取消任务。
