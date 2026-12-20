# 技术设计：`cli status` 自动检查 SpecTrail 新版本

## 1. 整体机制与数据流

将更新检查逻辑收敛在 `packages/core/src/update-check.ts`，通过 Node.js 20+ 内置 `fetch` + `AbortSignal.timeout` 与 `~/.config/spectrail/update-check.json` 实现零依赖、带节流的轻量检查；`cli status` 在解析 `repoRoot` 后即并发发起检查，与 `syncDocRepo` 及 PR 状态核对重叠执行，不增加正常路径延迟。

```mermaid
flowchart LR
  S["cli status"] --> F{"--skip-update-check\n或 --skip-plugin-check?"}
  F -- "是" --> N["update: null（零联网）"]
  F -- "否" --> V["读取仓内 version.json"]
  V -- "缺失/无效" --> N
  V --> C["读取 config.json.updateCheck"]
  C -- "enabled === false" --> D["disabled"]
  C --> U{"解析检查源 URL"}
  U -- "非 upstream 且无 updateCheckUrl" --> O["unsupported-origin"]
  U -- "有效 URL" --> K{"update-check.json 缓存命中?\n(成功 3h / 失败 15m)"}
  K -- "命中" --> CMP["compareSemver 比较 & 过滤 ignoredVersion"]
  K -- "未命中/过期" --> H["GET (redirect: manual, 1.5s timeout)\n30x Location 或 200 JSON"]
  H --> W["原子写缓存（最多保留 20 源）"]
  W --> CMP
  CMP --> R["纯文本仅在 update-available 输出一行\nJSON 输出 update 字段"]
```

## 2. 共享契约与数据结构

### 2.1 分发元信息（`package.json` → `version.json`）

- `scripts/lib/build-plugin-bundle.mjs` 的 `resolveDistributionMeta(rootPkg)` 扩展读取可选 `rootPkg.spectrail.updateCheckUrl`：
  - 必须是合法 `http:` / `https:` URL，禁止嵌入 `username` / `password`，长度 ≤ 2048；非法时在构建期直接报错失败。
  - **隔离 `plugin/meta.json`**：写入 `plugin/meta.json` 时剥离 `updateCheckUrl`（`plugin/meta.json` 不消费该字段），仅由 `scripts/build-skill.mjs` 写入 `.agents/skills/spec-trail/version.json`。
- `scripts/build-skill.mjs` 仅在 `meta.updateCheckUrl` 存在时写入 `.agents/skills/spec-trail/version.json`：

```json
{
  "version": "1.12.0",
  "origin": "upstream",
  "upstreamBaseVersion": "1.12.0",
  "updateCheckUrl": "https://..."
}
```

- `packages/core/src/update-check.ts` 提供 `readRepoVersionMeta(filePath)`，在运行时复刻同样的校验（`version` / `origin` / `upstreamBaseVersion` 及可选 `updateCheckUrl` 的 `http:`/`https:`、无凭据、长度 ≤ 2048 规则）。
- 在 `packages/cli/src/commands/plugin.ts` 提取共享 helper `resolveRepoSkillAsset(repoRoot, relPath)`（规范路径包含检查：仅允许 `repoRoot` 内 `process.argv[1]` 兄弟路径或 `.agents/skills/spec-trail/<relPath>`），供 `resolveBundledPluginDir` 与 `status.ts` 的 `resolveRepoVersionFile` 共同复用。

### 2.2 用户级配置（`packages/core/src/user-config.ts`）

```ts
export interface UserUpdateCheckConfig {
  enabled?: boolean;
  ignoredVersion?: string;
}

export interface UserConfig {
  schemaVersion: 1;
  plugin?: UserPluginConfig;
  updateCheck?: UserUpdateCheckConfig;
}
```

