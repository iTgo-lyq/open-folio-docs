# 需求说明：CLI 对象存储媒体上传与文档仓防膨胀门禁

## 目标与背景

研发过程（Change / Topic / Spike）经常产生截图、录屏、验收图片等二进制媒体素材；如果直接提交进独立文档仓（`.spectrail/docs`），会导致 Git 历史持续膨胀且难以清理。

本次目标是在 SpecTrail CLI 内置可扩展的对象存储上传/更新/查询能力（默认内置 Cloudflare R2 适配），并在 `doc publish` 阶段对新增/修改的二进制媒体文件执行硬门禁拦截与指引，同时配套更新本仓库 `workflow.json`、`.env.example`、`AGENTS.md` 与 `skills/spec-trail/`。

## 范围、行为变化与非目标

### 1. 仓库配置与凭据管理（`.spectrail/workflow.json` + 主工作区 `.env`）
- **现状 → 目标**：`workflow.json` 目前无对象存储配置 → 新增可选顶层字段 `mediaStorage`（非敏感配置），例如：
  ```json
  "mediaStorage": {
    "provider": "r2",
    "bucket": "open-folio-prototypes",
    "publicBaseUrl": "https://pub-cc623a99ce8e4606a3491cc2d4b4436c.r2.dev"
  }
  ```
  同时保留可选 `prefix`（覆盖默认仓库名前缀）及可扩展配置结构，供下游 fork 替换为企业内部对象存储（如 TOS / OSS / MinIO）。
- **凭据自动读取**：CLI 通过 `resolvePrimaryWorktreeRoot()` 自动定位主工作区，按 `process.env > <主工作区>/.env.local > <主工作区>/.env` 优先级加载凭据（在任意 worktree 运行无需重复拷贝 `.env`）。对于默认 R2 适配，主工作区 `.env` 仅需 **3 个键**：`R2_ACCOUNT_ID`、`R2_ACCESS_KEY_ID`、`R2_SECRET_ACCESS_KEY`。
- **缺凭据红线**：当 `workflow.json` 已配置 `mediaStorage` 但本地缺失 `.env` 或必填凭据项时，CLI 必须明确报错并要求 Agent **先向人类确认**（在主工作区补齐 `.env` 凭据，或经用户明确同意后才可使用跳过参数），禁止 Agent 擅自绕过。

### 2. 轻量可替换存储边界与 CLI 命令（`cli media`）
- **轻量存储边界**：在 `packages/core/src/storage/` 保持极薄的隔离层（仅定义最小 `MediaStorageAdapter` 接口 + 单点工厂函数，不做重型插件/注册表框架）；`workflow.json` 的 `mediaStorage` 仅在通用校验层约束 `provider` 为非空字符串，具体字段由各 provider 自行校验，下游 fork 替换为企业内部对象存储时（即使配置字段或命令形态完全不同），只需替换 `packages/core/src/storage/`（及按需重写 `packages/cli/src/commands/media.ts`），无需改 `schema.ts` 或 `publish.ts`。
- **对象路径隔离**：默认按 `<repo>/<kind-plural>/<YYYY-MM-DD>-<id>/<trail内相对路径>` 隔离存储：
  - `<repo>`：从业务仓 `origin` URL 提取仓库名（无 remote 时回退主工作区目录名），支持 `mediaStorage.prefix` 覆盖；
  - `<kind-plural>`：`changes` / `topics` / `spikes`；
  - `<YYYY-MM-DD>`：从文档仓 Git 历史中该 Trail 首次创建提交的日期推导（北京时间 UTC+8，本地未提交时取当日），归档目录已有日期前缀时直接沿用；同名 ID 归档后复用新建时天然获得新日期不撞车；
  - `<trail内相对路径>`：传入 Trail 内文件路径时自动取相对路径（如 `assets/demo.png`）；传入 Trail 外文件时结合当前分支或 `--scope` 落到 `assets/<basename>`（或显式 `--path` 指定）。
