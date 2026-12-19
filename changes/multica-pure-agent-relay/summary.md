# 一屏决策摘要：Multica 传话筒接入纯血 Coding Agent 链路

## 核心机制

- **纯 Skill 指引 + 隔离薄脚本，纯血 `cli.mjs` 零改动**：以 `multica-issue-sync` 为基线（已设 `dependsOn`），在 `skills-src/spec-trail/` 新增按需加载的传话筒指引（`references/multica-relay.{md,zh.md}`，含「最新触发消息置顶原样透传、附件与历史/增量讨论置后分区并尽量保留原文」的措辞排版规范）、接入文档（`references/setup.{md,zh.md}`）及独立于 `cli.mjs` 的零依赖薄脚本（`relay.mjs`），并在主 `SKILL.md` 加精炼硬禁令（检测到 Multica 平台流程提示词注入时严禁走 SpecTrail 开发或改仓，仅允许只读问答）。
- **对话单与 Trail 彻底解耦，原生卡片弱关联**：对话承载 Issue 不反向绑定为 Trail、也不占 `parent_issue_id`，用户在任意项目均可发对话；纯血推进或新建相关 Trail 后，传话筒从对应 Trail 的 `*.json` 读取 `multica` 引用，幂等在当前对话单描述末尾轻量区块追加 Multica 原生 `[<identifier>](mention://issue/<uuid>)` 胶囊卡片（保留人工正文、支持点击/悬停/Peek 直达且一对多无上限）。若对话本身就在已绑定 Trail 单内，首轮透传关联 Trail 提示且不自引用。
- **多传话筒二维隔离 + 传话筒自主 `@` 路由**：不支持单会话切引擎；多引擎或不同场景通过多传话筒同入一 Issue 实现，会话键按 `issue-<issue_id>-<relay_id>`（Chat 同理）隔离绑定文件、`acpx` 会话、仓库外附件目录与 `wakeupId`。直接复用 Multica 原生增量评论上下文；纯血无感 Multica 多人/多 Agent 环境，回复是否 `@` 成员或 `mention://agent/<id>` 由传话筒结合现场自主判断（仅在明确转交/新任务时触发，无新任务时不回 `@` 防乒乓）。
- **薄脚本克制封装 + 稳妥长任务等待**：薄脚本仅封装 4 类确定性操作（读配置与绑定态 / 基于 `acpx sessions show --format json` 真实消息数判完工并纯提取 `Text` 剥离 `Thinking` / 原子更新绑定状态 / 幂等写入原生弱关联卡片），`acpx steer|cancel|status|watch` 与 `multica` CLI 均保留给传话筒透明直调；长任务采用默认 60s 短等 + `wakeup --every`（Issue 1m / Chat 10m）静默 `checkin`。

## 关键取舍与不做项

- **不做「对话单反向绑定 Trail / `--multica-issue`」**：免去纯血 CLI 改动、跨项目迁移与双认领竞态，让纯血 Agent 100% 无感 Multica。
- **不用 `parent_issue_id` 挂对话单**：`parent_issue_id` 仅支持单父，完整留给 `multica-issue-sync` 维护 `Topic ← Change ← 子 Change ← Spike` 树，避免冲突。
- **不做单会话切引擎、不自建评论游标、不管控平台侧非通用额外指令**：分别由多传话筒机制、Multica 原生增量评论与用户平台自由配置承载。
- **不引入脱离托管的后台常驻监听进程**：避免孤儿进程与重复唤醒竞态，优先稳妥。

## 风险、不可逆影响与恢复

- **对话单描述并发编辑风险**：弱关联追加统一携带 `--description-base-revision` 与 `--no-start`，仅增量追加末尾区块、失败时非阻塞跳过，不覆写人类编辑正文且不误触发重跑。
- **多传话筒同改同一工作区竞态**：同一 Issue 若人工同时让两个传话筒写同一份代码存在本地文件竞争（文档明确分工提示；只读评审 + 开发互不干扰，`.spectrail/docs/` 由 SpecTrail 锁保护）。
- **回退路径极简**：本 Change 不改 `cli.mjs` 核心与数据结构，回退仅需移除传话筒引用与对应 Skill 参考文档/薄脚本即可，零数据迁移成本。

## 待拍板项 / 关键假设

- 无阻塞决策项。请确认以上一屏决策摘要是否与预期一致；确认后我将进入技术方案设计（`technical.md`）与实施计划（`plan.md`），并在 `multica-issue-sync` 合入 `develop` 后启动正式开发与 BOE `folio-test` 端到端验证。
