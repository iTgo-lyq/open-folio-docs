# 技术方案：优化插件自动更新提醒与程序化调用跳过检查机制

## 1. 端到端机制与改动边界

本次改动涉及三个包（`@open-folio/core`、`@open-folio/cli`、`@open-folio/plugin`）及 `pnpm build:skill` 生成的分发产物，数据流与调用链如下：

```text
[程序化调用方：plugin trails.ts / hook.ts / 外部脚本]
  └─ node <cli> status --json --skip-plugin-check
       └─ runStatus -> runLocalPluginCheck(repoRoot, actions, skipPluginCheck=true)
            └─ 直接返回 { summary: null }，不读取/写入 ~/.config/spectrail/config.json

[Agent / 人工交互调用]
  └─ node <cli> status [--json]
       └─ runStatus -> runLocalPluginCheck(repoRoot, actions, skipPluginCheck=false)
            └─ reconcilePluginStatus({ bundleDir })
                 └─ 触发偏好源自动更新（state: "auto-updated"）
                      ├─ statusLine: "已自动更新 <origin>@<version>（宿主：...；如需立即生效请在宿主重载插件）"
                      └─ actions.push(显式面向 Agent 的转告待办)
                           └─ status-render.ts 渲染为 `- 待办：...` 与 `json.actions[]`
```

## 2. 精确接口契约与文件级设计

### 2.1 `@open-folio/core`：`packages/core/src/plugin-install.ts`

在 `reconcilePluginStatus` 的偏好源自动更新成功分支（当前约 L600-L613）：

- 构造显式提醒文案（抽为纯辅助函数 `formatAutoUpdatedAction(meta: PluginMeta, hosts: PluginHost[]): string`，避免内联拼接过长）：
  - 基础句：`SpecTrail 插件已自动更新至 \`${meta.origin}@${meta.version}\`（宿主：${hosts.join(", ")}），请明确告知用户在对应宿主中重载或重启插件使其立即生效`
  - 若 `hosts.includes("antigravity")`，追加：`（Antigravity 可在回复中附带 \`[SpecTrail](customization://${PLUGIN_NAME})\` 引导用户关闭再打开插件页完成热重载）`（复用模块常量 `PLUGIN_NAME`，不重复硬编码字面量）
  - 结尾句号：`。`
- 将该提醒写入 `actions`（位于 `for (const w of warnings) actions.push(w)` 之前，保证主提醒优先展示，非致命注册告警紧随其后）。
- 保留现有 `summary`（`state: "auto-updated"` 及原字段不变）与 `statusLine`（不变），确保 JSON 契约向后兼容。

### 2.2 `@open-folio/cli`：`packages/cli/src/commands/status.ts` 与 `packages/cli/src/help.ts`

- **`status.ts`**：
  - `runStatus` 的 `parseFlags` 改为：
    ```ts
    const parsed = parseFlags(argv, {
      recent: { type: "boolean" },
      "skip-plugin-check": { type: "boolean" },
    });
    const skipPluginCheck = getBoolFlag(parsed, "skip-plugin-check");
    ```
  - `runLocalPluginCheck` 签名改为：
    ```ts
    async function runLocalPluginCheck(
      repoRoot: string,
      actions: string[],
      skipPluginCheck: boolean,
    ): Promise<{ summary: PluginStatusSummary | null; statusLine?: string }>
    ```
  - 函数体内改为 `if (skipPluginCheck) return { summary: null };`，**彻底移除 `process.env.SPECTRAIL_SKIP_PLUGIN_CHECK` 读取**。
  - `runStatus` 内全部 3 处 `runLocalPluginCheck` 调用（缺 `workflow.json`、缺 `.spectrail/docs`、正常完整路径）统一透传 `skipPluginCheck`。
- **`help.ts`**：
  - 在 `HELP_TEXT.status` 的 `选项:` 中新增：
    ```text
      --skip-plugin-check  跳过本机 SpecTrail 插件检查与自动更新（供程序化/后台调用使用）
    ```

