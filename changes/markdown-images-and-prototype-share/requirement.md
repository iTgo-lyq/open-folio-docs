# 需求说明：Markdown 支持外部 HTTPS 图片渲染与原型模块匿名分享

## 目标与背景

- 当前 OpenFolio 的 Markdown 阅读器仅允许展示同一 Git 提交内的仓库图片，按项目规范通过 `cli media upload` 上传至对象存储（如 R2）并在 Specs / Trail 文档中引用的 `https://` 图片无法预览，导致图文文档体验割裂。
- 当前匿名只读分享仅覆盖 Trail（`Topic` / `Change` / `Spike`），「原型」模块缺少免登录只读分享入口，无法将 `prototypes.json` 中的产品原型集直接分享给外部评审或非登录协作者。

## 范围、行为变更与非目标

### 1. Markdown 正文放开外部 HTTPS 图片渲染
- **现状 -> 目标**：
  - 现状：`MarkdownImage` 仅解析同提交仓库内图片 blob，所有外链图片统一降级为「图片未预览：仅支持同一提交内的仓库图片」。
  - 目标：在保留同提交仓库图片解析的基础上，放开任意合法外部 `https://` 图片直连渲染（拒绝 `http:`、`data:`、`javascript:`、`blob:` 及包含 `username`/`password` 凭据的 URL），工作台 Specs、Trail 正文、附加文档抽屉（`DocumentSheet`）与匿名 Trail 分享页统一生效。
- **体验与安全边界**：
  - 外链图片由浏览器直接加载并强制 `referrerPolicy="no-referrer"`（叠加全局 `Referrer-Policy: no-referrer`），不经服务端代理拉取，避免 SSRF。
  - 外链图片复用 `DocumentImage` 与 Lightbox 缩放查看；加载失败时降级为清晰的失败提示，避免残留破图图标。
  - Agent 文本分享（`/share/agent`、`/s/<id>/agent`）保持原有行为，原样保留外部 `https://` 图片 URL。

### 2. 「原型」模块匿名只读分享
- **分享入口（登录工作台）**：
  - 在「原型」页面右侧顶栏新增「分享」按钮与弹层（同时支持分组页与叶子原型页），仅提供「网页链接」（`/s/<shortId>`）、一键复制与「打开分享页」入口。
  - 生成短链时保存当前规范目标（仓库、集成分支）与当前定位（选中节点 `p` 与可选视口 `vp`），复用 `OPENFOLIO_DATA_DIR/share-links/<shortId>.json` 不可变内容哈希持久存储。
- **匿名只读分享页（`/s/<shortId>`）**：
  - 免登录访问，复用 `PublicShell` 顶栏（仓库标题回跳工作台原型入口、同步状态检查与明暗主题切换）与 `Prototypes` 预览能力。
  - 初始定位到短链记录的节点 `p` 与视口 `vp`（显式 URL 参数 `?p=...&vp=...` 覆盖保存定位），保留左侧整棵 `prototypes.json` 原型目录树供访客自由切换其他分组与原型页面。
  - 支持图片型（外链或文档仓）与 HTML 型（外链或文档仓 `trail-files` 匿名代理）原型预览、PC / iPad / 手机视口切换、浅/深色双链接实时切换、全幅 HTML 渲染与「在新标签页打开」、以及自动/手动同步刷新。
  - 分享态隐藏「查看来源 Trail」与「分享」按钮，不展示内部 Trail ID/归档路径。
- **严格隔离与安全边界**：
  - 仅允许通过已创建的持久短链 `shortId` 访问，服务端不提供按任意 `repository` 查询串枚举 `prototypes.json` 的无状态公开接口。
  - 复用现有多工作台凭据故障切换与代码仓+文档仓双仓读权核验；所有候选工作台均失权或解绑后返回 `403/404 SHARE_UNAVAILABLE`，不以旧缓存延续访问。
  - 白名单仅投影 `prototypes.json` 节点树与必要展示字段，剥离 `trailKey`、`trailTitle`、`trailArchived`、`trailPrototypes`、内部 `source.id` 与内部文档仓路径；绝不泄露 Specs、Trail 文档/状态/PR、仓库列表、账号或 Token。
  - 匿名原型静态文件代理仅放行当前快照 `prototypes.json` 中已登记 Trail 叶子节点对应目录下的静态资源，图片型叶子严格限定为其视口配置的目标文件，HTML 型叶子禁止读取 `change.json`/`topic.json`/`spike.json` 及 `*.md`/`*.markdown`；快照淘汰返回 `409 SHARE_VERSION_CHANGED`。

