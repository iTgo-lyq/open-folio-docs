# 实施计划

关联需求：[requirement.md](./requirement.md) · 技术设计：[technical.md](./technical.md)

## T1：`cli init` 安装已初始化受管子模块 `pre-push` 护栏并收紧子模块跨工作区校验

垂直切片范围（单次完整实现-构建-验证-提交闭环）：

1. 实现 `packages/cli/src/commands/init.ts`：在 `submodules.enabled: true` 时遍历受管子模块，仅对 `isSubmoduleInitialized(subDir)` 为 `true` 的子模块调用 `installSubmoduleGitHooks(subDir)`，并在文本与 JSON 输出中如实报告 `submodulesInstalled`。
2. 修改 `packages/cli/src/commands/hook.ts`：移除 `runSubmodulePrePush` 中的 `isMainFormal &&` 限制，统一阻断任意与主仓当前分支不匹配的 `change/*`/`topic/*` 推送，并区分主仓正式分支与非正式分支提示语。
3. 同步 `packages/cli/src/help.ts`、`docs/project/specs/spec-trail/{cli-help.zh.md,cli-io.zh.md,spec.md}`、`skills-src/spec-trail/references/setup.{md,zh.md}`。
4. 扩展 `packages/cli/test/cli.test.mjs` 子模块协同 E2E 用例，覆盖安装/幂等/跳过忽略与未初始化子模块、主工作区直推拦截与主工作区跨分支推 `change/*` 拦截。
5. 运行 `pnpm build:skill && pnpm typecheck && pnpm test && pnpm token-report` 验证通过（不修改 `package.json` 版本号）。

## 交付与验收

- 独立代码审查（针对 `origin/develop...HEAD`）。
- 整理 `acceptance.md` 与最终 `summary.md`，流转至 `accept` 等待用户确认后再归档合入。
