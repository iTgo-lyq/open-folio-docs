# 技术方案：工作台大屏宽度适配、全幅 HTML 渲染与原型明暗双链接

## 1. 端到端机制与数据流

```mermaid
flowchart LR
  PJSON["prototypes.json (v2)<br/>viewport: string | {light, dark}"] --> CORE["packages/core/prototypes.ts<br/>Schema + 文件校验 + 脏边签名"]
  PJSON --> WEB_IDX["apps/web/server/prototypes.ts<br/>Zod Schema + 双主题文件校验"]
  WEB_IDX --> SNAP["Snapshot.prototypes"]
  SNAP --> UI_PROTO["components/prototypes.tsx<br/>useTheme() 实时选源 + 顶栏控件"]
  UI_PROTO --> READER["components/reader.tsx<br/>layout: prose | wide | canvas | bleed"]
  TRAIL["components/trail-detail.tsx<br/>HTML -> layout=bleed"] --> READER
  CTX["components/context.tsx<br/>manual refresh -> refreshVersion++"] --> UI_PROTO
  CTX --> TRAIL
  CTX --> SHEET["components/reading-document.tsx<br/>DocumentSheet HTML 铺满"]
```

## 2. 共享契约与 Schema 变更

### 2.1 `prototypes.json` 视口目标契约（`schemaVersion: 2` 向后兼容）

在 `packages/core/src/types.ts`、`apps/web/src/lib/model.ts`、`apps/web/src/server/schema.ts` 统一引入：

```ts
export type PrototypeThemeTarget = {
  light: string;
  dark: string;
};

export type PrototypeViewportTarget = string | PrototypeThemeTarget;

export type PrototypeViewportError =
  | string
  | {
      light?: string;
      dark?: string;
    };
```

- **合法性规则（`packages/core` 与 `apps/web` 完全对齐）**：
  - `viewports` 键集合固定为 `pc | ipad | mobile`，至少配置一项。
  - 每个已配置项必须为 `string` 或严格仅含 `{ light: string, dark: string }` 的对象（缺任一键或存在多余键直接校验失败）。
  - `source.kind === "url"`：每个目标字符串必须满足无凭据 `http:` / `https:` URL（长度 `<= 2048`，同步补齐 `packages/core/src/schema.ts` `isValidHttpUrlNoCredentials` 长度限制与 `apps/web` 对齐）。
  - `source.kind === "change" | "spike"`：每个目标字符串经 `splitRelativeTarget(raw)` 拆分为 `{ filePath, suffix }`：
    - 找到首个 `?` 或 `#` 位置，`filePath` 为前缀，`suffix` 为包含 `?`/`#` 的后缀（若无则为空串）。
    - 拒绝首尾空白、控制字符 `[\u0000-\u001f\u007f]`、长度 `> 512`。
    - `filePath` 必须满足既有的安全相对文件路径规则（非空、非 `/` 开头、不含 `\` 与盘符、逐段非空且非 `.` / `..`）。
    - 文件存在性/非符号链接/普通文件校验仅对 `filePath` 执行；若 `{ light, dark }` 中仅一方缺失，`indexPrototypes` 记录 `{ light?: msg, dark?: msg }`，允许另一主题正常展示并对缺失主题展示明确错误，CLI 发布门禁则对任意缺失直接阻断。
  - 辅助函数收口：`apps/web/src/lib/model.ts` 统一导出 `splitRelativeTarget`、`resolvePrototypeTarget`、`resolvePrototypeViewportError` 供 `server/schema.ts`、`server/prototypes.ts`、`components/context.tsx` 与 `components/prototypes.tsx` 复用（`packages/core` 维持零依赖独立边界）。
- **缓存升级失效（`apps/web/src/server/git.ts`）**：
  - 将 `SCAN_FINGERPRINT` 由 `"spectrail-v2-scan-2"` 升级为 `"spectrail-v2-scan-3"`，确保已有缓存快照在升级后自动重扫 `prototypes.json`，避免历史失败诊断残留。
- **发布脏边签名（`packages/core/src/prototypes.ts`）**：
  - `collectPrototypeEntitySignatures` 使用 `JSON.stringify` 序列化视口目标（`typeof v === "string" ? JSON.stringify(v) : JSON.stringify({ light: v.light, dark: v.dark })`），消除分隔符歧义并确保修改单侧主题路径触发脏边校验。
- **Trail 静态代理 URL 构造（`apps/web/src/components/context.tsx`）**：
  - `trailFileUrl(trailRelDir, relFilePath)` 拆分 `{ filePath, suffix }`，仅对 `filePath` 的各路径段做 `encodeURIComponent`，然后将 `suffix` 原样拼回 URL 末尾（保留 `?query` 与 `#hash` 语义，同时不绕过后端 `trail-files` 仅按 pathname 读 bare Git blob 的安全边界）。

