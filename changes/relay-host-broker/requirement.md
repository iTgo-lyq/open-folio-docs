# 传话筒 `acpx` 环境隔离：默认跨边界清洗 + 可选平级宿主 Broker

## 背景与问题

当前 Multica 传话筒（Relay Agent）在任务工作目录执行 `relay.mjs send` 时，直接通过 `execFileSync("acpx", ...)` 拉起 `acpx`，再由 `acpx` 派生常驻后台进程 `acpx __queue-owner` 及底层的纯血 Coding Agent（如 `agy` / `codex` / `claude`）。

这导致两层环境问题：

1. **任务态环境污染（在线上多轮 Issue 推进中可复现，且会触发全仓 `.spectrail/multica-sync-failed.json` 熔断锁）**：
   - 继承第 1 轮任务的 `MULTICA_TOKEN`（一次性 `mat_` token）、`MULTICA_TASK_ID`、`MULTICA_TASK_CONFIG_ROOT`、`MULTICA_TASK_HOST_PROFILES=false`、`MULTICA_DAEMON_PORT` 等。第 1 轮结束或转入 `wakeup` 后该 token 立即吊销，纯血 Agent 在第 2 轮或长任务中途调用 `cli.mjs` 同步 Multica 时直接失败；
   - 继承指向第 1 轮任务临时目录的 `TMPDIR`/`TMP`/`TEMP`（`/tmp/multica-task-*`）与 `__queue-owner` 自身的 `cwd`（任务临时 `workdir`），任务 GC 后失效；
   - 继承外层传话筒运行时变量（`DSH_*`、`CLAUDECODE`、`CODEX_*`、任务级隔离目录与 `GIT_CONFIG_*` 等）。
2. **宿主凭据变量被外层运行时剥离**：
   - DSH 的 `scrubbedParentEnv()`（`/KEY|PASSWORD|SECRET|TOKEN/i`）和 Codex 的 `shell_environment_policy` 会在传话筒执行 bash 前剥离宿主凭据类环境变量（如 `HOST_API_TOKEN`、`HOST_SECRET_KEY`、`NPM_TOKEN` 等），同时 `@multica-ai/dsh-runtime` 仅豁免了 `mat_` 开头的 `MULTICA_TOKEN`；
   - 仅靠进程内清洗无法找回已被外层运行时提前剥掉的宿主变量，也无法区分传话筒 `custom_env` 与宿主同名变量；而强制所有用户必须先手工启一个常驻 Broker 又会抬高常规接入的使用门槛。

## 目标与范围

同时落地**默认跨边界环境清洗**与**可选平级宿主 Broker**两层机制（Broker 在线优先走 Broker，未运行则自动走跨边界清洗直连）：

1. **默认层（零配置开箱即用）：`acpx` 跨边界环境清洗 + `cwd` 固定**：
   - 当宿主 Broker 未运行时，`relay.mjs` 自动以清洗后的 `env` 与目标业务仓 `cwd` 异步执行 `acpx`，无需额外常驻进程即可彻底解决跨轮吊销 token 与临时目录失效故障；
   - 剥离全部 `MULTICA_*`（仅保留 `MULTICA_CA_BUNDLE`）、Multica 临时目录（`TMPDIR`/`TMP`/`TEMP`/`CLAUDE_CODE_TMPDIR`/`GH_CONFIG_DIR` 命中 `multica-task-*` 或 `MULTICA_TASK_WORKSPACES_ROOT`）、任务级隔离目录（`CODEX_HOME`/`CURSOR_DATA_DIR`/`OPENCLAW_*`/`REASONIX_STATE_HOME`/`HERMES_HOME` 命中任务或 `.multica/` 路径）、Managed Bot 短期 `ghs_` `GH_TOKEN`、外层运行时嵌套标记（`DSH_*`、Claude/Codex/Cursor 精确会话标记）、继承的 Git 任务覆写（含 `GIT_CONFIG_KEY_*`/`GIT_CONFIG_VALUE_*`）及陈旧 `PWD`；
   - `relay.mjs` 自身进程环境不动，`context` / `poll`（wakeup 退避）/ `link-trail` 调用 `multica` CLI 继续合法使用当轮 `MULTICA_*`。
2. **可选源头隔离层（100% 宿主原生环境）：平级宿主 Broker（`relay.mjs broker`）**：
   - 在 `relay.mjs` 新增零依赖用户级常驻子命令：`broker start`、`broker run`（前台模式，供 `supervisord` / `launchd` / `systemd --user` 托管）、`broker status`、`broker stop`；
   - 整机单用户共享本地 IPC 端点（POSIX：`~/.acpx/relay-broker.sock`，权限 `0600`；Windows：按用户主目录哈希隔离的 named pipe），同时服务本机所有仓库、所有引擎与任意多并发会话；
   - **启动防呆（Fail-fast）**：`broker start` / `broker run` 检测到 Multica 任务态环境或标记文件时以 `BROKER_ENV_UNSAFE` 拒绝启动（不误伤宿主个人 `mul_` token）；
   - **全异步多会话并发 + 受限语义 RPC**：仅暴露 `ping`、`shutdown` 与 4 个结构化 `acpx` 动作（`ensure` / `show` / `prompt` / `status`），客户端断连立即中止对应短命 `acpx` CLI 子进程而不影响已 detached 的 `__queue-owner`；
   - **严格故障语义（不静默吞错、不重复提交）**：仅在连接建立前遇到 `ENOENT` / `ECONNREFUSED`（Broker 未运行）时自动回退到跨边界清洗直连；若 Broker 已在线但协议版本不匹配（`BROKER_PROTOCOL_MISMATCH`）、已连接后异常断连（`EOF`/`ECONNRESET`）、超时或 `acpx` 执行失败，一律显式报错，绝不静默回退或重发 prompt。
