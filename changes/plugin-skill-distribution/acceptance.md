# 验收汇总：`plugin-skill-distribution`

- **PR**：https://github.com/iTgo-lyq/open-folio/pull/6（Draft，`change/plugin-skill-distribution -> develop`）
- **版本**：次版本升版 `1.1.0 -> 1.2.0`（根 `package.json` 唯一真源）

## 1. 实际交付范围

1. **零依赖 MCP 协议层与三宿主合一运行时（`packages/plugin`）**：
   - 彻底移除 `zod`、`ajv`、`@modelcontextprotocol/ext-apps` 运行时依赖；`@modelcontextprotocol/sdk` 仅保留在 `devDependencies` 用于官方客户端协议兼容测试；仅保留轻量 `smol-toml` 解析 Codex `config.toml`。
   - 新增原生 JSON-RPC 2.0 协议层：`packages/plugin/src/mcp-stdio.ts`（stdio NDJSON、协议协商、`ping`、`Object.hasOwn` 严格入参校验、`resources/list`、`resources/templates/list`、`resources/read`、服务端 `roots/list`）与 `packages/plugin/src/mcp-app-client.ts`（`postMessage` 握手、`event.source` 严格校验、`ping` / `ui/resource-teardown`、支持收缩的 inline `ResizeObserver`）。
   - 统一入口 `entry.ts --host antigravity|codex|claude` 与单份未压缩 `ui.html`（运行期 `data-host` / `data-surface`），新增 `claude.ts` 支持 Claude Code CLI `@` MCP Resources（Git 根隔离、实时快照校验、失效引用拒绝）。
   - `trails.ts` 与 `hook.ts` 接入多 CLI 候选探测（用户 `config.json` `cliPriority` → 同目录 `meta.json` `cliPriority` → `.agents/skills/spec-trail/cli.mjs`）并在刷新 `cli status --json` 时注入 `SPECTRAIL_SKIP_PLUGIN_CHECK=1` 避免递归自更新。
2. **Skill 一体化打包分发（`scripts/lib/build-plugin-bundle.mjs`、`scripts/build-skill.mjs`、`scripts/build-plugin.mjs`）**：
   - `pnpm build:skill` 同步构建未混淆、行级 diff 清晰的 `.agents/skills/spec-trail/plugin/`（总大小 **151.2 KB**，相比原先单宿主 ~1.9 MB / 双宿主 ~3.8 MB 缩减 >90%，零 `zod`/`ajv`）。
   - 下游 fork 在根 `package.json` 的 `spectrail` 字段显式声明 `origin` 与 `upstreamBaseVersion`（缺失或非合法 SemVer 构建即失败）。
   - 规避 Linux 5.4 `overlayfs` 上连续 `copyFileSync` 挂死问题（小文件改用 `readFileSync` + `writeFileSync`）。
3. **用户级配置、多宿主安装器与 `cli plugin` / `cli status` 状态机（`packages/core`、`packages/cli`）**：
   - 新增 `packages/core/src/user-config.ts`、`packages/core/src/plugin-install.ts`，并在 `lock.ts` 抽离通用 `withDirLock` 保护 `~/.config/spectrail/.plugin.lock`。
   - 实现 Antigravity / Codex（`env_vars` 默认透传 `XDG_CONFIG_HOME` 与 `SPECTRAIL_CONFIG`；外部 `codex` 注册失败降级告警）/ Claude Code（全局锁内预校验并原子合并 `~/.claude.json`，损坏 JSON 拒绝覆盖）三宿主安装。
   - 新增 `cli plugin status | install | disable | ignore-upstream` 与 `cli status` 全路径本地检查（首次未配置不自动探测宿主、偏好源更高版本自动更新并清空 `ignoredUpstreamVersion`、非偏好上游超前提醒与按版本忽略）。
4. **文档与 Specs 同步**：
   - 同步更新 `docs/project/specs/spec-trail/{spec.md,cli-help.zh.md,cli-io.zh.md,plugin/spec.md}` 与双语 `skills/spec-trail/{SKILL.md,SKILL.zh.md}`。
   - `skills/` Token 变化（`gpt-tokenizer` / `o200k_base`）：
     - `skills/spec-trail/SKILL.md`：EN `2257 -> 2314`（`+57`），ZH `2803 -> 2870`（`+67`）
     - `.agents/skills/spec-trail/` 分发目录：`3911 -> 3968`（`+57`，3 EN `.md`，0 `.zh.md`；`token-report.mjs` 已排除 `plugin/` 运行时资产目录）

