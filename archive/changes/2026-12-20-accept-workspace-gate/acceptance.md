# 验收和归档工作区门禁

[Draft PR #32](https://github.com/iTgo-lyq/open-folio/pull/32)，提交 `1837e4f`。

## 流转行为与复现

在对应 Change 工作区运行 `cli change stage --to accept`。保留一个未跟踪的临时文件时，实测命令退出码为 1，返回 `GATE_FAILED` 和文件名，原有 `execute` 阶段和 `agent` 子状态保持不变。复测未提交和未推送两种状态，纯文本分别显示文件名和分支领先数量，并提示提交推送。

运行 `node --test --test-name-pattern='checked-out nested|full Change lifecycle' packages/cli/test/cli.test.mjs` 可复现真实 Git 仓库的两级子模块和完整生命周期测试。测试覆盖主仓分支不匹配、脏文件、提交未推送、子模块未初始化、忽略配置、嵌套模块未推送、远端不可用及固定历史版本。归档时重新核对远端，已删除的远端分支不能靠本地缓存通过，推送标签后可恢复。失败时保留状态和草稿 PR。

## 代码自审与边界

进入验收和归档共用同一函数，检查在写状态和发布前完成。仅切换子状态和验收打回不受影响。子模块以各自 origin 的分支和标签为准，无法验证时阻断。不会检出子模块或自动推送。

## 构建与测试

`pnpm typecheck`、`pnpm build:skill`、`pnpm test`、`git diff --check` 通过。全仓 66 项核心、CLI 与插件测试及 18 项 Web 测试通过。撤销 Skill 说明后，CLI 产物不变，Skill 中英文及分发 token 相对基线均无变化。复跑 CLI 帮助、嵌套子模块和完整生命周期 3 项测试均通过。
