# Multica 任务状态自动流转与协作同步

## 目标与背景

在 SpecTrail v2（`Topic` / `Change` / `Spike` 与 `discuss -> execute <-> accept -> archive` 四阶段模型 + `substage: "agent"`）下，让本地会话或外部纯血 Coding Agent 推进研发时，Multica 看板上的 Issue 状态、跨项目层级关系、正文摘要、OpenFolio 链接、关联 PR 以及黑盒验收报告能够**随现有 SpecTrail 生命周期命令自动保持一致**，且在 OpenFolio 工作台可直接跳转对应 Multica Issue。

本 Change 聚焦确定性自动状态流转、受管描述同步、PR 关联、附件上传与工作台链接展示；Multica 传话筒接入纯血 Agent 链路在独立 Change `multica-pure-agent-relay` 中推进，从 Multica 已有 Issue 反向认领绑定到新建 Trail 的能力留给后续专门 Change 设计。

## 范围、行为变更与 Non-Goals

### 新增与变更能力（当前 → 目标）

1. **文档仓 Multica 配置文件（新增 `.spectrail/docs/multica.json`）**
   - **当前**：SpecTrail 无 Multica 协作配置，所有命令均不与 Multica 交互。
   - **目标**：在独立文档仓根目录支持可选 `.spectrail/docs/multica.json`（不污染业务代码仓、各 worktree 自动同步，纳入 `doc publish` 白名单 scope 与 Schema 校验）：
     - 配置 Multica 站点/工作区标识（如 `workspaceId`/`workspaceSlug`、`serverUrl`/`webUrl`、可选 `profile`）、唯一绑定自定义属性名（`bindingProperty`）；
     - 分别为 `topic`、`change`、`spike` 配置**彼此独立的 Project ID**（校验三者互不相同；若未配置或某类未启用则按配置边界处理）；
     - 支持配置各类型优先同步的正文文档列表（如 `change` 默认 `["summary.md", "requirement.md"]`，`topic` 默认 `["overview.md"]`，`spike` 默认优先 `spike.json.summary` 再回退 `["notes.md"]`）；
     - 支持可选 `statusMap` 覆写默认状态 Key 映射表。
   - **静默跳过原则**：文档仓不存在 `multica.json` 时，所有 SpecTrail 命令完全静默跳过 Multica 逻辑，零额外外部进程调用。

2. **三类对象双写绑定与自动建单（`Topic` / `Change` / `Spike`）**
   - **当前**：`topic.json` / `change.json` / `spike.json` 不含外部任务引用，且 `packages/core` 与 OpenFolio Web 的 Schema 均为严格字段校验。
   - **目标**：
     - 三类状态 JSON 新增可选 `multica` 引用对象（记录 `id`、`identifier`、`url`），同时写入 Multica Issue 的 **Custom Property**（作为看板可见筛选字段与跨会话幂等防重兜底键）；
     - 同步时先读 `*.json` 中的 `multica.id`（免去每次列表检索）；若缺失则先按 Custom Property 在对应 Project/Workspace 查重，仍不存在时自动建单并回写 `*.json`；
     - **触发时机与原子提交**：统一在发布/终态检查点自动触发（`doc publish` 提交前、`change stage` 自动推送、`change archive`、`change cancel`、`topic archive/cancel`、`spike start/archive`、`status` 自动探测 PR 合入翻 `merged`），回写 `*.json` 与本次文档提交合并推送，不遗留额外脏文件。
     - **非阻塞降级**：`multica` CLI 未安装、未登录、网络异常、自定义状态 Key 不存在或接口报错时，仅输出清晰警告提示，**绝不阻断**文档发布、阶段推进、归档或代码交付。

3. **跨项目父子挂靠与依赖同步**
   - **当前**：SpecTrail 的 `Topic ← Change ← 子 Change`、`Change/Topic ← Spike` 与 `Change.dependsOn` 仅存在于文档仓 JSON。
   - **目标**：按 SpecTrail 真实树跨 Project 挂靠 Multica `parent_issue_id`（创建或更新子 Issue 时始终显式传入子对象自己的 `--project` 与父对象 Issue 的 `--parent`，避免被 Multica 默认继承父 Project）：
     - 顶层 `Change` 若有 `topic` → `parent` 指向该 Topic Issue；
     - 子 `Change` → `parent` 指向父 Change Issue（支持多级递归）；
     - `Spike` 若关联 `change` → `parent` 指向该 Change Issue；否则若关联 `topic` → 指向该 Topic Issue；独立 Spike 无 `parent`；
     - `Change.dependsOn` → 同步维护 Multica `--blocked-by`（改挂或清空父项/依赖时增量同步）。
     - 若父对象尚无 Multica Issue，同步子对象前先补齐父对象 Issue 或在父对象未同步时降级跳过挂靠并告警。

