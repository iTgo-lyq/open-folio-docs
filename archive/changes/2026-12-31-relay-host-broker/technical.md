# 技术设计：Relay 双层环境隔离（默认跨边界清洗 + 可选平级宿主 Broker）

## 1. 整体架构与双层决策流

两层方案共用同一套 `acpx` 参数校验、argv 构造、异步执行与脱敏诊断逻辑，唯一的差异只在「由谁的执行环境来运行 `acpx`」：

- **Broker 在线（可选，100% 源头纯净）**：由平级宿主进程 `relay.mjs broker` 在原生宿主环境 + 目标业务仓 `cwd` 中异步执行 `acpx`，完整保留被 DSH/Codex 剥离的 `*TOKEN*`/`*KEY*`/`*SECRET*`/`*PASSWORD*` 宿主变量，零黑名单维护、零传话筒 `custom_env` 泄漏；
- **Broker 未运行（默认，零配置开箱即用）**：POSIX 下先以 `existsSync(sockPath)` 快速判定（避免超长 `HOME` 路径触发 `EINVAL`），不存在或在建连前遇到 `ENOENT` / `ECONNREFUSED`（Windows named pipe 直接尝试建连并仅对 `ENOENT`/`ECONNREFUSED` 回退）时，回退到本地异步执行 `acpx`，传入 `buildSanitizedAcpxEnv(process.env)` 与目标业务仓 `cwd`，彻底阻断 `MULTICA_*` / `multica-task-*` / `DSH_*` / 嵌套标记 / Git 任务覆写。

```mermaid
flowchart TD
  RL["传话筒进程\n(带 mat_ MULTICA_TOKEN / TMPDIR / DSH_*;\n且宿主 *TOKEN*/*KEY* 已被 DSH 剥离)"]
  RM["relay.mjs send / poll"]
  MC["multica CLI\n(context / wakeup / link-trail)\n原样使用当轮合法 MULTICA_*"]

  RL --> RM
  RM -. 传话筒自身环境不变 .-> MC
  RM --> TRY{"探测并连接宿主 Broker\n(POSIX 先查 existsSync 防长路径 EINVAL)"}

  TRY -->|"建连成功 & 协议版本一致"| BR["平级宿主 Broker\n(100% 原生宿主 env, 全异步并发)"]
  TRY -->|"socket 不存在或建连前 ENOENT / ECONNREFUSED\n(Broker 未运行)"| DIR["本地跨边界清洗直连\nbuildSanitizedAcpxEnv(process.env)\n+ cwd = 目标业务仓"]
  TRY -->|"协议不匹配 / 建连后 EOF / 超时 / 过载 / acpx 报错"| ERR["显式失败\n绝不静默回退或重复提交"]

  BR --> ACPX1["acpx __queue-owner\n(原生宿主 env, cwd = 业务仓)"]
  DIR --> ACPX2["acpx __queue-owner\n(已清洗 env, cwd = 业务仓)"]
```

### 关键边界不变量

1. **单一 `acpx` 执行内核**：`acpx.ts` 持有唯一的异步 `execAcpxAction()`（参数校验、argv 构造、`hasAcpxTtl`、统一 `PWD`/`OLDPWD` 清理、手动超时 + `SIGTERM → 2s → SIGKILL` 中止器、`safeDiagnostic`），Broker 与清洗直连共享同一实现，零重复执行逻辑。
2. **绝不吞错、绝不重复提交**：
   - 仅 POSIX `existsSync(sockPath) === false` 或建连阶段 `ENOENT` / `ECONNREFUSED` 回退清洗直连；
   - 一旦连上 Broker，任何协议不匹配（`BROKER_PROTOCOL_MISMATCH`）、半途断连（`EOF`/`ECONNRESET` → `BROKER_UNAVAILABLE`）、超时（`BROKER_TIMEOUT`）、过载（`BROKER_OVERLOADED`）、停服中（`BROKER_SHUTTING_DOWN`）或 `acpx` 业务报错一律直接向上抛错，绝不偷偷回退本地执行；
   - `cmdSend` 中围绕 `showAcpxSession` 的 `try/catch` 仅吞掉非 Broker 级查询异常，对 `err instanceof RelayError && err.code?.startsWith("BROKER_")` 必须直接重抛，防止半途退化。
