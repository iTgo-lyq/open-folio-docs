# 技术方案：SpecTrail 插件零依赖重构、随 Skill 分发、Claude Code `@` 适配与 CLI 自动更新

## 1. 架构总览与数据流

```mermaid
flowchart LR
  RootPkg["root package.json<br/>version + spectrail{}"] --> BuildSkill["scripts/build-skill.mjs<br/>pnpm build:skill"]
  PluginSrc["packages/plugin/src<br/>零 zod/ajv 运行时"] --> BuildSkill
  CliSrc["packages/cli + core"] --> BuildSkill
  BuildSkill --> DistSkill[".agents/skills/spec-trail/<br/>cli.mjs + plugin/*"]
  DistSkill --> CliStatus["Agent/User cli status & cli plugin"]
  UserCfg["~/.config/spectrail/config.json<br/>(.plugin.lock 串行化)"] <--> CliStatus
  CliStatus --> HostInstall["Host Installers<br/>Antigravity / Codex / Claude"]
  HostInstall --> Runtime["server.mjs --host &lt;host&gt;"]
  UserCfg -.->|cliPriority| Runtime
  Runtime -->|execFile + SPECTRAIL_SKIP_PLUGIN_CHECK=1| RepoCli["repo cli.mjs status --json"]
```

核心分层与单一真源：
1. **`packages/core/src/user-config.ts` & `packages/core/src/plugin-install.ts`**：
   - `user-config.ts` 作为用户级配置（`~/.config/spectrail/config.json`）路径、解析、校验与原子写入的**唯一实现**；`packages/plugin` 通过 workspace 依赖 `@open-folio/core` 直接复用它（`esbuild` 仅 tree-shake 该模块进 `server.mjs` / `hook.mjs`，避免重复解析 ENV 与 JSON）。
   - `packages/core/src/lock.ts` 抽离通用 `withDirLock(lockDir, fn, waitMs)`，同时服务 `.spectrail/docs` 锁与 `~/.config/spectrail/.plugin.lock` 全局插件写锁。
   - `plugin-install.ts` 集中实现 SemVer 2.0 比较、`PluginMeta` 校验、三宿主安装器（Antigravity / Codex / Claude）及 `cli status` 升级状态机。
2. **`packages/plugin/src/`**：
   - `mcp-stdio.ts`：零依赖 MCP stdio JSON-RPC 2.0 服务端（NDJSON framing、`initialize` 版本协商、`ping`、`tools/list`、`tools/call`、`resources/list`、`resources/templates/list`、`resources/read`、服务端发起 `roots/list` 及超时清理）。
   - `mcp-app-client.ts`：零依赖 MCP Apps `postMessage` JSON-RPC 2.0 客户端（`ui/initialize`、`ping`、`tools/call`、`ui/update-model-context`、`ui/message`、`ui/resource-teardown`、auto-resize `ResizeObserver`、主题与 CSS 变量同步）。
   - `entry.ts`：统一单入口，解析 `--host antigravity|codex|claude`（缺失或非法时显式报错退出），分别挂载对应能力模块（`antigravity.ts` / `codex.ts` / `claude.ts`）。
   - `trails.ts`：共享快照扫描、`cli status --json` 宽容解析与多 CLI 候选路径探测（读取 `user-config.ts` 的 `cliPriority` → 同目录 `meta.json` 的 `cliPriority` → 默认 `.agents/skills/spec-trail/cli.mjs`）；错误提示与 `nextCommand` 统一使用命中的相对 CLI 路径。
   - `client.ts`：移除编译期 `__CODEX__` 宏，改为运行期读取 `document.documentElement.dataset.host === "codex"`，单份未压缩 `ui.html` 服务 Antigravity 与 Codex。