3. **传话筒提示词与接入指南同步更新**：
   - 中英双语更新 `skills-src/spec-trail/references/multica-relay.{md,zh.md}` 与 `setup.{md,zh.md}`（并构建 `.agents/skills/spec-trail/` 产物）：
     - 明确禁止传话筒自行执行 `relay.mjs broker start|run|stop`；
     - 转发失败且报错涉及宿主 Broker（`BROKER_UNAVAILABLE` / `BROKER_PROTOCOL_MISMATCH` / `BROKER_TIMEOUT` / `BROKER_OVERLOADED` / `BROKER_SHUTTING_DOWN`）时，明确要求传话筒回报脱敏摘要并**提醒用户亲手在干净宿主终端启动/重启 Broker**，随后立即停止；
     - 接入指南说明默认已内置环境清洗，同时给出可选宿主 Broker（推荐在 DSH/Codex 传话筒或需要完整宿主 `*TOKEN*`/`*KEY*` 场景启用）的启动与托管方式，并更新 Multica Agent Instructions 模板。
4. **Specs 与自动化回归测试**：
   - 同步更新 `docs/project/specs/spec-trail/spec.md` 的 Relay 契约；
   - 补充覆盖默认跨边界清洗、Broker 源头原生环境保留（含宿主 `*TOKEN*`/`*KEY*`）、连接后故障不重复提交、脏环境拒启、多会话真并发、断连清理、stale socket 恢复与跨版本停服的回归测试。

## 非目标

- 不改变 `multica-relay.md` 中原生 `acpx` 只读/控制逃生口（`status` / `sessions show` / `sessions watch` / `steer` / `cancel`，它们不创建 `__queue-owner`）；
- 不修改 `packages/core/src/multica/client.ts` 的鉴权逻辑，不尝试在传话筒侧绕过 Multica Daemon 或 DSH 的安全边界；
- 不自动修改用户系统的 `launchd` / `systemd` / `supervisord` 配置文件。

## 验收标准

1. **默认跨边界清洗（无 Broker 运行）**：在携带完整 Multica 任务脏环境（`MULTICA_TOKEN=mat_*`、`MULTICA_TASK_*`、`MULTICA_DAEMON_PORT`、`MULTICA_CA_BUNDLE`、`TMPDIR=/tmp/multica-task-*`、`DSH_AGENTS_HOME`、`CLAUDECODE=1`、`CLAUDE_CODE_USE_BEDROCK=1`、任务内 `CODEX_HOME`、`GIT_CONFIG_COUNT`/`GIT_CONFIG_KEY_0`、`GH_TOKEN=ghs_*`）并在任务目录调用 `relay.mjs send` 时，自动走清洗直连（`acpxTransport: "direct_sanitized"`），`acpx` 收不到上述任务脏变量、保留 `MULTICA_CA_BUNDLE` / `CLAUDE_CODE_USE_BEDROCK` / 非任务路径 `CODEX_HOME` / `PATH` / `HOME`，且 `process.cwd()` 为目标业务仓；同时 `context` / `poll`（wakeup）/ `link-trail` 调用 `multica` CLI 仍完整保留当轮 `MULTICA_*`。
2. **宿主 Broker 源头隔离（Broker 运行中）**：在干净宿主环境（含 `HOST_API_TOKEN` 等会被 DSH 剥离的凭据变量）启动 `relay.mjs broker start` 后，由缺失这些变量且携带脏任务环境的传话筒调用 `relay.mjs send`，自动走 Broker（`acpxTransport: "broker"`），`acpx` 拿到完整的宿主原生变量且零任务污染、`process.cwd()` 为目标业务仓。
3. **故障不静默吞错**：Broker 协议版本不匹配时 `send` 返回 `BROKER_PROTOCOL_MISMATCH`（不静默回退直连），`broker start` 报错提示重启，而 `broker status` / `broker stop` 跨版本正常工作；Broker 接通后异常断连（EOF）直接报 `BROKER_UNAVAILABLE` 且不回退重复执行 `acpx`。
4. **脏环境启动守卫**：携带 `MULTICA_TASK_*`、`mat_` `MULTICA_TOKEN`、`MULTICA_AGENT_ID`、`MULTICA_DAEMON_PORT`、`MULTICA_DSH_SESSION_ROOT`、`DSH_SESSION_ROOT`、`DSH_PROFILE=multica`、`multica-task-*` `TMPDIR`、任意祖先目录 `.multica/daemon_task_context.json` 或 `.managed_env.json` 时，`broker start` / `broker run` 均以 `BROKER_ENV_UNSAFE` 拒绝启动；宿主个人 `MULTICA_TOKEN`（非 `mat_`）放行。
5. **并发、回收与全仓检查**：同一 Broker 多会话慢/快请求真正并行执行、客户端提前断连中止对应短命 `acpx` 子进程、stale socket 自动恢复、`broker stop` 干净移除 socket；文档/Specs/产物完整同步，`pnpm typecheck`、`pnpm build:skill`、`pnpm token-report` 与 `pnpm test` 全绿。