3. **传话筒自身环境不变**：`bindings.ts`、`wakeup.ts`、`trails.ts` 与 `cmdSend` 解析相对 `--file ./prompt.md` 均继续在传话筒自身 `cwd` 和 `process.env` 中运行。
4. **单向无环模块依赖**：保持 `index.ts → broker.ts → acpx.ts + bindings.ts`，零循环依赖、零第三方依赖，经 `scripts/build-skill.mjs` 仅打入 `.agents/skills/spec-trail/scripts/relay.mjs`，与 `cli.mjs` 彻底物理隔离。

---

## 2. 模块划分与核心契约

### 2.1 无环模块布局（`index.ts → broker.ts → acpx.ts + bindings.ts`）

- **修改 `packages/cli/src/relay/acpx.ts`**（纯 `acpx` 领域层，**不依赖 `broker.ts`**）：
  - 统一定义 `RelayErrorCode` 与 `RelayError`：
    ```ts
    export type RelayErrorCode =
      | "BROKER_UNAVAILABLE"
      | "BROKER_PROTOCOL_MISMATCH"
      | "BROKER_ENV_UNSAFE"
      | "BROKER_TIMEOUT"
      | "BROKER_OVERLOADED"
      | "BROKER_SHUTTING_DOWN"
      | "BROKER_INVALID_REQUEST"
      | "ACPX_NOT_FOUND"
      | "ACPX_FAILED";

    export class RelayError extends Error {
      readonly code: RelayErrorCode;
      constructor(code: RelayErrorCode, message: string) { ... }
    }
    ```
  - 定义 `AcpxActionRequest`（`ensure` / `show` / `prompt` / `status`）、严格参数校验、argv 构造（含 `hasAcpxTtl(cwd)`）；
  - 实现 `buildSanitizedAcpxEnv(baseEnv?: NodeJS.ProcessEnv): NodeJS.ProcessEnv`（跨边界清洗规则见 §2.2）；
  - 实现异步 `execAcpxAction(req, options: { env: NodeJS.ProcessEnv; signal?: AbortSignal })`：
    - 始终浅拷贝 `options.env` 并删除 `PWD` 与 `OLDPWD`（同时保护 Broker 跨仓调用与直连路径，避免把启动 Broker 时的旧目录漏进另一仓库的 `acpx`）；
    - 使用手动 `setTimeout` 驱动超时并调用统一中止器 `abortChild(child)`（`SIGTERM` → 2s `.unref()` 定时器 → `SIGKILL`；不使用 Node `execFile` 内置的仅发 `SIGTERM` 的 `timeout` 选项）；
    - 显式追踪 `timedOut` 布尔值，超时抛出 `RelayError("ACPX_FAILED", \`${operation} failed: Operation timed out\`)`；`ENOENT` 抛出 `RelayError("ACPX_NOT_FOUND", "\`acpx\` CLI not found on PATH. Install acpx first.")`；非零退出将异步 `execFile` 的数字型 `err.code` 格式化为 `exit <code>`（保留既有 `"exit 27"` 行为）并经 `lastAcpxJson` / `safeDiagnostic` 脱敏抛出 `RelayError("ACPX_FAILED", ...)`；
  - 保留全部 journal 增量扫描与提取逻辑；`readCompletedTurnReply()` 改为注入 `showSession: () => Promise<AcpxShowResult>` 回调以解耦传输层。
