# Multica 传话筒接入纯血 Coding Agent 链路

## 目标与背景

在 Multica 标准远程仓库模式下，平台启动 Agent 时的初始工作目录为空隔离目录且会注入平台流程提示词与受管运行环境，导致无法直接以本地业务代码仓根目录为 `cwd` 启动原生「纯血」Coding Agent（如 Antigravity、Codex、Claude Code 等）并完整加载仓内 `AGENTS.md`、`.agents/skills/`、插件与本地配置。

本 Change 以 `multica-issue-sync` 合入为基线，在开源版 `spec-trail` Skill 中沉淀「Multica 轻量传话筒 Agent → `acpx`（ACP 协议）→ 本机纯血 Coding Agent」的标准化协作指引与极简传话筒专用薄脚本，做到：
- 用户在 Multica 任意项目的 Issue 或 Chat 中，可像直接与本机纯血 Coding Agent 对话一样推进 SpecTrail 研发；
- 纯血 Agent 与 SpecTrail `cli.mjs` 保持 100% 无感与零改动，不新增任何面向纯血 Agent 的 CLI 命令；
- 支持多个传话筒同入一个 Issue 协同工作（用于控制不同纯血引擎或由用户在平台自定义场景指令）；
- 传话筒在对话承载 Issue 中自动以 Multica 原生 Issue 引用卡片弱关联推进中的 Trail Issue，方便一键跳转查看实时阶段。

## 范围、行为变更与 Non-Goals

### 新增与变更能力（当前 → 目标）

1. **SpecTrail 主 Skill 兜底硬禁令（`skills-src/spec-trail/SKILL.{md,zh.md}`）**
   - **当前**：`SKILL.md` 无 Multica 平台运行态拦截规则，受管环境下的 Agent 容易误接开发任务或在空目录误跑 SpecTrail 流程。
   - **目标**：在 `SKILL.md` / `SKILL.zh.md` 显眼位置新增精炼硬约束（严控 token 增量，约 40–60 EN tokens）：一旦检测到当前会话系统提示词注入了 Multica 平台流程协作引导，**绝对禁止**走 SpecTrail 研发流程、**绝对禁止**承接代码仓或文档仓变更任务，仅允许配合纯只读问答（研发诉求须由传话筒转派纯血 Agent）。

