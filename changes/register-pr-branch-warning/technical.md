# 技术方案：`register-pr` 分支非阻断警告

## 1. 机制与控制流

在 `packages/cli/src/pr-warnings.ts` 新增共享辅助函数 `checkRegisteredPrBranches`，由 `changeRegisterPr`（独立拆分至 `packages/cli/src/commands/change/register-pr.ts`）与 `topicRegisterPr`（`packages/cli/src/commands/topic.ts`）统一调用，不向 `packages/core` 引入多余耦合。

### 接口契约

```ts
export interface PrBranchWarningInput {
  platform: PlatformRegistry;
  prUrl: string;
  cwd: string;
  repoCwd?: string;
  expectedHeadBranch: string;
  expectedBaseBranch: string;
  subjectLabel: string;
}

export async function checkRegisteredPrBranches(input: PrBranchWarningInput): Promise<string[]>;
```

### 推导规则复用

| 命令分支 | `expectedHeadBranch` | `expectedBaseBranch` | `repoCwd` | `subjectLabel` |
|---|---|---|---|---|
| `change register-pr`（主仓） | `rec.state.branch` | `resolveChangeTargetBranch(rec.state, store, ctx.workflow)` | `undefined` | `主仓 PR` |
| `change register-pr --submodule <p>` | `rec.state.branch` | `resolveSubmoduleTargetBranch(subEntry, mainTargetBranch, ctx.workflow)` | `isSubmoduleInitialized(subDir) ? subDir : undefined` | ``子模块 `${subPath}` 的 PR`` |
| `topic register-pr`（主仓） | `rec.state.branch` | `ctx.workflow.integrationBranch` | `undefined` | `Topic 批次 PR` |
| `topic register-pr --submodule <p>` | `rec.state.branch` | `resolveSubmoduleTargetBranch(subEntry, ctx.workflow.integrationBranch, ctx.workflow)` | `isSubmoduleInitialized(subDir) ? subDir : undefined` | ``Topic 子模块 `${subPath}` 的批次 PR`` |

### 校验与输出约定

1. 既有硬校验（URL 合法性、实体存在性、子模块白名单与仓库 URL 匹配、主仓先登记）和状态落盘逻辑不变。
2. 每次登记（非幂等路径先完成 `writeJsonClean` 落盘后再检查；含 `change register-pr` 幂等重复登记分支与 `topic register-pr` 去重分支）调用 `checkRegisteredPrBranches`：
   - 调用 `platform.getPrState(prUrl, { cwd, repoCwd })`；
   - 若 `prState.headBranch && prState.headBranch !== expectedHeadBranch`，生成警告：
     ``${subjectLabel}源分支为 `${prState.headBranch}`，与预期源分支 `${expectedHeadBranch}` 不一致，请确认是否误登记或提错分支。``
   - 若 `prState.baseBranch && prState.baseBranch !== expectedBaseBranch`，生成警告：
     ``${subjectLabel}目标分支为 `${prState.baseBranch}`，与推导目标分支 `${expectedBaseBranch}` 不一致（若非有意调整，建议先修改 PR 目标分支）。``
   - 若 `headBranch` 或 `baseBranch` 为 `undefined`（自定义平台适配器未返回该字段），跳过对应项不误报。
3. 输出格式对齐现有 CLI 约定：
   - 纯文本：每条警告追加 `- 警告：${w}`；
   - `--json`：仅在 `warnings.length > 0` 时附带 `warnings: string[]`。

## 2. 失败路径与边界

- `platform.getPrState` 抛出任何异常（离线、`gh` 未安装、认证失败、404、未知平台等）时，捕获异常并将错误信息折成单行，返回单条可观测的非阻断警告：
  `无法核对${subjectLabel}的分支信息（${msg}），已照常登记。`
- 不影响 `change.json` / `topic.json` 写入，退出码始终为 `0`。
- 兼容既有自动化测试中“先 `register-pr`、后 `setPr`”的用例（仍返回退出码 `0` 且落盘行为不变）。

## 3. 契约与文档同步

- 更新 `packages/cli/src/help.ts` 中 `change register-pr` 与 `topic register-pr` 的简短说明；
- 归档前同步更新 `docs/project/specs/spec-trail/spec.md`、`cli-io.zh.md`、`cli-help.zh.md`；
- 运行 `pnpm build:skill` 重新打包 `.agents/skills/spec-trail/cli.mjs`。

## 4. 验证策略

- 在 `packages/cli/test/cli.test.mjs` 新增回归用例（通过现有假 `gh` shim 覆盖端到端真实子进程调用）：
  1. 子 Change（含父 Change 目标分支）与子模块 `change register-pr`：目标分支/源分支不匹配时返回退出码 `0` 并输出对应 `warnings`（含幂等重复登记场景），匹配时无 `warnings`；
  2. `topic register-pr`（主仓与子模块）：目标分支/源分支不匹配时输出 `warnings`，匹配时无 `warnings`；
  3. 平台查询失败（404 / 未配置 PR）时返回退出码 `0`、正常写入 JSON 并输出无法核对的警告。
- 执行全量 `pnpm typecheck`、`pnpm build:skill`、`pnpm test`。