- **新增 `packages/cli/src/relay/broker.ts`**（单向依赖 `acpx.ts`、`bindings.ts`）：
  - 定义 `AcpxTransport = "broker" | "direct_sanitized"`；
  - 负责端点推导、POSIX `0600` 权限与 `<104B` 长度检查、干净宿主环境守卫（`assertCleanHostEnvironment`）、启停互斥锁（`.relay-broker.lock`）与 stale socket 清理；
  - 实现异步并发 NDJSON 服务端（`runBrokerServer`）、生命周期命令（`startBrokerDetached` / `getBrokerStatus` / `stopBroker`）与统一派发函数 `dispatchAcpxAction(req): Promise<{ result: Record<string, unknown>; transport: AcpxTransport }>`，并导出强类型包装：
    - `ensureAcpxSession(cwd, agent, sessionKey): Promise<AcpxEnsureResult & { transport: AcpxTransport }>`
    - `showAcpxSession(cwd, agent, sessionKey): Promise<AcpxShowResult>`
    - `queueAcpxPrompt(cwd, agent, sessionKey, absPromptFile): Promise<AcpxPromptQueuedResult & { transport: AcpxTransport }>`
    - `getAcpxStatus(cwd, agent, sessionKey): Promise<AcpxStatusSnapshot>`
- **修改 `packages/cli/src/relay/index.ts`**：
  - `parseCliArgs` 显式支持 `broker <start|run|status|stop>` 二级子命令（其余命令保持拒绝多余位置参数）；
  - `cmdSend` 中对 `showAcpxSession` 的 `catch` 显式重抛 `RelayError` 中 `code.startsWith("BROKER_")` 的错误；`cmdSend` 最终输出的 `acpxTransport` 取自 `queueAcpxPrompt` 返回的 `transport`（真正启动/投递 `__queue-owner` 的那次调用）；
  - `main().catch()` 对 `RelayError` 输出 `{ ok: false, errorCode: err.code, error: err.message }`（普通 `Error` 输出 `{ ok: false, error }`）。
- **文档与产物**：
  - `skills-src/spec-trail/references/multica-relay.{md,zh.md}`
  - `skills-src/spec-trail/references/setup.{md,zh.md}`
  - `docs/project/specs/spec-trail/spec.md`
  - 运行 `pnpm build:skill` 同步更新 `.agents/skills/spec-trail/`。

### 2.2 跨边界环境清洗规则（`buildSanitizedAcpxEnv`，无 Broker 直连时启用）

`buildSanitizedAcpxEnv(baseEnv = process.env)` 先读取参考锚点 `taskRootAnchors`（`MULTICA_TASK_WORKSPACES_ROOT` 与 `MULTICA_TASK_CONFIG_ROOT` 中非空项）并按多信号判定 `inMulticaTask`（存在非空 `MULTICA_TASK_*`、`MULTICA_AGENT_ID`、`MULTICA_DAEMON_PORT`、`MULTICA_DSH_SESSION_ROOT`、`mat_` `MULTICA_TOKEN` 或 `multica-task-*` 临时目录），随后复制构造干净 `env`（不修改 `process.env`）；`isPathWithinRoot` 要求双方均为绝对路径，避免任务工作目录下将非路径标量值（如 `OPENCLAW_PROFILE`、URL）相对解析误判为任务目录：