4. **约定工作流状态映射与 `setup` 接入示例**
   - **当前**：[setup.md](file:///home/tiger/workspace/open-folio/skills-src/spec-trail/references/setup.md) / [setup.zh.md](file:///home/tiger/workspace/open-folio/skills-src/spec-trail/references/setup.zh.md) 仅涵盖文档仓、Git Hooks 与 GitHub CI 接入。
   - **目标**：
     - 在 `setup.md` / `setup.zh.md` 中提供完整的 Multica 独立工作流创建（使用 `workflow create` 内联 `new_status`，**绝不改动内置 `Default` 工作流**）、项目绑定（`multica project workflow set ...`）、中文展示名/描述更新（`multica issue-status update ...`）与原生看板标签创建（`multica label create ...`）配置示例；
     - 日常同步**不执行**前置工作流巡检，直接按目标 status key 更新（所有状态/属性更新一律带 `--no-start` 防误触发平台 Agent），目标状态缺失或被拒时输出异常警告；
     - 默认状态映射（4 个自定义 Change 状态 + 2 个原生看板标签）：
       - **Change 项目工作流**（看板列序）：
         1. `discuss`（`active` + `discuss`：讨论中）
         2. `execute`（`active` + `execute`：开发中）
         3. `accept`（`active` + `accept`：待人工验收）
         4. `pending_merge`（`archived`：已归档待合入 PR）
         5. `done`（`merged`：已合入交付，天然兼容 Multica PR 自动合入流转）
         6. `cancelled`（`cancelled`：已取消留存归档）
       - **Change 原生看板标签（`projects.change.agentLabelId` / `blockedLabelId`，可选）**：
         - `Agent Working`（`#8b5cf6`）：`status === "active" && substage === "agent"` 时自动挂载，否则移除；
         - `疑似阻塞`（`#ef4444`）：`status === "active" && stage === "execute" && substage !== "agent"` 时自动挂载，否则移除；
         - 不触碰人类手动添加的其他标签。
       - **Topic 项目工作流**：`active -> in_progress`、`archived -> done`、`cancelled -> cancelled`；
       - **Spike 项目工作流**：`active -> in_progress`、`settled -> done`、`dropped -> cancelled`；
       - **彻底删除（`cancel --mode delete`）**：同步调用 `multica issue delete --yes` 删除对应 Multica Issue。

5. **受管描述区块、多 PR 关联与 `acceptance.html` 附件同步**
   - **受管描述更新**：以 TipTap 富文本编辑器可完整保留的标准 Markdown 边界（`## SpecTrail` 起至 `*Managed by SpecTrail*` 止）局部更新 Issue 描述，保留人类在区块外编写的正文；区块内容包含 OpenFolio 分享链接、分支、关联 PR 列表，以及按可配优先顺序命中的文档摘要（`Change` 默认 `["summary.md", "requirement.md"]`，均缺失时仅展示元信息与链接）。
   - **PR 关联**：
     - `Change` 登记或更新 `pr` 后自动幂等调用 `multica issue pull-requests link`，沿用工作区默认 PR 合入联动；
     - `Topic` 启用专属分支产生多个批次 PR（`topic.json.prs`）时，逐个幂等关联到 Topic Issue，且建 Topic Issue 时固定传 `--pr-auto-complete off`，避免合并前期批次 PR 提前将未达里程碑的 Topic 翻为 `done`。
   - **验收报告同步**：
     - 不将 `acceptance.md` 全文灌入描述；
     - 当 Trail 存在 `acceptance.html` 时，在受管描述中附带 `acceptance.html` 的 OpenFolio 直达分享链接（复用 `share link --doc acceptance.html`），**并**将 `acceptance.html` 原文件作为 Issue 附件上传；
     - 通过 Multica 原生 `issue metadata`（`spectrail_acceptance_sha` / `spectrail_acceptance_card`）记录 `acceptance.html` 内容哈希与已上传附件卡片实现幂等防重复上传（内容不变时不重复上传、原位保留附件卡片，仅内容更新如 `re-verify` 后重新上传替换）；若检测到 HTML 内含本地相对路径资源引用，同步输出提示建议通过 OpenFolio 链接查看完整配图，不改写 HTML 内容。

6. **OpenFolio 工作台兼容与链接展示**
   - **当前**：`apps/web/src/server/schema.ts` 严格校验 `topic.json` / `change.json` / `spike.json` 且不展示外部 Issue 链接。
   - **目标**：同步更新 Web 端类型与 Zod Schema 放行 `multica` 字段，并在 OpenFolio Trail 详情页头部展示可点击的 Multica Issue 跳转链接（显示 `identifier` 如 `MUL-123`）。

### Explicit Non-Goals（明确不做）

- **不新增顶层 CLI 子命令**：不增加 `cli multica ...`、不做 `comment` / `comments` 封装、不做本地 `handoff` 派发平台智能体命令。
- **不做从 Multica 已有 Issue 反向认领绑定**：由用户在 Multica 看板先建单再通过传话筒触发新建 Change 的认领机制（如 `--multica-issue` 或上下文自动认领）留给后续专门 Change 设计。
- **不做多任务平台通用抽象**：不做 `tracker.json` / Jira / Linear 通用适配框架；代码侧收敛在 `packages/core/src/multica/` 独立薄层，主流程只调用轻量钩子，下游 fork 按需替换该模块即可。
- **不做 `acceptance.html` 本地资源 base64 内联改写**：直接上传原文件，依赖对象存储外链（`mediaStorage`）与 OpenFolio 直达链接兜底。
- **不把 `acceptance.md` 全文同步到 Issue 详情**。
- **日常同步不做前置工作流配置巡检**：不每次拉取工作区状态目录校验，直接发送目标 status key，失败再告警。

## 技术可行性与实现思路

- **外部原语已核实可用**：
  - `multica` CLI 原生提供 `issue create / update / get / list / status / delete / edit-description / pull-requests link`、`issue-status create`、`workflow create`、`project workflow set`，以及全局 `--profile / --server-url / --workspace-id` 参数；
  - 已查核 `multica-ai/multica` 后端源码确认：同一 Workspace 内允许跨 Project 挂靠 `parent_issue_id`（显式传 `--project` 即可保留子对象所属项目与工作流），且单 Issue 原生多对多支持关联多个 PR；
  - 已查核 `multica-ai/multica` 前端预览源码确认：HTML 附件以 `<iframe srcDoc sandbox="allow-scripts">` 渲染，Oat UI CDN 与 R2 公开 HTTPS 媒体可正常显示，本地相对路径资源不可加载（因此需保留 OpenFolio 直达链接兜底）。
- **核心架构分层**：
  - `packages/core/src/multica/` 独立薄层封装：配置读取与校验（`multica.json`）、`multica` CLI 子进程调用器（支持超时与干净错误分类）、Issue 幂等查找/建单/跨项目父子与 `blocked-by` 维护、受管描述区块拼接与局部替换（含 `acceptance.html` 内容哈希比对与原位附件更新）、PR 幂等关联与删除清理；
  - `packages/core/src/schema.ts`、`scope.ts`、`publish.ts` 扩展：允许 `topic.json` / `change.json` / `spike.json` 的可选 `multica` 字段，新增 `multica` 根配置文件白名单 scope；
  - 生命周期挂载点：`doc publish`（在校验通过后、提交前执行同步并将新绑定回写 `*.json` 一并提交）、`change stage`（自动推送路径）、`change archive`、`change cancel`、`change rename`（同步更新标题/受管链接与 Custom Property）、`topic archive / cancel`、`spike start / archive`、`status`（自动翻 `merged` 后补同步 `done`）；
  - `apps/web/` 更新 Trail Schema 与详情页头部 Multica 链接徽章；
  - `skills-src/spec-trail/references/setup.{md,zh.md}` 补充 Multica 工作流与 `multica.json` 接入示例，同步执行 `pnpm build:skill` 与 `pnpm token-report`。
- **关键约束与成本控制**：
  - 所有 Multica 变更均使用 `--no-start`（除 `issue create` 本身无该参数，需在 `setup` 工作流示例中说明初始状态不配置自动派发 handoff），避免与 `multica-pure-agent-relay` 互相循环唤醒；
  - 保持零新增重型第三方依赖，确保打包后的 `.agents/skills/spec-trail/cli.mjs` 体积精简可审计。

## 需求澄清关键决策记录

| 决策项 | 最终选择 | 核心依据 |
| --- | --- | --- |
| 协作能力与 CLI 命令面 | 零新增顶层 CLI 子命令；不做 `comment`/`comments` 与本地 `handoff` | 传话筒（`multica-pure-agent-relay`）已承载对话回传，避免重包装与重复评论 |
| 同步对象与项目隔离 | `Topic` / `Change` / `Spike` 全同步，各自配置独立 `projectId`（禁止相同） | 三类对象工作流与看板视角不同，分项目更清晰 |
| 跨项目父子挂靠 | 完整映射 SpecTrail 树（`Topic <- Change <- 子 Change`、`Change/Topic <- Spike`）+ `dependsOn -> blocked-by` | 已核实 Multica 原生支持同 Workspace 跨 Project 父子挂靠 |
| 绑定机制 | 双写：Multica Custom Property + Trail `*.json` `multica` 字段 | 减少日常同步检索开销、提供跨会话幂等防重，同时让 OpenFolio 直接展示链接 |
| 触发时机与事务 | 在发布/终态检查点触发，建单回写 `*.json` 随本次发布同一次提交推送 | 纯本地未发布草稿不污染看板，且文档仓不出现发布后二次变脏 |
| 已有 Issue 认领 | 移出本 Change，交由后续专门 Change 设计 | 聚焦当前正向自动同步闭环，避免范围蔓延 |
| 工作流与状态 Key | `setup` 使用内联 `new_status` 创建独立工作流（不修改内置 `Default`）；Change 仅保留 4 个自定义状态（`discuss`/`execute`/`accept`/`pending_merge`）加内置 `done`/`cancelled`，并用原生看板标签 `Agent Working` 标记 `substage: "agent"`、`疑似阻塞` 标记非 `agent` 的 `execute`；日常不做前置巡检 | 看板列精简清晰、卡片默认直接露出标签 Chip，不污染系统默认工作流 |
| `cancel --mode delete` | 直接删除对应 Multica Issue（`issue delete`） | 与 SpecTrail 彻底删除语义一致，不留垃圾单 |
| 正文摘要与兜底 | 在 `multica.json` 可配优先同步文件列表（`Change` 默认 `["summary.md", "requirement.md"]`），全缺失走元信息兜底 | 兼顾讨论初期无 `summary.md` 与定稿后精炼摘要的场景 |
| 验收报告同步 | 不同步 `acceptance.md` 全文；受管描述放 `acceptance.html` OpenFolio 直达链接 + 原文件上传为 Multica 附件（哈希防重、不做本地资源 base64 内联，含相对路径时输出提示） | 满足看板直开预览与完整兜底，同时避免附件堆积与 HTML 改写风险 |
| OpenFolio 工作台范围 | 同步更新 Web Schema 并在 Trail 详情页展示 Multica 跳转链接 | 一次闭环，避免新字段触发 Web `.strict()` 校验报错 |

## 验收标准

### 正常主流程

1. **未配置静默跳过**：前置条件：文档仓无 `multica.json` → 动作：执行 `doc publish` / `change stage` / `change archive` / `change cancel` / `status` → 预期：行为与现有版本完全一致，不调用 `multica` CLI，无任何 Multica 提示或警告。
2. **配置校验**：前置条件：编写 `.spectrail/docs/multica.json` 且 `topic`、`change`、`spike` 中任意两项使用了相同 `projectId` → 动作：执行 `doc publish --scope multica -m "..."` → 预期：发布被 Schema 校验拦截并明确报错指出三类项目 ID 必须互不相同。
3. **自动建单与双写绑定**：前置条件：已配置有效 `multica.json` 且新建活跃 Change（尚无 `multica` 字段，存在 `requirement.md` 但无 `summary.md`）→ 动作：执行 `cli doc publish -m "..."` → 预期：自动在 `change` 项目创建 Issue（状态 `discuss`，写入绑定 Custom Property，受管描述区块使用 `requirement.md` 兜底并附 OpenFolio 链接），将 `multica: { id, identifier, url }` 写回 `change.json` 并随本次 `doc publish` 单次提交推送，发布后文档仓保持干净。
4. **文档优先级切换与人类正文保护**：前置条件：上述 Issue 描述在受管区块外有人工编辑文字，Trail 中新增 `summary.md` → 动作：执行 `cli doc publish -m "..."` → 预期：受管区块切换为同步 `summary.md`，区块外人工编辑文字原样保留，未重复建单。
5. **跨项目父子挂靠与依赖**：前置条件：存在活跃 `Topic`、归属该 Topic 的父/子 `Change`（含 `dependsOn`）及关联 `Spike` → 动作：依次发布 → 预期：三类 Issue 分别落在各自独立 Project；顶层 Change 的 `parent` 指向 Topic Issue，子 Change 的 `parent` 指向父 Change Issue，Spike 的 `parent` 指向所属 Change/Topic Issue，`dependsOn` 同步为 Multica `blocked-by`。
6. **状态流转与原生标签**：前置条件：已绑定 Change（配置 `agentLabelId` 与 `blockedLabelId`，且预挂个人工标签）依次执行 `change stage --to discuss --substage agent` → `change stage --to execute --substage agent` → `change stage --substage none` → `change stage --to accept --substage agent` → `change stage --substage none` → `change archive` → PR 合入后执行 `cli status` → 预期：Multica Issue 状态与受管标签依次为 `discuss`+`Agent Working` → `execute`+`Agent Working` → `execute`+`疑似阻塞` → `accept`+`Agent Working` → `accept`（无受管标签） → `pending_merge`（无受管标签） → `done`（无受管标签），人工标签全程保留，所有更新均带 `--no-start`。
7. **PR 多对多关联与 Topic 保护**：前置条件：活跃 Change 登记 `pr`，含专属分支的活跃 Topic 登记 2 个批次 PR → 动作：执行发布同步 → 预期：Change Issue 关联其 PR；Topic Issue 建单带 `--pr-auto-complete off` 且两个批次 PR 均成功幂等关联，不因前序 PR 合入提前标 `done`。
8. **`acceptance.html` 附件幂等同步**：前置条件：Change Trail 新增 `acceptance.html` → 动作：首次 `doc publish` → 预期：上传 `acceptance.html` 附件并在受管描述保留 OpenFolio 直达链接与哈希注释；再次无改动 `doc publish` → 预期：跳过附件上传，不新增重复附件；修改 `acceptance.html` 后再次 `doc publish` → 预期：重新上传并原位更新受管区块中的附件卡片；若 HTML 含本地相对路径引用则输出提示。
9. **取消与彻底删除联动**：前置条件：两个已绑定 Change 分别执行 `change cancel --mode keep --reason "..."`（并发布）与 `change cancel --mode delete` → 预期：`keep` 将 Issue 状态更新为 `cancelled`；`delete` 调用 `multica issue delete` 删除对应 Issue。
10. **OpenFolio Web 兼容与展示**：前置条件：文档仓存在含 `multica` 字段的 `topic.json` / `change.json` / `spike.json` → 动作：在 OpenFolio Web 加载工作台并打开对应 Trail 详情页 → 预期：不报 Schema 校验错误，详情页头部渲染可点击的 Multica 链接（新标签页直达对应 Issue）。

### 失败降级与负向约束

- **非阻塞降级**：`multica` 命令不存在、鉴权失效、网络超时或目标工作流缺少约定状态 Key 时，所有 SpecTrail 写命令均正常完成 Git/文档仓交付，仅在输出中打印清晰告警原因（退出码仍为 0）。
- **负向约束 1**：不得新增任何顶层 `cli multica ...` 子命令。
- **负向约束 2**：任何状态或属性更新调用不得在未传 `--no-start` 时触发 Multica Agent 自动运行。
- **负向约束 3**：不得改写受管区块之外由人类编写的 Issue 描述内容，不得把 `acceptance.md` 全文同步到 Issue 描述。
- **负向约束 4**：不得在代码、文档、Specs、Trail 或日志中写入任何本机代理 URL 或私密凭据。

## 依据、核查记录与外部参考

- **已核实外部源码**（核查日期：2026-12-18，公开仓库 `multica-ai/multica`）：
  - `server/internal/service/issue.go` & `server/internal/handler/issue.go`：确认同一 Workspace 下支持跨 Project 挂靠 `parent_issue_id`（显式传 `--project` 保留子对象项目与工作流，未传则继承父项目）；确认 `IssueResponse` 返回 `id`/`identifier` 而非完整 Web URL。
  - `server/pkg/db/queries/github.sql`：确认 `issue_pull_request` / `issue_vcs_pull_request` 为多对多关联，单 Issue 原生支持绑定多个 PR。
  - `packages/views/editor/code-block-iframe.tsx` & `html-preview-body.tsx`：确认 HTML 附件采用 `<iframe srcDoc sandbox="allow-scripts">` 渲染，公开 HTTPS 外链可正常显示、本地相对路径资源不可加载。
  - `apps/web/app/[workspaceSlug]/(dashboard)/issues/[id]`：确认前端 Issue 详情页 URL 结构。
- **已核实本机 CLI 能力**（核查日期：2026-12-18，`multica 0.1.44`）：确认 `issue create/update/status/delete/edit-description/pull-requests link`、`issue-status create`、`workflow create --steps-file`、`project workflow set` 及 `--no-start`、`--pr-auto-complete`、`--attachment` 参数契约。
- **关联变更边界**：[multica-pure-agent-relay/requirement.md](../multica-pure-agent-relay/requirement.md) 负责 Multica 传话筒接入纯血 Agent 链路，与本 Change 职责解耦。
