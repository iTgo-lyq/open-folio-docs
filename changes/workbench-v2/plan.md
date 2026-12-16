# 实施计划：OpenFolio v2 工作台

## 阶段 1：Monorepo、`@open-folio/ui` 与服务端底座
1. 更新 `pnpm-workspace.yaml` 与根 `package.json` 脚本（`dev:web`、`build:web`、`ui:dev` 等），保持已有 `core` / `cli` / `build:skill` 全部脚本不变。
2. 迁移并精简 `packages/ui`（`@open-folio/ui`）组件源码、公共样式与独立预览配置，确认类型检查与 Vite 构建通过。
3. 搭建 `apps/web` Next.js 16 应用骨架，迁移个人账号、加密多 Token 绑定、设备会话、权限校验、GitHub Provider（含 PR 元信息查询与 `embedUrl` 扩展点）与冷却模块，以及全部账号/连接/会话/配置 API 路由。
4. 实现纯 SpecTrail v2 仓库发现（`.spectrail/workflow.json` `schemaVersion: 2`）、bare Git 采集（代码仓 `specsPath` + 独立文档仓 `topics/changes/spikes/archive`）、快照持久化与后台刷新调度。
5. 提交可运行基线，创建 Draft PR 并登记到文档仓。

## 阶段 2：工作台壳层、首页与 Specs 阅读器
1. 迁移玻璃壳层（3 槽导航：`我的仓库` / `Specs` / `Trails`）、浅深主题切换、登录/注册、Token 与设备设置、我的仓库发现首页。
2. 迁移并适配 Specs 能力树、Markdown/GFM、`/diagram-renderer` Mermaid 沙箱、安全 SVG 与 Lightbox 看图器、相对附属文档抽屉、同步状态与阅读链接。
3. 验证仓库发现与本仓库 `docs/project/specs/spec-trail/spec.md` 渲染链路。

## 阶段 3：统一 Trails 引擎、关联视图/看板与 Trail 详情
1. 完善文档仓 `topics/changes/spikes` 索引（含 Git 历史作者推导、重名归档目录消歧、PR 实时状态关联、Spec 反链与诊断）。
2. 实现统一 `Trails` 页面：`进行中 / 历史归档` 2 个固定 Tab、Topic-Change-Spike 关联分组视图、桌面端 4 阶段看板（含 Topic 聚焦条与独立 Spike 入口）、URL 筛选器与一键「与我相关（本人）」。
3. 实现统一 Trail 详情阅读器（Topic / Change / Spike 概览、关系跳转、PR 卡片与平台 `embedUrl` iframe 扩展槽、动态文档目录、`assets/` 图片画廊与 Lightbox）。

## 阶段 4：测试、审查与验收准备
1. 补充服务端单元与集成测试（v2 发现、文档仓 `topics/changes/spikes` 索引与重名消歧、PR 状态适配、Specs 扫描、账号权限边界）与 `Trails` 视图逻辑测试。
2. 执行 `pnpm typecheck`、`pnpm test`、`apps/web` 测试与生产构建，以及 `@open-folio/ui` 构建校验。
3. 独立复查代码实现与安全性（权限隔离、无旧版残留、无凭据泄露），记录 `execution.md` 与 `review.md`，推进至 `accept`，启动本地开发服务供用户经 Merlin 转发验收。