- **子命令**（默认紧凑纯文本，支持 `--json`）：
  - `cli media upload <file...> [--scope <kind/id>] [--path <rel>] [--rm]`：上传一个或多个文件；默认防覆盖（远端同 key 已存在时拒绝并提示改用 `update`）；上传完成后对公开 URL 做可读校验并输出「原路径 → 公开 URL」映射；传入 `--rm` 时仅在上传与校验成功后删除本地源文件。
  - `cli media update <file> [--scope <kind/id>] [--path <rel>] [--key <key>] [--rm]`：显式覆盖更新既有对象并做公网校验（缓存头避免长期 `immutable` 导致更新不生效）。
  - `cli media list [--scope <kind/id>] [--prefix <prefix>]`：按当前 Trail（自动推导或显式 `--scope`）或自定义前缀列举已上传对象（key、公开 URL、大小、更新时间）。
  - `cli media info <target> [--scope <kind/id>]`：查询单个对象的存在性、公开 URL、Content-Type、大小、ETag 与更新时间。

### 3. `doc publish` 媒体防膨胀门禁
- **触发条件**：仅当 `workflow.json` 配置了 `mediaStorage` 且未显式传 `--allow-media` 时启用（未配置 `mediaStorage` 的下游仓库零影响；`change archive` / `spike archive` / 解归档等移动历史目录的内部发布不误拦既有文件）。
- **拦截规则**：检查本次待提交范围内在磁盘上存在（排除删除操作）的常见二进制图片/视频/音频文件（`.png`、`.jpg`、`.jpeg`、`.webp`、`.gif`、`.avif`、`.bmp`、`.ico`、`.mp4`、`.webm`、`.mov`、`.mkv`、`.mp3`、`.wav`）；放行 `.svg` 文本矢量图与 `.html`/`.css`/`.js` 原型。
- **拦截指引**：拒绝提交/推送，列出被拦截文件与体积，给出可直接执行的 `cli media upload ... --rm` 建议命令及替换文档引用提醒；同时检测凭据状态——若凭据缺失，重点提示 Agent **先向用户确认**再决定补 `.env` 还是经用户授权使用 `--allow-media` 跳过，绝不擅自跳过。

### 4. 本仓库配置、文档与技能同步
- 在本仓库 `.spectrail/workflow.json` 接入 `mediaStorage`（复用旧仓 R2 桶 `open-folio-prototypes` 与公开地址）。
- 新增 `.env.example`（仅含 3 个 `R2_*` 占位键与说明），并从旧仓本地 `.env` 迁出凭据到本机 Git 忽略的 `.env`（`chmod 600`，凭据严禁入库或输出到日志）。
- 更新 `AGENTS.md`、`skills/spec-trail/`（中英双语同步并执行 `pnpm token-report` 与 `pnpm build:skill`）、`docs/project/specs/spec-trail/`（`spec.md`、`config-demos.md`、`cli-help.zh.md`、`cli-io.zh.md`）。

### 非目标（Non-Goals）
- 不自动正则改写 Markdown / HTML / `prototypes.json` 内的图片引用（由 Agent 根据上传映射精准替换，避免误改代码块或正文）。
- 不提供 `delete` / 批量垃圾回收命令或 R2 桶管理/建桶能力。
- 不修改 `change.json` / `topic.json` / `spike.json` 状态 Schema（不新增日期字段）。
- 不引入 `@aws-sdk/client-s3` 等重型依赖，避免污染单文件自包含 `.agents/skills/spec-trail/cli.mjs` 体积。

## 技术可行性与方案概要

- **零第三方依赖 S3/R2 实现**：基于 Node 20+ 原生 `node:crypto`（AWS SigV4 签名）+ 原生 `fetch` 实现 `PutObject`（`If-None-Match: "*"` 防覆盖）、`HeadObject`、`ListObjectsV2`（轻量 XML 解析），代码约 150 行、对 309 KB 的 `cli.mjs` 增量不足 10 KB，满足 `AGENTS.md`「产物精简自包含」约定。
- **适配层解耦**：`packages/core/src/storage/` 提供 `MediaStorageAdapter` 接口与 `StorageRegistry`，内置 `r2` 适配器；下游只需注册新适配器即可替换存储后端。
- **复用既有基础设施**：复用 `resolvePrimaryWorktreeRoot()` 读取主工作区 `.env`，复用 `publishDocScopes()` 校验管道挂载媒体门禁，复用 `formatBeijingDate()` 与文档仓 `git log --diff-filter=A` 推导 Trail 创建日。

