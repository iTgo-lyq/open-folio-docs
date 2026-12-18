# 优化插件自动更新提醒与程序化调用跳过检查机制

## 目标与背景

当 `cli status` 触发本机 SpecTrail 插件自动更新时，CLI 只会原子替换磁盘上的插件文件，宿主内已运行的 MCP 进程不会热重载；当前 `cli status` 仅在顶部状态行输出弱提示（`- 插件：已自动更新 ...`），Agent 往往忽略而未转告用户重载插件。同时，程序化自动调用 `cli status` 的场景应统一通过显式 CLI 参数跳过插件更新检查，避免后台静默吃掉更新，让插件自动更新尽量只在 Agent 交互调用 `cli status` 时触发并把重载提醒送达用户。

## 范围、行为变化与不做项

### 行为变化

1. **程序化跳过插件检查统一为显式 CLI 参数（Breaking Change）**：
   - **当前行为**：`cli status` 仅通过未在 `--help` 中暴露的环境变量 `SPECTRAIL_SKIP_PLUGIN_CHECK=1` 跳过插件检查；内置插件（`packages/plugin` 的 `trails.ts` 与 `hook.ts`）调用 `node <cli> status --json` 时注入该环境变量。
   - **目标行为**：`cli status` 新增显式布尔参数 `--skip-plugin-check`（写入 `cli status --help` 与相关 Specs）；**移除 `SPECTRAIL_SKIP_PLUGIN_CHECK` 环境变量**；内置插件的面板/卡片刷新与 Hook 预取统一改传 `["status", "--json", "--skip-plugin-check"]`（不再注入环境变量）。
   - **不兼容影响与确认策略**：本机全局插件改传 `--skip-plugin-check` 后，尚未升级 `cli.mjs`（v1.4.0 及以前）的旧仓库在触发插件刷新时会因 `args.ts` 严格校验而报 `INVALID_ARGS`（未知选项）；用户已明确确认接受该激进升级，不保留双机制兼容层。

2. **插件自动更新后在 `cli status` 的 `actions` 输出显式转告待办**：
   - **当前行为**：`reconcilePluginStatus` 自动更新成功（`state: "auto-updated"`）时，仅设置顶部 `statusLine`（`- 插件：已自动更新 ...`），`actions` 为空（除非存在非致命告警）。
   - **目标行为**：自动更新成功时，除保留现有 `statusLine` 与 `--json` 的 `plugin` 摘要外，同步向 `actions` 追加一条明确面向 Agent 的待办提示：告知插件已自动更新的版本与宿主列表，要求 Agent 明确提醒用户在对应宿主重载或重启插件使其生效；当已安装宿主包含 `antigravity` 时，一并提示可在回复中附带 `[SpecTrail](customization://spectrail-trails)` 快捷链接引导热重载。

### 明确不做项（Non-Goals）

- 不修改 `skills-src/spec-trail/SKILL.md`（不增加 Skill 常驻上下文 token）；
- 不实现跨宿主进程热重载或通过宿主内部 RPC 重启 MCP Server；
- 不保留 `SPECTRAIL_SKIP_PLUGIN_CHECK` 环境变量兼容分支，也不在插件内增加旧版 CLI 报错回退重试逻辑；
- 不新建或挂载 Topic，作为独立 Change 推进。

## 技术要点与实现思路

- `packages/cli/src/commands/status.ts` 在 `parseFlags` 中声明 `"skip-plugin-check": { type: "boolean" }`，将其透传给全部 3 处 `runLocalPluginCheck` 调用（正常路径 + 缺 `workflow.json` + 缺 `.spectrail/docs` 早退路径），移除对 `process.env.SPECTRAIL_SKIP_PLUGIN_CHECK` 的读取；`packages/cli/src/help.ts` 补齐选项说明。
- `packages/plugin/src/trails.ts` 与 `packages/plugin/src/hook.ts` 调用 `node <cli> status --json --skip-plugin-check`，移除 `SPECTRAIL_SKIP_PLUGIN_CHECK: "1"` 环境变量注入。
- `packages/core/src/plugin-install.ts` 在 `reconcilePluginStatus` 自动更新成功分支向 `actions` 写入显式重载提醒（在非致命 `warnings` 之前），由 `status-render.ts` 自动渲染至文本 `- 待办：...` 与 JSON `actions[]`。
- 同步更新核心、CLI、插件自动化测试，运行 `pnpm build:skill` 重建 `.agents/skills/spec-trail/`（`cli.mjs` 与 `plugin/`）并同步代码仓 Specs。

## 用户澄清结果

- **Q1（跳过检查机制形态）**：选择 **选项 B（激进统一）**——新增 `cli status --skip-plugin-check`，移除 `SPECTRAIL_SKIP_PLUGIN_CHECK` 环境变量，内置插件同步改传 `--skip-plugin-check`，接受对旧版仓库 `cli.mjs` 的不兼容。
- **Q2（更新提醒渠道）**：选择 **选项 A（仅 CLI `actions` 强提示）**——通过 `cli status` 的 `actions` 驱动 Agent 提醒用户重载插件，不修改 `SKILL.md` 增加常驻 token。
- **Topic 归属**：不建 Topic，独立 Change 推进。

## 验收标准

1. **显式参数跳过检查**：运行 `cli status --skip-plugin-check`（含 `--json` 及缺少 `workflow.json` / `.spectrail/docs` 早退场景）→ 不读取也不修改本机插件状态，`--json` 中 `plugin` 为 `null`，且不会触发插件自动更新或未配置待办。
2. **环境变量彻底移除**：设置 `SPECTRAIL_SKIP_PLUGIN_CHECK=1` 运行 `cli status`（不传 `--skip-plugin-check`）→ 正常执行插件检查（不再被环境变量跳过）；全仓代码不再读取或注入 `SPECTRAIL_SKIP_PLUGIN_CHECK`。
3. **内置插件程序化调用**：`packages/plugin` 的面板/卡片刷新（`runCliStatus`）与 Antigravity Hook 预取（`runPrefetchWorker`）均以 `["status", "--json", "--skip-plugin-check"]` 调用目标仓库 CLI，不再注入 `SPECTRAIL_SKIP_PLUGIN_CHECK`。
4. **自动更新强提醒**：当偏好源仓库插件版本高于已装版本并运行 `cli status`（不带 `--skip-plugin-check`）→ 自动更新成功，`--json` 的 `plugin.state === "auto-updated"`，且文本输出 `- 待办：` 与 JSON `actions[]` 均包含版本、宿主及“提醒用户重载/重启插件”的明确提示（宿主含 `antigravity` 时包含 `[SpecTrail](customization://spectrail-trails)`，仅含 `codex` 时不包含 Antigravity 链接）。
5. **帮助文本与产物一致**：`cli status --help` 展示 `--skip-plugin-check`；`pnpm build:skill` 重新打包后的 `.agents/skills/spec-trail/cli.mjs` 与 `plugin/{server,hook}.mjs` 同步生效；`pnpm typecheck` 与 `pnpm test` 全量通过。
6. **负面约束**：不修改 `skills-src/spec-trail/SKILL.md` 及任何其他 Skill 提示词文档，不产生额外 Skill token 增量。
