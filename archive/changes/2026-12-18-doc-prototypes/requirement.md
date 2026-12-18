# 支持文档仓原型配置与工作台预览（含 Trail 第一层材料与 HTML 渲染）

## 目标与背景

OpenFolio v2 不再维护独立的原型构建与托管服务，但研发与产品仍需要跨 Change / Spike 按模块聚合查看多端（PC / iPad / 手机）及多状态的静态截图与交互 HTML 原型，同时在单个 Trail 内也需要直接渲染顶层 HTML 报告/设计文档（如 `acceptance.html`）并正常加载子目录中的相对路径附件。

本次 Change 在同一闭环内补齐：
1. **文档仓原型配置与 CLI 联动**：以独立文档仓根目录 `prototypes.json` 维护嵌套原型树，CLI 提供校验、发布、单 Trail 体积门槛及归档/解归档/取消自动同步。
2. **OpenFolio 原型浏览页与统一静态文件服务**：通过 bare Git 路径式静态代理同时支撑多文件 HTML 原型与 Trail 顶层 HTML 的相对路径资源加载，并按需提供全局「原型」工作台视图。
3. **Trail 第一层材料约定与文件目录优化**：明确仅 Trail 第一层文件作为主材料加载展示（子目录仅作附件引用），在 Skill 中简要提示，并升级 Trail 详情左侧目录与 HTML 渲染。

---

## 范围、行为变更与不做项

### 1. 文档仓原型清单（`.spectrail/docs/prototypes.json`）与体积门槛

- **新增 `prototypes.json`（独立文档仓根目录，`schemaVersion: 2`）**：
  - 使用统一递归树 `nodes`，每个节点互斥为两类之一：
    - **分组节点**：`id`、`title`、可选 `description`、`children` 数组（支持任意深度嵌套，表达模块 → 页面 → 多状态聚合）。
    - **原型叶子节点**：`id`、`title`、可选 `description`、必填 `type`（`"image"` | `"html"`）、必填 `source`（`{ kind: "change" | "spike", id: "<id|YYYY-MM-DD-id>" }` 或 `{ kind: "url" }`）、必填 `viewports`（`pc` / `ipad` / `mobile` 各自可选，至少填一个）。
  - 全树 `id` 全局唯一；当 `source.kind` 为 `change` 或 `spike` 时，`viewports` 中的路径必须为相对该 Trail 目录的具体文件路径（禁止目录、禁止 `..` 路径穿越）；当 `source.kind` 为 `url` 时，`viewports` 中为合法 `http`/`https` 链接。响应式 HTML 三端可指向同一路径。
- **单 Trail 体积上限（`workflow.json` 可选扩展）**：
  - 现行 `.spectrail/workflow.json` 严格白名单无体积字段 → 新增可选正数 `maxTrailSizeMb`（默认 `20`，单位 MB），表示单个 Trail 目录发布上限。
- **SpecTrail CLI / Core 联动**：
  - `cli doc publish`：新增支持 `--scope prototypes`（可与其他 scope 逗号合并，如 `--scope spike/ui-mock,prototypes`）；发布前校验 `prototypes.json` Schema 与本地目标文件存在性（非目录、不越界），并校验本次发布涉及的各 Trail 目录总体积不超过 `maxTrailSizeMb`（默认 20 MB），超限时拒绝并列出占用最大的文件。
  - `change archive`：归档移动目录时自动扫描 `prototypes.json`，将匹配当前活跃项的 `source.id` 统一改写为归档全名 `YYYY-MM-DD-<id>`，并在同一次归档文档提交中一起推送；`spike archive` / `change cancel --mode keep` 沿用现有 CLI 约定在本地同步改写为归档全名 `YYYY-MM-DD-<id>`，并在后续 `cli doc publish --scope ...,prototypes` 时随归档改动同次提交推送（若漏传 `prototypes` scope 则由关联脏检拦截提示）。
  - `change stage` 解归档回流：对称将 `prototypes.json` 中指向该归档目录全名的 `source.id` 还原回短 `<id>` 并同次提交推送。
  - `change cancel --mode delete`：若 `prototypes.json` 仍有条目引用该 Change，直接拦截并提示先摘除引用（或改用 `--mode keep` 保留归档），防止死链。

### 2. Trail 第一层材料约定与 Skill 提示

