# 实施计划：CLI 对象存储媒体上传与文档仓防膨胀门禁

关联文档：[requirement.md](./requirement.md)、[technical.md](./technical.md)。

## 交付目标

1. 在 `packages/core` 新增轻量可替换对象存储边界（内置零依赖 Cloudflare R2 实现）、主工作区 `.env` 集中加载、Trail 媒体路径推导与 `workflow.json` 的 `mediaStorage` 校验（同步兼容 `apps/web`）。
2. 在 `packages/cli` 新增 `cli media upload|update|list|info` 命令，并在 `cli doc publish` 增加媒体防膨胀门禁（含纯移动豁免、未推送提交检查、`--allow-media` 跳过与缺凭据强确认提示）。
3. 接入本仓库 `.spectrail/workflow.json`、`.env.example`、`AGENTS.md`、中英双语 `skills/spec-trail/`、Spec 文档与重建 `.agents/skills/spec-trail/`，完成自动化测试与真实 R2 端到端验证。

## 垂直切片任务

### T1：存储薄边界、`mediaStorage` 契约（Core + Web）与 `cli media` 端到端闭环
- **范围**：
  - 抽离 `packages/core/src/validation.ts`（消除 `schema.ts ↔ storage/r2.ts` 循环依赖）并将 `resolvePrimaryWorktreeRoot` 迁至 `packages/core/src/git.ts`。
  - 新增 `packages/core/src/storage/`（`types.ts`、`env.ts`、`r2.ts`、`index.ts`：工厂内部绑定主工作区 `.env`，实现零依赖 SigV4 + `fetch`、`ListObjectsV2` 分页与 XML 反转义、公网 `Accept-Encoding: identity` 回读校验）与 `packages/core/src/media.ts`（扩展名、MIME、Trail 创建日推导含 `HEAD` 存在性检查防止复用 ID 撞旧归档日期、路径解析）。
  - 更新 `packages/core/src/types.ts`、`schema.ts`、`index.ts` 与 `apps/web/src/lib/model.ts`、`apps/web/src/server/schema.ts`（`workflowV2Schema` 兼容可选 `mediaStorage`）。
  - 新增 `packages/cli/src/commands/media.ts` 并接入 `index.ts`、`help.ts`（支持 `upload` / `update` / `list` / `info`，批量预校验、`--rm` 原子性、缺凭据报 `AUTH_ERROR` 要求先向用户确认）。
- **验证**：新增基于本地 `node:http` S3/公开回读 stub server 的跨模块端到端测试（含 `apps/web` `parseWorkflowV2` 回归、worktree 读主 `.env`、上传防覆盖、覆盖更新、分页列举、查询、缺凭据报错），执行 `pnpm typecheck` 与测试通过。

### T2：`doc publish` 媒体防膨胀门禁、纯移动豁免与跳过机制
- **范围**：
  - 更新 `packages/core/src/publish.ts` 与 `packages/cli/src/commands/doc.ts`、`help.ts`：
    - `doc publish` 支持 `--allow-media`；
    - 当 `workflow.mediaStorage` 已配置且未传 `--allow-media` 时，在 `git add`/`git commit` 之前检查待提交改动（通过 `HEAD` blob SHA-1 比对豁免 `spike archive` / `topic archive` / `cancel --mode keep` 等纯目录移动，放行删除操作与 `.svg`/`.html`）以及未推送本地提交（含 `remoteRef` 缺失兜底）；
    - 拦截时输出文件清单、体积、`cli media upload ... --rm` 建议命令与引用替换提醒；凭据缺失时高亮要求 Agent 先向用户确认、严禁擅自跳过。
- **验证**：补充 CLI 集成测试（未配置 `mediaStorage` 零回归、已配置拦截 `.png`/`.mp4` 及未推送提交中的媒体、缺凭据提示确认、放行 `.svg` 与删图、`--allow-media` 跳过、`spike archive` 移动含图片 Trail 后 `doc publish` 不误拦），`pnpm typecheck` 与 `pnpm test` 全绿。

### T3：本仓库接入配置、Skill/Specs/AGENTS 同步、构建与真实 R2 验收
- **范围**：
  - `.spectrail/workflow.json` 接入 `mediaStorage`（`r2`、`open-folio-prototypes`、`https://pub-cc623a99ce8e4606a3491cc2d4b4436c.r2.dev`）。
  - 新增 `.env.example`（3 个 `R2_*` 占位键）；更新 `AGENTS.md`（补充媒体静态资源防堆砌与 CLI 约定）。
  - 同步 `skills/spec-trail/SKILL.md` & `SKILL.zh.md` 与 `docs/project/specs/spec-trail/`（`spec.md`、`config-demos.md`、`cli-help.zh.md`、`cli-io.zh.md`）。
  - 按根 `package.json` 版本约定升次版本号（新增 `cli media` 特性 `1.2.0 -> 1.3.0`），执行 `pnpm token-report`、`pnpm build:skill`、`pnpm typecheck`、`pnpm test`。
- **验证**：就绪主工作区本地 `.env`（复用 `open-folio-v1/.env` 的 3 项凭据，`chmod 600`），用打包后的 `.agents/skills/spec-trail/cli.mjs` 跑通真实 R2 的 `upload -> info -> list -> update` 与 `doc publish` 门禁验收，执行独立代码审查后收尾。（合入 `develop` 后因涉及 `apps/web`，按 `AGENTS.md` 执行 `pnpm service:restart`。）
