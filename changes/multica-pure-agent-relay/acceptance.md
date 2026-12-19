# 验收结论：Multica 传话筒接入纯血 Coding Agent 链路

## 交付范围摘要

- **传话筒专用薄脚本（与 `cli.mjs` 彻底隔离）**：新增 `packages/cli/src/relay/`（`bindings.ts`、`acpx.ts`、`trails.ts`、`index.ts`），由 `scripts/build-skill.mjs` 独立打包为未混淆单文件 `.agents/skills/spec-trail/scripts/relay.mjs`（`56.6 KB`，零新增外部依赖，`.gitattributes` 标记 `linguist-generated=true`）；纯血 `cli.mjs`（`468.1 KB`）与 `packages/core/src/multica/sync.ts` 保持零改动。提供 5 个确定性原语：`context`、`send`、`poll`、`set-wakeup`、`link-trail`，支持二维 `issue/chat-<id>-<relay_id>` 绑定隔离、`(agent, cwd)` 锁定、`--file` 按传话筒 CWD 绝对化、增量 UTF-8 读 `stream.ndjson` + `.stream.1.ndjson` 轮转、基于 `agent_message_chunk` 完整无损还原 >8,000 字回复（100% 剔除 `Thinking`/`ToolUse`）、非 `alive` 状态防无限 `wakeup`、缺失日志诚实报错、以及基于 `--resolve-properties` 与远端 Custom Property 兜底的非侵入 `[<identifier>](mention://issue/<uuid>)` 原生卡片弱关联。
- **双语 Skill 指引、接入文档与 Specs 同步**：
  - `skills-src/spec-trail/SKILL.{md,zh.md}`：新增 Multica 受管环境硬禁令（检测到 Multica 平台流程提示词注入时禁止走 SpecTrail 开发或改仓，仅允许只读问答）；
  - `skills-src/spec-trail/references/multica-relay.{md,zh.md}`：新增完整传话筒协作指引（透明嘴替铁律、最新消息置顶原样 + 附件/历史置后原文排版、二维隔离、传话筒自主 `@` 路由与防乒乓、`relay.mjs` + 原生 `acpx`/`multica` 直调指南、60s 短等 + `wakeup` 静默 `checkin` 与 `idle` 孤儿清理）；
  - `skills-src/spec-trail/references/setup.{md,zh.md}`：新增第 5 节 `acpx` 与传话筒搭建、极简 3–5 行指令模板及多传话筒按引擎分工配置；
  - 同步更新 `docs/project/specs/spec-trail/spec.md` 第 4 节分发产物与协作边界。
- **自动化验证**：`packages/cli/test/relay.test.mjs` 新增 8 组系统级测试（假 `acpx`/`multica` 二进制 + 隔离 `HOME`，零业务代码 mock 钩子）；全仓 `pnpm typecheck`、`pnpm build:skill`、`pnpm test`（**77 / 77** 通过：59 core/cli/plugin + 18 web）全绿。

## Token 变化报告（`o200k_base`）

- `skills-src/spec-trail/SKILL.md`：EN `2667 -> 2748`（`+81`），ZH `3282 -> 3381`（`+99`）
- `skills-src/spec-trail/references/multica-relay.md`（新增按需文档）：EN `0 -> 2146`（`+2146`），ZH `0 -> 2417`（`+2417`）
- `skills-src/spec-trail/references/setup.md`（按需文档）：EN `1989 -> 2476`（`+487`），ZH `2296 -> 2851`（`+555`）
- `spec-trail` 分发包总计：`5387 -> 8101`（`+2714` EN tokens，其中 `2633` tokens 位于按需加载的 `references/`，主 `SKILL.md` 仅 `+81`）；`.agents/skills/spec-trail/` 含 0 个 `*.zh.md`，`cli.mjs` 维持 `468.1 KB`（零变动），新增独立 `scripts/relay.mjs`（`56.6 KB`）。

## 白盒代码审查结论