- `validateUserConfig` 在 `plugin === undefined` 早退路径与 `plugin !== undefined` 常规路径均校验并保留 `updateCheck`：若存在须为普通对象；`enabled`（若提供）须为 boolean；`ignoredVersion`（若提供）须通过 `isValidSemver`。
- 新增 `getUpdateCheckCachePath(configPath?: string)`，返回 `join(dirname(getUserConfigPath(configPath)), "update-check.json")`。
- **防止插件写配置覆盖用户偏好**：`packages/core/src/plugin-install.ts` 中全部 4 处 `writeUserConfig` 调用点（`reconcilePluginStatus`、`installPluginCommandAction`、`disablePluginCommandAction`、`ignoreUpstreamCommandAction`）均须保留已有 `cfgRes.config?.updateCheck`（以及 `reconcilePluginStatus` 锁内重读后的 `lockedCfgRes.config?.updateCheck`）。

### 2.3 更新检查引擎（`packages/core/src/update-check.ts`，由 `packages/core/src/index.ts` 导出）

- 常量：
  - `DEFAULT_UPSTREAM_UPDATE_CHECK_URL = "https://github.com/iTgo-lyq/open-folio/releases/latest"`
  - `UPDATE_CHECK_TTL_MS = 3 * 60 * 60 * 1000`（3 小时）
  - `UPDATE_CHECK_FAILURE_TTL_MS = 15 * 60 * 1000`（15 分钟失败冷却，防止离线环境每次 `status` 都等 1.5s）
  - `UPDATE_CHECK_TIMEOUT_MS = 1_500`
  - `MAX_CACHE_SOURCES = 20`
  - `MAX_RESPONSE_BYTES = 16_384`
- 核心类型：

```ts
export type UpdateCheckState =
  | "update-available"
  | "up-to-date"
  | "disabled"
  | "ignored"
  | "unsupported-origin"
  | "check-failed";

export interface UpdateCheckSummary {
  state: UpdateCheckState;
  origin: string;
  currentVersion: string;
  latestVersion?: string;
  ignoredVersion?: string;
  checkedAt?: string;
  cached?: boolean;
}
```

- 缓存文件结构（`~/.config/spectrail/update-check.json`）：

```json
{
  "schemaVersion": 1,
  "sources": {
    "https://github.com/iTgo-lyq/open-folio/releases/latest": {
      "ok": true,
      "latestVersion": "1.13.0",
      "checkedAt": "2026-12-20T16:00:00.000Z"
    }
  }
}
```

- 解析规则（仅接收稳定版，拒绝带 `-` 预发布后缀）：
  - **配置前置读取（同步 fail-closed）**：`checkForUpdates` 在发起任何 `await fetch(...)` 之前同步读取 `config.json`（避免与同一 `status` 流程中的 `reconcilePluginStatus` 写入交错）。若 `cfgRes.error !== null`，跳过联网且不写冷却缓存，直接返回 `{ state: "check-failed", origin, currentVersion }`。
  - **重定向 `301|302|303|307|308`**：立即 `res.body?.cancel().catch(() => {})` 释放连接；以 `checkUrl` 为基准 `new URL(location, checkUrl)`，断言 `http:`/`https:` 协议后对 `resolvedUrl.pathname` 匹配 `/\/(?:releases\/tag|tag)\/v?([^/?#]+)\/?$/i`，提取并校验 `isValidSemver(v) && !v.includes("-")`。
  - **HTTP `200`**：按流式/上限 `MAX_RESPONSE_BYTES`（16 KB）读取响应体并解析 JSON，提取 `version` 或 `tag_name`（去除前导 `v`），校验 `isValidSemver(v) && !v.includes("-")`。
  - 其余状态码均立即 `res.body?.cancel().catch(() => {})` 并视作失败；超时、网络错误、非法 URL、非 JSON 或非法版本号均写入 15 分钟冷却缓存并返回 `check-failed`。
- 原子写缓存：写临时文件后 `renameSync`，按 `checkedAt` 降序截断最多 `MAX_CACHE_SOURCES`（20）条，只读环境或写入异常静默忽略。
- 版本比较：复用 `compareSemver`；仅当 `compareSemver(latestVersion, currentVersion) > 0` 时才检查 `ignoredVersion`（若 `compareSemver(latestVersion, ignoredVersion) <= 0` 返回 `ignored`，否则 `update-available`）。

