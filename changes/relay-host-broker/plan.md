# 实施计划：Relay 双层环境隔离（`relay-host-broker`）

## 交付目标

为 `relay.mjs` 同时落地**默认跨边界环境清洗**（零常驻进程开箱即用）与**可选平级宿主 Broker**（`relay.mjs broker`，100% 原生宿主环境、全异步多会话并发、脏环境拒启、不静默吞错），同步更新传话筒指引、接入文档、Specs 与分发产物，并补齐完整系统级回归测试。

## 垂直切片任务

### T1. 落地共享 `acpx` 异步执行与跨边界清洗内核 + 可选平级宿主 Broker 与全链路回归测试

- **实现范围**：
  - 重构 `packages/cli/src/relay/acpx.ts` 为纯 `acpx` 领域层（不依赖 `broker.ts`）：
    - 统一定义 `RelayErrorCode` 与 `RelayError`；
    - 实现 `buildSanitizedAcpxEnv`（按 §2.2 精确剥离 `MULTICA_*` 保留 `MULTICA_CA_BUNDLE`、结合 `MULTICA_TASK_WORKSPACES_ROOT` 与 `MULTICA_TASK_CONFIG_ROOT` 锚点按路径边界剥离 `multica-task-*`/任务隔离目录、按 `path.delimiter` 过滤 `OPENCLAW_INCLUDE_ROOTS`、Managed Bot `ghs_` `GH_TOKEN`、`DSH_*`、精确 Claude/Codex/Cursor 嵌套标记与 Git 覆写含 `GIT_CONFIG_KEY_*`/`VALUE_*`）；
    - 实现统一异步 `execAcpxAction`（4 动作严格参数校验、argv 构造、`hasAcpxTtl`、统一删除 `PWD`/`OLDPWD`、手动超时 + `SIGTERM → 2s → SIGKILL` 中止器、显式 `timedOut` 与数字型 `err.code` 映射 `exit <code>`、`safeDiagnostic` 脱敏）；
    - `readCompletedTurnReply` 改为回调注入 `showSession`。
  - 新增 `packages/cli/src/relay/broker.ts`（单向依赖 `acpx.ts` + `bindings.ts`）：
    - 实现端点推导（POSIX `0600` + `<104B` 绑定前检查；Windows `resolve(homedir()).toLowerCase()` 哈希 named pipe；POSIX 专属系统调用均做平台隔离）、`fileURLToPath(import.meta.url)` 脚本路径解析、干净宿主环境守卫（`assertCleanHostEnvironment`）、`.relay-broker.lock` 启停互斥与 stale socket 清理；
    - 实现异步并发 NDJSON 服务端（默认 `allowHalfOpen: false`、5s 读超时、`MAX_IN_FLIGHT = 64`、`ping`/`shutdown` 版本无关、`acpx` 严格版本校验、统一幂等 `gracefulShutdown` 绑定 `shutdown` RPC / `SIGTERM` / `SIGINT`）及 `start`（预记录 log 偏移 + `closeSync` + `windowsHide`）/ `run` / `status`（3s 超时）/ `stop`（等待端点不可达且 `!isPidAlive(pid)`）；
    - 实现统一派发入口 `dispatchAcpxAction()`：POSIX 先检查 `existsSync(sockPath)`（防长 `HOME` 路径触发 `EINVAL`），仅不存在或建连前 `ENOENT`/`ECONNREFUSED` 自动回退 `execAcpxAction(req, { env: buildSanitizedAcpxEnv(process.env) })`；协议不匹配、建连后 EOF/超时与 `acpx` 错误一律显式失败不回退。
  - 修改 `packages/cli/src/relay/index.ts`：支持 `broker <start|run|status|stop>` 二级子命令、经 `broker.ts` 异步调用 `acpx`、`cmdSend` 中 `showAcpxSession` 的 `catch` 重抛 `BROKER_*` 错误、以 `queueAcpxPrompt` 的传输方式输出 `acpxTransport`、对 `RelayError` 输出 `errorCode`。
  - 更新 `packages/cli/test/relay.test.mjs`：
    - 既有 14 个用例默认跑在零 Broker 的清洗直连路径下并全绿；
    - 新增系统级回归测试（沙箱剥离潜在宿主 Multica 任务标记并在 `afterEach` 兜底回收 detached Broker），完整覆盖默认跨边界清洗（含长 `HOME` 路径与混合 `OPENCLAW_INCLUDE_ROOTS`）、Broker 原生宿主凭据保留与跨仓 `PWD`/`OLDPWD` 清理、建连后 EOF 不重复提交（含 `showAcpxSession` 阶段不吞错）、协议失配 Fail-closed + 跨版本 `status`/`stop`、脏环境拒启（含个人 `mul_` token 放行）、多会话真并发、断连中止、`SIGTERM` 优雅停服、stale socket 恢复与非法参数拒绝。
- **验证方式**：
  - 先验证 Layer 1（`acpx.ts` 异步化 + 跨边界清洗）下既有 14 个用例全绿，再合入 `broker.ts` 并运行完整测试；
  - 运行 `pnpm build:skill` 生成最新 `.agents/skills/spec-trail/scripts/relay.mjs`；
  - 运行 `pnpm typecheck` 与 `node --test packages/cli/test/relay.test.mjs`，确认所有既有与新增用例全绿且无残留后台进程。

### T2. 更新传话筒提示词、接入文档、Specs 并完成全仓校验

- **前置依赖**：T1（命令形态与报错文案定型）。
- **实现范围**：
  - 中英双语同步更新 `skills-src/spec-trail/references/multica-relay.{md,zh.md}`：
    - 严禁传话筒自行执行 `relay.mjs broker start|run|stop`；
    - 在铁律 3 中明确豁免 `BROKER_*` 错误（`BROKER_UNAVAILABLE` / `BROKER_PROTOCOL_MISMATCH` / `BROKER_TIMEOUT` / `BROKER_OVERLOADED` / `BROKER_SHUTTING_DOWN`，覆盖 `send` 与 `poll`），要求回报脱敏摘要并提醒用户亲手在干净宿主终端启动/重启 Broker 后立即停止。
  - 中英双语同步更新 `skills-src/spec-trail/references/setup.{md,zh.md}`：
    - 说明默认已内置跨边界环境清洗（零常驻进程开箱即用）；
    - 新增可选平级宿主 Broker 步骤（说明 DSH/Codex 剥离 `*TOKEN*`/`*KEY*` 背景、`broker start` 与托管 `broker run` 用法）；
    - 更新 Multica Agent Instructions 模板加入 Broker 故障提醒与禁自启约束。
  - 同步更新 `docs/project/specs/spec-trail/spec.md` 的 Relay 契约描述。
- **验证方式**：
  - 运行 `pnpm token-report` 核对并记录 `skills-src/` 与分发产物 token 变化；
  - 运行 `pnpm build:skill`、`pnpm typecheck`、`pnpm test` 确认全仓零回归；
  - 在本机真实环境做双路径端到端冒烟验证（无 Broker 清洗直连 + 干净宿主 `broker start` / `status` / 脏环境拒启 / `stop` 清理）。