| 类别 | 剥离规则 | 保护边界（不误伤） |
| :--- | :--- | :--- |
| **Multica 任务与守护变量** | 删除所有 `/^MULTICA_/i`（**仅保留 `MULTICA_CA_BUNDLE`**） | 保留企业自定义 CA 信任，一次覆盖全部既有与未来 `MULTICA_*` |
| **任务临时目录** | `TMPDIR`、`TMP`、`TEMP`、`CLAUDE_CODE_TMPDIR`、`GH_CONFIG_DIR`：值命中 `/(?:^|[\\/])multica-task-[^\\/]+(?:[\\/]|$)/` 或位于任一 `taskRootAnchors` 路径下时删除 | 不误伤正常宿主自定义 `TMPDIR` 或 Windows 系统 `TEMP`/`TMP` |
| **任务级 Provider 隔离目录** | `CODEX_HOME`、`CURSOR_DATA_DIR`、`REASONIX_STATE_HOME`、`HERMES_HOME`、`GIT_CONFIG_GLOBAL`、`GIT_CONFIG_SYSTEM` 与其余 `OPENCLAW_*`：值命中 `multica-task-*`、任一 `taskRootAnchors` 或 `/(?:^|[\\/])\.multica(?:[\\/]|$)/` 时删除；`OPENCLAW_INCLUDE_ROOTS` 按 `path.delimiter` 拆分过滤上述命中项，若过滤后为空则删除该键，否则重新拼接保留宿主原有项 | 保留用户在宿主自行设置的独立目录与原有 `OPENCLAW_INCLUDE_ROOTS` 项 |
| **Managed Bot 短期 GitHub Token** | 存在任意 Multica 任务态信号（`MULTICA_TASK_*`、`MULTICA_AGENT_ID`、`MULTICA_DAEMON_PORT`、`MULTICA_DSH_SESSION_ROOT`、`mat_` `MULTICA_TOKEN` 或 `multica-task-*` 临时目录）且 `GH_TOKEN` 以 `ghs_` 开头时删除 | 保留用户个人 `ghp_`/`github_pat_`/`gho_` 凭据 |
| **外层传话筒嵌套/会话标记** | 删除全部 `/^DSH_/i`；删除精确 Claude 嵌套标记 `CLAUDECODE`、`CLAUDE_CODE_ENTRYPOINT`、`CLAUDE_CODE_SSE_PORT`、`CLAUDE_CODE_SESSION_ID`；删除精确 Codex 嵌套标记 `CODEX_THREAD_ID`、`CODEX_MANAGED_BY_NPM`、`CODEX_MANAGED_BY_BUN`、`CODEX_SANDBOX`、`CODEX_SANDBOX_NETWORK_DISABLED`、`CODEX_CI`；删除精确 Cursor 嵌套标记 `CURSOR_MCP_AUTH_SOURCE`、`CURSOR_AGENT`、`CURSOR_CLI`、`CURSOR_TRACE_ID`、`CURSOR_SESSION_ID`、`CURSOR_INVOKED_AS` | 不按 `CLAUDE_CODE_*` 整前缀误删（保护 `CLAUDE_CODE_GIT_BASH_PATH`、`CLAUDE_CODE_USE_BEDROCK` 等用户配置） |
| **继承的 Git 任务覆写** | 删除 `GIT_DIR`、`GIT_WORK_TREE`、`GIT_INDEX_FILE`、`GIT_COMMON_DIR`、`GIT_OBJECT_DIRECTORY`、`GIT_ALTERNATE_OBJECT_DIRECTORIES`、`GIT_PREFIX`、`GIT_SUPER_PREFIX`、`GIT_CONFIG_PARAMETERS`、`GIT_CONFIG_COUNT`、`/^GIT_CONFIG_KEY_\d+$/`、`/^GIT_CONFIG_VALUE_\d+$/`、`GIT_SHALLOW_FILE`，并在任务态下删除 `GIT_CONFIG_NOSYSTEM`（`PWD`/`OLDPWD` 由 `execAcpxAction` 统一删除） | 配合 `execFile(..., { cwd: targetCwd })`，彻底脱离任务临时 `workdir` |

*路径前缀匹配工具 `isPathWithinRoot(candidate, root)` 先做 `resolve` 规范化并校验路径分隔符边界（Windows 下忽略大小写比较），防止 `/foo/bar2` 误匹配 `/foo/bar`。*

### 2.3 Broker 端点、权限与干净宿主守卫

