# 技术方案：OpenFolio v2 工作台

## 1. Monorepo 与包划分

在 `pnpm-workspace.yaml` 中纳入 `apps/*` 与 `packages/*`：
- `packages/ui`（`@open-folio/ui`）：完整迁移旧版基础 React 组件库、主题 token（`--of-*` / `of-ui-`）、独立 Vite 预览配置。
- `packages/core`（`@open-folio/core`）：已有 SpecTrail v2 核心引擎与类型定义。
- `packages/cli`（`@open-folio/cli`）：已有 SpecTrail CLI（不改动对外打包产物与契约）。
- `apps/web`（`@open-folio/web`）：Next.js App Router + React 19 工作台主应用，消费 `@open-folio/ui`；Node 24 运行时，默认监听 `127.0.0.1:10681`，数据目录默认 `~/.local/share/open-folio-v2`（可用 `OPENFOLIO_DATA_DIR` 覆盖）。

> TypeScript 兼容性：根仓库 `typescript` 为 `7.0.2`，若 Next.js 16 与其存在兼容差异，`apps/web` 与 `packages/ui` 在各自 workspace 依赖中固定兼容的 TypeScript 版本（如 `5.9.x`），不影响 `packages/core` / `packages/cli`。

## 2. 服务端架构（`apps/web/src/server/`）

### 复用与精简模块
- **个人访问与安全边界**：沿用 `personal-sessions.ts`、`account-passwords.ts`、`personal-http.ts`、`repository-permissions.ts`、`connection-api.ts`、`credential-api.ts`、`preferences-api.ts`、`config.ts`、`errors.ts`、`access.ts`，移除原型上传密钥、公开预览撤回、自定义视图存储等废弃代码。
- **平台适配层（`providers/`）**：
  - `RepositoryProvider` 扩展 PR 查询与可选内嵌契约：`fetchPullRequest(ctx, prUrl)` / `listPullRequests(...)` 返回标准化 `PullRequestInfo`（`url`, `diffUrl`, `embedUrl?`, `number`, `title`, `state: "draft" | "open" | "merged" | "closed"`, `baseBranch`, `headBranch`, `mergedAt?`, `additions?`, `deletions?`, `changedFiles?`）。
  - `github.ts`：实现 GitHub.com 仓库枚举、文件内容读取、PR 批量/单条查询与 `github-cooldown.ts` 共享冷却；因 `github.com` 强制 `x-frame-options: deny` 与 `frame-ancestors 'none'`，GitHub 适配器固定不返回 `embedUrl`，返回规范 `url` 与 `diffUrl`（`<url>/files`）。

### SpecTrail v2 发现、Git 采集与索引
- **仓库发现（`discovery.ts`）**：
  - 探测集成分支（默认 `develop`，支持 HTTPS 地址手动覆盖并保存选择）中的 `.spectrail/workflow.json`。
  - 严格按 `schemaVersion: 2` 校验 `integrationBranch`（须与探测分支一致且不同于 `releaseBranch`）、`releaseBranch`、`openfolioUrl`、`specsPath`、`documentRepo.{repository, branch}`。
