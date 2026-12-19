# 验收结论：Multica 传话筒接入纯血 Coding Agent 链路

## 交付范围摘要

- **传话筒专用薄脚本（与 `cli.mjs` 彻底隔离）**：新增 `packages/cli/src/relay/`（`bindings.ts`、`acpx.ts`、`trails.ts`、`wakeup.ts`、`index.ts`），由 `scripts/build-skill.mjs` 独立打包为未混淆单文件 `.agents/skills/spec-trail/scripts/relay.mjs`（`71.0 KB`，零新增外部依赖，`.gitattributes` 标记 `linguist-generated=true`）；纯血 `cli.mjs`（`468.1 KB`）与 `packages/core/src/multica/sync.ts` 保持零改动。提供 5 个确定性原语：`context`、`send`、`poll`、`set-wakeup`、`link-trail`，支持 `--relay-id` 从 `.multica/daemon_task_context.json` / `.managed_env.json` 自动推导二维 `issue/chat-<id>-<relay_id>` 与 `--issue`（失败显式报错并提示回退 `--key`/`--issue`）、`(agent, cwd)` 锁定、`--file` 按传话筒 CWD 绝对化、默认 `900s` 短等窗口、统一增量 `JournalCursor` 状态机读取 `stream.ndjson` + `.stream.1.ndjson` 轮转、运行中 `state: "interim"` 与 `poll --wait` 同回合原地续等、基于 `agent_message_chunk` 提取最后一段无损收尾正文（绕开 `sessions show` 8,000 字截断，100% 剔除 `Thinking`/`ToolUse`）、Issue `wakeup` 程序化阶梯退避（`3m→3m→5m→5m→10m*N`，fail-open 且绝不借用宿主 `~/.multica` 个人 profile 凭据）、非 `alive` 状态防无限 `wakeup`、缺失日志诚实报错、以及基于 `--resolve-properties` 与远端 Custom Property 兜底的非侵入 `[<identifier>](mention://issue/<uuid>)` 原生卡片弱关联。
- **双语 Skill 指引、接入文档与 Specs 同步**：
  - `skills-src/spec-trail/SKILL.{md,zh.md}`：新增 Multica 受管环境硬禁令（检测到 Multica 平台流程提示词注入时禁止走 SpecTrail 开发或改仓，仅允许只读问答）；
  - `skills-src/spec-trail/references/multica-relay.{md,zh.md}`：新增完整传话筒协作指引（透明嘴替铁律、显式 Multica 平台操作直连、最新消息置顶原样 + 附件/历史置后原文排版、二维隔离与禁翻源码/绑定目录、传话筒自主 `@` 路由与防乒乓、`relay.mjs` + 原生 `acpx`/`multica` 直调指南、`900s` 短等 + `interim` 续等 + Issue 静默挂 `wakeup --every 3m` 自动退避 / Chat `10m`/`16h` 守住 100 次上限 + 双 `wakeup` 清理护栏与 `idle` 孤儿清理）；
  - `skills-src/spec-trail/references/setup.{md,zh.md}`：新增第 5 节 `acpx` 与传话筒搭建、极简 DSH + `medium` 思考 + `bash-sandbox`（`timeoutMs: 960000` / `maxTimeoutMs: 1200000`）+ `DSH_AGENTS_HOME` 原生 `AGENTS.md` 软链注入最佳实践（备注仅靠指令引用文件不够稳定）以及多传话筒按引擎分工配置；
  - 同步更新 `docs/project/specs/spec-trail/spec.md` 第 4 节分发产物与协作边界。
- **自动化验证**：`packages/cli/test/relay.test.mjs` 新增 12 组系统级测试（假 `acpx`/`multica` 二进制 + 隔离 `HOME`，零业务代码 mock 钩子）；全仓 `pnpm typecheck`、`pnpm build:skill`、`pnpm test`（**81 / 81** 通过：63 core/cli/plugin 含 relay 12/12 + 18 web）全绿，脱敏扫描 0 内部/BOE/Merlin URL 泄露。

## Token 变化报告（`o200k_base`，对比 `origin/develop`）

- `skills-src/spec-trail/SKILL.md`：EN `2667 -> 2748`（`+81`），ZH `3282 -> 3381`（`+99`）
- `skills-src/spec-trail/references/multica-relay.md`（新增按需文档）：EN `0 -> 2907`（`+2907`），ZH `0 -> 3261`（`+3261`）
- `skills-src/spec-trail/references/setup.md`（按需文档）：EN `1989 -> 2863`（`+874`），ZH `2296 -> 3327`（`+1031`）
- `spec-trail` 分发包总计：`5387 -> 9249`（`+3862` EN tokens，其中 `3781` tokens 位于按需加载的 `references/`，主 `SKILL.md` 仅 `+81`）；`.agents/skills/spec-trail/` 含 0 个 `*.zh.md`，`cli.mjs` 维持 `468.1 KB`（零变动），新增独立 `scripts/relay.mjs`（`71.0 KB`）。