| 项 | POSIX（Linux / macOS） | Windows |
| :--- | :--- | :--- |
| IPC 端点 | `join(homedir(), ".acpx", "relay-broker.sock")` | `\\\\.\\pipe\\acpx-relay-broker-${sha256(resolve(homedir()).toLowerCase()).slice(0, 16)}` |
| 启停互斥锁 | `join(homedir(), ".acpx", ".relay-broker.lock")`（`openSync(..., "wx", 0o600)`） | 同左 |
| 后台启动日志 | `join(homedir(), ".acpx", "relay-broker.log")`（`0o600`） | 同左 |

- **不写冗余 `relay-broker.json` 元数据文件**：运行态信息（`pid`、`startedAt`、`endpoint`、`protocolVersion`、`inFlight`、`scriptPath`）直接由版本无关的 `ping` RPC 实时返回。
- **脚本路径解析**：使用 `fileURLToPath(import.meta.url)` 获取当前 `relay.mjs` 的绝对路径用于 `broker start` 拉起 `broker run`（`cwd: homedir()`、`windowsHide: true`）以及 `ping` 返回的 `scriptPath`（不受相对 `process.argv[1]` 影响）。
- **不暴露额外 ENV 开关**：端点严格由 `homedir()` 推导（测试通过临时 `HOME` / `USERPROFILE` 自动隔离）。
- **POSIX 专属守卫（全部放在 `process.platform !== "win32"` 分支下）**：
  - `broker run` 绑定前校验 `Buffer.byteLength(sockPath, "utf8") < 104`，超限时显式报错；
  - 新建 `~/.acpx` 权限 `0o700`；`listen` 前设 `process.umask(0o077)` 并在 `finally` 恢复，绑定后显式 `chmodSync(sockPath, 0o600)` 并记录 `boundSocketInode = lstatSync(sockPath).ino`。
- **干净宿主环境守卫（`assertCleanHostEnvironment`）**：`broker start` 与 `broker run` 入口命中任一条件即抛 `RelayError("BROKER_ENV_UNSAFE", ...)`：
  1. 存在任意非空 `/^MULTICA_TASK_/` 环境变量；
  2. `MULTICA_AGENT_ID`、`MULTICA_DAEMON_PORT`、`MULTICA_DSH_SESSION_ROOT`、`DSH_SESSION_ROOT` 任一非空，或 `DSH_PROFILE=multica`；
  3. `MULTICA_TOKEN` 去首尾空白后以 `mat_` 开头（放行宿主个人 `mul_` 等 token）；
  4. `TMPDIR` / `TMP` / `TEMP` 命中 `/(?:^|[\\/])multica-task-[^\\/]+(?:[\\/]|$)/`；
  5. 任意祖先目录存在 `.multica/daemon_task_context.json` 或 `.managed_env.json`。

### 2.4 NDJSON RPC 协议与参数校验

- **连接模型**：单连接单请求，服务端使用 **Node 默认 `allowHalfOpen: false`**。客户端写完一行 JSON + `\n` 后保持连接打开直至读完响应行再关闭；客户端崩溃/被杀时服务端即时触发 `socket.on("close")` 并中止对应短命 `acpx` CLI 子进程。
- **大小与超时护栏**：
  - 请求行上限 `64 KB` + 服务端 `5s` 请求行读取超时（读到 `\n` 即清除）；
  - 响应行上限 `33 MB`（覆盖 `ACPX_SHOW_MAX_BUFFER = 32 MB` + 封装）；
  - 客户端控制面（`ping` / `shutdown`）socket 超时 `3_000 ms`（防止 `broker status`/`stop`/`start` 在卡死监听器上无限挂起）；
  - 客户端 `acpx` 动作 socket 超时 = 动作超时 + `5_000 ms`（超时抛 `RelayError("BROKER_TIMEOUT", ...)`）。
- **版本策略（`BROKER_PROTOCOL_VERSION = 1`）**：
  - `ping` 与 `shutdown` **版本无关**（升级后新版 `broker status` / `broker stop` 始终能平滑查询并停掉旧 Broker）；
  - `op: "acpx"` 严格校验 `req.protocolVersion === 1`，不匹配返 `BROKER_PROTOCOL_MISMATCH`；
  - `broker start` 若 `ping` 到活体 Broker 且版本不匹配，以 `BROKER_PROTOCOL_MISMATCH` 报错而非误报 `already_running`。