3. **`packages/cli/src/commands/plugin.ts` & `status.ts`**：
   - 提供 `cli plugin status|install|disable|ignore-upstream`；
   - 在 `cli status` 中接入纯本地插件检查与偏好源自动更新；当子进程携带内部标记 `SPECTRAIL_SKIP_PLUGIN_CHECK=1`（由插件 `trails.ts` / `hook.ts` 刷新 `cli status --json` 时注入，保持 CLI 参数仍为 `["status", "--json"]` 以完全兼容旧仓库 `cli.mjs`）时跳过插件检查与全局写入，彻底消除递归自更新与竞态。

---

## 2. 核心契约与数据结构

### 2.1 根 `package.json` 发行元信息（唯一真源）

根 `package.json` 可选配置 `spectrail` 字段（上游仓库缺省即代表上游）：

```ts
export interface DistributionConfig {
  /** 默认 "upstream"；下游 fork 填写非空标识符（不含空白），如 "internal"。 */
  origin: string;
  /** 上游固定等于 root package.json version；下游必填合法 semver，缺失或非法时构建失败。 */
  upstreamBaseVersion: string;
  /** 可选：内置默认 CLI 探测顺序（相对仓库根路径），自动去重并保证以 ".agents/skills/spec-trail/cli.mjs" 兜底。 */
  cliPriority: string[];
  /** 可选：Codex .mcp.json 追加透传的环境变量名（与上游默认 env_vars 合并去重）。 */
  extraCodexEnvVars: string[];
}
```

### 2.2 Skill 内嵌插件包（`.agents/skills/spec-trail/plugin/`）

由共享构建助手 `scripts/lib/build-plugin-bundle.mjs` 驱动，`pnpm build:skill` 原子产出（**全部未混淆 `minify: false`**，保持行级 diff 清晰与可审计性）：
- `meta.json`：
  ```json
  {
    "schemaVersion": 1,
    "name": "spectrail-trails",
    "origin": "upstream",
    "version": "1.1.0",
    "upstreamBaseVersion": "1.1.0",
    "cliPriority": [".agents/skills/spec-trail/cli.mjs"],
    "extraCodexEnvVars": []
  }
  ```
- `server.mjs`：统一三宿主 MCP stdio 服务（打包 `entry.ts`，含轻量 `smol-toml`，无 `zod`/`ajv`/`@modelcontextprotocol/*`）。
- `hook.mjs`：Antigravity 会话与预取 Hook。
- `ui.html`：统一未压缩 Antigravity + Codex MCP App HTML（内联 `template.html` + 未压缩 `client.ts`）。
- `logo.svg`、`AGENTS.md`、`README.md`、`CODEX.md`。

> CLI 解析当前仓库内置插件包目录：
> 1. 若当前执行脚本位于 `.agents/skills/<name>/cli.mjs`（分发模式），使用同目录 `join(dirname(scriptPath), "plugin")`；
> 2. 否则（源码开发/测试模式 `packages/cli/src/index.ts`），仅解析目标工作区 `<cwdRepoRoot>/.agents/skills/spec-trail/plugin`，绝不回退读取其他仓库的插件包。

### 2.3 用户级配置（`~/.config/spectrail/config.json`）

集中于 `packages/core/src/user-config.ts`：
- 路径：`process.env.SPECTRAIL_CONFIG?.trim() || join(process.env.XDG_CONFIG_HOME || join(homedir(), ".config"), "spectrail", "config.json")`。
- 全局写锁目录：`join(dirname(configPath), ".plugin.lock")`，串行化 `config.json`、各宿主目录替换与 `~/.claude.json` 写入。
- Schema：
  ```ts
  export type PluginHost = "antigravity" | "codex" | "claude";

  export interface InstalledPluginState {
    origin: string;
    version: string;
    upstreamBaseVersion: string;
    hosts: PluginHost[];
    updatedAt: string;
  }

  export interface UserPluginConfig {
    enabled: boolean;
    hosts: PluginHost[];
    preferredOrigin: string;
    cliPriority?: string[];
    ignoredUpstreamVersion?: string;
    installed?: InstalledPluginState;
  }

  export interface UserConfig {
    schemaVersion: 1;
    plugin?: UserPluginConfig;
  }
  ```
