# 需求说明：恢复并适配 SpecTrail v2 工作台

## 目标

在当前 Monorepo 恢复 OpenFolio Web 工作台，沿用旧版中性底色、陶土强调、墨色标志与玻璃胶囊壳层风格及 Next.js + bare Git 快照技术路径，围绕 SpecTrail v2 数据模型完成内容与交互重构。

## 范围

### 1. 仓库内核心导航与能力
- 仓库内一级导航收敛为 3 个入口：`我的仓库`、`Specs`、`Trails`（不再设原型入口，也不拆分 Topic / Change / Spike 独立导航）。
- **个人访问与仓库发现**：保留账号密码注册登录、加密多 Token 绑定、设备会话、5 分钟权限复用、GitHub 限流冷却与后台刷新；仓库发现仅支持 SpecTrail v2（`.spectrail/workflow.json` `schemaVersion: 2`），支持推荐集成分支探测与 HTTPS 地址手动补充检查。
- **Specs 阅读**：按配置 `specsPath` 递归扫描 `<capability-path>/spec.md` 能力树，支持 Markdown/GFM、Mermaid 沙箱、安全 SVG 与图片 Lightbox、相对附属文档打开、同步状态查看及文末关联 Trails 反链。
- **Trails 统一视图（Topic / Change / Spike 联动）**：
  - 顶层固定 2 个 Tab：`进行中`（活跃 Topic、活跃及已归档待合入 Change、活跃 Spike）与 `历史归档`（已合入 Change、已归档 Topic、已定型/废弃 Spike、已取消项）；取消全部个人自定义 Tab 功能。
  - `进行中` 默认提供**关联视图**（按 Topic 分组卡片展示里程碑、批次 PR 及旗下 Change 父子树与 Spike；无 Topic 归属的 Change 父子树附带关联 Spike 胶囊；独立 Spike 紧凑区）与桌面端 **4 阶段看板**（`讨论 / 执行 / 验收 / 待合入`，顶栏附 Topic 快捷聚焦与独立 Spike 入口）。
  - 轻量筛选保留：一键「与我相关（本人）」开关、对象类型（Topic/Change/Spike）、Topic、`types` 标签、`urgency` 及排序，状态存于 URL。
- **统一 Trail 详情阅读器**：
  - 三栏阅读布局（左目录 / 正文 / 右章节大纲），支持 Topic、Change、Spike 统一阅读。
  - 概览展示对象状态、关系跳转（Topic / 父子 Change / dependsOn / 关联 Spike）、Git 推导创建者与协作者，以及基于显式 `pr` / `previousPrs` / `prs` 的 PR 实时状态卡片与外链。
  - 动态枚举 Trail 目录内实际存在的 Markdown 文档（按推荐序置顶，不报缺省材料错误）；若目录含 `assets/` 图片（含 Spike 原型截图），自动呈现图片画廊与 Lightbox 查看。
  - 不再自研代码 Diff 解析与渲染；在平台适配层预留可选 `embedUrl` 能力，支持内嵌的平台直接通过 `<iframe>` 呈现 PR 变更，GitHub.com 等禁止 iframe 平台退化为 PR 状态卡片 + 外跳 PR/Files Diff 链接。

## 非目标

- 不兼容 SpecTrail v1 仓库配置（`docs/project/workflow.json`）及旧版运行数据目录。
- 本次不恢复原型构建/托管/预览与 Playwright 截图依赖。
- 本次不恢复自研代码 Diff、基于发版分支的发布时间线与版本探测、个人自定义 Tab 管理、匿名只读分享（`/s/*`、`/share`）及开发机长期服务运维脚本。
- 验收期间直接以本地开发服务配合 Merlin 临时端口暴露进行验证。

## 验收边界

1. 账号注册/登录、多 Token 绑定/切换、退出与设备管理正常运作；全新数据目录无旧版依赖。
2. 正确发现并刷新遵循 `.spectrail/workflow.json` (`schemaVersion: 2`) 的仓库（含本仓库 `iTgo-lyq/open-folio` 与 `iTgo-lyq/open-folio-docs`）。
3. `Specs` 正确展示 `specsPath` 能力树、渲染 Mermaid/SVG/图片与相对附属文档。
4. `Trails` 正确展示 `进行中 / 历史归档` 2 个 Tab、关联视图与 4 阶段看板、筛选、Topic/Change/Spike 详情、动态文档、`assets/` 画廊及 PR 状态外链。
5. 类型检查、单元测试与生产构建全部通过，并通过本地开发服务实际渲染与交互验收。