2. **传话筒核心协作指引（新增 `skills-src/spec-trail/references/multica-relay.{md,zh.md}`）**
   - **当前**：无标准化开源传话筒指引，平台侧需手工维护大段易出错的提示词。
   - **目标**：在按需加载的 `references/` 下维护中英双语传话筒指引（常规本地 SpecTrail 会话零 token 负担），Multica 平台上的传话筒 Agent 指令只需极简 3–5 行引用该文件路径并声明本地 `cwd`、固定 `acpx` 引擎与 `relay_id`（用户可按需在平台自行叠加非通用场景指令）。指引覆盖：
     - **透明「嘴替」定位、显式平台直连、人话提纯与传话排版措辞**：
       - 默认 100% 透传用户原话给唯一绑定的纯血 Agent 并原样输出其正式回复（不抢答、不自我介绍、不套传话壳子）；仅 4 类非研发场景由传话筒直接处理（其中**显式 Multica 平台操作**——如 Issue 增删改查、状态/标签/指派、子单、Workspace Docs、成员/项目查询、提醒等——可直接用 `multica` CLI 执行并回报，若同消息夹杂研发/读仓/通用问答诉求仍将研发部分转交纯血）；发活前剔除 Multica 系统规则、回复模板与平台噪音；
       - **传话措辞与排版结构**：
         1. **最新触发消息放最开头原样透传**（不套「用户问：……」第三人称壳子；若无附件/引用/补充背景，整个 prompt 就是原始消息本身）；
         2. **其余补充信息放后半段，且尽量保留原文**（避免轻模型过度转述导致代码、报错、数字失真），仅在确有对应内容时用简洁分区按需附加，无则整段省略：如「附件（本机绝对路径清单）」「期间新增或引用的历史讨论/描述片段（保留原话与发言人区分，仅在极长时节选）」；
       - 充分利用 Multica 原生提供的未读/合并评论增量与引用提示，在用户引用历史评论、Issue 描述或附件时按需用 `multica` CLI 回读；附件统一下载到业务仓外的本机目录（如 `~/.acpx/multica-attachments/<sessionKey>/`）避免污染业务仓 `git status`。
     - **严格 1:1 绑定与多传话筒共存（不支持单会话切引擎）**：
       - 会话键按二维维度隔离：`issue-<issue_id>-<relay_id>` / `chat-<chat_id>-<relay_id>`，持久化到 `~/.acpx/multica-bindings/<sessionKey>.json`（不受 Multica 工作区 GC 影响）；
       - 同一 Issue 拉入多个传话筒（如不同纯血引擎）时，绑定文件、`acpx` 会话、附件目录与 `wakeupId` 彻底隔离互不覆盖；单个会话终生锁定其固定引擎，不提供切引擎机制。
     - **传话筒自主判断 `@` 路由与防乒乓**：
       - 纯血 Agent 不感知 Multica 多人/多 Agent 环境（对其而言始终是同一对话者），回复是否需要 `@` 人类成员或其他 Agent（含是否使用 `[@Name](mention://agent/<id>)` 触发唤醒）由**传话筒**结合 Multica 现场自主判断；
       - 防乒乓护栏：仅在确有明确转交任务或用户要求拉人时才使用 `mention://agent/<id>`，避免纯致谢/引用观点式 `@` 触发无谓运行；若本轮触发源为其他 Agent 且无明确新任务，直接静默结束不回 `@`。
     - **对话单与 Trail 的非侵入弱关联（仅 Issue 会话且存在 `.spectrail/docs/multica.json`）**：
       - 对话承载 Issue 本身**不绑定**为 Trail（用户在任意项目均可发起对话，`multica-issue-sync` 照常把正式 `Topic`/`Change`/`Spike` 建到各自配置项目与工作流中）；
       - 若当前对话本身就在 `multica-issue-sync` 已创建的 Trail Issue 内（`bindingProperty` 非空），跳过自引用；
       - 否则，每轮纯血回复后，传话筒语义识别本轮**新建或实质推进**且与当前任务相关的 Trail（过滤仅只读参考的历史提及），读取对应 Trail `*.json` 中的 `multica: { id, identifier }`，幂等在当前对话 Issue 描述末尾轻量区块追加 Multica 原生引用卡片 `- [<identifier>](mention://issue/<id>)`（带 `--description-base-revision` 与 `--no-start`，保留人类正文，不占用 `parent_issue_id`，支持单对话弱关联任意多个 Trail，且支持点击/悬停/Shift+Click Peek 实时查看状态）。
     - **长任务等待、过程段透出、唤醒与原生 `acpx` 直调逃生口**：
       - 常规发活走短等窗口（默认 `900s` / 15 分钟，可参数覆写）；运行中若吐出已落定过程段（`interimReply`），通过 `state: "interim"` 与 `poll --wait 900` 在同回合原地续等（不刷评论区）；超时未完确认进程 `alive` 后挂 Multica `wakeup --every`（Issue 初始 `3m` 并由 `relay.mjs poll` 程序化按 `3m → 3m → 5m → 5m → 10m*N` 阶梯退避，且 **Issue 交接时静默不发「后台执行中」评论**；Chat 维持 `--every 10m --expires-in 16h` 共 96 次以规避 100 次上限），并在后续巡检中通过静默 `checkin` 持续等待，终态时仅输出最后一段收尾正文（`reply`），绝不擅自杀死仍在正常推进的纯血会话；异常退出（`dead`）立即报错；
       - 明确记录原生 `acpx`（`steer`、`cancel`、`status`、`sessions show|watch|history`）与 `multica` CLI 命令用法，确保用户询问进度、纠偏、强停或排障时传话筒可直接透明操作底层 ACP。