- **结构化参数校验**（`acpx.ts` 统一执行，Broker 与直连共用；非法参数抛 `RelayError("BROKER_INVALID_REQUEST", ...)`）：
  - `cwd`：`isAbsolute(cwd)` 且 `statSync(cwd).isDirectory()`；
  - `agent`：匹配 `/^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$/`（防参数注入）；
  - `sessionKey`：复用 `validateSessionKey(sessionKey)`；
  - `promptFile`（仅 `prompt`）：`isAbsolute(promptFile)` 且 `statSync(promptFile).isFile()`；
  - `args` 固定由 `acpx.ts` 构造（`prompt` 由执行侧调 `hasAcpxTtl(cwd)` 决定是否加 `--ttl 1800`）。

```ts
export type BrokerRequest =
  | { protocolVersion: number; op: "ping" }
  | { protocolVersion: number; op: "shutdown" }
  | {
      protocolVersion: number;
      op: "acpx";
      action: "ensure" | "show" | "status";
      cwd: string;
      agent: string;
      sessionKey: string;
    }
  | {
      protocolVersion: number;
      op: "acpx";
      action: "prompt";
      cwd: string;
      agent: string;
      sessionKey: string;
      promptFile: string;
    };

export type BrokerResponse =
  | {
      protocolVersion: number;
      ok: true;
      pid?: number;
      startedAt?: string;
      endpoint?: string;
      scriptPath?: string;
      inFlight?: number;
      result?: Record<string, unknown>;
    }
  | {
      protocolVersion: number;
      ok: false;
      errorCode: RelayErrorCode;
      error: string;
    };
```

---

## 3. 并发、生命周期与提示词联动

### 3.1 异步并发与断连回收

- Broker 端每条 `op: "acpx"` 请求独立调用异步 `execAcpxAction`，`MAX_IN_FLIGHT = 64`（超限返 `BROKER_OVERLOADED`），多会话并发零阻塞；
- 客户端在响应写出前断开时，`socket.on("close")` 触发 `AbortController.abort()` → 统一中止器 `SIGTERM` → 2s `.unref()` → `SIGKILL` 清理短命 `acpx` CLI 子进程（已 detached 的 `__queue-owner` 不受影响）。

### 3.2 启停竞争、Stale Socket、优雅退出与日志处理

1. **共享启停互斥锁（`withBrokerLock`）**：`~/.acpx/.relay-broker.lock`（`wx` + 死 PID / >15s 陈旧锁回收，最长等 5s，`finally` 必释放）；`broker run` 绑定前与 `broker stop` 清理死 socket 共用同一把锁，杜绝 TOCTOU 竞争。
2. **`broker start`**：先 `assertCleanHostEnvironment()` → 快速 `ping`（存活且版本匹配返 `already_running`，版本不匹配抛 `BROKER_PROTOCOL_MISMATCH`）→ 记录 `~/.acpx/relay-broker.log` 当前偏移（Broker 未运行且日志 > `1 MB` 时先截断）→ `try/finally` 打开/关闭 `logFd` 以 `detached: true`、`cwd: homedir()`、`windowsHide: true` 启动 `broker run` → 50ms 轮询 `ping`（最长 5s）；若子进程早退先二次 `ping` 消解并发启动竞态，否则仅读取预记录偏移后新增日志抛出错误。
3. **`broker run`**：
   - `assertCleanHostEnvironment()` → 锁内 `ping` 检查（存活报错退出）→ POSIX 下仅 `ECONNREFUSED` 且 `lstatSync(sockPath).isSocket()` 时清理死 socket → 绑定并记录 `boundSocketInode`；
   - **统一幂等 `gracefulShutdown()`**：同时绑定到 `shutdown` RPC、`SIGTERM` 与 `SIGINT`（适配 `supervisord` / `launchd` / `systemd --user` 与 Ctrl-C）：
     - 若由 `shutdown` RPC 触发：先写出 `{ protocolVersion, ok: true, pid }` 并等待 socket `end` 回调 flush 完成；
     - 置 `shuttingDown = true`，调用 `server.close()` 停止接受新连接，并在 POSIX 下校验 `lstatSync(sockPath).ino === boundSocketInode` 后立即 `unlinkSync(sockPath)`；
     - 对所有在途短命 `acpx` 子进程执行 `abortChild`（`SIGTERM` → 2s → `SIGKILL`）并等待全部退出后再 `process.exit(0)`。
