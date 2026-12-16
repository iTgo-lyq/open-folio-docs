# 执行记录：OpenFolio v2 工作台

## 实际交付范围

1. **Monorepo 与共享 UI**：
   - 更新 `pnpm-workspace.yaml`、`package.json`、`.gitignore` 与 `.github/workflows/ci.yml`，纳入 `apps/web` 与 `packages/ui`。
   - 完整迁移 `@open-folio/ui`（`packages/ui`）组件、主题 token 与独立 Vite 预览。
2. **纯 SpecTrail v2 服务端与平台适配层（`apps/web/src/server/`）**：
   - 迁移账号密码登录（scrypt + 限流）、加密多 Token 绑定（AES-256-GCM + HMAC 索引）、设备会话、5 分钟权限复用、GitHub 限流冷却与后台定时刷新；默认全新数据目录 `~/.local/share/open-folio-v2`，不兼容旧版。
   - 重写仓库发现（仅识别 `.spectrail/workflow.json` `schemaVersion: 2`）、bare Git 采集（代码仓 `specsPath` + 独立文档仓 `topics/changes/spikes` 与 `archive/{topics,changes,spikes}/` + Git 历史推导创建者/协作者）与不可变文件快照存储。
   - 平台适配层预留可选 `embedUrl` 扩展点；GitHub 适配器提供批量 PR 元信息查询与外链 `url`/`diffUrl`（不返回 `embedUrl`，规避 GitHub `X-Frame-Options: deny`）。
3. **前端工作台（`apps/web/src/components/`）**：
   - 3 槽位导航壳层（`我的仓库` / `Specs` / `Trails`），沿用旧版悬浮胶囊侧轨、玻璃顶栏与浅/深主题。
   - `Specs` 能力树与 Markdown / GFM / Mermaid 沙箱（`/diagram-renderer`）/ 安全 SVG / Lightbox 阅读器及文末「相关 Trails」反链。
   - 统一 `Trails` 工作区：固定 `进行中 / 历史归档` 2 个 Tab（移除全部自定义 Tab），`进行中` 提供 Topic-Change-Spike 关联分组视图与桌面端 4 阶段看板，支持一键「与我相关」及基础筛选；统一 Trail 详情阅读器支持 Topic/Change/Spike 概览、关系跳转、PR 卡片（及可选平台内嵌 iframe 页签）、动态文档目录与 `assets/` 截图画廊。
4. **未包含项（按需求明确裁剪）**：
   - 原型子系统与 Playwright 截图依赖、自研代码 Diff、发版时间线与版本探测、自定义 Tab、匿名只读分享（`/s/*`）、开发机长期服务脚本。

## 验证命令与结果

- Clean-checkout 全量校验：`rm -rf apps/web/.next apps/web/next-env.d.ts apps/web/tsconfig.tsbuildinfo && pnpm typecheck && pnpm ui:build && pnpm build:web && pnpm test`
  - `pnpm typecheck`（`core` / `cli` / `ui` / `web`）：通过（0 错误）
  - `pnpm ui:build`：通过
  - `pnpm build:web`：通过（Next.js 16.3.7 Turbopack 生产构建与静态预渲染全部通过）
  - `pnpm test`：`packages/core` + `packages/cli` 14/14 通过；`apps/web` 6/6 通过（含真实本地 Git 端到端 Specs/Topics/Changes/Spikes 索引、重名归档消歧、SVG 资源、账号会话与 GitHub 适配测试）
- 本地生产服务 HTTP 冒烟验证（临时数据目录）：`/`、`GET /api/session`、`/diagram-renderer`、`/diagram-renderer/library` 均 200，跨站 `POST /api/accounts/register` 返回 403，同源注册返回 201。
