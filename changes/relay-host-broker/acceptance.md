# 验收记录：传话筒 `acpx` 双层环境隔离（`relay-host-broker`）

## 1. 交付范围

- **核心实现（`packages/cli/src/relay/`）**：
  - `packages/cli/src/relay/acpx.ts`：新增结构化错误码 `RelayErrorCode` / `RelayError`、跨边界环境变量清洗 `buildSanitizedAcpxEnv()`（剥离 `MULTICA_*` 仅保留 `MULTICA_CA_BUNDLE`、任务临时/隔离目录、`OPENCLAW_INCLUDE_ROOTS` 任务项、Managed Bot `ghs_` `GH_TOKEN`、`DSH_*`、Claude/Codex/Cursor 精确嵌套标记、Git 任务覆写、`PWD`/`OLDPWD`）以及统一异步执行内核 `execAcpxAction()`（固定在目标业务仓 `cwd` 中执行 `acpx`，支持 `AbortSignal` 触发 `SIGTERM -> 2s -> SIGKILL`）。
  - `packages/cli/src/relay/broker.ts`：新增可选平级宿主 Broker（`broker start` / `broker run` / `broker status` / `broker stop`），采用 `~/.acpx/relay-broker.sock`（`0600`）与 Windows 用户隔离 named pipe、脏任务环境启动防呆 `assertCleanHostEnvironment()`、owner-token 文件锁 `withBrokerLock()`、全异步 NDJSON 服务端（并发上限 `64`、版本无关 `ping`/`shutdown`、`SIGTERM`/`SIGINT` 优雅退出）以及传输分发 `dispatchAcpxAction()`（仅在未运行/建连前 `ENOENT`/`ECONNREFUSED` 自动回退 `direct_sanitized`，建连后故障显式报错不静默重发）。
  - `packages/cli/src/relay/index.ts`：接入 `broker` 子命令、全链路异步 `acpx` 调用、`send` 输出 `acpxTransport` 及 JSON 报错 `errorCode`。
- **测试、文档、Specs 与分发产物**：
  - `packages/cli/test/relay.test.mjs`：新增覆盖默认跨边界清洗、Broker 源头原生环境保留（含会被 DSH 剥离的宿主 `*TOKEN*`/`*KEY*`）、建连后故障不静默回退、脏环境拒启、真多会话并发、断连中止、stale socket 恢复与跨版本停服的回归套件。
  - `skills-src/spec-trail/references/{multica-relay,setup}.{md,zh.md}` 与 `.agents/skills/spec-trail/`：同步中英双语提示词与接入文档，并基于纯上游源码重构建 `.agents/skills/spec-trail/scripts/relay.mjs`（`73.7 KB -> 117.7 KB`，`+44.0 KB`）。
  - `docs/project/specs/spec-trail/spec.md`：同步 Relay 双层环境隔离与 Broker 契约。

## 2. 自动化验证与构建证据

| 检查项 | 命令 | 结果 |
| --- | --- | --- |
| Skill 构建与零漂移校验 | `pnpm build:skill` + `git status -- .agents/skills` | **Pass**（`relay.mjs` `117.7 KB`，零漂移） |
| Token 变化统计（`o200k_base`） | `pnpm token-report` | **Pass**（`spec-trail` EN `11211 -> 11672` `+461`，ZH `13261 -> 13809` `+548`；Dist `64754 -> 65215` `+461`） |
| 全仓严格类型检查 | `pnpm typecheck` | **Pass**（core / cli / plugin / ui / web / site 全部通过） |
| 全仓生产构建（与 CI 一致） | `pnpm ui:build && pnpm build:web && pnpm build:site` | **Pass** |
| 全仓自动化测试 | `pnpm test` | **Pass**（`packages/*` **89/89** 通过，`apps/web` **29/29** 通过，总计 **118/118**） |

## 3. 验收标准覆盖

- **AC-1（默认跨边界清洗）**：已由 `relay.test.mjs` 验证——无 Broker 运行时 `send` 返回 `acpxTransport: "direct_sanitized"`，任务脏环境变量全部剥离、`MULTICA_CA_BUNDLE` / `CLAUDE_CODE_USE_BEDROCK` / 非任务路径 `CODEX_HOME` 保留、`process.cwd()` 为目标业务仓；`context` / `poll` / `link-trail` 调用 `multica` CLI 仍保留当轮 `MULTICA_*`。
- **AC-2（宿主 Broker 源头隔离）**：已由 `relay.test.mjs` 验证——干净宿主环境启动 `broker start` 后，缺失宿主凭据且携带脏任务环境的传话筒调用 `send` 自动返回 `acpxTransport: "broker"`，`acpx` 完整拿到 `HOST_API_TOKEN` / `HOST_SECRET_KEY` 且零任务污染。
- **AC-3（故障不静默吞错）**：已由 `relay.test.mjs` 验证——协议不匹配返回 `BROKER_PROTOCOL_MISMATCH`（`broker status`/`stop` 仍跨版本可用），建连后异常 EOF 返回 `BROKER_UNAVAILABLE` 且不回退重发 prompt。
- **AC-4（脏环境启动守卫）**：已由 `relay.test.mjs` 验证——命中任务 env、`mat_` `MULTICA_TOKEN`、`DSH_SESSION_ROOT`、`DSH_PROFILE=multica`、`multica-task-*` `TMPDIR` 或祖先目录标记文件时返回 `BROKER_ENV_UNSAFE`；个人 `mul_` token 放行。
- **AC-5（并发、回收与全仓检查）**：已由 `relay.test.mjs` 验证——双会话并行执行、客户端提前断连中止对应子进程、stale socket 恢复与 `broker stop` 清理全部通过；全仓构建与测试 118/118 通过。

## 4. 未决项

- 无未决项，等待人类确认后执行归档与 PR 合入。
