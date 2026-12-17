# 需求说明：SpecTrail 插件零依赖重构、随 Skill 分发、Claude Code `@` 适配与 CLI 自动更新

## 目标与背景

当前 SpecTrail 插件存在以下痛点：
1. Antigravity 与 Codex 分别独立打包，引入 `zod`、`ajv`、`@modelcontextprotocol/sdk`、`@modelcontextprotocol/ext-apps` 导致单宿主产物约 1.9 MB（97% 为第三方依赖），难以随 `.agents/skills/spec-trail/` 一起打包分发。
2. 缺乏 Claude Code CLI（纯命令行，不依赖 App）的 `@` 快速任务选择支持。
3. 插件均为全局安装，缺乏清晰的用户级偏好配置与「单下游 fork 覆盖安装且兼容上游」的契约与升级防降级机制。
4. 用户在业务仓库切换或升级 Skill 时，缺少通过 CLI `status` 检查并按个人偏好自动安装/更新插件的能力。

## 核心需求范围

### 1. 去重依赖、三宿主合一打包并随 Skill 分发
- 抽除插件运行时中的 `zod`、`ajv`、`@modelcontextprotocol/sdk`、`@modelcontextprotocol/ext-apps` 重型依赖，改用轻量手写 JSON-RPC 2.0 协议层（MCP stdio 与 MCP Apps `postMessage`）；保留极轻量的 `smol-toml` 用于解析 Codex `config.toml`。
- Antigravity、Codex、Claude Code 共享同一份运行时产物（`server.mjs`、`ui.html`、`hook.mjs`、静态资产与 `meta.json`），通过启动参数 `--host antigravity|codex|claude` 分流。
- 随 `pnpm build:skill` 一并构建到 `.agents/skills/spec-trail/plugin/`（保持未混淆、行级 diff 清晰、总增量控制在百 KB 量级），离线可用，CLI 安装插件无需 `esbuild`。
- 兼容现有 `pnpm build:plugin` / `pnpm install:plugin` / `pnpm install:plugin:codex` 等开发脚本（复用统一打包与安装引擎）。

### 2. Claude Code CLI `@` 资源选择适配
- 新增 `--host claude` 模式，以标准 MCP stdio 服务暴露当前工作区进行中及待合入的 Trail（`resources/list` + `resources/read`），支持在 Claude Code 命令行通过 `@` 上下键与模糊过滤快速选中并附加 Trail 上下文。
- 安装目标：写入 `~/.local/share/spectrail-trails/claude/` 并在 `~/.claude.json` 的 `mcpServers.spectrail` 注册 user-scope stdio MCP 服务（保留其他所有配置键，JSON 异常时显式报错不覆盖）。
- 作用域安全边界与 Codex 一致：从进程 `cwd` 向上定位 `.spectrail/workflow.json` 且止于 Git 根；未接入仓库返回空资源列表；读取引用时按当前本地快照重新核验完整 URI，拒绝失效或越界引用。

### 3. 上下游插件版本契约与多 CLI 探测优先级
- 随 Skill 分发的 `plugin/meta.json` 明确声明 `origin`、`version` 与 `upstreamBaseVersion`：
  - 上游（`origin: "upstream"`）默认 `upstreamBaseVersion === version`；
  - 下游 fork 必须在根 `package.json` 的 `spectrail` 配置块中显式声明 `origin` 与 `upstreamBaseVersion`（缺失或非合法 semver 时构建即失败）。
- 全局插件在目标仓库执行 `cli status --json` 时，按「用户配置的 `cliPriority` → 插件内置默认优先级（下游优先，兜底 `.agents/skills/spec-trail/cli.mjs`）」探测首个存在的 CLI 入口。
- 插件解析 `cli status --json` 与 `.spectrail/docs/**/*.json` 保持宽容兼容：允许下游扩展字段，上游仓库缺失扩展字段时静默降级不报错。

### 4. 用户级个人配置（`~/.config/spectrail/config.json`）与 `cli status` 检查/自动更新
- 用户个人偏好存于本机 `~/.config/spectrail/config.json`（支持 `XDG_CONFIG_HOME` / `SPECTRAIL_CONFIG` 覆盖），不写入业务仓库配置。
- **不自动探测宿主**：首次检测到本机未配置插件偏好时，不探测目录、不静默安装；由 `cli status` 输出待办引导 Agent 明确询问用户是否安装及具体支持哪些宿主（`antigravity` / `codex` / `claude`）。用户明确拒绝则记录 `enabled: false` 后续静默跳过。
- **`cli status` 自动更新与忽略状态机**（仅读本地小文件，无额外网络开销）：
  1. 已启用且当前仓库自带插件属于用户偏好的 `preferredOrigin`，且存在更高版本（或已选宿主目录缺失/落后）→ **主动静默更新**用户选定的全部宿主，更新成功后**清空**已忽略的上游版本记录；
  2. 已启用、非偏好源，且当前仓库为上游源（`origin === "upstream"`）且其 `version > installed.upstreamBaseVersion`：
     - 若该上游版本尚未被忽略 → 在 `cli status` 待办中提醒用户是否更新/同步下游/忽略该版本；
     - 若用户明确拒绝 → 通过命令记录 `ignoredUpstreamVersion`（后续该版本不再重复提醒）；
     - 一旦后续发生任意实际安装或更新 → 立即清空 `ignoredUpstreamVersion`。
- 提供显式 CLI 子命令 `cli plugin status | install | disable | ignore-upstream` 管理插件配置与安装。

## 明确非目标

- 不支持多下游并存（遵循单一全局安装槽位覆盖模型）。
- 不为 Claude Code CLI 提供 HTML 侧边栏、Hook 预取或自定义斜杠命令（仅做 `@` MCP Resource 选择）。
- 不在 `cli status` 自动重载宿主进程（宿主需按自身机制刷新或重开会话以加载新版本）。

## 验收边界

1. 零 `zod` / `ajv` / `@modelcontextprotocol/sdk` / `@modelcontextprotocol/ext-apps` 运行时依赖；`.agents/skills/spec-trail/plugin/` 未混淆打包体积极简，与 `cli.mjs` 一同由 `pnpm build:skill` 生成。
2. 现有 Antigravity 与 Codex 全部 MCP 协议、面板交互、信任边界与共享线程测试 100% 通过。
3. Claude Code `--host claude` 通过真实 MCP client 端到端测试（`resources/list`、`resources/read`、Git 根隔离、失效引用拒绝）及 `~/.claude.json` 安全合并写入测试。
4. `cli status` 与 `cli plugin` 覆盖完整状态机测试：首次未配置提示（不自动探测）、拒绝禁用、偏好源自动升级、非偏好上游超前提醒、忽略指定版本、任意更新后清空忽略记录、多 CLI 优先级探测、损坏用户配置显式报错。
5. 业务仓 Specs（`docs/project/specs/spec-trail/`）、`skills/spec-trail/` 双语文档与 token 变化报告同步完成。