- **现行 → 目标**：
  - 现行：OpenFolio `indexTrails` 将 Trail 任意深度的 `.md`/`.json` 平铺列入左侧文档列表，忽略 `.html` 与其他格式；`SKILL.md` 未强调文件层级约定。
  - 目标：明确 **Trail 目录仅第一层文件作为主材料加载与展示**，子文件夹（如 `assets/`、`proto/`）内容仅作相对路径附件引用。
  - 在 `skills/spec-trail/SKILL.md` 与 `skills/spec-trail/SKILL.zh.md` 的 `Trail Material Conventions` / `Trail 资料约定` 中增加一句简明提示（不要把关键阅读材料写进深层子目录），并按仓库约定执行 `pnpm build:skill` 与 `pnpm token-report` 同步对外产物。
  - **不**将 OpenFolio 原型配置细节塞进通用 `skills/spec-trail/SKILL.md` 主体（保持通用工作流常驻 token 精简）。

### 3. OpenFolio 静态文件路由、原型工作台与 Trail 文件树升级

- **统一路径式静态资源代理路由（无 checkout）**：
  - 新增静态代理路由，按当前快照锁定的文档仓 `docCommit` 直接从 bare Git 仓读取目标 Trail 目录内的任意静态文件（`.html`/`.js`/`.mjs`/`.css`/`.svg`/`.png`/`.webp`/`.jpg`/`.gif`/`.avif`/`.woff2`/`.json` 等）并返回正确 `Content-Type`。
  - 鉴权上下文（`connectionId` 与 `snapshot`）嵌入 URL 路径段而非 query string，确保 HTML 内部的相对路径引用（`<script type="module" src="./app.js">`、`<link href="./style.css">`、`./assets/img.png`、`fetch('./data.json')`）原生命中同一快照且不丢鉴权，同时校验路径严格不越出所属 Trail 目录。
  - 初期视文档仓内 HTML 为完全可信任静态资源，放开 iframe 权限，不做额外沙箱阻断或实时构建编译。
- **OpenFolio 全局「原型」导航与视图**：
  - 现行 3 槽导航（`我的仓库 / Specs / Trails`）→ 当且仅当文档仓存在 `prototypes.json` 时，按需展示第 4 槽一级导航 **「原型」**（无 `prototypes.json` 的仓库维持 3 槽零打扰）。
  - 左侧渲染 `prototypes.json` 递归目录树（折叠/展开任意嵌套分组）；支持 URL 状态同步以便分享直达节点与视口。
  - 选中**原型叶子节点**：展示主画布与 PC / iPad / 手机视口切换器（仅显示该条目已配置的端；HTML 按对应设备视口尺寸用全权限 `<iframe>` 渲染，图片按画布适配并支持放大查看），提供「新标签页打开」与「查看来源 Trail」跳转（非 `url` 来源）。
  - 选中**分组节点**：右侧展示该分组下直接子原型的**多状态总览网格**（图片直览；HTML 原型不做服务端截图，前端直接用 CSS 等比缩放的 `<iframe>` 渲染缩略预览），点击任意卡片进入单节点细看。
  - 在关联 Change / Spike 的 **Trail 详情概览**中，展示指向其已登记原型的快捷入口。
- **Trail 详情左侧材料目录与 HTML 渲染**：
  - 左侧材料目录仅列出 Trail **第一层**的所有材料（不含状态 JSON `change.json`/`topic.json`/`spike.json`），按推荐顺序置顶 `summary.md`、`requirement.md`、`technical.md`、`plan.md`、`acceptance.md`、`acceptance.html` 等，完整覆盖第一层 `.md`、`.html`/`.htm`、`.json`、图片及其他第一层文件（不可直接预览的格式展示为可识别条目并给出清晰提示，不静默丢弃）。
  - 点击第一层 `.html` / `.htm` 文件时，右侧通过统一路径式静态代理在全权限 `<iframe>` 中渲染（附新标签页打开按钮），可正常加载 Trail 下子文件夹内的相对路径图片/脚本/样式资源。
  - 子文件夹内的文件不混入左侧第一层材料目录；现有「截图与资源」画廊保留用于聚合浏览 Trail 内图片附件。

### 明确不做项（Non-Goals）

