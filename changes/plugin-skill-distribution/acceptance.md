# 验收汇总：`plugin-skill-distribution`

- **PR**：https://github.com/iTgo-lyq/open-folio/pull/6（Draft，`change/plugin-skill-distribution -> develop`）
- **版本**：次版本升版 `1.1.0 -> 1.2.0`（根 `package.json` 唯一真源）

## 1. 实际交付范围

1. **零依赖 MCP 协议层与双宿主合一运行时（`packages/plugin`）**：
   - 彻底移除 `zod`、`ajv`、`@modelcontextprotocol/ext-apps` 运行时依赖；`@modelcontextprotocol/sdk` 仅保留在 `devDependencies` 用于官方客户端协议兼容测试；仅保留轻量 `smol-toml` 解析 Codex `config.toml`。
   - 新增原生 JSON-RPC 2.0 协议层：`packages/plugin/src/mcp-stdio.ts`（stdio NDJSON、协议协商、`ping`、`Object.hasOwn` 严格入参校验、`resources/list`、`resources/templates/list`、`resources/read`、服务端 `roots/list`）与 `packages/plugin/src/mcp-app-client.ts`（`postMessage` 握手、`event.source` 严格校验、`ping` / `ui/resource-teardown`、支持收缩的 inline `ResizeObserver`）。
   - Antigravity 与 Codex 统一为单入口 `entry.ts --host antigravity|codex` 与单份未压缩 `ui.html`（运行期 `data-host` / `data-surface`）。
   - `trails.ts` 与 `hook.ts` 接入多 CLI 候选探测（用户 `config.json` `cliPriority` → 同目录 `meta.json` `cliPriority` → `.agents/skills/spec-trail/cli.mjs`）并在刷新 `cli status --json` 时注入 `SPECTRAIL_SKIP_PLUGIN_CHECK=1` 避免递归自更新。
2. **Skill 一体化打包分发（`scripts/lib/build-plugin-bundle.mjs`、`scripts/build-skill.mjs`、`scripts/build-plugin.mjs`）**：
   - `pnpm build:skill` 同步构建未混淆、行级 diff 清晰的 `.agents/skills/spec-trail/plugin/`（总大小约 **147 KB**，相比原先单宿主 ~1.9 MB / 双宿主 ~3.8 MB 缩减 >90%，零 `zod`/`ajv`）。
   - 下游 fork 在根 `package.json` 的 `spectrail` 字段显式声明 `origin` 与 `upstreamBaseVersion`（缺失或非合法 SemVer 构建即失败）。
   - 规避 Linux 5.4 `overlayfs` 上连续 `copyFileSync` 挂死问题（小文件改用 `readFileSync` + `writeFileSync`）。
3. **用户级配置、双宿主安装器与 `cli plugin` / `cli status` 状态机（`packages/core`、`packages/cli`）**：
   - 新增 `packages/core/src/user-config.ts`、`packages/core/src/plugin-install.ts`，并在 `lock.ts` 抽离通用 `withDirLock` 保护 `~/.config/spectrail/.plugin.lock`。
   - 实现 Antigravity 与 Codex（`env_vars` 默认透传 `XDG_CONFIG_HOME` 与 `SPECTRAIL_CONFIG`；外部 `codex` 注册失败降级告警）双宿主原子安装。
   - 新增 `cli plugin status | install | disable | ignore-upstream` 与 `cli status` 全路径本地检查（首次未配置不自动探测宿主、偏好源更高版本自动更新并清空 `ignoredUpstreamVersion`、非偏好上游超前提醒与按版本忽略）。
4. **范围收敛记录（T5 验收回流）**：
   - 经真实 `claude.exe` 实测，Claude Code CLI 的 `@` 自动补全会与普通文件混排并插入原始 URI，而独立交互选择面板需经过模型触发 `elicitation`，不符合预期体验；已按用户确认彻底移除 Claude Code 宿主支持，并清理本机 `~/.claude.json` 与 `~/.local/share/spectrail-trails/claude`。
5. **文档与 Specs 同步**：
   - 同步更新 `docs/project/specs/spec-trail/{spec.md,cli-help.zh.md,cli-io.zh.md,plugin/spec.md}` 与双语 `skills/spec-trail/{SKILL.md,SKILL.zh.md}`。
   - `skills/` Token 变化（`gpt-tokenizer` / `o200k_base`）：
     - `skills/spec-trail/SKILL.md`：EN `2257 -> 2314`（`+57`），ZH `2803 -> 2870`（`+67`）
     - `.agents/skills/spec-trail/` 分发目录：`3911 -> 3968`（`+57`，3 EN `.md`，0 `.zh.md`）

## 2. 自动化验证证据

执行命令：`pnpm build:skill && timeout 60s node --test packages/core/test/*.test.mjs packages/cli/test/*.test.mjs packages/plugin/test/*.test.mjs && pnpm --filter @open-folio/web test && pnpm typecheck && pnpm token-report`

- `pnpm build:skill`：通过（`.agents/skills/spec-trail` `v1.2.0`，零 `zod`/`ajv`）
- `packages/core/test/*.test.mjs`：**10/10 通过**
- `packages/cli/test/*.test.mjs`：**11/11 通过**（含全部 34 条 `--help` 逐字契约校验与 `cli status`/`cli plugin` 全状态机）
- `packages/plugin/test/*.test.mjs`：**15/15 通过**（官方 `@modelcontextprotocol/sdk` Client 全量验证 Antigravity / Codex 协议、安全边界、多 CLI 优先级及 `McpAppClient` / `validateToolArgs` 单元测试）
- `apps/web` 测试：**6/6 通过**
- `pnpm typecheck`（`core` / `cli` / `plugin` / `ui` / `web`）：**0 错误**

## 3. 独立评审与复验结论

1. **设计评审（编码前）**：闭环 3 项阻塞点与 2 项高优项（插件调用 `cli status` 递归自更新与竞态、Codex 环境变量透传、`meta.json` 路径对齐、CLI/协议契约、切片依赖顺序）。
2. **代码评审（编码后）**：闭环全部 6 项 P1 安全/协议/状态机问题与 6 项边界缺口，移除 Claude 后全量 42/42 测试与 5 包 `typecheck` 复验全部通过。

## 4. 待人工验收项

- 本机已同步重新安装新版 `upstream@1.2.0` 至 Antigravity 与 Codex（`~/.config/spectrail/config.json` 已更新为 `["antigravity", "codex"]`）。
- 确认无误后，请告知是否执行归档（`cli change archive`，自动将 PR #6 转为 Ready）。