3. **传话筒专用薄脚本（隔离于 `cli.mjs`）**
   - **当前**：原实测方案靠轻模型手拼 `acpx sessions history --limit 4`（超过 2 轮 `count` 恒为 4 导致完工判定卡死）、肉眼截断 `sessions read` 中的英文 `Thinking` 与 `[tool:...]`、手工维护绑定 JSON，容错差。
   - **目标**：在 `spec-trail` Skill 分发目录中提供独立零依赖薄脚本（`scripts/relay.mjs`，不进入 `cli.mjs` 命令面、纯血 Agent 无需感知），仅封装 5 个高确定性原语、绝不过度封装（均支持 `--relay-id` 从 `.multica/daemon_task_context.json` / `.managed_env.json` 自动推导会话键与 `--issue`，失败时显式报错并允许回退 `--key`/`--issue`）：
     - `context`：读取 `<cwd>/.spectrail/docs/multica.json`（若存在）、当前 `sessionKey` 绑定 JSON，以及（Issue 场景）当前 Issue 的 `bindingProperty` 绑定态；
     - `send` / `poll`：基于 `acpx prompt --no-wait --format json` 获取精确 `requestId`，以统一增量状态机读取 `stream.ndjson`（含 `.stream.1.ndjson` 轮转）精准判定 `turn_result` 与过程段（`state: "interim"`、`poll --wait` 原地续等），完工后从 `agent_message_chunk` 提取最后一段收尾正文（绕开 `sessions show` 的 8,000 字截断，100% 剥离 `Thinking` / `ToolUse`），并在唤醒 `poll`（`--wait 0`）中自动执行 Issue `wakeup` 阶梯退避；
     - `set-wakeup`：原子更新绑定 JSON 中的 `wakeupId`、`wakeupPollCount` 与 `wakeupEvery`，防止轻模型写坏 JSON；
     - `link-trail`：根据 Trail 标识读取对应 `.spectrail/docs/.../*.json` 中的 `multica` 引用（或远端 Custom Property 只读兜底），校验同 Workspace 后幂等向当前对话 Issue 描述末尾轻量区块追加 `[<identifier>](mention://issue/<id>)`（`--description-base-revision` + `--no-start`）。

4. **接入前置说明（`skills-src/spec-trail/references/setup.{md,zh.md}`）**
   - **当前**：`setup` 文档（经 `multica-issue-sync` 扩展后）包含文档仓、Git Hooks、CI 与 Multica 任务同步配置，尚未涵盖 `acpx` 与传话筒搭建。
   - **目标**：新增独立章节「可选：接入 Multica 传话筒（纯血 Agent 转发）」，说明安装与配置 `acpx`、对接目标纯血 Agent（如 `agy acp` / `codex` / `claude`）、推荐极简 DSH + `medium` 思考 + `bash-sandbox`（`timeoutMs: 960000` / `maxTimeoutMs: 1200000`）+ `DSH_AGENTS_HOME` 原生 `AGENTS.md` 软链注入（备注仅靠平台指令引用文件不够稳定），以及多传话筒按引擎分工的典型配法。

### Explicit Non-Goals（明确不做）

- **不改动 SpecTrail 纯血 CLI（`cli.mjs`）与 `packages/core/src/multica/sync.ts`**：不新增顶层 `cli` 命令，不给 `change create` / `topic create` / `spike start` 加 `--multica-issue`，不改动现有 `multica-issue-sync` 同步逻辑。
- **不将对话承载 Issue 反向绑定为 Trail，也不用 `parent_issue_id` 强挂对话单**：彻底避免与 SpecTrail 跨项目父子树（`Topic ← Change ← 子 Change ← Spike`）和项目工作流状态冲突。
- **不支持单传话筒会话中途切换引擎**：多引擎协同通过拉入多个对应引擎的传话筒实现。
- **不维护自定义 `lastSeenCommentId` 增量评论游标**：直接复用 Multica 平台原生的未读/合并评论增量机制。
- **不管控用户在 Multica 平台侧为单个传话筒追加的非通用场景指令**（含是否向首轮注入额外角色提示）。
- **不引入脱离托管的后台常驻监听进程**：长任务等待统一使用短等窗口 + Multica 原生 `wakeup` 静默 `checkin`。
- **不把任何内部/BOE 站点地址、Merlin 代理 URL 或私密凭据写入仓库代码、文档、Specs 或 Trail**。