## 白盒代码审查结论

- **初审（`d00c97e`）**：**Go**（初审 5 项 P1 + 2 项 P2 均已在 `d00c97e` 闭环并经 `verification` 确认无回归）。
- **汇总追审（`d00c97e..ebf21c4` → 修复提交 `45ba250` + 文档仓 `9972ed7`）**：**Go**（`verification` 复审确认全部 4 项问题已闭环、无回归；附带 P3 `CR-005` 文档参数细节已同次修正）。
  - `CR-001`（P1）：`packages/cli/src/relay/acpx.ts` 统一为单一增量解析器 `TurnJournalAccumulator` + `feedTurnJournalLines` + `parseTurnResultEntry`，`scanJournalIncremental` 严格 O(新增字节) 推进并仅在 `poll --wait` 初始化或轮转/截断时单次读取 `.stream.1.ndjson`；移除 `waitForTurn` 内每 tick 及连续两次全量 `inspectTurnJournal` 重扫。
  - `CR-002`（P2）：`cmdSend` 在 `existing.wakeupId` 非空时保留 `wakeupEvery` 以便下轮 `poll` 重置远端间隔回 `3m`；`fallbackInstruction` 补齐 `--issue ${issueId}`；`multica-relay.{md,zh.md}` 增补重入 `state: "running"` 时先删旧 `wakeup` 再建新规则的防重复护栏。
  - `CR-003`（P2）：同步 `.spectrail/docs/changes/multica-pure-agent-relay/{requirement,technical,summary}.md` 对齐最新实现与 `spec.md`。
  - `CR-004`（P3）：移除 `waitForTurn` 未使用的 `taskContext` 参数与 `wakeup.ts` 对业务仓 `cwd` 的无谓耦合（改继承任务 `process.cwd()`）。
  - `CR-005`（P3）：修正 `technical.md` 中 `--interim-debounce-ms` 默认值标注（`1500` → `3000`）与 Mermaid 节点文案。

## 黑盒端到端自验结论

- **结论**：**有条件通过（Conditionally Accepted）** — 详见交互式验收报告 [acceptance.html](./acceptance.html)。
- **统计（11 项 AC/NC）**：失败 `0` | 需人工 `2` | 通过 `9`（基于 `d00c97e` 在本机真实 `acpx 0.27.1`（`antigravity` / `codex` / `claude`）与真实 BOE 测试空间端到端复验通过，全量清理了临时测试 Issue、`acpx` 会话与本机绑定/附件目录，产物与报告扫描 0 内部/BOE/Merlin URL 泄露）。
- **关键实测证据亮点**：
  - 真实 `acpx 0.27.1 + antigravity` 4 轮连续对话与思考/工具剥离通过；260 行长回复实测 `acpx sessions show` 在 8,000 字处截断，而 `relay.mjs` 从日志无损还原完整 **15,102 字符**且零 `Thinking`/`ToolUse` 泄露；
  - 同一 BOE Issue ID 上 `antigravity` 与 `codex` 双传话筒二维键完全隔离，切引擎/切 `cwd` 均被拒绝；
  - 真实上传并下载 PNG 图片至 `~/.acpx/multica-attachments/<sessionKey>`，纯血准确读图且业务仓 `git status` 保持干净；
  - BOE 测试空间实测非 Trail 对话单弱关联 1 对多原生 `mention://issue/<uuid>` 卡片、幂等去重、保留人工正文与 `parent_issue_id: null`、已绑定 Trail 单跳过自引用、以及无本地 `changes/` 目录时的远端 Custom Property 兜底弱关联全部通过；
  - 真实 `acpx cancel`、`SIGKILL`（`dead`）、未鉴权 `claude`（`failed`）与删日志诚实报错（`exit 1`）全部通过。

## 验收结论与残余风险

- **归档结论**：**已通过并归档**（经用户确认复审无问题后归档；`d00c97e..45ba250` 追审结论为 **Go**，全量自动化测试 `81 / 81` 全绿）。
- **留待上线后持续观察（非阻塞 Verification Focus & 残余风险）**：
  - 真实 `multica issue wakeup get -> update` 在 Poll #2（`3m -> 5m`）/ Poll #4（`5m -> 10m`）时的远端元数据保留（已在测试空间完成单次 schema 探测）。
  - 个别 ACP 引擎若在最终答复中途插入 `agent_thought_chunk` / `usage_update`，末段提取可能截断前半段；`state: "interim"` 连续触发 `poll --wait 900` 多次续等时受平台单次 run 总时长限制。
  - 双传话筒并发对同一对话单调用 `link-trail` 时，其中一次可能触发乐观锁版本冲突并走 `failed_non_blocking` 非阻塞降级。
  - `defaultEventLogPath` 在 `sessions show` 不可用时按 `~/.acpx/sessions/<acpxRecordId>.stream.ndjson` 推导，对标准 UUID/字母数字安全，若未来上游 `acpx` 变更文件名清洗规则则依赖 `sessions show` 返回的 `eventLog.active_path`。