4. **`broker status` / `broker stop`**：
   - `status` 实时返回 `running`、`protocolVersion`、`protocolCompatible`、`pid`、`startedAt`、`inFlight`、`scriptPath` 或 `staleSocket`；
   - `stop` 发送版本无关 `shutdown` RPC（3s 超时），拿到 `pid` 后**轮询等待直至端点不可达且 `!isPidAlive(pid)`（最长 5s，覆盖 2s `SIGKILL` 窗口）**，超时显式报错，消除 `broker stop && broker start` 竞态；若初始即不可达，则在 `withBrokerLock` 内二次确认仍不可达且为 POSIX dead socket 时清理残留 socket，返回 `{ ok: true, action: "already_stopped", endpoint }`。

### 3.3 提示词与指南联动

- **`multica-relay.{md,zh.md}`**：
  - 严禁传话筒自行执行 `relay.mjs broker start|run|stop`；
  - 铁律 3 明确豁免：当 `send` 或 `poll` 遭遇 `BROKER_*` 错误（`BROKER_UNAVAILABLE` / `BROKER_PROTOCOL_MISMATCH` / `BROKER_TIMEOUT` / `BROKER_OVERLOADED` / `BROKER_SHUTTING_DOWN`）时，回报失败摘要并**直接提醒用户亲手在干净宿主终端启动/重启 Broker**（附带报错中的启动/重启命令），随后立即停止。
- **`setup.{md,zh.md}`**：
  - 说明 `relay.mjs` 默认已内置跨边界环境清洗与目标 `cwd` 隔离（零常驻进程开箱即用）；
  - 新增可选「平级宿主 Broker（推荐在 DSH/Codex 传话筒或纯血 Agent 需要宿主 `*TOKEN*`/`*KEY*`/`*SECRET*`/`*PASSWORD*` 变量时启用）」一节，给出 `broker start` 与托管前台 `broker run` 用法；
  - 更新 Multica Agent Instructions 模板加入 Broker 故障提醒与禁自启约束。

---

## 4. 关键取舍与边界

1. **为什么双层共存而不二选一**：
   - 仅做直连清洗：对 DSH（`SENSITIVE_ENV_PATTERN = /KEY|PASSWORD|SECRET|TOKEN/i`）与 Codex 传话筒无法恢复已被外层运行时剥掉的宿主凭据变量，也无法区分传话筒 `custom_env` 与宿主同名变量；
   - 仅做强制 Broker：抬高所有新用户/轻量场景的上手与运维门槛；
   - **Broker 优先 + 清洗直连兜底**同时做到「普通场景零配置即稳（直接根治任务态 token 污染与临时目录失效故障）、高要求场景起一次 Broker 即享 100% 原生宿主环境」，且两层共用同一 `execAcpxAction` 实现，仅增加极薄的传输分发判断，不产生双套 `acpx` 执行逻辑。
2. **原生 `acpx` 逃生口保持不变**：已核实 `acpx@0.27.1` 中 `status` / `sessions show` / `sessions watch` / `steer` / `cancel` 均不派生 `__queue-owner`。
3. **升级迁移说明**：已存活的旧 `__queue-owner`（升级前拉起的旧进程）不会自动刷新环境变量，需 `sessions close` 或等待 TTL 退出后重新拉起生效。

