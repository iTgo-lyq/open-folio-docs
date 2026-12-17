# 一屏决策摘要（doc-prototypes）

### 核心机制
- **原型清单放独立文档仓**：根目录新增 `prototypes.json`（递归树 `nodes`，支持任意深度分组聚合与 `change` / `spike` / `url` 叶子节点，必填 `type: "image" | "html"`，非外链必须指向 Trail 内具体文件）。
- **CLI 校验、体积门槛与归档联动**：`workflow.json` 新增可选 `maxTrailSizeMb`（默认 20 MB）；`cli doc publish` 支持 `--scope prototypes` 并校验 Schema、文件存在性与单 Trail 体积上限；归档 / 取消留存自动把 `source.id` 改写为 `YYYY-MM-DD-<id>`，解归档对称还原，删除取消拦截死链。
- **统一 bare Git 静态文件代理**：OpenFolio 新增路径式静态代理路由（鉴权与快照放路径段而非 query string），不检出磁盘即可按快照直接服务多文件 HTML（含 ESM / CSS / 图片相对路径）与 Trail 附件。
- **按需原型页 + Trail 顶层材料升级**：仅在存在 `prototypes.json` 时开放第 4 槽「原型」（左树 + 分组多状态网格 + 单节点 PC/iPad/手机切换 + Trail 双向跳转；HTML 缩略图直接用前端缩放 `<iframe>`，不做服务端截图）；Trail 详情左侧仅展示全部第一层材料（含顶层 HTML 全权限渲染与子目录相对资源加载），子目录只作附件引用并在 `spec-trail` Skill 简要提示。

### 关键取舍与不做项
- **不放 `workflow.json`**：原型清单放独立文档仓，避免 Spike 无法合入 `develop` 及归档弄脏业务代码仓。
- **不新增 `cli prototype` 命令组**：树形结构直接编辑 `prototypes.json`，CLI 只负责校验发布与引用同步。
- **无配置零打扰**：无 `prototypes.json` 的仓库维持 3 槽导航，通用 `SKILL.md` 不塞入 OpenFolio 原型细节。
- **不做实时编译、服务端截图与初期沙箱隔离**：HTML 要求浏览器可直接运行的静态文件，缩略图用前端缩放 `<iframe>` 实现，初期完全信任并放开 iframe 权限。
- **不另开 UI Spike**：直接沿用现行 `DESIGN.md` 与 `@open-folio/ui` 体系实现。

### 风险、不可逆影响与恢复
- **大体积资源拖慢同步**：通过 `doc publish` 默认 20 MB 单 Trail 上限拦截，避免大图/依赖污染独立文档仓。
- **HTML 相对路径与权限越界**：静态代理将 `connectionId` 与 `snapshot` 放在 URL 路径段保活相对请求，同时强制会话鉴权与 Trail 路径边界防穿越。
- **重名归档串台**：归档一律改写 `source.id` 为 `YYYY-MM-DD-<id>`、解归档改回 `<id>`，复用历史 ID 时不会指错目录。

### 待拍板项 / 关键假设
- 本次 Change 已挂入活跃 Topic `openfolio-service` 并登记 `dependsOn: ["service-hosting-and-read-perf"]`，无未决阻断项；待前置 Change 进入 `accept`（待验收）后，将基于其最新代码继续完成 `technical.md` / `plan.md`、独立设计评审与端到端实现，直至推进到 `accept` 等待人工验收。