## 澄清决策记录

1. **配置拆分与未配置行为**：`workflow.json` 新增可选 `mediaStorage` 存非敏感配置，主工作区 `.env` 仅留 `R2_ACCOUNT_ID` / `R2_ACCESS_KEY_ID` / `R2_SECRET_ACCESS_KEY` 3 个键；仅配置了 `mediaStorage` 的仓库启用 `doc publish` 媒体门禁。
2. **拦截文件类型**：默认拦截常见图片/视频/音频二进制文件，放行 `.svg` 与 `.html`/`.css`/`.js`，提供 `--allow-media` 显式跳过。
3. **存储路径日期隔离**：由文档仓 Git 历史中该 Trail 首次创建提交的北京时间日期推导（不改状态 JSON Schema、无需额外 R2 请求、同名复用不撞车）。
4. **CLI 职责边界**：CLI 聚焦纯净上传/更新/查询（支持可选 `--rm`），文档引用替换交由 Agent 完成。
5. **可扩展性与缺凭据强确认**：存储实现收敛至独立适配层便于下游替换；配置了 `mediaStorage` 但缺失 `.env`/凭据时必须阻断并要求 Agent 先向人类确认。

## 验收标准

1. **配置与向后兼容**：未配置 `mediaStorage` 的仓库执行 `cli doc publish` 提交图片文件 → 正常通过，零行为回归；配置非法 `mediaStorage` → `validateWorkflow` 报错拒绝。
2. **主工作区 `.env` 读取与缺凭据拦截**：
   - 在独立 worktree（目录内无 `.env`）执行 `cli media upload` / `list` / `info` → 自动读取主工作区 `.env` 成功操作 R2。
   - 配置了 `mediaStorage` 但主工作区 `.env` 与环境变量缺失任意必填键 → `cli media ...` 退出码 1 且输出明确要求 Agent 先向用户确认的提示；`cli doc publish` 遇到新增媒体文件时退出码 1 并同样高亮要求先向用户确认，不可静默降级。
3. **上传、防覆盖、更新与查询**：
   - 首次 `cli media upload` Trail 内图片 → 上传至 `<repo>/<kind-plural>/<YYYY-MM-DD>-<id>/<relPath>`，公开 URL 回读校验通过后输出路径映射；加 `--rm` 时仅在成功后删除本地文件。
   - 同路径再次 `cli media upload` → 因对象已存在（412）明确失败并提示改用 `cli media update`。
   - `cli media update` 同路径新内容 → 覆盖成功且公网回读返回新字节。
   - `cli media list` 与 `cli media info` → 正确返回对应 Trail 下的对象列表/元数据及公开 URL，且 `--json` 输出结构稳定。
4. **`doc publish` 门禁与跳过**：
   - 配置 `mediaStorage` 时新增 `.png`/`.mp4` 并执行 `cli doc publish` → 退出码 1、未产生提交，输出被拦截文件清单、`cli media upload ... --rm` 建议命令及 `--allow-media` 跳过提示。
   - 同一场景显式加 `--allow-media` → 正常提交推送。
   - 新增 `.svg` 或删除已有 `.png` 执行 `cli doc publish` → 正常放行。
   - `change archive` / `spike archive` 移动含历史图片的 Trail → 不被新增媒体门禁阻塞。
5. **产物与真环境验证**：
   - `pnpm typecheck`、`pnpm test`、`pnpm build:skill` 全绿，`cli.mjs` 保持精简无重型依赖引入。
   - 使用本机真实 R2 凭据完成端到端上传 → 查询 → 更新 → 公网访问验证（验证完清理测试对象或仅留本次有效验收素材），且仓库/日志中无任何凭据泄露。