## 3. 前端布局与组件设计

### 3.1 `Reader` 布局与大屏断点（`apps/web/src/components/reader.tsx`）
- `layout` 枚举扩展为 `"prose" | "wide" | "canvas" | "bleed"`。
- 外层 grid 显式补齐 `grid-rows-[minmax(0,1fr)]`，保证 `bleed` 子内容严格受视口高度约束，不受左侧目录树高度撑开。
- 当 `resolvedLayout === "bleed"`：
  - 中间主区域容器改为 `relative col-start-2 row-start-1 flex min-h-0 min-w-0 flex-col overflow-hidden pt-[var(--bar-h)]`（不设外层滚动与 padding，让全幅子内容自己接管视口与内部滚动）；
  - `<article>` 改为 `relative flex min-h-0 flex-1 flex-col w-full outline-none`。
  - `hideToc` 为 `true`（仅 `prose` 显示右侧 TOC）。
- 大屏响应式宽度调整：
  - `prose`：`max-w-[820px] min-[1440px]:max-w-[920px] min-[1720px]:max-w-[1080px]`
  - `wide`：`max-w-[1280px] min-[1720px]:max-w-[1440px]`
  - `TrailsDirectory`（`apps/web/src/components/trails-directory.tsx`）：`max-w-[1280px] min-[1600px]:max-w-[1480px]`
  - `PersonalHome`（`apps/web/src/components/personal-home.tsx`）：`max-w-[960px] min-[1600px]:max-w-[1080px]`
  - `DocumentSheet`（`apps/web/src/components/reading-document.tsx`）：`w-[min(1120px,calc(100vw-48px))]`
  - 同步更新 `DESIGN.md` 的布局宽度与 `type-prose` 注释。

### 3.2 工作台全局刷新联动（`apps/web/src/components/context.tsx`）
- `WorkspaceValue` 新增 `refreshVersion: number`（初始 `0`）。
- 在 `loadWorkbench(triggerRefresh, automatic)` 中：当 `triggerRefresh && !automatic`（即用户主动点击顶栏刷新按钮）且请求正常结束（未被 abort 或新请求覆盖）时，执行 `setRefreshVersion((v) => v + 1)`。
- 60 秒自动静默刷新（`automatic === true`）不递增 `refreshVersion`；若远端确有新提交导致 `data.id` 变化，`trailFileUrl` 嵌入的快照 ID 变化会自然驱动 `<iframe>` 切换至新快照。

### 3.3 右下角悬浮「在新标签页打开」按钮（`apps/web/src/components/floating-open-link.tsx`）
- 新建小巧高内聚组件 `FloatingOpenLink({ href, label = "在新标签页打开", avoidMobileNav = true })`：
  - 使用 `DESIGN.md` 既有磨砂胶囊容器 `.of-glass-capsule`（`rounded-full p-1`）包裹 `<Button variant="ghost" size="sm" className="rounded-full" nativeButton={false} render={<a href={href} target="_blank" rel="noopener noreferrer" />} />`（仅加 `rounded-full` 贴合外层胶囊圆角，不覆盖共享组件颜色/边框语义）。
  - 定位：`absolute right-4 bottom-4 z-10`，当 `avoidMobileNav` 为 `true` 时增加 `max-[760px]:bottom-[calc(76px+env(safe-area-inset-bottom))]` 以避开 70px 高移动端底部导航胶囊。
  - 桌面端显示图标 + 「新标签页打开」文字，窄屏 `max-[480px]` 收起文字保留图标并附 `aria-label` 与 `title`。

### 3.4 三处 HTML 渲染改造
1. **Trail 详情第一层 HTML（`apps/web/src/components/trail-detail.tsx`）**：
   - 删除 `htmlReloadSeq` 状态与局部 `RefreshCw` 按钮、删除顶部路径条与圆角边框包裹。
   - 可读 HTML（`isHtmlDoc && selectedDocEntry?.readable && selectedStaticUrl`）使用 `layout="bleed"`，渲染无边框 `h-full w-full flex-1` `<iframe>`（`key={`${trail.key}:${selectedDocEntry.relPath}:${refreshVersion}`}`）+ `<FloatingOpenLink href={selectedStaticUrl} />`。
   - 不可读 HTML 退回 `layout="prose"` 以舒适边距呈现 `<Empty>` 错误态。