- 校验策略（fail-fast）：
  - 文件不存在 → `{ exists: false, config: null, error: null }`；
  - 文件存在但 JSON 损坏、`schemaVersion !== 1`、`hosts` 含非法宿主、`enabled === true` 但 `hosts` 为空、`cliPriority` 含绝对路径或 `..` 等 → 返回 `{ exists: true, config: null, error }`；在 `cli plugin` 命令中抛出 `ErrorCode: "CONFIG_ERROR"`（新增到 `packages/core/src/types.ts`），在 `cli status` 中上报 `plugin.state = "config-error"` 与明确待办，**绝不静默覆盖损坏文件**。
- 原子写入：写同目录临时文件 + `renameSync`，失败清理临时文件。

### 2.4 宿主安装目标与统一 `meta.json` / `ui.html` 定位

为彻底消除跨布局路径不一致，**每个宿主的 `dist/` 下均与 `server.mjs` 同目录放置 `meta.json`（及需要 UI 时的 `ui.html`）**。运行时一律通过 `new URL("./meta.json", import.meta.url)` 与 `new URL("./ui.html", import.meta.url)` 读取（Antigravity 保留 `SPECTRAIL_INLINE_HTML` 仅用于调试覆盖）。

| 宿主 | 全局安装目录 | 入口命令与参数 | 写入文件与注册动作 |
| :--- | :--- | :--- | :--- |
| `antigravity` | `join(homedir(), ".gemini/config/plugins/spectrail-trails")` | `node ${PLUGIN_ROOT}/dist/server.mjs --host antigravity` | `plugin.json`、`mcp_config.json`、`hooks.json`、`rules/AGENTS.md`、`README.md`、`assets/logo.svg`、`dist/{server.mjs,hook.mjs,ui.html,meta.json}` |
| `codex` | `join(homedir(), ".local/share/spectrail-trails/codex")` | `node <abs>/plugins/spectrail-trails/dist/server.mjs --host codex` | `.agents/plugins/marketplace.json`、`plugins/spectrail-trails/{.codex-plugin/plugin.json,.mcp.json,README.md,assets/logo.svg,dist/{server.mjs,ui.html,meta.json}}`；`.mcp.json` 默认 `env_vars` 固定包含 `["CODEX_HOME", "XDG_CONFIG_HOME", "SPECTRAIL_CONFIG", "HTTP_PROXY", "HTTPS_PROXY", "NO_PROXY", "http_proxy", "https_proxy", "no_proxy"]` 并合并 `meta.extraCodexEnvVars`；执行 `codex plugin marketplace add <dir>` 与 `codex plugin add spectrail-trails@spectrail-local`（`stdio: "pipe"`，超时 15s） |
| `claude` | `join(homedir(), ".local/share/spectrail-trails/claude")` | `node <abs>/dist/server.mjs --host claude` | `dist/{server.mjs,meta.json}`；在全局写锁内原子合并 `join(homedir(), ".claude.json")` 的 `mcpServers.spectrail = { type: "stdio", command: "node", args: ["<abs>/dist/server.mjs", "--host", "claude"], env: {} }`（保留其他全部键；若 `~/.claude.json` 存在但 JSON 损坏，抛 `CONFIG_ERROR` 拒绝覆盖） |

**失败与部分失败语义**：
- 致命错误（文件写入失败、`~/.claude.json` JSON 损坏等）：立即中止，不更新 `config.plugin.installed`，记录 `auto-update-failed` / 抛出 `CONFIG_ERROR` 供修复后重试。
- 非致命注册告警（Codex 全部插件文件与 `.mcp.json` 已原子写入完毕，仅外部 `codex` CLI 缺失、超时或退出非零）：文件更新视为已完成并写入 `installed`（避免后续 `cli status` 陷入死循环重试），同时将明确警告写入返回 `warnings` 与 `actions`（提示用户手动运行 `codex plugin marketplace add ...` / `codex plugin add ...`）。

### 2.5 `cli status` 插件检查与自动更新状态机