### 2.4 CLI 集成（`packages/cli/src/commands/status.ts` / `status-render.ts` / `help.ts`）

- `runStatus` 新增布尔参数 `"skip-update-check": { type: "boolean" }`。
- `skipUpdateCheck = getBoolFlag(parsed, "skip-update-check") || skipPluginCheck;`（让 `packages/plugin` 现有的 `["status", "--json", "--skip-plugin-check"]` 无需改动即可自动跳过更新检查，对旧仓零破坏）。
- 在 `repoRoot` 解析完毕后立即启动 `updateCheckPromise`（与文档仓同步/PR 查询并发），并在 3 个渲染入口（`renderMissingWorkflowOutput`、`renderMissingDocOutput`、`renderStatusOutput`）统一消费 `await updateCheckPromise`：
  - **纯文本**：仅当 `update?.state === "update-available"` 时在插件状态行附近输出：
    `- 更新：发现 SpecTrail 新版本 \`${update.latestVersion}\`（当前 \`${update.currentVersion}\`）`
    不输出升级命令，不加入 `actions` 待办。
  - **JSON**：始终包含 `update: UpdateCheckSummary | null`。
- `packages/cli/src/help.ts` 的 `status` 帮助补充 `--skip-update-check` 及 `--skip-plugin-check` 联动跳过说明。

## 3. 失败路径、并发与边界保护

- 并发发起的 `updateCheckPromise` 内部捕获全部异常，保证绝不产生未处理的 Promise Rejection，也不改变 `cli status` 退出码。
- 缓存文件损坏或缺失时直接忽略并视作未命中，不报错。
- 临时文件写入失败时清理残留 tmp 并静默忽略，确保只读 HOME / 沙箱环境中 `status` 照常运行。
- `response.body` 若超过 `MAX_RESPONSE_BYTES` 立即取消读取并视为失败，防止异常端点返回超大响应体。
- 不加环境变量开关，符合仓内「ENV 克制暴露、配置集中校验」规范。

## 4. 关键取舍

- **不修改 `packages/plugin` 的 `CLI_STATUS_ARGS`**：避免本机全局插件升级后对仍停留在旧版 `cli.mjs` 的业务仓报 `INVALID_ARGS: 未知选项：--skip-update-check`。
- **不走 GitHub REST API**：用 `releases/latest` 的 `redirect: "manual"` `Location` 头规避共享出口 IP 的 60 次/小时限流。
- **成功 3h / 失败 15m TTL**：满足用户要求的 3 小时检查间隔，同时避免离线时每次 `status` 重复等待 1.5s 超时。
- **不输出升级命令与待办**：按用户确认保持提示极简，不打扰 Agent 或强推特定安装命令。

## 5. 验证策略

- **核心层测试（`packages/core/test/update-check.test.mjs` 与 `plugin-manager.test.mjs`）**：使用真实本地 `node:http` stub 服务（不向业务代码加测试钩子），在 `update-check.test.mjs` 精炼覆盖 302 重定向（含 query string）解析、200 JSON 自定义 URL、预发布版拒收、3h 缓存命中、15m 失败冷却、超时/500/超大响应静默降级、损坏 `config.json` fail-closed、`updateCheck.enabled: false` 与 `ignoredVersion`、下游 Fork 无自定义源跳过；`plugin-install.ts` 各写操作保留 `updateCheck` 的断言归入现有 `packages/core/test/plugin-manager.test.mjs`。
- **CLI 端到端测试（`packages/cli/test/cli.test.mjs`）**：在临时 Git 仓写入含 `updateCheckUrl` 的 `version.json` 对接本地 `node:http` stub 服务，验证新版本简洁提示（无升级命令、无 `待办`、业务仓零改动）、缓存命中不重发请求、`--skip-update-check` 与 `--skip-plugin-check` 跳过联网、服务异常静默降级。
- **全量检查**：`pnpm typecheck && pnpm build:skill && pnpm test`。
