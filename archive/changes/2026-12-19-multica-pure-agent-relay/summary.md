# 一屏决策摘要：Multica 传话筒接入纯血 Coding Agent 链路

## 核心机制

- **纯 Skill 指引 + 隔离薄脚本，纯血 `cli.mjs` 零改动**：以已合入的 `multica-issue-sync` 为基线，在 `skills-src/spec-trail/` 新增按需加载的传话筒指引（`references/multica-relay.{md,zh.md}`，含「最新触发消息置顶原样透传、附件与历史/增量讨论置后分区并尽量保留原文」措辞规范）、接入文档（`references/setup.{md,zh.md}`）及独立 esbuild 打包的零依赖薄脚本（`scripts/relay.mjs`，复用了核心的只读 `readMulticaConfig` 与 `updateMulticaIssueDescription`），主 `SKILL.md` 仅新增精炼硬禁令（约 40–55 EN tokens）。
- **对话单与 Trail 彻底解耦，原生卡片弱关联**：对话单不绑定 Trail、不占 `parent_issue_id`；传话筒语义识别本轮新建或实质推进的关联 Trail 后，由 `relay.mjs link-trail` 读对应 `*.json.multica` 并以 `--resolve-properties` 排除已绑定 Trail 单，幂等在对话单描述末尾 `## Related Trails` 追加 Multica 原生 `[<identifier>](mention://issue/<uuid>)` 胶囊卡片（支持点击/悬停/Peek 直达，带 `--description-base-revision` + `--no-start` 保留人工正文）。
- **精准完工、过程段透出与收尾正文提取**：`relay.mjs` 支持 `--relay-id` 从 `.multica/daemon_task_context.json`（兜底 `.managed_env.json`）自动推导会话键与 `--issue`；通过 `acpx prompt --no-wait --format json` 拿精确 `requestId`，默认短等 `900s`（15 分钟），以统一增量状态机读取 `stream.ndjson`（含 `.stream.1.ndjson` 轮转）监控 `turn_result` 与过程段（`state: "interim"`、`poll --wait 900` 原地续等），完工后从 `agent_message_chunk` 提取最后一段收尾正文（绕开 `sessions show` 8,000 字截断，100% 剥离 `Thinking`/`ToolUse`）。超时转后台时 **Issue 静默挂 `wakeup --every 3m`** 并由 `relay.mjs poll` 程序化按 `3m → 3m → 5m → 5m → 10m*N` 阶梯退避（绝不借用宿主 `~/.multica` 个人 profile 凭据）；Chat 挂 `--every 10m --expires-in 16h`；显式 Multica 平台操作允许传话筒直接用 `multica` CLI 执行。
- **多传话筒二维隔离 + 传话筒自主 `@` 路由**：会话键按 `issue-<issue_id>-<relay_id>`（Chat 同理）隔离绑定 JSON（锁定 `agent`/`cwd` 不可切换）、`acpx` 会话、仓库外附件目录与 `wakeupId`。复用 Multica 原生增量评论上下文，是否 `@` 成员或 `mention://agent/<id>` 由传话筒结合现场自主判断，并在终态自动清理遗留 `wakeup`。

## 关键取舍与不做项

- **不做对话单反向绑定 / `parent_issue_id` 强挂**：零修改 `cli.mjs` 与 `sync.ts`，纯血 Agent 100% 无感 Multica，不与 `multica-issue-sync` 跨项目父子树冲突。
- **不做单会话切引擎、不保留猜测性 `messages.length` 回退、不自建评论游标**：多引擎由多传话筒承载，完工判定以 `turn_result` 为唯一权威信号，增量评论直接复用 Multica 原生机制。
- **不管控平台侧非通用场景指令、不引入脱离托管的后台常驻监听进程**：保持脚本薄且透明，`acpx steer|cancel|status|watch` 与 `multica` CLI 均留给传话筒直调。

## 风险、不可逆影响与恢复

- **对话单描述并发编辑风险**：弱关联追加统一携带 `--description-base-revision` 与 `--no-start`，冲突时非阻塞返回告警，不覆写人工正文且不阻断回复。
- **多传话筒同改同一工作区竞态**：同一 Issue 若人工同时让两个传话筒改写同一份代码存在文件竞态（文档明确分工提醒；只读评审 + 开发互不干扰，`.spectrail/docs/` 由 CLI 锁保护）。
- **回退路径极简**：零改动 `cli.mjs` 与既有数据结构，回退仅需移除 Skill 文档与独立 `scripts/relay.mjs`。

## 待拍板项 / 关键假设

- 无阻塞决策项（独立设计评审已通过全部 7 项契约修正，结论为 `Human review not needed`）。直接切出独立 worktree 启动实施与测试。
