# 技术方案：CLI 对象存储媒体上传与文档仓防膨胀门禁

## 1. 端到端架构与边界

```mermaid
flowchart LR
  subgraph CLI["packages/cli"]
    MC["commands/media.ts\n(upload / update / list / info)"]
    DC["commands/doc.ts\n(publish --allow-media)"]
  end

  subgraph Core["packages/core"]
    VL["validation.ts\n(共享基础校验叶模块)"]
    SC["schema.ts\n(validateWorkflow)"]
    MD["media.ts\n(扩展名判别 / 路径推导 / MIME)"]
    PB["publish.ts\n(publishDocScopes 媒体门禁)"]
    subgraph ST["storage/ (下游可整体替换)"]
      TI["types.ts + index.ts\n(薄接口 + 工厂绑定主工作区 env)"]
      EV["env.ts\n(主工作区 .env 解析)"]
      R2["r2.ts\n(零依赖 SigV4 + fetch)"]
    end
  end

  subgraph Web["apps/web"]
    WS["server/schema.ts\n(workflowV2Schema 放行 mediaStorage)"]
  end

  MC --> MD
  MC --> TI
  DC --> PB
  DC --> TI
  SC --> VL
  SC --> TI
  PB --> MD
  TI --> EV
  TI --> R2
  R2 --> VL
```

- **下游可替换边界**：所有存储后端协议、凭据加载与 `mediaStorage` 内部字段校验收敛在 `packages/core/src/storage/`（不建重型插件/注册表框架）。`createMediaStorageAdapter(config, primaryRoot)` 在工厂内集中绑定主工作区 `.env` 加载，CLI 命令层与 `publish.ts` 均不接触具体环境变量名。若下游 fork 使用字段完全不同的内部对象存储，只需替换 `storage/`（必要时同步调整 `packages/cli/src/commands/media.ts`）。
- **无循环依赖**：将 `isNonEmptyString`、`isValidHttpUrlNoCredentials`、`isSafeRelativePath`、`isPlainObject`、`checkAllowedKeys` 抽到共享叶模块 `packages/core/src/validation.ts`（`schema.ts` 重新导出以保兼容），由 `schema.ts` 与 `storage/r2.ts` 共同引用。
- **主工作区定位复用**：将 `resolvePrimaryWorktreeRoot(repoRoot)` 抽到 `packages/core/src/git.ts`（`packages/cli/src/context.ts` 复用并重导出）。
- **零第三方依赖**：`r2.ts` 使用 Node 20+ 原生 `node:crypto`（AWS SigV4）与全局 `fetch`，保持 `.agents/skills/spec-trail/cli.mjs` 精简自包含。

## 2. 共享契约与数据模型

### 2.1 `.spectrail/workflow.json` 新增可选 `mediaStorage`（同步兼容 `apps/web`）

`packages/core/src/types.ts`（与 `apps/web/src/lib/model.ts` 同步）：
```ts
export interface MediaStorageConfig {
  provider: string;
  [key: string]: unknown;
}

export interface WorkflowConfig {
  schemaVersion: 2;
  integrationBranch: string;
  releaseBranch: string;
  openfolioUrl: string;
  specsPath: string;
  maxTrailSizeMb?: number;
  mediaStorage?: MediaStorageConfig;
  documentRepo: WorkflowDocumentRepo;
}
```

- `packages/core/src/schema.ts`：
  - 将 `"mediaStorage"` 加入 `WORKFLOW_KEYS`。
  - 当 `value.mediaStorage !== undefined` 时，仅要求其为普通对象且 `provider` 为非空字符串，随后委托 `validateMediaStorageConfig(value.mediaStorage)` 校验 provider 专属字段。
- `apps/web/src/server/schema.ts`：
  - `workflowV2Schema` 新增可选 `mediaStorage: z.object({ provider: z.string().trim().min(1).max(120) }).passthrough().optional()`，确保 `.strict()` 校验接受本仓及下游自定义字段的 `mediaStorage`（避免 OpenFolio Web 返回 422 `WORKFLOW_INVALID`）。