运行位置：在 `runStatus` 末尾、**所有 3 条返回路径（`renderMissingWorkflowOutput`、`renderMissingDocOutput`、`renderStatusOutput`）之前统一执行一次**（若环境变量 `SPECTRAIL_SKIP_PLUGIN_CHECK=1` 或当前仓库不存在 `plugin/meta.json`，直接返回 `pluginCheck = null` 跳过）。

```ts
export type PluginCheckState =
  | "none"
  | "config-error"
  | "unconfigured"
  | "disabled"
  | "auto-updated"
  | "auto-update-failed"
  | "up-to-date"
  | "upstream-ahead"
  | "upstream-ignored"
  | "non-preferred";

export interface PluginStatusSummary {
  state: PluginCheckState;
  configPath: string;
  available?: { origin: string; version: string; upstreamBaseVersion: string };
  installed?: InstalledPluginState;
  preferredOrigin?: string;
  ignoredUpstreamVersion?: string;
  warnings?: string[];
  error?: string;
}
```

状态判定与不变量（纯函数评估 + 持 `.plugin.lock` 执行写入）：
1. **SemVer 2.0 比较**：解析 `major.minor.patch` 与可选 prerelease，禁止字典序比较。
2. **首次未配置（`unconfigured`）**：不探测宿主目录、不写配置、不安装；向 `actions` 追加待办引导 Agent 明确询问用户是否安装及具体宿主列表（同意执行 `cli plugin install --hosts <列表>`，拒绝执行 `cli plugin disable`）。
3. **已禁用（`disabled`）**：静默跳过，不输出待办。
4. **偏好源自动更新（`repoMeta.origin === pluginCfg.preferredOrigin`）**：
   - 满足以下任一即触发自动更新：
     - 尚未安装（`!installed`）；
     - 同源有更高版本：`installed.origin === repoMeta.origin && compareSemver(repoMeta.version, installed.version) > 0`；
     - 跨源切回偏好源且不降级上游基线：`installed.origin !== repoMeta.origin && compareSemver(repoMeta.upstreamBaseVersion, installed.upstreamBaseVersion) >= 0`（防止用户刚用 `--force` 临时切到更高上游版本后，回到滞后下游仓被静默降级）；
     - 任一已选宿主目录下的 `dist/meta.json` 缺失，或与当前已装 `(origin, version)` 不一致（且当前仓版本 `>=` 已装版本）。
   - 自动更新成功后写入新 `installed`、**清空 `ignoredUpstreamVersion`**，在文本输出增加 `- 插件：已自动更新 <origin>@<version>（宿主：...；重载宿主后生效）`（若有非致命告警则追加到 `actions`）。
5. **非偏好源 + 上游超前提醒（`repoMeta.origin !== pluginCfg.preferredOrigin && repoMeta.origin === "upstream"`）**：
   - 当 `installed` 存在且 `compareSemver(repoMeta.version, installed.upstreamBaseVersion) > 0`：
     - 若 `ignoredUpstreamVersion` 存在且 `compareSemver(repoMeta.version, ignoredUpstreamVersion) <= 0` → `upstream-ignored`（静默）；
     - 否则 → `upstream-ahead`，向 `actions` 追加提醒（说明上游版本与已装偏好源所基于的上游版本差异，并给出选项：同步下游后再更新、`cli plugin install --force` 临时切换、或 `cli plugin ignore-upstream <version>` 忽略该版本）。
6. **`status --json` 输出**：在顶层新增 `plugin: PluginStatusSummary | null` 字段（严格 additive-only，不破坏已有消费方）。

### 2.6 CLI `plugin` 子命令契约

