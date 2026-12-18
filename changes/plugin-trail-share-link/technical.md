# 技术设计：插件点击 Trail 通过 share link 跳转 OpenFolio 详情页

## 1. 端到端机制与数据流

```mermaid
sequenceDiagram
    participant U as 用户
    participant UI as 插件 UI (client.ts / ui.html)
    participant S as MCP Server (antigravity.ts / codex.ts)
    participant CLI as 目标仓库 CLI (cli.mjs)
    participant H as 宿主 (Antigravity / Codex)

    U->>UI: 点击 Trail 主体按钮 (button.row-main)
    UI->>S: tools/call resolve_trail_share_link
    S->>S: 校验工作区范围（不改写会话绑定）+ kind / trailRef
    S->>CLI: node <cli> share link --id <trailRef> --kind <kind> --json
    CLI-->>S: { webUrl, ... }
    S->>S: 校验 webUrl 为无凭据 http(s) URL
    S-->>UI: structuredContent: { webUrl }
    alt Antigravity 宿主
        UI->>H: com.google.antigravity/toggle-aux-pane (browserView, webUrl, timeout 4s)
        alt 返回 isError 或抛出/超时
            UI->>H: ui/open-link (webUrl)（需 openLinks 能力）
        end
    else Codex 宿主
        UI->>H: ui/open-link (webUrl)（需 openLinks 能力）
    end
    opt 宿主无法自动打开或 openLink 返回 isError
        UI->>U: 顶部内联提示 + 展示可复制纯文本 webUrl (code)
    end
```

### 关键设计要点

- **按需离线调用目标仓库 CLI**：仅在用户点击 Trail 时触发 `resolve_trail_share_link`，避免面板首帧与刷新阶段批量拉起子进程；通过现有 `resolveRepoCliPath(workspacePath)` 探测并执行目标仓库 CLI，完整尊重 `cliPriority` 与下游 fork 自定义的 `share link` 规则。
- **不新增无关配置项，补充 `OPENFOLIO_URL` `.env` 覆盖**：复用 `packages/core/src/storage/env.ts` 新增 `loadWorkspaceEnv(repoRoot, primaryRoot, processEnv)`（仅合并非空值，优先级 `process.env > 当前 worktree .env.local/.env > 主工作区 .env.local/.env`），并在 `packages/core/src/share.ts` 新增 `resolveEffectiveOpenfolioUrl(repoRoot, workflowOpenfolioUrl)` 统一服务 `cli share link` 与 `tryBuildRepoShareLinks`；`OPENFOLIO_URL` 非法时 fail-fast 返回 `CONFIG_ERROR` 并准确指向 `OPENFOLIO_URL`。
- **性能与资源上界**：单次点击最多并发 1 个本地离线 `cli share link` 子进程（10s 超时、1 MiB `maxBuffer`），无网络 I/O；前端通过 `openingKey` 串行互斥防止连点产生多 Tab 或并发子进程。

## 2. 共享契约与接口定义

### 2.1 `TrailItem` 扩展与防重名修复（`packages/plugin/src/trails.ts` & `client.ts`）

- 新增显式字段 `trailRef: string`（取 `basename(relDir)`）：
  - 活跃项：`relDir = ".spectrail/docs/changes/<id>"` -> `trailRef = "<id>"`
  - 待合入归档项：`relDir = ".spectrail/docs/archive/changes/YYYY-MM-DD-<id>"` -> `trailRef = "YYYY-MM-DD-<id>"`
- 修复 `buildItem()` 中 `key` 唯一性：由 `` `${group}:${kind}:${id}` `` 改为 `` `${group}:${kind}:${trailRef}` ``，避免 Antigravity 下同名多日期待合入归档项（如 `2026-12-11-fix` 与 `2026-12-12-fix`）在 `byKey` 索引与 `openingKey` 高亮时冲突。

### 2.2 离线 CLI 封装（`packages/plugin/src/trails.ts`）

```ts
export type CliShareLinkResult =
  | { ok: true; webUrl: string }
  | { ok: false; error: string };

export async function runCliShareLink(
  workspacePath: string,
  input: { kind: TrailKind; trailRef: string },
): Promise<CliShareLinkResult>;
```

边界不变量（内部解析函数保持私有，通过 MCP 工具端到端测试覆盖）：
- 执行子进程前，校验 `kind` 属于 `"change" | "topic" | "spike"`，且 `isValidId(trailRef) || Boolean(parseArchiveDirName(trailRef))`（复用 `@open-folio/core` 校验函数，拒绝 `--flag` 注入与路径穿越）。
- 调用参数固定为 `["share", "link", "--id", trailRef, "--kind", kind, "--json"]`（`share link` 纯离线且不触发插件更新检查，不传 `--skip-plugin-check`）。
- 解析返回 JSON 后，用 `@open-folio/core` 的 `isValidHttpUrlNoCredentials(webUrl)` 严格校验 `webUrl`（仅放行无内嵌凭据的 `http://` 或 `https://` 地址，拒绝 `javascript:`、`file://`、`data:` 等非法协议）。仅返回 `webUrl`，不透传未使用的 `agentUrl`。