- 内置 `provider: "r2"` 校验规则（位于 `packages/core/src/storage/r2.ts`）：
  - 允许字段：`provider`、`bucket`、`publicBaseUrl`、可选 `prefix`、可选 `endpoint`。
  - `bucket`：匹配 `/^[a-z0-9][a-z0-9-]{1,61}[a-z0-9]$/`。
  - `publicBaseUrl`：`isValidHttpUrlNoCredentials` 且无 `?query` 与 `#hash`（内部统一去尾斜杠再拼 `/`）。
  - `prefix`（可选）：`isSafeRelativePath`。
  - `endpoint`（可选）：`isValidHttpUrlNoCredentials` 且无 `?query` 与 `#hash`（内部统一去尾斜杠）；缺省时由 `R2_ACCOUNT_ID` 构造 `https://${accountId}.r2.cloudflarestorage.com`（支持 R2 自定义 jurisdiction 端点与本地 HTTP stub 服务系统级测试，零业务 mock 钩子）。
  - 未知 `provider`：`validateMediaStorageConfig` 返回 `不支持的 mediaStorage.provider "<p>"（内置支持：r2）`。

### 2.2 存储薄接口与集中 env 绑定（`packages/core/src/storage/`）

`packages/core/src/storage/types.ts`：
```ts
export interface MediaCredentialStatus {
  configured: boolean;
  missingKeys: string[];
  invalidKeys: string[];
  primaryEnvPath: string;
  hint?: string;
}

export interface MediaObjectInfo {
  key: string;
  url: string;
  size: number;
  contentType?: string;
  etag?: string;
  lastModified?: string;
}

export interface MediaUploadOptions {
  key: string;
  body: Uint8Array;
  contentType: string;
  overwrite: boolean;
}

export interface MediaStorageAdapter {
  readonly provider: string;
  checkCredentials(): MediaCredentialStatus;
  publicUrlFor(key: string): string;
  upload(opts: MediaUploadOptions): Promise<MediaObjectInfo>;
  info(key: string): Promise<MediaObjectInfo | null>;
  list(prefix: string): Promise<MediaObjectInfo[]>;
}
```

- 工厂函数 `createMediaStorageAdapter(config: MediaStorageConfig, primaryRoot: string, processEnv?: NodeJS.ProcessEnv): MediaStorageAdapter` 在内部调用 `loadPrimaryWorkspaceEnv(primaryRoot, processEnv)`，将环境绑定在适配器实例内。
- `storage/env.ts`：
  - 优先级：`processEnv`（非空值） > `<primaryRoot>/.env.local` > `<primaryRoot>/.env`。
  - 忽略空行与 `#` 注释行，支持可选 `export ` 前缀、单引号字面值、双引号基本转义（`\n`/`\"`/`\\`）以及无引号值尾部的 ` #` 注释。
- R2 必填凭据（仅 3 个键）：`R2_ACCOUNT_ID`（`/^[a-f0-9]{32}$/i`）、`R2_ACCESS_KEY_ID`（非空）、`R2_SECRET_ACCESS_KEY`（非空）。

### 2.3 媒体类型判别与对象路径隔离（`packages/core/src/media.ts`）

- **门禁拦截扩展名集合**（不区分大小写）：
  - 位图：`.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.avif`, `.bmp`, `.ico`
  - 视频：`.mp4`, `.webm`, `.mov`, `.mkv`, `.avi`, `.m4v`
  - 音频：`.mp3`, `.wav`, `.ogg`, `.m4a`, `.flac`
  - 放行：`.svg`、`.html`、`.css`、`.js`、`.json`、`.md` 等文本资源。