### 显式非目标（Non-Goals）
- 不引入域名白名单配置或图片服务端代理。
- 不为原型分享提供 Agent 文本入口（`/s/<id>/agent` 命中原型短链时返回 `404` 明确提示）、无状态长链 `/share?...` 或 `cli share link` 命令。
- 不恢复旧版 `/preview/<id>` 静态上传托管、服务端 Chromium 截图或单链接独立撤销机制。

## 技术可行性与方案要点

- **Markdown 外链图片**：在 `apps/web/src/lib/markdown.ts` 新增纯函数 `resolveExternalHttpsImageUrl` 校验无凭据 `https:` URL；`DocumentImage` 增加 `referrerPolicy="no-referrer"` 与按 `src` 绑定的失败降级渲染；`MarkdownImage` 在内部仓库图片未命中时走外链渲染路径。改动集中、无服务端新增接口。
- **原型匿名分享**：将 `ShareTarget` / `ShareLinks` 升级为基于 `kind` 的判别联合（`topic | change | spike` 与 `prototypes`），完全兼容既有短链文件；泛化 `readSharedTarget` 复用双仓鉴权与凭据故障切换；新增 `/api/shared-prototypes/index` 与 `/api/shared-prototypes/trail-files/[shortId]/[snapshotId]/[leafId]/[...filePath]`（按公开 `leafId` 在服务端映射真实 `trailRelDir`，避免客户端接触内部路径）并在 `next.config.ts` 放行其 `X-Frame-Options: SAMEORIGIN`；前端新增 `SharedPrototypesProvider`、`SharedPrototypesPage` 与 `PrototypeShareManager`，直接复用 `Prototypes` 与 `PublicShell`。

## 澄清决策记录

1. **Q1 — 外部 HTTPS 图片放开范围**：放开任意合法 `https://` 图片（拒绝 `http:`/`data:`/`javascript:` 与含凭据 URL，强制 `no-referrer`），不设域名白名单，与 `prototypes.json` 现有外部图片策略一致。
2. **Q2 — 原型匿名分享访问粒度**：开放整棵 `prototypes.json` 原型目录并初始定位到当前选中节点与视口，同时严格隔离 Specs、Trail 正文/状态/PR 与账号信息。
3. **Q3 — 原型分享入口形态**：仅提供工作台顶栏「分享」弹层生成的持久网页短链（`/s/<id>`），不新增 Agent 文本入口、无状态长链或 CLI 命令。

## 验收标准

1. **Markdown 外部 HTTPS 图片渲染**：
   - 前置：Specs 或 Trail Markdown 正文包含合法 `https://` 图片（如 R2 图片）、非法协议图片（`http://`、`data:`、`javascript:`）、含凭据图片（`https://user:pass@example.com/a.png`）及同提交仓库图片。
   - 操作：分别在登录工作台（Specs、Trail、`DocumentSheet`）及匿名 Trail 分享页打开该文档，并点击外部 HTTPS 图片。
   - 预期：仓库图片与合法 `https://` 图片均正常渲染（带 `referrerPolicy="no-referrer"`）且支持 Lightbox 放大；非法协议与含凭据 URL 仍降级为未预览提示；外部图片加载失败时显示清晰失败提示而非破图；Agent 文本分享原样保留外部 `https://` URL。
2. **原型分享短链创建与匿名访问**：
   - 前置：已登录且具备代码仓+文档仓读权的仓库配置了 `prototypes.json`（含外链图片与文档仓 Trail HTML 原型）。
   - 操作：在「原型」页分别于分组视图与叶子视图点击顶栏「分享」按钮，复制并打开生成的 `/s/<shortId>` 链接（无 Cookie 匿名上下文）。
   - 预期：短链原子持久化且同位置重复分享复用同一 `shortId`；匿名访问自动定位到分享时的节点与视口，左侧原型目录树可自由切换其他分组/叶子，浅/深色主题与 PC/iPad/手机视口切换正常，文档仓 HTML 原型全幅渲染且支持「在新标签页打开」，顶栏手动刷新触发内容与 iframe 同步重载。
3. **安全与隔离负向约束**：
   - 匿名访问 `/s/<prototypeShortId>/agent` 返回 `404` 纯文本提示。
   - 匿名原型 API 响应不包含 `trailKey`、`trailTitle`、`trailArchived`、`trailPrototypes`、内部 `source.id` 或其他 Trail/Spec/账号数据。
   - 通过匿名原型 `trail-files` 接口尝试访问未在 `prototypes.json` 引用的 Trail、越权路径穿越（`..`）、Trail 下的 `change.json`/`*.md` 或图片型叶子未登记文件均被拒绝（`400`/`403`/`404`）。
   - 候选工作台全部失权/解绑后，匿名原型短链与 `trail-files` 接口均返回 `403`/`404 SHARE_UNAVAILABLE`，不沿用旧缓存；快照被淘汰后静态资源接口返回 `409 SHARE_VERSION_CHANGED`。
