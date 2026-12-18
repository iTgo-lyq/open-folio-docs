# 验收汇总：优化需求早登记、分支改名删除与 Agent 主理中状态

## 1. 实际改动范围

- **Core（`packages/core`）**：
  - `types.ts` / `schema.ts`：新增可选 `ChangeSubstage = "agent"` 与严格校验（仅 `status === "active"` 允许设置，历史与现有无该字段记录零迁移兼容）；
  - `publish.ts`：扩展 `moveAndPublishTrail`（支持 `extraScopes`、`mediaGate`、`ExtraFileRewrite.allowDirty`、`HEAD` 精确区分提交前失败回滚与提交后推送失败，并在回滚时 `git reset` 清理暂存区）；新增对称原语 `deleteAndPublishTrail`（使用 `.git/` 同文件系统临时备份防 `EXDEV`，纯本地未发布草稿直接跳过提交推送）。
- **CLI（`packages/cli`）**：
  - 新增 `change/branch-guard.ts`（共享业务分支无变更守卫、`git update-ref -d ... <sha>` 本地空分支 CAS 清理、父项仅新增子项脏改精准判定）；
  - 新增 `cli change rename --id <old> --to <new> [--title <文本>]`（全量离线引用/Schema/分支无变更/文档仓预检 → CAS 建新远端分支 → 原子迁移发布并同步活跃父 `children` → CAS 清理旧空分支）；
  - 增强 `cli change cancel --mode delete`：业务分支无变更时自动原子删除发布并 CAS 清理空分支（纯本地未发布草稿直接清理且不阻塞未发布/多子项父级）；分支有提交/worktree/PR 或上游目标分支缺失时安全回退 Path B（仅删本地 Trail，不动分支）；
  - 扩展 `cli change stage` 支持 `--substage agent|none`（可单独调用或与 `--to` 组合；跨阶段未显式指定、`archive`、`cancel --mode keep` 均自动清除；凡涉及 `substage` 设置或清除自动仅提交并推送该 Change 的 `change.json`，不影响同目录未发布草稿）；`cli status` 文本与 JSON 输出同步体现 `substage` 与 `Agent 主理中`；
  - 更新 `help.ts` 与全部 42 块 `--help` 契约，并补充高价值核心流与门禁测试。
- **OpenFolio Web（`apps/web`）**：
  - `lib/model.ts`、`server/schema.ts`：对齐 `ChangeSubstage` 与 `SUBSTAGE_LABELS = { agent: "Agent 主理中" }` 及严格 Schema；
  - `components/trails-directory.tsx`、`components/trail-detail.tsx`：复用 `@open-folio/ui` `<Badge variant="accent">` 与 `<Bot />` 在关联列表、4 列看板卡片、Trail 详情头及 4 阶段进度条（`@container` `@[560px]:grid-cols-4` 响应断点）呈现 `Agent 主理中`，保持 4 列看板与现有筛选栏简洁，移动端 `ChangeRow` 右侧元信息支持折行防溢出。
- **SpecTrail Plugin（`packages/plugin`）**：
  - `trails.ts`、`client.ts`、`template.html`：活跃 Change 设置 `substage: "agent"` 时，`stageLabel` 统一呈现 `<阶段> · Agent 主理中`（透传至内联卡片、侧栏、`@` 胶囊、Codex 列表与引用上下文），采用 `--accent-bg` / `--accent` 强调胶囊样式，并修正 `.pill` 固定高度与 `line-height: 1` 确保文字垂直居中。
- **Skills & Specs（`skills-src/spec-trail/`、`docs/project/specs/`、`.agents/skills/spec-trail/`）**：
  - 双语同步更新 `SKILL.md` / `SKILL.zh.md`（明显迭代意图早登记梗概、方向偏移更新/改名/删除、`substage` 仅高强度自主任务使用纪律与 `rename` 入口）；
  - 同步 `docs/project/specs/spec-trail/{spec.md,cli-help.zh.md,cli-io.zh.md,config-demos.md,plugin/spec.md}` 与 `docs/project/specs/workbench/trails-tracking/spec.md`；
  - 全量重建 `.agents/skills/spec-trail/`（`cli.mjs` 403.4 KB、`plugin/` 150.4 KB）。