- **上传 MIME 映射**：覆盖上述所有扩展名外加 `.svg`/`.html`/`.css`/`.js`/`.json`/`.pdf`/`.woff2`，未知回退 `application/octet-stream`。
- **对象路径规则**：`<repoPrefix>/<kind-plural>/<YYYY-MM-DD>-<id>/<trailRelPath>`
  - `<repoPrefix>`：若 `mediaStorage.prefix` 存在则使用它；否则从业务仓 `git remote get-url origin` 提取仓库名（去末尾 `.git`、取末段并规范化），无 remote 时回退 `basename(primaryRoot)`。
  - `<kind-plural>`：`changes` | `topics` | `spikes`。
  - `<YYYY-MM-DD>-<id>`：
    - 已归档 Trail（`archive/<kind-plural>/<YYYY-MM-DD>-<id>`）：直接使用归档目录名 `<YYYY-MM-DD>-<id>`；
    - 活跃 Trail（`<kind-plural>/<id>`）：先校验 `git rev-parse --verify --quiet HEAD:<kind-plural>/<id>/<kind>.json` 是否存在：
      - 若存在：执行 `git log -1 --diff-filter=A --format=%cI -- <kind-plural>/<id>/<kind>.json` 取创建提交时间并经 `formatBeijingDate()` 转北京时间 `YYYY-MM-DD`；
      - 若不存在（本地新建尚未提交）：直接返回当日 `formatBeijingDate()`，避免复用历史已归档同名 ID 时误读旧 Change 的创建日期。
  - `<trailRelPath>`（文件路径一律按 `path.resolve(runtime.cwd, arg)` 解析，与 `.spectrail/docs` 做词法前缀比对，使 `--rm` 删除后仍可通过原路径执行 `cli media info`）：
    - 位于 `.spectrail/docs/<trailRelDir>/...` 内：自动推导 `scope` 与 Trail 内相对路径（若同时显式传 `--scope` 且冲突，报 `INVALID_ARGS`）；
    - 位于 Trail 外：按显式 `--scope` 或当前分支 `inferBranchScope(branch)` 定位 Trail（均缺失时报 `INVALID_ARGS`），默认落到 `assets/<basename>`，单文件上传支持 `--path <rel>` 覆盖（校验 `isSafeRelativePath`）。
    - 上传/更新前批量预校验全部输入文件（存在、为普通非符号链接文件、目标 key 无重复）。

### 2.4 CLI 命令契约（`packages/cli/src/commands/media.ts` & `doc.ts`）

顶层新增命令组 `media`（`GROUP_COMMANDS` 加入 `"media"`，同步更新 `help.ts`）：
- 前置公共校验：
  - 未配置 `workflow.mediaStorage` → 抛 `CONFIG_ERROR`（退出码 1）；
  - 缺少 `.spectrail/docs` 且需要解析 Trail 范围时 → 抛 `DOC_MISSING`（退出码 1）；
  - `--scope prototypes` → 明确抛 `INVALID_ARGS`（`prototypes` 不是 Trail）；
  - 同 ID 命中多条归档记录且未传带日期目录名 → 抛 `INVALID_ARGS` 提示用完整归档目录名消歧。
- `cli media upload <file...> [--scope <kind/id>] [--path <rel>] [--rm] [--json]`
  - 多文件时禁止传 `--path`。
  - 预校验凭据 + 全部文件 + 目标 key 去重后再开始逐个上传（`overwrite: false`）；每个文件在 PUT + 公开校验成功后按需 `--rm` 删除本地文件；中途失败时将已上传项记录到 `SpecTrailError.completedSteps`。
  - 文本展示相对 `runtime.cwd` 的路径（仓库外文件展示原始入参/规范路径）→ 公开 URL；`--json` 输出 `{ provider, scope, prefix, uploaded: [...] }`。
- `cli media update <file> [--scope <kind/id>] [--path <rel>] [--key <key>] [--rm] [--json]`
  - 仅接受 1 个本地文件；`--key` 与 `--scope`/`--path` 互斥。
  - 采用显式覆盖 upsert 语义（`overwrite: true`，不要求先 `HEAD` 存在，覆盖后做公网校验并按需 `--rm`）。