## 技术可行性与实现思路

- **外部原语均已核实**：
  - `acpx 0.27.1` 原生支持 `sessions ensure`、`prompt --no-wait -f <file>`、`status --format json`、`cancel`、`steer` 及 `sessions show --format json`（返回完整 `messages[]` 真实长度，且将 `Agent.content` 结构化拆分为 `Thinking` / `ToolUse` / `Text`）；
  - `multica 0.1.44` 原生支持 `issue get / update --description-file --description-base-revision --no-start`、`issue comment list`、`chat history / thread`、`attachment download -o <dir>`、Issue `wakeup`（最小 `1m` + `checkin` + `delete`）与 Chat `wakeup`（最小 `10m` + `checkin` + `finish`）；
  - `multica` 源码已核实：描述中写入 `[<identifier>](mention://issue/<uuid>)` 经 TipTap `MentionSchema` 100% 往返保真，前端渲染为带实时状态图标、悬停预览、点击直跳与 Shift+Click 侧栏 Peek 的 `IssueMentionCard`；仅 `[@Name](mention://agent/<id>)` 语法会入队唤醒其他 Agent，纯文本 `@Name` 不触发；Multica Daemon 原生向每轮运行提供 `CoalescedCommentIDs` / `NewCommentsSince` 增量评论上下文。
- **实现与分发结构**：
  - 源码位于 `skills-src/spec-trail/`（`SKILL.{md,zh.md}`、`references/multica-relay.{md,zh.md}`、`references/setup.{md,zh.md}`）及独立薄脚本源码（由 `pnpm build:skill` 同步打包进 `.agents/skills/spec-trail/`，零新增外部依赖，保持单文件可审计）；
  - 通过 `pnpm token-report` 核查主 `SKILL.md` 增量严格受控；
  - 在 `multica-issue-sync` 合入 `develop` 后启动正式开发与测试，在 BOE `folio-test` 测试空间完成端到端真实验证。

## 需求澄清关键决策记录

| 决策项 | 最终选择 | 核心依据 |
| --- | --- | --- |
| 基线与归属 | 不建 Topic；声明 `dependsOn: ["multica-issue-sync"]`，等待其合入后启动执行 | 依赖 `multica.json` 与 `*.json.multica` 契约并避免 `SKILL.md`/`setup.md` 合并冲突 |
| 对话单与 Trail 关联方式 | 对话单不绑定 Trail、不占 `parent_issue_id`；传话筒语义识别后在对话单描述末尾用 Multica 原生 `[<identifier>](mention://issue/<uuid>)` 卡片弱关联 | 零 CLI/sync 改动、纯血 Agent 100% 无感、任意项目可发起对话、天然支持 1 对多且原生支持悬停/跳转/Peek |
| 引擎切换与多传话筒 | 单会话不支持切引擎；通过多传话筒同入一 Issue 控制不同引擎，采用二维会话键 `issue-<id>-<relay_id>` 隔离 | 彻底防止绑定文件/`acpx` 会话/`wakeupId`/附件目录串写，且保持单会话模型简单 |
| 传话措辞与排版 | 最新触发消息置顶原样透传（无第三人称包装），附件与历史/增量讨论按需置后分区且以保留原文为主，不额外附加「关联背景」样板段 | 让纯血 Agent 聚焦当下主诉求，避免样板噪音与轻模型过度改写失真 |
| 增量评论与平台自定义指令 | 不在脚本自建评论游标（直接依赖 Multica 原生增量评论传递）；不管控用户在平台侧为单传话筒配的非通用场景指令 | 核实 Multica Daemon 已原生投递增量评论，避免重复造轮子与过度设计 |
| `@` 路由与防乒乓 | 纯血无感 Multica 环境，回复是否 `@` 成员或 `mention://agent/<id>` 由传话筒结合现场自主判断；仅在有明确新任务/转交时触发其他 Agent，被他 Agent 无新任务触发时静默不回 `@` | 保持纯血心智模型纯粹（始终面对单一对话者），同时避免礼节性 `@` 引发传话筒间乒乓循环 |
| 脚本封装边界 | 独立零依赖薄脚本（与 `cli.mjs` 隔离），仅包 `context`/`send`/`poll`/`state`/`link-trail`；保留原生 `acpx` 与 `multica` 命令给传话筒透明直调 | 彻底修复 `sessions history --limit 4` 卡死与 `Thinking` 泄露，同时避免过度封装丧失 `steer`/`cancel`/`watch` 灵活性 |
| 长任务等待策略 | 默认 `900s`（15 分钟）短等窗口 + `poll --wait` 同回合透出过程段 + Multica 原生 `wakeup --every`（Issue 初始 `3m` 并由 `relay.mjs poll` 程序化按 `3m→3m→5m→5m→10m*N` 退避，交接静默不刷评；Chat `10m` / `16h` 守住 100 次上限）+ 静默 `checkin`，不拉后台常驻监听进程 | 零孤儿进程、零越权借用宿主 profile 凭据，兼顾短任务即时回执与长任务低空转 |

