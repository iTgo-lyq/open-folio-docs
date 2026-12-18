# 需求说明：恢复工作台与 CLI 只读分享能力并补充系统原型

## 目标与背景

当前 OpenFolio v2 工作台已完成核心 Specs 阅读、Trails 统一追踪、原型预览与常驻服务托管，但尚未恢复旧仓库 `open-folio-v1` 的只读分享与 Agent 文本分享能力，CLI 亦缺少分享链接命令与创建后链接提示；同时本仓库 `.spectrail/docs/` 下尚未登记 OpenFolio 自身系统的原型集合。

本 Change 归属活跃 Topic `openfolio-service`，目标是在 Change 1（大屏宽度、全幅 HTML 与原型明暗双链接）合入后：
1. 完整恢复工作台匿名只读网页分享与 Agent 文本分享能力，并适配 v2 统一 Trail（`Topic` / `Change` / `Spike`）与独立文档仓模型；
2. 补齐 SpecTrail CLI 分享命令与创建/聚焦输出提示，同步更新 Skill 文档与打包产物；
3. 待 `media-storage-cli` 合入并 rebase 后，采用新媒体防膨胀方案为当前 OpenFolio 系统补充多端明暗原型并登记至 `.spectrail/docs/prototypes.json`。

## 范围、行为变更与非目标

### 1. 工作台匿名只读分享（网页 + Agent 文本）
- **覆盖对象**：全部 3 类 Trail（`Change` / `Topic` / `Spike`），支持活跃项与归档项。
- **入口路由**：
  - 持久化短链：`/s/<id>`（网页）与 `/s/<id>/agent`（Agent 纯文本 Markdown），映射持久化于 `OPENFOLIO_DATA_DIR/share-links/<id>.json`（SHA-256 22 位 base64url 内容哈希，原子发布，保留当前阅读定位如选中文档/锚点/原文态，不存凭据与正文）。
  - 无状态长链：`/share?...` 与 `/share/agent?...`（供 CLI 离线按 `workflow.json.openfolioUrl` 直接拼接，无需预请求服务端）。
- **分享弹层（`ShareManager`）**：在 Trail 详情顶栏提供「分享」按钮，点击生成并展示「网页短链」与「Agent 文本短链」，支持一键复制与新标签打开分享页。
- **匿名只读分享页与 API**：
  - 访客免登录与 Token，复用服务端已绑定且有权限（代码仓 + 文档仓）的工作台凭据读取，严格白名单投影单条 Trail 状态、第一层文档、图片、PR 元信息与关联原型，绝不泄露其他 Trail、仓库目录、账号或 Token 信息。
  - 新增单 Trail 范围匿名 `trail-files` 静态代理，使分享页内第一层 HTML 文档（如 `acceptance.html`）及其相对资源与工作台一致地全幅渲染。
  - 分享页头部提供同步状态检查与返回工作台入口（`spacePath`），沿用 `no-store` / `nosniff` / `no-referrer` / `noindex, nofollow` 响应安全策略。
- **Agent 文本分享**：`GET`/`HEAD` 直接返回 `text/plain; charset=utf-8` Markdown（含项目/Trail 元信息、状态 JSON、PR 信息、材料目录、正文或超 512 KiB 时的分篇链接、图片与原型引用，相对链接改写为绝对快照链接）。

### 2. CLI 分享命令与提示
- 新增独立子命令 `cli share link`（支持 `--id <trail-id>` 或 `--kind <change|topic|spike>` 与可选 `--doc <relPath>`，离线基于 `.spectrail/workflow.json` 的 `openfolioUrl` 与代码仓 `origin` 构造网页与 Agent 分享链接，支持 `--json`）。
- 在 `change create`、`topic create`、`spike start` 与 `status <id>` 聚焦特定 Trail 时默认输出分享链接提示（纯文本与 JSON 字段保持一致）。
- 同步更新 `skills/spec-trail/` 中英文文档、Specs（`cli-help.zh.md`、`cli-io.zh.md`、`spec.md`、`workbench/spec.md`）并运行 `pnpm token-report` 与 `pnpm build:skill`。

### 3. 补充当前 OpenFolio 系统原型并登记到 `.spectrail/docs/prototypes.json`
- 等待 `media-storage-cli` 合入后执行 rebase，使用其文档仓媒体存储方案（防止文档仓体积膨胀）保存真实运行中的 OpenFolio 核心页面多端明暗截图（PC + Mobile × `light` / `dark`），并辅以代表性 HTML 样例。
- 在 `.spectrail/docs/prototypes.json` 分组登记，充分利用 Change 1 引入的 `light`/`dark` 双链接能力，使工作台「原型」导航位激活并支持随系统外观自动切换。

### 非目标
- 不支持匿名访问未接入工作台的任意外部仓库，不提供单链接单独启停或过期撤销机制（失权/解绑即自动失效）。
- 不做单独的 Specs 匿名分享（本次聚焦统一 Trail 分享）。

## 澄清决策记录
- **支持对象**：覆盖全部 Trail（Change / Topic / Spike），完整恢复旧仓库网页短链 + Agent 文本分享 + 匿名只读页（含 HTML 代理）+ 顶部「分享」弹层。
- **CLI 输出**：提供 `cli share link` 独立命令，并在 `change create` / `topic create` / `spike start` / `status <id>` 聚焦时输出分享链接。
- **系统原型形态**：主用真实运行界面的多端明暗截图（`type: "image"`）+ 适当 HTML 样例，等待 `media-storage-cli` 合入并 rebase 后使用其防膨胀媒体机制完成登记。
