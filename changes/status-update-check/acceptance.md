# 验收汇总：`status-update-check`

## 1. 交付范围与 PR

- **分支 / 提交**：`change/status-update-check`（`4f6c96a`）
- **Draft PR**：https://github.com/iTgo-lyq/open-folio/pull/44
- **实际改动范围**：
  - `packages/core/src/update-check.ts`（并从 `packages/core/src/index.ts` 导出）：零依赖版本检查引擎（默认上游 `releases/latest` 重定向解析、自定义 `updateCheckUrl` 兼容 `30x` 与 `200` JSON、拒绝预发布版、成功 3h / 失败冷却 15m 缓存、1.5s 超时与 16 KB 响应体上限、损坏 `config.json` fail-closed）。
  - `packages/core/src/user-config.ts` & `packages/core/src/plugin-install.ts`：新增 `UserConfig.updateCheck` 校验（修复无 `plugin` 字段时早退丢字段），并确保 4 处插件写操作保留 `updateCheck`。
  - `scripts/lib/build-plugin-bundle.mjs` & `scripts/build-skill.mjs`：支持可选 `spectrail.updateCheckUrl` 构建校验并仅写入 `.agents/skills/spec-trail/version.json`（不泄漏至 `plugin/meta.json`）。
  - `packages/cli/src/commands/plugin.ts`、`status.ts`、`status-render.ts`、`help.ts`：提取共享 `resolveRepoSkillAsset`；`cli status` 并发发起更新检查，发现更高稳定版时纯文本仅输出一行简洁提示（不含升级命令、不写入 `待办`），`--json` 输出 `update` 字段；新增 `--skip-update-check`，同时 `--skip-plugin-check` 联动跳过远端更新检查，保持 `packages/plugin` 零破坏兼容。
  - `docs/project/specs/spec-trail/cli-help.zh.md` 与重建后的 `.agents/skills/spec-trail/` 产物（`package.json` 版本号保持 `1.12.0` 未改动）。

## 2. 自动化验证

- `pnpm typecheck`：全部通过（core / cli / plugin / ui / web / site）
- `pnpm build:skill`：构建通过
- `pnpm test`：全部通过（核心 / CLI / 插件 77/77，Web 20/20）

## 3. 独立白盒代码评审

- **结论**：**Go**（0 个 P0/P1 阻塞项）
- **后续/可选改进项**（未阻塞进入验收）：
  - **CR-001 (P2)**：`packages/core/src/update-check.ts` 可复用 `validation.ts` 中现有 `isValidHttpUrlNoCredentials` 避免规则重复。
  - **CR-002 (P2)**：`docs/project/specs/spec-trail/cli-io.zh.md` 待在归档 Specs 同步时补齐 `- 更新：` 行、`--skip-update-check` 与 JSON `update` 字段说明。
  - **CR-003 (P3)**：barrel re-export 导致 2 个未使用的 TTL 常量出现在插件/relay bundle 中（零运行时开销）。
  - **CR-004 (P3)**：`packages/core/test/update-check.test.mjs` 的 `slow` stub 定时器可在 `res.on("close")` 时清理；可选补充缓存 20 条上限裁剪与 `meta.json` 剥离断言。
- **残余风险**：多个进程同时拉取不同自定义检查源时对 `update-check.json` 的读改写未加锁（单次原子 `renameSync` 不会损坏 JSON，最坏仅多发一次请求）。

## 4. 独立黑盒实测验收

- **结论**：**有条件通过（Conditionally Accepted）** — 7 项验收项：6 项通过、0 项失败、0 项需人工介入、1 项降级验证（AC-1）。
- **详细报告**：[acceptance.html](./acceptance.html)
- **关键实测结果**：
  - 线上实测 `https://github.com/iTgo-lyq/open-folio/releases/latest`：761 ms 返回 `up-to-date`（因当前最新 release 为 `v1.12.0`，故新版本 `update-available` 分支通过本地 HTTP stub 验证，记为 AC-1 降级验证）。
  - `301`/`302` 重定向（含相对路径、query/hash、可选 `v` 前缀、拒绝预发布版）、`200` JSON（`version` / `tag_name`）、3h 成功缓存 TTL 与 15m 失败冷却、超时 / 断网 / 500 / 404 / 超 16 KB 响应体静默降级、损坏缓存自愈均通过。
  - `--skip-update-check` 与 `--skip-plugin-check` 均跳过联网；无 `plugin` 的 `config.json` 正常生效 `updateCheck.enabled: false` 与 `ignoredVersion`；损坏配置 fail-closed；`cli plugin` 写操作保留 `updateCheck`；下游 Fork 无自定义源跳过。
  - 缺 `workflow.json`、缺 `.spectrail/docs` 与完整初始化 3 条渲染路径均仅输出 `- 更新：发现 SpecTrail 新版本 \`1.13.0\`（当前 \`1.12.0\`）`，无升级命令、无 `待办`、业务仓零改动。

## 5. 待用户确认事项

- 是否通过验收并进入归档（归档同步 `cli-io.zh.md` 对应 Spec 说明，同时是否顺带处理 CR-001/CR-004 可选清理）？