## 验收标准

### 正常主流程

1. **多轮会话与纯正文提取（修复 2 轮卡死与思考泄露）**：前置条件：在 BOE 测试空间配置传话筒指向本机测试仓与纯血引擎 → 动作：在同一 Issue 连续进行 ≥ 4 轮多轮对话（含纯血 Agent 调用工具与产生思考过程的轮次）→ 预期：第 3、4 轮均可正常判定完工（不因消息数超过 4 条卡死），返回给用户的评论仅为纯血正式回复正文，不含 `Thinking` 英文思考段或 `[tool:...]` 标签。
2. **多传话筒同入一 Issue 隔离**：前置条件：在 BOE 测试空间配置 2 个不同 `relay_id`（不同引擎）的传话筒，拉入同一个 Issue → 动作：依次 `@传话筒A` 与 `@传话筒B` 对话 → 预期：`~/.acpx/multica-bindings/` 下各自生成独立 `issue-<id>-<relay_id>.json` 与独立 `acpx` 会话，互不覆盖，回复分别来自对应纯血引擎。
3. **附件下载零仓库污染**：前置条件：用户在 Issue 评论上传图片并提问 → 动作：传话筒下载附件并转交纯血 Agent → 预期：纯血 Agent 正确识别图片内容作答，且下载文件落在业务仓外目录，业务仓 `git status` 保持干净。
4. **对话单弱关联 Trail 原生卡片**：前置条件：业务仓已配置 `.spectrail/docs/multica.json`，用户在任意非 SpecTrail 项目建对话单并 `@传话筒` 推动纯血 Agent 创建 1 个及以上 Trail（或实质推进已有 Trail）并 `doc publish` → 动作：纯血回复后传话筒识别关联 Trail 并登记 → 预期：对话单描述末尾轻量区块幂等追加 `- [<identifier>](mention://issue/<uuid>)`（重复轮次不重复追加，区块外人工正文完整保留），在 Multica UI 渲染为可点击/悬停的原生 Issue 卡片；若对话单本身已是绑定 Trail 单则跳过自引用。
5. **长任务挂 `wakeup`、阶梯退避与静默 `checkin`**：前置条件：给纯血 Agent 下发耗时超过短等窗口（如 > 900s）的任务 → 动作：触发发活并等待完工 → 预期：超时后脚本返回 `running`，传话筒确认 `alive` 后创建 `wakeup`（Issue 初始 `3m` 且静默不发评论；Chat `10m`/`16h` 简短告知已转后台）；执行期间每次巡检调用 `relay.mjs poll`（`--wait 0`）触发 Issue 程序化阶梯退避（`3m→3m→5m→5m→10m*N`）并静默 `checkin`，不刷屏且不杀死纯血进程；完工后自动清理/结束 `wakeup` 并仅原样输出纯血最后一段收尾正文。
6. **原生 `acpx` 控制与取消**：前置条件：纯血任务正在后台运行 → 动作：用户询问进度，随后要求停止 → 预期：询问进度时传话筒查询状态简短回报且不中断任务；要求停止时执行 `acpx cancel` 并清理 `wakeup` 后回报。
7. **SpecTrail 主 Skill 兜底禁令与构建校验**：前置条件：完成 `skills-src/spec-trail/` 修改 → 动作：运行 `pnpm build:skill`、`pnpm token-report`、`pnpm typecheck`、`pnpm test` → 预期：全部通过，`.agents/skills/spec-trail/` 不含 `*.zh.md`，主 `SKILL.md` 清晰包含 Multica 平台运行态禁令且 token 增量受控，薄脚本独立于 `cli.mjs`。