- `cli media list [--scope <kind/id>] [--prefix <prefix>] [--json]`
  - `--prefix` 优先（支持安全相对路径及可选尾斜杠）；否则按 `--scope` 或当前分支推导 Trail 前缀 `<repoPrefix>/<kind-plural>/<YYYY-MM-DD>-<id>/`；在主分支且均未传时默认列 `<repoPrefix>/`。
- `cli media info <target> [--scope <kind/id>] [--json]`
  - `<target>` 词法解析顺序：位于 `.spectrail/docs/<trailRelDir>/...` 内 → 映射对应 key；以 `<repoPrefix>/` 开头 → 直接作为完整 key；存在 `--scope` 或当前分支 Trail → 拼为 `<trailPrefix><target>`；否则作为完整 key。不存在返回 `NOT_FOUND`（退出码 1）。
- `cli doc publish` 新增布尔选项 `--allow-media`；`cli media` 不强制远端同步 `.spectrail/docs`。

## 3. R2 SigV4 协议、失败路径与安全不变量

- **SigV4 签名（`r2.ts`）**：
  - 路径风格 S3 URL：`${endpoint}/${bucket}/${encodedKey}`（`endpoint` 与 `publicBaseUrl` 统一去尾斜杠规范化）。
  - 严格 RFC 3986 编码（包含 `! ' ( ) *`）：路径逐段编码保留 `/`；查询参数按 key/value 字典序编码，支持 `ListObjectsV2` 按 `IsTruncated` / `NextContinuationToken` 完整分页，并对 `<Key>` / `<ETag>` 做标准 XML 实体反转义（`&amp;`、`&lt;`、`&gt;`、`&quot;`、`&apos;`）。
  - `AWS4-HMAC-SHA256`，`region = "auto"`，`service = "s3"`，`x-amz-content-sha256` 传真实 payload SHA-256 hex。
  - 超时：S3 API 请求 `60s`，公开回读校验 `30s`。
- **防覆盖、缓存与公开回读校验**：
  - `upload`（`overwrite: false`）：携带 `If-None-Match: "*"`，遇 HTTP `412` 抛出 `ALREADY_EXISTS` 提示改用 `cli media update`。
  - `Cache-Control`：统一设为 `public, no-cache`（支持 CDN/浏览器 ETag 重校验，同时保证 `update` 覆盖后立即可见新内容）。
  - 公开回读校验：匿名请求 `publicUrlFor(key)`，携带 `Accept-Encoding: identity`、`Cache-Control: no-cache` 与 `redirect: "error"`：
    - `<= 10 MiB`：`GET` 校验 HTTP 200 与完整字节相等；
    - `> 10 MiB`：`HEAD` 校验 HTTP 200 与 `Content-Length` 相等。
    - 失败抛出 `NETWORK_ERROR`，不删除本地文件。