### 2.3 新增 App-Only MCP 工具：`resolve_trail_share_link`

- **Antigravity（`packages/plugin/src/antigravity.ts`）**：
  - `_meta: { ui: { visibility: ["app"] } }`
  - `inputSchema`：
    ```json
    {
      "type": "object",
      "properties": {
        "kind": { "type": "string" },
        "trailRef": { "type": "string" },
        "workspacePath": { "type": "string" }
      },
      "required": ["kind", "trailRef"],
      "additionalProperties": false
    }
    ```
  - 工作区解析复用 `resolveWorkspace(server, workspacePath, extra, { persistSession: false })`：只读查找，绝不因为点击历史内联卡片而改写当前会话绑定的工作区；未绑定有效仓库时返回 `isError: true`。
  - 成功返回 `{ content: [{ type: "text", text: webUrl }], structuredContent: { webUrl } }`；失败返回 `{ isError: true, content: [{ type: "text", text: error }] }`。

- **Codex（`packages/plugin/src/codex.ts`）**：
  - `annotations: { readOnlyHint: true, openWorldHint: false }`
  - `_meta: { ui: { visibility: ["app"] } }`
  - `inputSchema`：
    ```json
    {
      "type": "object",
      "properties": {
        "key": { "type": "string" }
      },
      "required": ["key"],
      "additionalProperties": false
    }
    ```
  - **工作区安全隔离**：不接受客户端传入 `workspacePath`。抽取共用辅助函数 `resolveMentionTarget(rawUri, { allowMergedArchive })`：
    - 安全解析 `rawUri`（捕获非法 URL 与非 `spectrail://trails/...` 协议），校验 `wsId` 属于当前允许范围 `await mentionProjects()`；
    - 在对应 `project.path` 快照中精确匹配完整 `mentionUri(candidate, project.id) === uri.href`；
    - `registerResourceTemplate` 保持 `allowMergedArchive: false`（延续已有失效/已合入拒绝契约）；`resolve_trail_share_link` 允许 `allowMergedArchive: true` 以兼容同步后暂留在列表中的 `MERGED_LOCAL` 归档项（仍严格要求归档目录与 `change.json` 真实存在且位于受信项目内）。
    - 校验通过后执行 `runCliShareLink(project.path, { kind: item.kind, trailRef: item.trailRef })`。

### 2.4 `McpAppClient` 宿主打开能力（`packages/plugin/src/mcp-app-client.ts`）

- `McpAppHostCapabilities` 新增 `openLinks?: unknown`。
- 内部 `request(method, params, timeoutMs?)` 支持按调用覆盖超时。
- 新增公开方法：
  ```ts
  async openLink(params: { url: string }): Promise<{ isError?: boolean }>;
  async toggleAuxPane(
    params: { tabType: "browserView"; uri: string },
    options?: { timeoutMs?: number },
  ): Promise<{ isError?: boolean }>;
  ```
  分别发送 JSON-RPC `"ui/open-link"` 与 `"com.google.antigravity/toggle-aux-pane"`；`toggleAuxPane` 默认采用短超时（`4_000` ms），避免宿主静默丢弃扩展方法时锁死 UI 30 秒。

### 2.5 前端交互与降级逻辑（`packages/plugin/src/client.ts` & `template.html`）

- **状态收敛**：
  - `state.caps` 新增 `openLinks: boolean`；
  - `state.openingKey: string | null` 记录正在解析/打开的条目；
  - 将错误态统一为 `state.inlineError: { text: string; url?: string } | null`，确保任意动作清错时不会遗留过期降级链接。
- **语义化原生按钮与结构隔离**：
  - 当 `state.caps.serverTools` 为真时，将 `.row-main` 渲染为原生 `<button type="button" class="row-main is-clickable" data-action="open-detail" data-key="...">`（内部包裹元素使用 `<span>` 满足 HTML phrasing content 规范），复用现有 `querySelectorAll<HTMLButtonElement>("[data-action]")`、原生 `Enter`/`Space` 激活、焦点样式与 `disabled` 状态；`.row-actions` 与 `.row-main` 为兄弟节点，点击右侧 `@ 附加` 与 `确认现状 / 检查合入` 完全隔离。