- **结论**：**Go**（初审发现 5 项 P1、2 项 P2，均已在 `d00c97e` 闭环并经独立复审 `verification` 确认无回归）。
- **已闭环关键修复**：
  - `CR-001`（P1）：`resolveTerminalTurn` 改为先完成回复提取再单次原子清除 `pendingRequestId`；`readCompletedTurnReply` 查不到完工轮次时显式抛错，杜绝瞬时失败丢回复。
  - `CR-002`（P1）：`effectiveRecordId` 变化时重置日志游标；`status === "alive"` 但事件日志缺失时显式报错，杜绝 48h 无限轮询。
  - `CR-003`（P1）：`scanJournalIncremental` 严检 `readSync` 的 `bytesRead` 并用 `StringDecoder("utf8")` 防跨读取截断多字节 UTF-8。
  - `CR-004`（P1）：`scanJournalFull` 始终按序扫描 `.stream.1.ndjson` 与 `.stream.ndjson`，并在 `sessions show` 后刷新 `turnStartedIds`，隔离轮转 + `steer` 与排队后继轮次。
  - `CR-005`（P1）：`link-trail` 在主仓 `.spectrail/docs/` 未找到本地 `multica` 引用时，只读回退 `listMulticaIssuesByProperty`，无缝支持独立 worktree 发布的 Trail。
  - `CR-006`（P2）：新增 `extractReplyFromJournal` 从 `stream.ndjson` 的 `agent_message_chunk` 直接无损还原完整回复，绕开 `acpx sessions show` 的 8,000 字符截断。
  - `CR-007`（P2）：中英版 `references/multica-relay` 补全 `poll` 返回 `state: "idle"` 时的孤儿 `wakeup` 清理与静默退出指引。

## 黑盒端到端自验结论

- **结论**：**有条件通过（Conditionally Accepted）** — 详见交互式验收报告 [acceptance.html](./acceptance.html)。
- **统计（11 项 AC/NC）**：失败 `0` | 需人工 `2` | 通过 `9`（基于 `d00c97e` 在本机真实 `acpx 0.27.1`（`antigravity` / `codex` / `claude`）与真实 BOE 测试空间端到端复验通过，全量清理了临时测试 Issue、`acpx` 会话与本机绑定/附件目录，产物与报告扫描 0 内部/BOE/Merlin URL 泄露）。
- **关键实测证据亮点**：
  - 真实 `acpx 0.27.1 + antigravity` 4 轮连续对话与思考/工具剥离通过；260 行长回复实测 `acpx sessions show` 在 8,000 字处截断，而 `relay.mjs` 从日志无损还原完整 **15,102 字符**且零 `Thinking`/`ToolUse` 泄露；
  - 同一 BOE Issue ID 上 `antigravity` 与 `codex` 双传话筒二维键完全隔离，切引擎/切 `cwd` 均被拒绝；
  - 真实上传并下载 PNG 图片至 `~/.acpx/multica-attachments/<sessionKey>`，纯血准确读图且业务仓 `git status` 保持干净；
  - BOE 测试空间实测非 Trail 对话单弱关联 1 对多原生 `mention://issue/<uuid>` 卡片、幂等去重、保留人工正文与 `parent_issue_id: null`、已绑定 Trail 单跳过自引用、以及无本地 `changes/` 目录时的远端 Custom Property 兜底弱关联全部通过；
  - 真实 `acpx cancel`、`SIGKILL`（`dead`）、未鉴权 `claude`（`failed`）与删日志诚实报错（`exit 1`）全部通过。

## 待人工确认项与残余风险

- **待人工确认（共 2 项，约 8 分钟，可顺便一并精调传话筒提示词）**：
  1. **`AC-5`（约 5 分钟）**：在 BOE 测试空间配置好传话筒 Agent 后，实测一次超 60s 长任务的 Multica Daemon 定时 `wakeup --every 1m` + 静默 `checkin` 全自动回传（当前测试空间尚未注册平台 Agent，故 `issue wakeup create` 无法由成员身份免 `--agent-id` 建规则）。
  2. **`NC-4`（约 3 分钟）**：在 Multica Web UI 中抽检 `## Related Trails` 原生胶囊卡片的悬停预览与 `Shift+点击` 侧栏 Peek 效果，并按实战手感精调 `references/multica-relay.{md,zh.md}` 提示词措辞与防乒乓表现。
- **残余风险（低）**：
  - 双传话筒并发对同一对话单调用 `link-trail` 时，其中一次可能触发乐观锁版本冲突并走 `failed_non_blocking` 非阻塞降级，待下轮补齐。
  - `defaultEventLogPath` 在 `sessions show` 不可用时按 `~/.acpx/sessions/<acpxRecordId>.stream.ndjson` 推导，对标准 UUID/字母数字安全，若未来上游 `acpx` 变更文件名清洗规则则依赖 `sessions show` 返回的 `eventLog.active_path`。
