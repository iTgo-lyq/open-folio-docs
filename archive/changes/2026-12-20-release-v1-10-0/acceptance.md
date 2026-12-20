# 发布准备验收

[PR #33](https://github.com/iTgo-lyq/open-folio/pull/33) 仅修改根版本及 5 个分发文件中的版本值。运行 `pnpm release:prepare --minor` 后 CLI 输出 1.10.0，针对 origin/master 与 v1.9.0 的版本校验通过，重复构建没有差异。业务规格沿用已验收合入的 [PR #32](https://github.com/iTgo-lyq/open-folio/pull/32)。用户已明确要求合入、发布到 master 并清理本次工作区和分支。