- **bare Git 采集与快照存储（`git.ts`、`store.ts`、`repositories.ts`、`background-refresh.ts`）**：
  - 代码仓定向 fetch 所选 `integrationBranch`，扫描 `<specsPath>/` 下的 `spec.md` 能力树、相对附属 `.md`/`.json` 与图片（PNG/JPEG/GIF/WebP/AVIF/安全校验后的 SVG）。
  - 独立文档仓按 `documentRepo.repository` 与 `documentRepo.branch` 定向 fetch，扫描：
    - 活跃目录：`topics/<id>/`、`changes/<id>/`、`spikes/<id>/`
    - 归档目录：`archive/topics/YYYY-MM-DD-<id>/`、`archive/changes/YYYY-MM-DD-<id>/`、`archive/spikes/YYYY-MM-DD-<id>/`
  - **稳定唯一键**：工作台内部每条 Trail 使用 `key = "<kind>:<active|archive>:<dirName>"`（如 `change:active:workbench-v2`、`change:archive:2026-12-15-foo`），彻底解决 v2 允许历史归档复用 ID 时的消歧问题；活跃项 URL 短参数用 `id`，历史重名时用 `dirName` 精确定位。
  - **动态文档与资源扫描**：每个 Trail 目录枚举所有普通文件——`*.json` 严格校验 `topic.json` / `change.json` / `spike.json`（保留坏文件诊断不阻断其他条目）；所有 `.md` 解析标题与大纲；所有合法图片（含 `assets/` 下截图）编入 `assets` 清单供正文内联与画廊复用。
  - **Git 创建者与协作者推导**：对文档仓单次历史遍历，按 Trail 路径（关联活跃与归档路径）归并首次提交作者/时间与参与协作者，用于展示字标、时间排序与「与我相关（本人）」过滤。
  - **PR 实时状态**：收集文档仓中登记的全部 `change.pr`、`change.previousPrs` 与 `topic.prs`，经平台适配器解析并批量读取状态（按仓库分页缓存复用，避免逐条 N+1 请求；失败时降级保留文档并显示 PR 待更新提示）。
  - **Specs 反链**：扫描活跃与近期归档 Trail 的 Markdown 相对链接或显式 `<specsPath>/...` 路径引用，构建 Spec 文末「相关 Trails」列表（最多展示最新 5 项）。

## 3. 前端模型与视图（`apps/web/src/lib/` & `apps/web/src/components/`）

- **壳层（`shell.tsx`）**：3 槽导航（`home` 我的仓库、`specs` Specs、`trails` Trails），`trails` 图标显示进行中 Change+Spike 总数（或活跃 Change 数）角标；保留展开侧栏 / 收起悬浮胶囊 / `Cmd/Ctrl+\` / 手机底栏 / 玻璃顶栏 / 主题切换与同步状态浮层。
- **Specs 阅读器（`specs.tsx`、`reader.tsx`、`document.tsx`、`mermaid-diagram.tsx`）**：基本完整复用旧版体验，适配动态 `specsPath` 与相关 Trails 跳转。
- **Trails 统一工作区（`trails.tsx`、`trail-directory.tsx`、`trail-kanban.tsx`、`trail-detail.tsx`）**：
  - URL 查询状态精简：`m=trails`、`tab=active|archive`、`view=grouped|board`、`mine=1`、`kind=topic|change|spike`、`topic=<id>`、`types=[...]`、`urgency=...`、`sort=recent|urgency`、`trail=<key>`、`doc=<relPath>`、`anchor=<id>`。
  - **关联分组算法**：
    - `进行中`：先渲染有活跃项（或自身 `active`）的 Topic 分组卡片（含 `milestone`、批次 PR、进度摘要，内嵌旗下活跃/待合入 Change 父子树与关联 Spike，支持一键展开该 Topic 下已归档 Change）；再渲染无 Topic 归属的 Change 父子树（关联 Spike 作为行内徽标/胶囊直接可点）；最后渲染独立活跃 Spike 列表。
    - `历史归档`：按归档日期（`archiveDate` / Git 创建时间）倒序展示全部已结束项，提供状态徽标（已合入 / 已归档 / 已定型 / 已废弃 / 已取消）与类型/状态/标签筛选。
  - **4 阶段看板（桌面端 `进行中`）**：4 列固定映射 `discuss`、`execute`、`accept`、`archive`（含 `status === "archived"` 待合入）；顶部提供活跃 Topic 筛选条与独立 Spike 快捷胶囊条。
  - **Trail 详情阅读器**：左栏（概览 + 动态文档列表 + `assets/` 资源画廊 + 条件性 `PR 变更` iframe 页签）+ 中栏正文 + 右栏章节目录，复用旧版 `Reader`、`Document`、原文抽屉与 Lightbox 组件。

## 4. 风险与应对

- **Next.js 16 与 `pnpm` Monorepo / TS 版本衔接**：先通过 `pnpm install`、`pnpm --filter @open-folio/web typecheck`、`pnpm --filter @open-folio/web build` 在第一里程碑即刻跑通冷启动与生产构建，排除工具链摩擦。
- **v1 代码带入冗余耦合**：仅按需迁移经过审阅的核心模块，不整目录盲拷，每迁移一组文件即清除原型/旧视图/旧 Diff 死代码，保证 `typecheck` 零告警。