## 2. 自动化验证证据

执行命令：`pnpm build:skill && timeout 60s node --test packages/core/test/*.test.mjs packages/cli/test/*.test.mjs packages/plugin/test/*.test.mjs && pnpm --filter @open-folio/web test && pnpm typecheck && pnpm token-report`

- `pnpm build:skill`：通过（`.agents/skills/spec-trail` `v1.2.0`：`cli.mjs=283.6 KB`，`plugin/=151.2 KB`，零 `zod`/`ajv`）
- `packages/core/test/*.test.mjs`：**10/10 通过**（含 SemVer 2.0、配置损坏/空白路径穿越拒绝、三宿主安装与 `~/.claude.json` 预校验保护、完整升级/防降级/忽略/清空状态机）
- `packages/cli/test/*.test.mjs`：**11/11 通过**（含全部 34 条 `--help` 逐字契约校验、3 条 `cli status` 返回路径插件检查、`cli plugin` 全流程、`SPECTRAIL_SKIP_PLUGIN_CHECK=1`、损坏配置保护）
- `packages/plugin/test/*.test.mjs`：**16/16 通过**（官方 `@modelcontextprotocol/sdk` Client 验证 Antigravity / Codex / Claude Code `--host claude` 全部协议与安全边界、多 CLI 优先级探测、`McpAppClient` 与 `validateToolArgs` 单元测试）
- `apps/web` 测试：**6/6 通过**
- `pnpm typecheck`（`core` / `cli` / `plugin` / `ui` / `web`）：**0 错误**

## 3. 独立评审与复验结论

1. **设计评审（编码前）**：独立 `research` 子代理发现 3 项阻塞点与 2 项高优项（插件调用 `cli status` 递归自更新与竞态、Codex 缺少 `XDG_CONFIG_HOME`/`SPECTRAIL_CONFIG` 透传、跨布局 `meta.json` 路径不一致、CLI/协议契约细节、T2/T3 依赖顺序），均在编码前修订 `technical.md` / `plan.md` 闭环。
2. **代码评审（编码后）**：独立 `research` 子代理发现 6 项 P1 问题与 6 项边界缺口：
   - P1-1 空白前缀绕过 `isSafeRelativePath` → 已严格拒绝未 trim 路径并在 `resolveRepoCliPath` 增加目录边界断言与单测；
   - P1-2 `validateToolArgs` 原型链属性绕过 → 已改为 `Object.hasOwn` 并补单测；
   - P1-3 `McpAppClient` 忽略 `event.source === null` 校验 → 已收紧为 `event.source !== targetWin` 并补单测；
   - P1-4 inline 卡片 `scrollHeight` 无法收缩 → 已改为 `getBoundingClientRect().height`；
   - P1-5 `disable` 后跨源安装守卫与空 `--hosts ""` → 已收紧为 `repoMeta.origin !== nextPreferred && !input.force` 并拒绝空 `--hosts ""`；
   - P1-6 符号链接工作区下 `resolveBundledPluginDir` 未对齐 → 已通过 `realpathSync` 规范化后比对；
   - 同步修复 `initialize` 默认协议回退最新版本、多宿主安装前预校验 `~/.claude.json`、`scripts/build-plugin.mjs` 加锁与防 `overlayfs` 复制挂死、SemVer 数值 prerelease 前导零校验及全路径测试补齐。
   - 修复后全量 43/43 测试与 5 包 `typecheck` 复验全部通过。

## 4. 待人工验收项

- 如需在本机立即体验新版三宿主插件（含 Claude Code `@` 补全），可在确认后运行 `node .agents/skills/spec-trail/cli.mjs plugin install --hosts antigravity,codex,claude`（并在对应宿主重载/新开会话）。
- 人工确认无误后，按 `spec-trail` 流程先归档（`cli change archive`）再由你决定是否合入 PR #6。
