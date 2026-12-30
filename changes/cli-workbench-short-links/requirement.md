# CLI 默认输出工作台短链并支持离线回退与显式只读分享

## 目标与背景

当前 SpecTrail CLI 与附属出口默认离线拼装匿名只读分享长链（`/share?repository=...`），存在两处体验痛点：
1. 日常开发、协作与 Multica Issue 追踪中，团队成员打开链接更期望直接进入**完整登录工作台**（可浏览仓库 Specs、其他 Trails、原型与管理操作），而不是每次落在单 Trail 只读分享页后再手动点左上角跳转。
2. 完整查询串 URL 较长，在终端、聊天与 Issue 中不易阅读和粘贴。

目标：让 CLI 默认优先向 OpenFolio 服务端换取**工作台短链**，在 Web 端打开后自动重定向恢复为标准工作台 URL；离线或服务端不可达时自动回退为离线直接拼装的工作台长链；仅在显式附加参数时输出**只读分享**链接。

## 范围、行为变更与非目标

### 1. CLI 显式取链命令（破坏性替换）
- **现状 -> 目标**：移除旧命令 `cli share link`，替换为更语义统一的 `cli link`：
  - `cli link [--id <id>] [--kind <change|topic|spike>] [--doc <filename>] [--share] [--offline] [--json]`
  - **默认模式（无 `--share`）**：输出**工作台链接**（优先在线换取工作台短链 `/w/<shortId>`，在线失败或指定 `--offline` 时回退离线拼装的工作台长链 `/open?...`）；不输出匿名只读网页或 Agent 文本链接。
  - **只读分享模式（加 `--share`）**：输出**只读分享网页链接**（优先在线换取 `/s/<shortId>`，离线/失败回退 `/share?...`）与 **Agent 文本链接**（优先 `/s/<shortId>/agent`，离线/失败回退 `/share/agent?...`）。
  - 保留既有参数推导能力（当前分支自动推 `id`/`kind`、本地 `.spectrail/docs` 推 `kind`、`OPENFOLIO_URL` 覆盖优先级与子路径部署前缀保留）。

### 2. CLI 日常命令与 Multica 同步出口统一
- **现状 -> 目标**：
  - `change create`、`change rename`、`topic create`、`spike start`、`status [id]`（聚焦态）：默认附带的 OpenFolio 链接由只读分享长链改为**工作台短链（离线回退工作台长链）**；纯文本标签同步调整为「工作台链接」，JSON 结构保持清晰语义（如输出 `link` / `webUrl` 等，具体字段在技术设计中与 Specs 一并定稿）。
  - `multica sync`：同步写入 Multica Issue 描述中的「OpenFolio 在线查看」及验收报告链接，统一改为**工作台短链（离线回退工作台长链）**。
  - `packages/plugin`（Antigravity / Codex 侧边栏与内联卡片）：点击 Trail 打开 OpenFolio 时升级为调用 `cli link --json`（直接进工作台）；为避免宿主机安装的插件在未升级 CLI 的老业务仓里立刻报错，仅在目标仓库 CLI 不识别 `link` 子命令时降级尝试 `cli share link --json`。

### 3. OpenFolio 服务端无认证短链签发接口
- **新增无认证 CLI 建链接口**（仅面向 `topic | change | spike` 类型的 Trail，明确不支持 `prototypes`）：
  - 接受 `{ mode: "workbench" | "share", repository, kind, trail, integrationBranch, tdoc? }`。
  - **无需用户登录鉴权**（能运行本地 CLI 即视为有代码/文档仓上下文）；但服务端仍执行严格输入校验、速率限制与仅针对当前实例**已跟踪仓库**放行（不触发外部托管平台网络探测，不接受任意陌生 URL 写盘），避免磁盘泛洪。
  - 复用内容哈希持久短链存储机制（幂等、同一目标返回同一 `shortId`），返回绝对/相对短路径（工作台 `/w/<shortId>`；只读分享 `/s/<shortId>` 与 `/s/<shortId>/agent`）。
  - 仓库未跟踪、参数不合法或服务异常时返回非 2xx，CLI 静默、无报错地回退到离线长链（不阻断任何 CLI 主流程）。