2. **原型工作台（`apps/web/src/components/prototypes.tsx`）**：
   - 删除 `reloadSeq` 状态与局部 `RefreshCw` 按钮；在顶层 `Prototypes` 统一调用 `useTheme()`、`useWorkspace()` 计算当前选中叶子的 `activeVp` 与 `resolved`（含 `url` / `error`），再作为单一真源同时决定 `<Reader layout={...}>` 与传入 `<PrototypeLeafView>`。
   - 选中叶子节点时，通过 `<ToolbarSlot side="right">` 统一呈现「视口切换（PC/iPad/手机）」与「查看来源 Trail」按钮，并做好窄屏防溢出折叠：`<900px` 隐藏视口文字标签仅保留图标（附 `aria-label` 与 Tooltip），`<900px` 将「查看来源 Trail」折叠为 `size="icon-sm"` 图标按钮（附 `aria-label` 与 Tooltip），确保 `390px` 顶栏无横向溢出。
   - 叶子 HTML 且 `resolved.url` 有效时使用 `layout="bleed"`（错误态回退 `layout="canvas"`）：
     - 若 `protoIndex.diagnostics.length > 0`，仅在 `bleed` flex 列顶部渲染一条紧凑单行诊断横幅；健康仓库零额外占用。
     - `<iframe>` 绑定 `key={`${leaf.id}:${activeVp}:${resolved.url}:${refreshVersion}`}`，同步响应工作台手动刷新与主题切换。
     - PC 视口：直接铺满整个内容区（无 padding/border/header），配 `<FloatingOpenLink href={resolved.url} />`。
     - iPad（`820px`）/ 手机（`390px`）视口：在 `bg-surface-subtle` 全高画布中水平居中按设备宽铺满可视高度，配 `<FloatingOpenLink href={resolved.url} />`。
   - 叶子为图片（`leaf.type === "image"`）时沿用 `layout="canvas"`，保留精简标题/来源标签头部与「在新标签页打开」按钮（视口切换与来源 Trail 仍由顶栏承载，不重复出现）。
   - `ScaledIframeThumbnail` 透传 `refreshVersion` 到 `<iframe>` key，并用 `loadedSrc` 状态（`const loaded = loadedSrc === src`）替代 `useEffect` 重置，切换浅/深色或全局刷新时无多余重渲染且保留已测量宽度。
3. **文档抽屉 HTML（`apps/web/src/components/reading-document.tsx`）**：
   - `SheetContent` 增加 `overflow-hidden`，并将移动端抽屉断点统一对齐 `max-md:top-6 max-md:max-h-none max-md:w-screen`（消除 `761–767px` 高度塌陷）。
   - 当 `DocumentSheet` 打开可读 HTML 文档时，内容容器改为 `relative flex min-h-0 flex-1 flex-col overflow-hidden border-t-[0.5px] border-border p-0`，内部铺满 `<iframe>`（`key={`${doc.id}:${staticUrl}:${refreshVersion}`}`）+ `<FloatingOpenLink href={staticUrl} avoidMobileNav={false} />`。

## 4. 故障边界与安全不变量

- `trail-files` 后端接口（`apps/web/src/server/repository-api.ts`）仍只按 URL `pathname` 段解析并校验路径，不信任也不透传 query 参数至 Git 命令，因此 Trail 相对路径附带 `?theme=dark` / `#dark` 不会扩大服务端文件读取面，仅由浏览器端 HTML 脚本读取 `location.search` / `location.hash`。
- 外链模式（`source.kind === "url"`）双链接仍逐项强制 `http:`/`https:` 且禁止嵌凭据。
- `useTheme()` 在 SSR 初始快照返回 `"light"`，客户端水合后与 `document.documentElement.classList` 同步，无不一致写入状态。

## 5. 验证策略

- **核心与服务端单测**：
  - `packages/core/test/core.test.mjs`：覆盖 `prototypes.json` 单字符串与 `{ light, dark }` 双链接校验（合法、缺键、多余键、Trail 路径带 `?query`/`#hash`、非法路径/外链凭据、文件缺失、脏边签名变化）。
  - `apps/web/test/prototypes-and-trail-files.test.ts`：覆盖 `parsePrototypesV2` 与 `indexPrototypes` 的明暗双链接索引、单侧主题文件缺失诊断、带 `?query`/`#hash` 路径校验。
  - 全量 `pnpm typecheck`、`pnpm test`、`pnpm build:skill` 与 `apps/web` 生产构建验证。
- **独立审查与黑盒实测**：
  - 派发独立 `frontend-development` + `code-review` 评审；
  - 派发独立黑盒验收子 Agent 在真实浏览器中验证大屏（1920px）与移动端（390px）宽度、三处全幅 HTML 与右下角悬浮打开、工作台全局刷新联动、原型浅/深色自动切换，产出 `acceptance.html` 与截图证据。