### 2.3 `@open-folio/plugin`：`packages/plugin/src/trails.ts` 与 `packages/plugin/src/hook.ts`

- **`trails.ts` (`runCliStatus`)**：
  - 导出共享常量 `export const CLI_STATUS_ARGS = ["status", "--json", "--skip-plugin-check"] as const;` 供 `trails.ts` 与 `hook.ts` 共用，防止双调用点参数漂移；
  - `runCliStatus` 以 `[resolved.absPath, ...CLI_STATUS_ARGS]` 调用 CLI，移除 `env: { ...process.env, SPECTRAIL_SKIP_PLUGIN_CHECK: "1" }`（默认继承父进程 `process.env`）。
- **`hook.ts` (`runPrefetchWorker`)**：
  - 复用 `./trails.ts` 导出的 `CLI_STATUS_ARGS`，以 `[resolvedCli.absPath, ...CLI_STATUS_ARGS]` 调用 CLI，移除 `env: { ...process.env, SPECTRAIL_SKIP_PLUGIN_CHECK: "1" }`。
- **不兼容边界**：由于 `packages/cli/src/args.ts` 对未声明选项抛出 `INVALID_ARGS`，已升级的全局插件在尚未更新 `cli.mjs`（v1.4.0 及以前）的仓库执行刷新时将收到 CLI 的 `未知选项：--skip-plugin-check` 并在插件面板 `syncIssue` 中诚实报错，符合已确认的激进升级策略（不做静默重试或环境变量兼容兜底）。

## 3. 失败路径与边界约束

- `--skip-plugin-check` 为布尔选项，按 `args.ts` 既有规则传入 `--skip-plugin-check=1` 会直接以 `INVALID_ARGS` 失败，无需额外分支处理。
- `reconcilePluginStatus` 自动更新失败（`state: "auto-update-failed"`）分支保持现有行为不变（已向 `actions` 写入失败提示）。
- `reconcilePluginStatus` 的 `up-to-date` / `disabled` / `non-preferred` / `upstream-ignored` 静默状态不产生 `actions`，仅在真正发生写入更新的 `auto-updated` 一次返回提醒，后续再次运行 `cli status` 回到 `up-to-date` 后不再重复刷屏。
- 不修改 `package.json` 版本号（遵循仓库日常开发不提前升版约定），不触碰 `skills-src/`。

## 4. 验证策略

- **核心单测**（`packages/core/test/plugin-manager.test.mjs`）：验证 `auto-updated` 在仅 `codex` 与含 `antigravity` 两种宿主组合下的 `actions` 内容差异，以及 `warnings` 存在时的保留顺序。
- **CLI 单测**（`packages/cli/test/cli.test.mjs`、`packages/cli/test/media.test.mjs`）：
  - 验证 `cli status --json --skip-plugin-check` 在正常路径与早退路径均跳过插件检查（`plugin === null` 且无插件待办）；
  - 验证设置 `SPECTRAIL_SKIP_PLUGIN_CHECK=1` 但不传 `--skip-plugin-check` 时仍正常执行插件检查；
  - 验证 `cli status` 触发 `auto-updated` 时，JSON `actions[]` 与纯文本 `- 待办：` 均包含更新与重载提醒；
  - 清理 `media.test.mjs` 中遗留的 `SPECTRAIL_SKIP_PLUGIN_CHECK` 环境变量，改为在 `status` 调用上显式传 `--skip-plugin-check`。
- **插件单测**（`packages/plugin/test/plugin.test.mjs`）：验证 `runCliStatus` 与 `hook.ts` 预取均以 `["status", "--json", "--skip-plugin-check"]` 调用 CLI 且不注入 `SPECTRAIL_SKIP_PLUGIN_CHECK`。
- **全量构建与检查**：执行 `pnpm build:skill`、`pnpm typecheck`、`pnpm test`，并在真实隔离沙箱中由独立黑盒验收 subagent 实测 `cli status --help`、`--skip-plugin-check`、自动更新触发提醒与构建产物。
