# 验收记录（init-submodule-hooks）

- **PR**：https://github.com/iTgo-lyq/open-folio/pull/42（Draft，目标分支：`develop`）
- **提交**：`1f04045`（11 个文件，`+160/-49`）

## 实际变更范围

- `packages/cli/src/commands/init.ts`：`submodules.enabled: true` 时遍历受管子模块，仅对 `isSubmoduleInitialized(subDir)` 为 `true` 的子模块调用 `installSubmoduleGitHooks(subDir)`，不主动初始化未检出子模块；仅新装时输出文本提示行，仅启用时在 JSON `hooks` 中附带 `submodulesInstalled`。
- `packages/cli/src/commands/hook.ts`：`runSubmodulePrePush` 移除 `isMainFormal &&` 前置限制；无论主仓处于正式分支、集成分支还是 detached HEAD，推送不匹配主仓当前分支的 `change/*` / `topic/*` 均抛出 `GATE_FAILED`，并在非正式分支/detached 时提示「请切换到对应工作区后再推送。」。
- `packages/cli/src/help.ts` 与 `docs/project/specs/spec-trail/{cli-help.zh.md,cli-io.zh.md,spec.md}`、`skills-src/spec-trail/references/setup.{md,zh.md}`：同步帮助文案、契约与双语接入指引。
- `.agents/skills/spec-trail/cli.mjs` & `.agents/skills/spec-trail/references/setup.md`：通过 `pnpm build:skill` 重建（未修改根 `package.json` 版本号）。
- `packages/cli/test/cli.test.mjs`：扩展子模块协同 E2E 与 `cold-start init` 用例。

## 自动化验证证据

- `pnpm build:skill`：通过（`spec-trail v1.11.1`，`cli.mjs` 558.7 KB）。
- `pnpm typecheck`：通过（`core`、`cli`、`plugin`、`ui`、`web` 全部 exit 0）。
- `pnpm test`：通过。
  - 核心/CLI/插件：74/74 通过（含 `cli-help.zh.md` 全量字节级一致性校验与扩展后的子模块协同 E2E）。
  - Web：20/20 通过。
- 临时目录实测（覆盖审查 `Verification Focus` 3 项）：`ALL VERIFICATION FOCUS CHECKS PASSED`
  - 纯文本 `cli init` 首次输出 `- 已安装子模块 \`pre-push\` 护栏：\`packages/sub\``，二次运行省略且 `submodulesInstalled: []`。
  - 预设自定义 `core.hooksPath` `pre-push` hook 时幂等追加且原逻辑仍执行（`CUSTOM_HOOK_RAN`）。
  - 主仓在 `develop` 与 detached HEAD 下从子模块真实 `git push` `topic/my-topic` 均被拦截且提示 `请切换到对应工作区后再推送。`（detached 含 `(detached)`）；`spike/try-it` 推送与删除均放行。

## Token 报告变化（`gpt-tokenizer` / `o200k_base`）

- `skills-src/spec-trail/references/setup.md`：`3654 -> 3683 (+29)`
- `skills-src/spec-trail/references/setup.zh.md`：`4255 -> 4295 (+40)`

## 独立评审结论

- **设计与计划评审**：`Approve` / `Human review not needed`。
- **白盒代码审查（`initial`，`origin/develop...HEAD`）**：**Go**。
  - 仅 1 条非阻塞 `P3`（`CR-001`）：常规 E2E 用例中未直接断言纯文本新增行、`topic/*`、`(detached)` 子串与 `cold-start init` 第二次 `"已是最新"` 文本（上述 `submodules.enabled` 纯文本行、`topic/*`、`(detached)` 与自定义 `core.hooksPath` 已在临时目录实测通过，不额外膨胀仓内测试代码）。
  - 残余风险：子模块目录存在损坏 `.git` 文件时 `cli init` 会显式报错（沿用既有辅助函数行为）；后续新启用 `submodules.enabled` 或新初始化的子模块需重跑 `cli init`（或 `change handoff`）补装 hook。

## 待人工验收

- 请确认上述行为与 PR #42 是否符合预期；确认后我将归档并标记 PR Ready。