## 2. 自动化验证与 Skill Token 变化

- `pnpm typecheck`：全仓 5 包（`core` / `cli` / `plugin` / `ui` / `web`）严格类型检查通过；
- `pnpm test`：Core + CLI + Plugin **46/46** 通过，Web **13/13** 通过；
- `pnpm build:web`：Next.js 生产构建通过；
- `pnpm token-report`（`o200k_base`）：
  - `skills-src/spec-trail/SKILL.md`：`2577 -> 2698`（`+121` tokens）
  - `skills-src/spec-trail/SKILL.zh.md`：`3188 -> 3325`（`+137` tokens）
  - `spec-trail` 分发总计：`4231 -> 4352`（`+121` EN tokens）

## 3. 独立白盒 Code Review 结论

- **通用白盒评审**（初始 `No-Go` → 修复全部 5 项 → 增量复审 **`Go`**）：
  - 修复并闭环 `CR-001`（移除父 Change 注入 BFS `scopes` 消除干净父节点连坐同级脏改及漏检父级未提交文档）、`CR-002`（`inspectUntouchedChangeBranch` PR/worktree 提前短路及 `cancel` 上游分支缺失安全回退 Path B）、`CR-003`（纯本地未追踪子 Change 直接本地清理并删空分支，不因未发布或多子项父级卡死）、`CR-004`（提交前失败回滚同步 `git reset` 清理暂存区，`cancel --mode delete` 提交后推送失败返回 `exitCode: 2`）、`CR-005`（补齐 `cancel --mode keep` 清除 `substage` 测试）。
- **前端专项评审**（初始 **`Go`**）：
  - 按评审建议落地 `FCR-001`（详情阶段条统一复用 `@open-folio/ui` `<Badge variant="accent">`，消除非空断言并改为 `@container` `@[560px]:grid-cols-4`）与 `FCR-002`（列表 `ChangeRow` 右侧元信息窄屏折行），并收紧插件 `trails.ts` 仅对活跃 `change` 解析 `substage`。

## 4. 独立黑盒实测验收结论

- **详细实测报告与截图证据**：[acceptance.html](./acceptance.html)
- **结论**：**有条件通过（7/7 AC 全部验证，4 通过 / 3 受外部隔离边界降级，0 失败，0 阻断）**。
- **复验覆盖**：
  - 独立临时双 Git 仓实测 `change rename`（18 例含全部 14 项安全门禁）、`change cancel --mode delete`（含同级脏改隔离、纯本地未发布多子项删除、3 类上游目标分支缺失 Path B 回退、发布输出空格修正）、`substage` 全生命周期与 `cli status`；
  - 真实打包 `plugin/server.mjs`（Antigravity & Codex stdio JSON-RPC）与 `ui.html`（460px 明/暗色）；
  - 独立临时端口 `next start` 实测 OpenFolio Web 关联列表（360px/375px/1440px 明/暗色）、4 列看板（1440px 明/暗色）与 Trail 详情阶段条（1440px / 1024px 双侧栏 / 761px / 375px / 390px 明/暗色），均无横向溢出与控制台报错。
- **降级边界**：`change archive` PR Ready 调用通过外部 PATH 桩隔离真实 GitHub；插件宿主壳与 Web GitHub 认证通过外部隔离桩替代（不触及生产端口 `11117`）。

## 5. 上线与遗留说明

- **无阻断遗留项**。
- **部署顺序注意**：本 Change 新增了 `change.json` 的可选字段 `substage`（当前线上 `develop` 服务的 `changeStateSchema` 为 `.strict()`），因此合入 `develop` 并执行 `pnpm service:restart` 重启 OpenFolio 常驻服务后，即可在日常任务中自由启用 `--substage agent`。