- **前端入参与打开流程（`openTrailDetail(item)`）**：
  1. 若 `!state.caps.serverTools || state.openingKey` 或 Codex 预览态正在 `refreshing`，直接返回。
  2. 设置 `state.openingKey = item.key`，清空 `state.inlineError = null`，重绘轻量 `打开中…` 态。
  3. 构造工具入参：
     - Antigravity：`targetWorkspace = state.payload?.workspacePath ?? explicitWorkspacePath`，发送 `{ kind: item.kind, trailRef: item.trailRef, ...(targetWorkspace ? { workspacePath: targetWorkspace } : {}) }`；
     - Codex：发送 `{ key: item.key }`。
  4. 调用 `resolve_trail_share_link` 获取 `webUrl`，前端二次校验 `^https?:\/\/`。
  5. **Antigravity（`!IS_CODEX`）**：
     - 优先调用 `app.toggleAuxPane({ tabType: "browserView", uri: webUrl }, { timeoutMs: 4_000 })`；若未抛异常且 `!res?.isError`，视为成功。
     - 若返回 `isError: true`、超时或抛错，且 `state.caps.openLinks` 为真，自动降级调用 `app.openLink({ url: webUrl })`，同样检查 `!res?.isError`。
  6. **Codex（`IS_CODEX`）**：若 `state.caps.openLinks` 为真，调用 `app.openLink({ url: webUrl })` 并检查 `!res?.isError`。
  7. 若打开均未成功（或宿主未声明 `openLinks`），设置 `state.inlineError = { text: "当前宿主暂不支持自动打开详情页，请复制以下链接在浏览器中打开：", url: webUrl }`，以可选中纯文本 `<code>` 渲染（绝不使用 `<a href>` 避免导航插件 iframe 自身）。
  8. `finally` 清空 `state.openingKey = null` 并重绘。
- **并发防打断**：`syncTrails` 对两端宿主均在 `state.openingKey` 进行中时跳过自动刷新，避免正在解析链接时被可见性刷新打断。

## 3. 失败路径、安全边界与恢复

| 场景 | 预期行为 |
| --- | --- |
| 目标仓库缺少 CLI 或 CLI 版本过老不支持 `share link` | `runCliShareLink` 返回结构化错误；面板顶部内联报错，不清空列表，不影响原有按钮 |
| 仓库无 `origin` 远端、为本地路径或 `openfolioUrl` 配置异常 | 透传 `cli share link` 结构化错误信息至内联错误栏 |
| CLI 被篡改或输出非 `http(s)` URL（如 `javascript:` / `file://`） | 服务端 `isValidHttpUrlNoCredentials` 拦截返回错误；前端二次校验协议，绝不发送给宿主 |
| Antigravity `browserView` 返回 `isError: true`、超时或抛错 | 4 秒内自动降级至 `ui/open-link`；若仍失败则展示纯文本可复制 `webUrl` |
| Codex 传入伪造、过期或未受信项目的 `key`，或尝试传 `workspacePath` | 服务端严格按 schema 与 `resolveMentionTarget` 拒绝，不执行任何 CLI |
| 快速双击同一行或连续点击多行 | `state.openingKey` 串行互斥，仅发起一次调用 |

无持久化数据变更；如需回滚，撤销插件源码改动并重跑 `pnpm build:skill` / 重装插件即可。

## 4. 关键权衡记录

- **点击时按需调用仓库 CLI vs 插件内嵌 `@open-folio/core` 拼 URL**：选择调用目标仓库 CLI，既满足用户要求，也保持全局插件对下游 fork `cliPriority` 与自定义 share 规则的零耦合兼容。
- **Codex 用 `key`（`mentionUri`）反查 vs 传 `workspacePath`**：沿用 Codex 插件既有安全契约，禁止工具参数覆盖工作区路径，保证多项目预览态与单项目线程具备同等防越权保障。
- **保持 OpenFolio `/share` `X-Frame-Options: DENY` 不变**：不弱化公开分享页安全头；需注意 `browserView` 若底层为原生/webview 标签则不受 `X-Frame-Options` 影响，若为受限 iframe 则可能表现为空白而非返回 `isError`，该运行期细节将在用户真实 Antigravity 验收中直接确认。

## 5. 验证策略

- **自动化测试（`packages/plugin/test/`）**：
  - `mcp-app-client.test.mjs`：覆盖 `openLinks` 能力识别、`openLink`（`ui/open-link`）、`toggleAuxPane`（`com.google.antigravity/toggle-aux-pane`）的正常返回、`isError`、短超时与 RPC 错误处理。
  - `plugin.test.mjs`：
    - Antigravity：`TrailItem.key` 对同名多日期归档项唯一性、`resolve_trail_share_link` 活跃项与归档项（`YYYY-MM-DD-<id>`）调用参数与 `webUrl` 返回、不覆写会话绑定、非法 `trailRef`/`kind` 拒绝、非 `http(s)` URL 拦截、CLI 失败错误透传。
    - Codex：`resolve_trail_share_link` 单项目、多项目共享预览态与 `MERGED_LOCAL` 归档项按 `key` 精准定位对应受信项目 CLI、拒绝 `workspacePath` 参数覆盖与越权/格式非法/未受信 `key`。
- **全仓类型、构建与测试门禁**：`pnpm typecheck`、`pnpm build:skill`、`pnpm test`。
- **真实宿主验收（用户侧实测）**：本地安装/重载最新插件后，由用户在 Antigravity 侧边面板与内联卡片中点击活跃/待合入 Trail 实测内置浏览器新 Tab 打开与降级表现。