- **`doc publish` 媒体门禁与纯移动豁免（`publish.ts`）**：
  - **在 `git add` / `git commit` 之前**统一执行两项检查（仅当传入 `mediaCheck` 且 `!allowMedia`）：
    1. **待提交工作区改动（`matchedPaths`）**：
       - 收集 `matchedPaths` 中已在工作区删除的追踪文件，经 `git ls-tree HEAD -- <deleted>` 获取其 `HEAD` blob SHA-1 集合；
       - 对 `matchedPaths` 中磁盘存在且 `isManagedMediaPath(p)` 为真的候选文件，计算其 Git blob SHA-1（`sha1("blob " + bytes.length + "\0" + bytes)`）；若命中已删除追踪文件的 blob SHA-1（如 `spike archive`、`topic archive`、`topic/change cancel --mode keep` 导致的 `moveDir` 纯目录迁移），判定为纯移动并放行；其余作为新增/修改媒体拦截。
    2. **未推送本地提交**：
       - 先判断 `remoteRef` 是否存在：若存在，运行 `git diff --name-only -M --diff-filter=AM <remoteRef>..HEAD`；若不存在（首次推送），运行 `git ls-tree -r --name-only HEAD`；
       - 命中 `isManagedMediaPath(p)` 的路径一律拦截（即使工作区已删除，提示未推送提交中仍携带二进制对象，需修改/回退提交或显式传 `--allow-media`）。
  - **缺凭据强确认红线**：
    - 门禁命中或 `cli media` 缺凭据时，通过 `mediaCheck.credentials` / `adapter.checkCredentials()` 判断凭据状态：
      - 若 `!configured`：明文列出缺失/非法键与主工作区 `.env` 路径，并明确要求 **Agent 先向用户确认**（补齐 `.env` 凭据或经用户明确同意后再带 `--allow-media` 跳过；严禁 Agent 擅自跳过）；
      - 若 `configured`：给出可直接执行的 `cli media upload <files...> --rm` 建议命令、替换引用提醒及可选 `--allow-media` 跳过说明。
- **凭据安全**：错误文本与 `--json` 绝不输出 `R2_ACCESS_KEY_ID`、`R2_SECRET_ACCESS_KEY` 或签名头值；本仓 `.env` 保持 `chmod 600` 且由 `.gitignore` 忽略。

## 4. 关键取舍

- **不引入 `@aws-sdk/client-s3`**：维持单文件未混淆 `.agents/skills/spec-trail/cli.mjs` 的精简体积与可审计性。
- **不做重型存储插件/注册表**：保持 `storage/` 为薄接口 + 单点工厂，下游 fork 可直接整体替换 `storage/`（及按需重写 `media.ts`）。
- **同步放宽 `apps/web` `workflowV2Schema`**：避免本仓及下游仓接入 `mediaStorage` 后触发工作台 422 校验失败。

## 5. 验证策略

- **核心、CLI 与 Web 自动化测试**（遵循系统级本地 HTTP stub server 原则，不往业务代码加 mock 钩子；长期保留的测试聚焦跨模块端到端流程与高价值门禁/安全回归）：
  - 启动本地 `node:http` 模拟 R2 S3 + 公开静态服务（经 `workflow.json` 的 `mediaStorage.endpoint` 与 `publicBaseUrl` 指向 `127.0.0.1`），验证：
    1. `workflow.json` 合法/非法 `mediaStorage` 校验（含 `packages/core` 与 `apps/web` `parseWorkflowV2` 回归）及未配置仓库零回归；
    2. 独立 worktree 自动读取主工作区 `.env`（含 `.env.local` / `process.env` 优先级）；
    3. `cli media upload`（含路径隔离、Git 历史日期推导、本地新建复用 ID 不撞旧归档日期、`--rm` 仅成功删除、批量预校验）、412 防覆盖、`cli media update`、`cli media list`（含分页）与 `info`（含删除后词法路径查询与 `--json`）；
    4. 缺凭据时 `cli media` 与 `cli doc publish` 均输出强制要求向人类确认的报错；
    5. `cli doc publish` 拦截新增 `.png`/`.mp4` 及未推送提交中的媒体、放行 `.svg`/删除旧图/`--allow-media` 跳过，且 `spike archive` / `topic archive` / `change cancel --mode keep` 移动含历史图片的 Trail 后执行 `cli doc publish` 不误拦。
- **构建与契约校验**：`pnpm typecheck`、`pnpm test`、`pnpm build:skill`、`pnpm token-report`，核对 `cli.mjs` 体积。
- **真实 R2 端到端冒烟**：复用本机旧仓 3 项凭据到主工作区 `.env` 后，用打包后的 `cli.mjs` 跑通真实 R2 的 `upload -> info -> list -> update` 与公网可读校验（完成后清理临时测试痕迹或仅留验收证据）。
