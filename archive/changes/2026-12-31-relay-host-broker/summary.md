# 一屏决策摘要：Relay 双层环境隔离（`relay-host-broker`）

- **当前阶段**：`discuss`（双层方案已完成需求、技术设计、实施计划修订并通过新一轮独立评审，结论 `Human review not needed`）

## 核心机制

- **双层共存，共用同一异步 `acpx` 执行内核**（`index.ts → broker.ts → acpx.ts + bindings.ts`，单向无环）：
  1. **默认层（零配置开箱即用）**：当宿主 Broker 未运行（POSIX 先判 `existsSync` 防超长 `HOME` 触发 `EINVAL`，或建连前 `ENOENT`/`ECONNREFUSED`）时，自动走跨边界清洗直连（`acpxTransport: "direct_sanitized"`），剥离 `MULTICA_*`（仅保留 `MULTICA_CA_BUNDLE`）、`multica-task-*` 与任务根锚点临时/隔离目录、`OPENCLAW_INCLUDE_ROOTS` 任务项、Managed Bot `ghs_` `GH_TOKEN`、`DSH_*`、精确 Claude/Codex/Cursor 嵌套标记、Git 任务覆写（含 `GIT_CONFIG_KEY_*`/`VALUE_*`）及 `PWD`/`OLDPWD`，并在目标业务仓 `cwd` 中执行 `acpx`。
  2. **可选源头隔离层（100% 宿主原生环境）**：在干净宿主终端运行 `relay.mjs broker start`（或托管前台 `broker run`，另支持 `status` / `stop`），整机单用户共享 `~/.acpx/relay-broker.sock`（`0600`，Windows 为用户隔离 named pipe），全异步多会话并发（上限 `64`），完整保留被 DSH/Codex 剥离的宿主 `*TOKEN*`/`*KEY*`/`*SECRET*`/`*PASSWORD*` 环境变量（`acpxTransport: "broker"`）。
- **双向守卫与不吞错语义**：
  - Broker 启动拒绝任何 Multica 任务态环境或 `.multica/daemon_task_context.json`/`.managed_env.json`（`BROKER_ENV_UNSAFE`，放行个人 `mul_` token）；
  - 一旦连上 Broker，协议不匹配（`BROKER_PROTOCOL_MISMATCH`）、建连后 `EOF`（`BROKER_UNAVAILABLE`）、超时（`BROKER_TIMEOUT`）或 `acpx` 报错均显式失败，绝不静默回退造成重复提交；
  - `multica-relay.{md,zh.md}` 与 `setup.{md,zh.md}` 明确禁传话筒自启 Broker，并在遇 `BROKER_*` 错误时直接提醒用户亲手在干净宿主终端启动/重启 Broker。

## 关键取舍与非目标

- **为什么双层并用**：DSH（`/KEY|PASSWORD|SECRET|TOKEN/i`）与 Codex 默认剥离宿主凭据变量（仅 Multica 桥豁免了 `mat_` `MULTICA_TOKEN`），仅清洗无法找回宿主 `*TOKEN*`/`*KEY*`；仅强制 Broker 又抬高普通接入成本。双层共享一套 `execAcpxAction` 实现，零重复执行逻辑。
- **不写冗余元数据文件 & 不改 `client.ts`**：运行态由版本无关的 `ping` 实时返回（跨版本 `status`/`stop` 始终可用）；传话筒自身的 `context`/`poll`/`link-trail` 继续使用当轮合法 `MULTICA_*`；原生 `acpx` 只读/控制逃生口（`status`/`show`/`watch`/`steer`/`cancel`）保持不变。

## 风险、不可逆影响与恢复

- **无不可逆持久化变更**：完全隔离在 `packages/cli/src/relay/` 与 Skill/Specs 文档内，随时可回滚。
- **已存活旧会话需重启**：升级前已启动并固化脏环境的旧 `acpx __queue-owner`不会热更新环境，需 `sessions close` 或等 TTL 退出后重新拉起。
- **优雅停服与升级**：`broker run` 统一处理 `shutdown` RPC、`SIGTERM` 与 `SIGINT` 清理 socket 并中止在途短命子进程；`broker stop` 等端点不可达且 PID 退出后返回，支持平滑 `broker stop && broker start`。

## 待确认项 / 默认假设

- 在 `open-folio`（目标分支 `develop`）切出 `change/relay-host-broker` 落地实现与全量验证。