- 不恢复或自建独立原型构建/托管服务，不做服务端 TS/JSX/Vite 实时编译，也不做 HTML 服务端截图（缩略图直接用前端缩放 `<iframe>` 渲染）。
- 不新增 `cli prototype` 增删改排命令组（由人或 Agent 直接编辑 `prototypes.json`，CLI 仅负责校验、发布与归档/取消联动）。
- 初期不对原型或 Trail HTML 做跨子域/低权限 `sandbox` 隔离（默认信任文档仓内 HTML）。
- `prototypes.json` 的 `source.kind` 暂不支持 `topic`（仅支持 `change` / `spike` / `url`）；路径不允许指向目录。
- 不为本次前端新页面单开探索 Spike，直接沿用仓库现行 `DESIGN.md` 与 `@open-folio/ui` 体系实现。

---

## 技术可行性与实现思路

- **复用现有 bare Git 不可变快照底座**：`apps/web/src/server/store.ts` 与 `git.ts` 已维护文档仓 bare Git 缓存与按快照锁定的 `documentStorage.commit`。静态资源路由校验会话 Cookie、仓库权限及快照归属后，直接执行 `git cat-file blob <docCommit>:<docRelPath>` 读取单文件流，无需检出磁盘目录，也不把 `.js`/`.css`/字体塞入 `snapshot.json` 触发 64 MB 快照上限。
- **共享静态代理机制**：原型叶子节点的 HTML/图片与 Trail 顶层 HTML 均复用同一路径式静态文件路由（带 Trail 边界防穿越与规范 MIME 映射），减少维护面。
- **CLI 与 Core 最小增量**：在 `packages/core` 扩展 `workflow.json` 白名单（可选 `maxTrailSizeMb`）、`prototypes.json` 校验器、Trail 目录体积统计与 `--scope prototypes` 范围解析；在 `packages/cli` 的归档/解归档/删除取消路径挂接 `prototypes.json` 引用检查与改写，不破坏现有单文件自包含打包体积优势。
- **前端布局复用**：原型页复用 `Shell` + `Reader` 风格的侧栏树 + 顶栏工具槽 + 主画布布局，严格消费 `@open-folio/ui` 与 `DESIGN.md` 语义 Token。

---

## 已确认的澄清决策

1. **配置归属独立文档仓（`prototypes.json`）**：避免 Spike 无法合入 `develop`、归档弄脏业务代码仓及双仓不同步；代码仓 `.spectrail/workflow.json` 仅保留可选仓库级阈值 `maxTrailSizeMb`。
2. **归档一律改写为 `YYYY-MM-DD-<id>`（解归档对称改回 `<id>`）**：防止日后复用历史 ID 新建活跃 Change/Spike 时原型串台。
3. **仅支持具体文件路径、禁止目录 + 递归 `nodes` 树**：消除目录嗅探歧义，同时满足模块/页面/多状态任意深度嵌套聚合。
4. **支持外部链接 + 必填 `type: "image" | "html"`**：统一显式指定渲染方式。
5. **信任模型**：初期 HTML 完全信任、直接静态代理直出，不增加沙箱/跨域复杂度。
6. **Topic 与单次闭环**：本 Change 挂入活跃 Topic `openfolio-service`，一次端到端交付 CLI/Core 与 OpenFolio Web。
7. **导航按需显示**：仅当文档仓存在 `prototypes.json` 时展示第 4 槽「原型」，无配置仓库保持 3 槽。
8. **分组节点多状态网格**：点击分组展示直接子原型多状态网格预览，点击卡片进入单节点细看。
9. **不另开 Spike**：直接按 `DESIGN.md` 与 `@open-folio/ui` 设计实现。
10. **Trail 第一层材料约定与 HTML 渲染**：仅 Trail 第一层文件作为主材料加载展示，子目录仅作附件引用；`SKILL.md` / `SKILL.zh.md` 简要提示；Trail 详情展示全部第一层材料并支持 HTML 文档及其子目录相对资源正常渲染。
11. **HTML 缩略图纯前端缩放 iframe**：不做 HTML 服务端截图，分组多状态网格中 HTML 卡片直接通过 CSS 缩放 `<iframe>` 呈现缩略预览。
12. **前置依赖**：登记 `dependsOn: ["service-hosting-and-read-perf"]`（待其进入 `accept` 后即可基于其最新分支代码继续出技术方案与推进实施，合入前再对齐最新 `develop`）。

---

## 验收标准