所有 `plugin` 子命令均不触碰 `.spectrail/docs` 远端同步：
- `cli plugin status [--json]`：无需当前仓库包含 `plugin/` 也可运行；输出用户配置路径、配置状态、当前仓内置插件（若有）与各宿主安装详情。
- `cli plugin install [--hosts <a,b,c>] [--preferred-origin <origin>] [--cli-priority <p1,p2>] [--force] [--json]`：
  - 要求当前仓库存在合法 `plugin/meta.json`；
  - `--hosts` 仅接受 `antigravity|codex|claude`（逗号分隔去重）；未传时沿用已有 `config.plugin.hosts`，若仍为空直接抛 `INVALID_ARGS`（绝不探测宿主）；
  - 跨源保护：已有 `preferredOrigin` 且 `repoMeta.origin !== preferredOrigin` 时，除非传 `--force` 或显式传 `--preferred-origin <repoMeta.origin>`，否则抛 `GATE_FAILED` 拒绝覆盖；
  - `--force` 切换非偏好源时默认保留原 `preferredOrigin`（若要永久切换偏好源可同时传 `--preferred-origin`）；
  - 安装成功后写入 `enabled: true`、`hosts`、`preferredOrigin`、`cliPriority`、`installed`，并**清空 `ignoredUpstreamVersion`**。
- `cli plugin disable [--json]`：无需当前仓库包含 `plugin/`；持久化 `enabled: false`、`hosts: []`（保留原 `preferredOrigin` / `cliPriority` 便于重开）。
- `cli plugin ignore-upstream <version> [--json]`：无需当前仓库包含 `plugin/`；校验 `<version>` 为合法 Semver 且当前 `plugin.enabled === true`，持久化 `ignoredUpstreamVersion`。

### 2.7 多 CLI 候选路径探测（插件运行时）

`packages/plugin/src/trails.ts` 提供 `resolveRepoCliPath(workspacePath)`（`hook.ts` 预取复用同一函数）：
1. 按优先级去重合并候选相对路径：
   - `readUserConfig()`（来自 `@open-folio/core`）中的 `plugin.cliPriority`（配置损坏时安全忽略并回退）；
   - 同目录 `new URL("./meta.json", import.meta.url)` 中的 `cliPriority`；
   - 兜底 `".agents/skills/spec-trail/cli.mjs"`。
2. 校验每条候选为安全相对路径（非绝对路径、规范化后不以 `..` 开头），返回首个 `existsSync(join(workspacePath, relPath))` 命中项（包含 `relPath` 与 `absPath`）。
3. `runCliStatus` 与 `hook.ts` 执行 `node <absPath> status --json` 时注入 `env: { ...process.env, SPECTRAIL_SKIP_PLUGIN_CHECK: "1" }`；`parseCliExecResult` 的 `nextCommand` 与缺失 CLI 提示使用命中的 `relPath`（未命中时展示首选候选路径）。

### 2.8 Claude Code `--host claude` MCP 行为