### 4. Web 端工作台短链与离线长链重定向恢复
- **新增工作台跳转路由**：
  - 短链入口：`/w/<shortId>`（读取服务端持久化目标）。
  - 离线回退长链入口：`/open?repository=...&kind=...&trail=...&integrationBranch=...`（可选 `&tdoc=...`）。
- **打开后的恢复与权限行为（严格工作台模式）**：
  - **已登录且当前连接包含该仓库**：自动解析服务端 `repositoryKey`、匹配活跃或已归档的 `trailKey`，重定向（或替换地址栏）恢复为标准工作台 URL `/?repo=<key>&fullName=...&integrationBranch=...&m=trails&trail=<trailKey>`（含可选 `&tdoc=...`），直接呈现对应 Trail / 文档。
  - **未登录**：展示工作台登录页（保留目标定位上下文），登录完成后自动继续解析并恢复为标准工作台 URL 直达目标 Trail。
  - **已登录但当前连接无该仓库**（如连接未同步或账号切在另一个连接/无仓库权限）：留在工作台并给出明确提示（引导切换连接或刷新仓库列表），**绝不自动降级为匿名只读分享视图**。
  - 短链 ID 不存在或参数不合法时，返回清晰的无效/不存在提示页。

### 5. 明确的非目标（Non-Goals）
- 不改变 Web 端已有登录态 `POST /api/share-links` 与 `/s/<shortId>`、`/share?...` 只读分享页的既有行为（`/s/<shortId>` 仍然严格只读，不自动跳转工作台）。
- 不允许无认证 CLI 接口签发 `prototypes` 原型短链（原型分享继续仅由已登录 Web 工作台创建）。
- 不为 CLI 引入 OpenFolio 登录态、Token 持久化或交互式登录流程。
- 不在 CLI 主流程（`create` / `status` / `multica sync` 等）因 OpenFolio 服务端离线或超时而报错或阻塞（保持 1.5s 左右短超时与静默回退）。

## 技术可行性与实现方向

- **复用现有无认证通信与限流范式**：CLI 在线请求复用 `packages/core/src/notify.ts` 的 `OPENFOLIO_URL` 解析、保留示例域名跳过（`example.com` 等）与短超时（~1.5s）静默失败机制；服务端复用 `apps/web/src/server/sync-notify.ts` 的限流器与已跟踪仓库匹配逻辑，零外部探活。
- **复用内容哈希短链存储**：扩展 `apps/web/src/server/share-links.ts`（或并列工作台短链存储），使用 `SHA256` 22 位 `base64url` 幂等落盘，同一目标多次调用不重复占空间。
- **Web 端无闪烁恢复**：`/w/<shortId>` 与 `/open?...` 复用工作台既有会话与目录解析能力——在服务端可读到已登录会话且已匹配仓库时可直接 HTTP 重定向或由工作台客户端接管解析后 `history.replaceState` 恢复标准 `/?repo=...` URL；归档后的 Trail（仅传原始 `id`）按 `kind + id/dirName` 匹配，确保历史短链在归档后依旧可直达。

## 澄清决策记录

1. **短链形态与鉴权（已拍板）**：采用**服务端哈希短链 + 离线回退长链**；CLI 调用建链接口**不需要鉴权**（能调用 CLI 说明对文档仓库有权限），服务端以参数校验、限流与已跟踪仓库约束保障运行安全。
2. **未登录/无权打开工作台链接（已拍板）**：采用**严格工作台权限**——未登录进登录页且登录后直达，已登录无权在工作台提示引导，绝不自动降级为匿名只读分享。
3. **生效范围（已拍板）**：**全量统一**——显式取链命令、日常 CLI 命令附带链接、Multica Issue 同步链接以及插件点击打开全部默认走工作台短链（离线回退工作台长链）。
4. **命令与参数契约（已拍板）**：用 `cli link` 替换 `cli share link`；默认输出工作台链接，仅传 `--share` 时输出只读分享网页链接 + Agent 文本链接。