1. **原型配置校验与发布（CLI）**：
   - 文档仓根目录编写合法嵌套 `prototypes.json`（含分组节点、`change` / `spike` / `url` 叶子节点、PC/iPad/mobile 路径）→ 执行 `cli doc publish --scope prototypes -m "..."` → Schema 与目标文件存在性校验通过并成功推送。
   - `prototypes.json` 中存在重名节点 `id`、同时含 `children` 与 `viewports`、路径指向目录、目标文件不存在或含 `..` 越界 → `cli doc publish` 明确报错拒绝推送。
   - 某 Trail 目录总体积超过 `maxTrailSizeMb`（默认 20 MB，或 `workflow.json` 自定义值）→ `cli doc publish` 拒绝推送并列出最大文件清单。
2. **归档、解归档与删除取消联动（CLI）**：
   - Change 执行 `change archive` → `prototypes.json` 中匹配的 `source.id` 自动改写为 `YYYY-MM-DD-<id>` 并随同归档提交一起推送；Spike 执行 `spike archive` 或 Change 执行 `change cancel --mode keep` → 本地同步改写 `source.id` 为 `YYYY-MM-DD-<id>`，且 `cli doc publish --scope ...,prototypes` 与归档改动同次推送（漏传 `prototypes` 时触发关联脏检提示）。
   - 上述已归档待合入 Change 执行 `change stage --to execute` 解归档回流 → `prototypes.json` 中对应的 `YYYY-MM-DD-<id>` 自动还原回短 `<id>` 并同次推送。
   - Change 仍被 `prototypes.json` 引用时执行 `change cancel --mode delete` → 命令拒绝并提示先摘除引用（负向约束：不得留下死链）。
3. **OpenFolio 原型工作台（Web）**：
   - 仓库文档仓无 `prototypes.json` → 侧栏与移动端底栏保持 3 槽（`我的仓库 / Specs / Trails`），不出现「原型」入口（负向约束）。
   - 仓库文档仓存在 `prototypes.json` → 自动出现第 4 槽「原型」；左侧正确渲染任意深度嵌套树；点击分组节点展示直接子原型多状态网格，点击卡片进入单节点预览。
   - 单节点预览：仅展示已配置的 PC / iPad / 手机端切换；切换视口正确调整预览画布尺寸；多文件 HTML 原型通过相对路径加载同目录或子目录的 `./*.js`（含 ES module）、`./*.css`、`./*.png`/`./*.svg` 全部返回 200 且正常渲染；图片原型（PNG/SVG 等）正常展示并支持放大；外部 `url` 按 `type` 正确以图片或 iframe 渲染；「新标签打开」与「查看来源 Trail」跳转正确；在关联 Trail 详情概览中可直达该原型。
   - 路径穿越请求（如请求 `../../` 越出 Trail 目录或未登录/无权会话访问静态代理路由）→ 服务端拒绝并返回 400/401/403/404（负向约束）。
4. **Trail 第一层材料目录与 HTML 渲染（Web + Skill）**：
   - Trail 目录含第一层 `.md`、`.html`（内部通过 `./assets/...` 引用子目录图片/JS/CSS）、`.json`、图片及其他第一层文件，同时子目录 `assets/` 内含图片、JS、CSS、嵌套 `.md` → 打开 Trail 详情，左侧目录展示全部第一层材料（不含状态 JSON），**不把子目录内文件混入左侧主材料目录**（负向约束）。
   - 点击 Trail 第一层 `.html` 文档 → 右侧通过静态代理在 iframe 中完整渲染，且相对路径引用的子目录资源全部正常加载。
   - `skills/spec-trail/SKILL.md` 与 `SKILL.zh.md` 包含 Trail 第一层文件与子目录附件约定的简明提示，`.agents/skills/spec-trail/` 已重建同步且未塞入 OpenFolio 原型细节。

---

## 证据、规范影响与关联对象

- **归属 Topic**：`openfolio-service`（无独立分支，直接合入 `develop`）。
- **已核查的现行 Specs（归档时需同步更新）**：
  - `docs/project/specs/workbench/spec.md`（按需第 4 槽「原型」导航与 bare Git 静态资源代理边界）
  - `docs/project/specs/workbench/trails-tracking/spec.md`（Trail 第一层材料目录、HTML 渲染与原型直达入口）
  - `docs/project/specs/spec-trail/spec.md`、`config-demos.md`、`cli-io.zh.md`、`cli-help.zh.md`（`workflow.json.maxTrailSizeMb`、`--scope prototypes`、单 Trail 体积校验与归档/取消联动）
- **新增能力 Spec（归档时评估建立）**：`docs/project/specs/workbench/prototypes/spec.md`（记录 `prototypes.json` 协议、静态代理与多端原型视图）。