- `capabilities: { resources: {} }`，无 tools，无 HTML UI。
- 工作区解析复用与 Codex 一致的 `findWorkspace(process.cwd())`（向上找 `.spectrail/workflow.json`，遇到 `.git` 根即停）。
- `resources/list`：按「活跃 Change → 待合入 Change → 活跃 Topic → 活跃 Spike」返回：
  ```ts
  {
    uri: `spectrail://trails/${workspaceId}/${item.group}/${item.kind}/${encodeURIComponent(basename(item.relDir))}`,
    name: `${item.pillLabel} · ${item.title}`,
    description: item.branch ? `${item.relDir} (${item.branch})` : item.relDir,
    mimeType: "text/plain",
  }
  ```
  未接入工作区返回 `{ resources: [] }`。
- `resources/templates/list`：返回 `{ resourceTemplates: [] }`。
- `resources/read`：按实时本地快照精确匹配完整 URI，命中返回 `{ contents: [{ uri, mimeType: "text/plain", text: item.attachContextText }] }`，失效或越界返回 JSON-RPC `-32602` 错误（消息含 `失效`）。

---

## 3. 零依赖协议层契约细节

1. **MCP stdio (`packages/plugin/src/mcp-stdio.ts`)**：
   - UTF-8 `StringDecoder` 按 `\n` 拆帧，兼容分片/粘包与 `\r\n`；绝不向 `stdout` 打印非 JSON-RPC 内容。
   - 支持服务端方法：`initialize`（协商版本 `["2025-11-25", "2025-06-18", "2025-03-26", "2024-11-05", "2024-10-07"]`，未命中时返回最新支持版本 `"2025-11-25"`）、`ping` → `{}`、`tools/list`（Codex 严格工具带 `additionalProperties: false` 与 `required`）、`tools/call`（按 `Object.hasOwn` 严格校验入参，非法返回 `{ isError: true, content: [{ type: "text", text }] }`）、`resources/list`、`resources/templates/list`、`resources/read`。
   - 支持服务端主动请求 `request("roots/list", {}, { timeout })`（独立请求 ID 前缀 `srv-<n>` + 超时清理）。
   - 支持通知忽略：`notifications/initialized`、`notifications/cancelled`。
2. **MCP Apps Client (`packages/plugin/src/mcp-app-client.ts`)**：
   - 监听 `window.addEventListener("message")`（校验 `event.source === window.parent` 与 `jsonrpc === "2.0"`），响应宿主发来的 `ping` → `{}` 与 `ui/resource-teardown` → `{}`。
   - `connect()` 发 `ui/initialize`（`protocolVersion: "2026-01-26"`）→ 缓存 `hostCapabilities` / `hostContext` / `hostInfo` → 发 `ui/notifications/initialized` → 对 `inline` 挂载 `ResizeObserver` 发送 `ui/notifications/size-changed`。
   - 提供 `callServerTool`、`updateModelContext`、`sendMessage`、`applyDocumentTheme`、`applyHostStyleVariables`。
3. **依赖收敛**：`packages/plugin/package.json` 仅保留 `@open-folio/core` 与 `smol-toml` 为运行时依赖；彻底移除 `zod` 与 `@modelcontextprotocol/ext-apps`；`@modelcontextprotocol/sdk` 仅留作 `devDependencies` 专供 `plugin.test.mjs` 的官方客户端兼容性测试。

---

## 4. 验证策略

1. **Core 单元测试（`packages/core/test/plugin-manager.test.mjs`）**：SemVer 比较、`user-config.ts` fail-fast 校验与原子写、`.plugin.lock` 锁、三宿主安装（含 `~/.claude.json` 保留原键与损坏拒绝、Codex `env_vars` 含 `XDG_CONFIG_HOME`/`SPECTRAIL_CONFIG`、缺失 `codex` CLI 降级告警）、完整状态机（未配置/禁用/偏好源自动升级/跨源防降级/上游超前提醒/忽略与更新清空忽略）。
2. **Plugin 端到端测试（`packages/plugin/test/plugin.test.mjs`）**：
   - 使用官方 `@modelcontextprotocol/sdk` Client 全量通过既有 Antigravity 与 Codex 测试（含 `ping`、`resources/templates/list`、严格入参拒绝、`openai/mentions`、共享线程信任与 MCP roots）；
   - 新增 Claude Code `--host claude` 端到端测试（`resources/list`、`resources/read`、Git 根隔离、失效 URI 拒绝）；
   - 新增多 CLI 优先级探测与 `SPECTRAIL_SKIP_PLUGIN_CHECK=1` 透传测试；
   - 新增 `mcp-app-client` 单元测试（握手、`ping`、`ui/resource-teardown`、工具调用、上下文更新、主题变量）。
3. **CLI 端到端与构建验证（`packages/cli/test/cli.test.mjs` + `pnpm build:skill`）**：
   - 测试夹具隔离 `SPECTRAIL_CONFIG` / `HOME`；
   - 验证 `pnpm build:skill` 产出 `.agents/skills/spec-trail/plugin/` 未混淆、零 `zod`/`ajv`、体积 < 200 KB，及下游缺 `upstreamBaseVersion` 构建报错；
   - 验证 `cli status`（3 条返回路径）与 `cli plugin status|install|disable|ignore-upstream` 全状态机；
   - 全仓 `pnpm typecheck && pnpm test && pnpm token-report`。