---

## 5. 验证策略

在 `packages/cli/test/relay.test.mjs` 通过系统级真实进程与临时 `HOME`（短前缀 `sr-` 防 `sun_path` 超限，零业务代码 mock hook）完成全链路验证：

1. **测试沙箱卫生**：默认沙箱不启动 Broker，先验证零配置直连清洗路径兼容全部既有 14 个用例（含测试长 `HOME` 路径不因 `EINVAL` 报错）；Broker 专项用例在构造干净宿主 env 时剥离潜在宿主 Multica 任务标记，并在 `afterEach` 统一 `broker stop` + `SIGKILL` 兜底回收。
2. **默认跨边界清洗回归（无 Broker）**：传话筒携带完整脏任务 env（`MULTICA_TOKEN=mat_*`、`MULTICA_TASK_*`、`MULTICA_DAEMON_PORT`、`MULTICA_TASK_CONFIG_ROOT`、`MULTICA_CA_BUNDLE`、`TMPDIR=/tmp/multica-task-*`、`DSH_AGENTS_HOME`、`CLAUDECODE=1`、`CLAUDE_CODE_USE_BEDROCK=1`、任务内 `CODEX_HOME`、混合宿主/任务 `OPENCLAW_INCLUDE_ROOTS`、`GIT_CONFIG_COUNT`/`GIT_CONFIG_KEY_0`、`GH_TOKEN=ghs_*`、`PWD`/`OLDPWD`）调用 `relay.mjs send`，验证 `acpxTransport === "direct_sanitized"`、脏变量全剥、合法宿主变量与非任务 `OPENCLAW_INCLUDE_ROOTS` 项保留、`process.cwd() === repoDir`；同时验证 `context` / `poll`（wakeup）/ `link-trail` 调用 `multica` 时仍完整保留当轮 `MULTICA_*`。
3. **宿主 Broker 源头隔离回归（有 Broker）**：Broker 在另一目录启动并携带会被 DSH 剥离的宿主凭据变量（如 `HOST_API_TOKEN`、`HOST_SECRET_KEY`），传话筒缺失这些变量且携带脏任务 env 调用 `relay.mjs send`，验证 `acpxTransport === "broker"`、假 `acpx` 拿到完整宿主凭据、零脏变量、不含陈旧跨仓 `PWD`/`OLDPWD` 且 `process.cwd() === repoDir`。
4. **故障不静默回退与防重复提交**：模拟 Broker 协议版本不匹配（`send` 与 `broker start` 报 `BROKER_PROTOCOL_MISMATCH` 且零本地 `acpx` 调用，`broker status` / `broker stop` 跨版本成功）；模拟 Broker 接通后 EOF 断连（`send` 报 `BROKER_UNAVAILABLE` 且零本地 `acpx` 回退；包含 `cmdSend` 中 `showAcpxSession` 阶段 Broker 报错不被 `catch` 吞掉）。
5. **脏环境启动守卫**：验证 `MULTICA_TASK_*`、`mat_` `MULTICA_TOKEN`、`MULTICA_AGENT_ID`/`DAEMON_PORT`/`DSH_SESSION_ROOT`、`multica-task-*` `TMPDIR`、`.multica/daemon_task_context.json`、`.managed_env.json` 均以 `BROKER_ENV_UNSAFE` 拒启；验证个人 `MULTICA_TOKEN=mul_personal` 放行。
6. **并发、超时、断连与优雅停服**：验证慢/快多会话并行（B 先于 A 完成）、客户端断连中止短命 `acpx` 子进程、`SIGTERM` 触发优雅退出并清理 socket、非零退出码（`exit 27`）与异步超时格式保留、`broker start` 幂等、stale socket 恢复、`broker stop` 等待进程完全退出再返回与非法参数拒绝。
7. **全量构建与检查**：执行 `pnpm typecheck`、`pnpm build:skill`、`pnpm token-report` 与 `pnpm test`。