## 验收标准

1. **在线生成工作台短链**：
   - 前置：OpenFolio 服务运行且已跟踪当前代码仓库，`OPENFOLIO_URL` 指向该服务。
   - 操作：执行 `cli link`（及 `cli link --doc requirement.md`、`cli change create`、`cli status <id>`）。
   - 预期：返回 `/w/<shortId>` 工作台短链（而非 `/share?...` 长链），重复调用同一目标返回相同短链。
2. **Web 打开工作台短链与离线长链重定向恢复**：
   - 前置：浏览器已登录 OpenFolio 且当前连接有该仓库权限。
   - 操作：分别打开 `/w/<shortId>` 与离线拼装的 `/open?repository=...&kind=...&trail=...&integrationBranch=...`（含带 `tdoc` 与 Trail 已归档两种场景）。
   - 预期：页面自动重定向/恢复为标准工作台 URL `/?repo=...&m=trails&trail=...`（含对应 `tdoc`），正常展示工作台导航与目标 Trail 内容。
3. **未登录与无权边界（含负向约束）**：
   - 前置：浏览器未登录 OpenFolio，或已登录但当前账号/连接不含目标仓库。
   - 操作：打开 `/w/<shortId>` 或 `/open?...`。
   - 预期：未登录时进入登录页，登录后自动恢复至目标工作台 Trail；无该仓库权限时留在工作台给出清晰引导提示；**禁止**自动降级渲染匿名只读分享内容。
4. **离线与服务不可达静默回退**：
   - 前置：传入 `--offline`，或 `OPENFOLIO_URL` 不可达/超时/指向未跟踪仓库/指向 `example.com`。
   - 操作：执行 `cli link`、`cli change create`、`cli status <id>`、`cli doc publish`（触发 Multica 同步）。
   - 预期：命令不报错、不长时间阻塞，自动回退输出离线拼装的 `/open?...` 工作台长链。
5. **显式只读分享模式**：
   - 前置：OpenFolio 服务在线及离线两种状态。
   - 操作：执行 `cli link --share`（及 `--doc requirement.md`）。
   - 预期：在线返回 `/s/<shortId>` 与 `/s/<shortId>/agent`（离线回退 `/share?...` 与 `/share/agent?...`）；打开 `/s/<shortId>` 仍保持匿名只读分享页，不自动跳转工作台。
6. **负向安全与契约约束**：
   - 无认证 CLI 建链接口拒绝 `kind: "prototypes"`、非法 URL/分支/文件名，且对未跟踪仓库不写盘落本地短链文件。
   - 旧命令 `cli share link` 已移除并由 `cli link` 取代；Specs（`spec-trail/spec.md`、`cli-help.zh.md`、`cli-io.zh.md`、`workbench/spec.md`、`plugin/spec.md`）与 `skills-src/` 同步更新。

## 冲突与既有 Specs 说明

- **覆盖 `docs/project/specs/spec-trail/spec.md` 与 `cli-io.zh.md` / `cli-help.zh.md`**：将既有 `share link` 离线只读分享命令替换为 `link`（默认在线工作台短链 + 离线回退，加 `--share` 输出只读分享与 Agent 文本），同步更新 `create`/`rename`/`start`/`status`/Multica 的默认链接形态与文本/JSON 字段说明。
- **扩展 `docs/project/specs/workbench/spec.md`**：新增工作台短链 `/w/<shortId>`、无状态跳转长链 `/open?...` 及无认证 CLI 建链接口说明；原 `/s/<shortId>` 与 `/share?...` 只读分享契约不变。
- **更新 `docs/project/specs/spec-trail/plugin/spec.md`**：插件点击条目由调用 `cli share link --json` 升级为优先调用 `cli link --json`（对旧仓 CLI 保留降级调用 `cli share link --json`）。