### 失败降级与负向约束

- **纯血异常退出告警**：纯血 `acpx` 进程处于 `dead` 时，脚本与传话筒立即汇报异常状态并清理对应 `wakeup`，不陷入无限轮询。
- **无 `multica.json` 静默降级**：目标业务仓未配置 `.spectrail/docs/multica.json` 或 Trail 尚未发布（无 `multica.id`）时，正常完成纯血转发，静默跳过弱关联登记，不报错阻断。
- **负向约束 1**：不得新增任何 SpecTrail 纯血 CLI 命令，不得修改 `packages/core/src/multica/sync.ts` 或破坏 `multica-issue-sync` 既有父子树。
- **负向约束 2**：传话筒绝不亲自读改业务仓/文档仓、绝不走 SpecTrail 研发流程、绝不擅自杀死仍在正常推进的长任务、绝不借用宿主机 `~/.multica` 个人 profile 凭据（显式 Multica 平台操作仅使用当轮合法受管环境与 `multica` CLI 执行）。
- **负向约束 3**：传话筒仅在确有明确转交/新任务时才通过 `mention://agent/<id>` 唤醒其他 Agent，被他 Agent 触发且无新任务时不得礼节性回 `@` 引发乒乓死循环。
- **负向约束 4**：仓库代码、文档、Specs、Trail 与测试日志中严禁出现任何内部/BOE 站点地址、Merlin 代理 URL 或私密凭据。

## 依据与外部参考

- **已核实前置基线**：[multica-issue-sync/technical.md](../multica-issue-sync/technical.md)（核查日期：2026-12-18，确认 `.spectrail/docs/multica.json` 与 `*.json.multica` 结构及 `sync.ts` 行为）。
- **已核实外部工具与源码**（核查日期：2026-12-18）：
  - 本机 `acpx 0.27.1`：确认 `sessions history --limit 4` 返回截断计数，而 `sessions show --format json` 返回完整 `messages[]` 与结构化 `Thinking`/`ToolUse`/`Text` 块；
  - 本机 `multica 0.1.44`：确认 Issue `wakeup`（最小 `1m` + `checkin` + `delete`）、Chat `wakeup`（最小 `10m` + `checkin` + `finish`）与 `issue update --description-base-revision --no-start` 契约；
  - `multica` 源码：`packages/views/editor/schema/mention.ts`、`packages/views/issues/components/issue-mention-card.tsx`（确认 `[<identifier>](mention://issue/<uuid>)` 原生卡片渲染与往返保真）；`server/internal/daemon/execenv/runtime_config_sections.go`（确认仅 `[@Name](mention://agent/<id>)` 触发唤醒）；`server/internal/daemon/prompt.go`（确认平台原生传递 `CoalescedCommentIDs` / `NewCommentsSince` 增量评论上下文）。
