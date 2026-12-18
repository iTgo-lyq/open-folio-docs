# 验收报告：doc-prototypes

- **当前状态**：自检、双路白盒评审与端到端黑盒验收全部通过，已推进至 `accept` 等待人工验收。
- **对应 PR**：[#8（Draft）](https://github.com/iTgo-lyq/open-folio/pull/8)（分支 `change/doc-prototypes`，当前最新提交 `15a25ae`，堆叠于前置依赖 `service-hosting-and-read-perf` / PR #7；待 PR #7 合入 `develop` 且人工验收通过后，再变基对齐 `develop`、同步长期 Specs 并归档）。
- **端到端黑盒可视化验收报告**：[acceptance.html](./acceptance.html)（含 12 张真实浏览器实测截图于 `./assets/`，可在 OpenFolio 本 Trail 左侧目录直接点开预览）。

---

## 1. 实际交付范围

1. **SpecTrail Core / CLI / Skill（`packages/core`、`packages/cli`、`skills/spec-trail`、`.agents/skills/spec-trail`）**：
   - 新增文档仓根目录 `prototypes.json`（`schemaVersion: 2`）递归树 Schema、全树唯一 ID、节点互斥、深度 ≤16 / 节点数 ≤500、无凭据 URL 与本地目标文件存在性/非目录/非符号链接校验（`packages/core/src/prototypes.ts`）。
   - `workflow.json` 新增可选 `maxTrailSizeMb`（范围 `(0, 500]`，默认 `20` MB），在 `cli doc publish`、自动变基及归档/解归档全链路执行单 Trail 体积校验并列出占用最大文件。
   - 扩展 `cli doc publish --scope prototypes`（可与其他 scope 逗号组合）；在 `packages/core/src/scope.ts` 按 `HEAD` 与工作区原始引用签名差异建立 `prototypes` 关联边；`validateHeadPrototypesForTrailChanges` 仅针对本次触及的 Trail 校验，不误阻断无关 Change 发布。
   - 归档/解归档/取消联动：`change archive` 与 `change stage`（解归档）在同一次事务提交中自动双向改写 `source.id`（`<id>` ↔ `YYYY-MM-DD-<id>`），解归档前置门禁在修改 PR 草稿前完成；`spike archive` 与 `change cancel --mode keep` 本地同步改写并给出正确的短 `--scope` 发布命令；`change cancel --mode delete` 离线按 `relDir` 精确阻断仍被引用的 Change。
   - 在 `skills/spec-trail/SKILL.md` 与 `SKILL.zh.md` 补充 Trail 第一层资料约定一句话提示并重建 `.agents/skills/spec-trail/`（同步 `docs/project/specs/spec-trail/cli-help.zh.md` 的 `doc publish --help` 区块）。
2. **OpenFolio 服务端（`apps/web/src/lib/model.ts`、`apps/web/src/server/`、`apps/web/next.config.ts`）**：
   - 新增路径鉴权静态文件代理 `GET|HEAD /api/repositories/[key]/trail-files/[ctx]/[snapshot]/[trailScope]/[...filePath]`，通过纯只读无 `mkdtemp` 流式 `readBareBlob` 直读共享 `docs.git`（不触碰 `docs.git/config`），严格校验设备会话、代码仓与文档仓读权限、防 `%2F` 解码穿越、返回准确 MIME 与单一 `X-Frame-Options: SAMEORIGIN` + `CSP: frame-ancestors 'self'`。
   - 升级 `scanFingerprint`（`spectrail-v2-scan-2`）与 `scanTree`：索引根目录 `prototypes.json` 与 Trail 全部第一层材料（`.md`/`.html`/`.json`/顶层图片/不可预览类型），子目录仅保留图片供画廊使用而不混入主列表；`indexPrototypes` 生成 `Snapshot.prototypes` 与 `trailPrototypes` 反向索引，`withoutDocuments` 完整脱敏；`store.document()` 拦截 `html`/`unsupported` 返回 `400`。
3. **OpenFolio 前端（`apps/web/src/components/`）**：
   - `Shell` 条件第 4 导航位「原型」（仅当文档仓存在 `prototypes.json` 时展示，覆盖桌面展开、收起态浮动胶囊与移动端底栏），扩展 `reading` 与 `SyncStatus` 兼容 `prototypes`。
   - 新增 `prototypes.tsx`：左侧递归目录树、分组多状态总览网格（HTML 采用前端 CSS 缩放 `inert` mini `<iframe>`，无服务端截图）、单原型 PC/iPad/手机多视口切换与来源 Trail 双向跳转、失效 `?p=<id>` 深链显式恢复空态。
   - 升级 `Reader`（`layout="canvas"` 与 `readingControls`）、`TrailDetail`（第一层全量材料图标、HTML 全高 `<iframe>` 渲染、顶层图片走 `trailFileUrl`、不可预览提示与概览「关联原型」入口）、`DocumentSheet`（支持 Trail HTML 内部链接与移动端自动换行）与集中式 `useDocument` 文本类型守卫。

---

## 2. 自动化构建、单测与 Skill Token 报告

- **类型检查与构建**：`pnpm build:skill`、`pnpm typecheck`、`pnpm build:web`（Next.js 16.3.7 Turbopack）全部退出码 `0`。
- **单元测试**：
  - `pnpm --filter @open-folio/core test`：全部通过（含 `prototypes.json` Schema/文件/符号链接/目录校验、`maxTrailSizeMb` 边界与目录体积统计）。
  - `pnpm --filter @open-folio/cli test`：全部通过（含 `--scope prototypes`、体积超限、无关 WIP 隔离、`change archive`/`unarchive`/`spike archive`/`change cancel --mode delete` 全链路与 `--help` 文档一致性）。
  - `pnpm --filter @open-folio/web test`：11/11 通过（含 `prototypes-and-trail-files.test.ts` 验证第一层索引、`indexPrototypes`、`trail-files` GET/HEAD/MIME/SAMEORIGIN、`docs.git/config` 零写入、穿越/目录/符号链接/无文档仓权限拦截）。
- **Skill Token 变化（`gpt-tokenizer` / `o200k_base`）**：
  - `skills/spec-trail/SKILL.md`：`2517 → 2555`（`+38` tokens）
  - `skills/spec-trail/SKILL.zh.md`：`3116 → 3164`（`+48` tokens）
  - 源总计：`EN 19649 → 19687`（`+38`），`ZH 24647 → 24695`（`+48`）；`.agents/skills/spec-trail/cli.mjs`：`281.2 KB → 308.8 KB`。

---

## 3. 独立评审与黑盒验收结论

| 验证轨道 | 初轮结果 | 修复提交 | 终轮结论 | 摘要 |
| --- | --- | --- | --- | --- |
| 通用白盒 Code Review | `No-Go`（3 P1 / 1 P2） | `15a25ae` | **Go** | `CR-001`（同步 `cli-help.zh.md`）、`CR-002`（`spike archive`/`cancel --mode keep` 短 `--scope` 覆盖活跃删除）、`CR-003`（按触及 Trail 过滤 `HEAD:prototypes.json` 校验）、`CR-004`（卡片 `<article>` 语义与 URL 清理）全部闭环，无回归。 |
| 前端领域 Code Review | `No-Go`（3 P1 / 2 P2） | `15a25ae` | **Go** | `FCR-001`（`<article>` + stretched `<button>` + `inert` iframe 焦点隔离）、`FCR-002`（移除遗留 `wide`、统一 `hideToc` 并保护 Specs 专注模式）、`FCR-003`（失效 `?p=` 显式空态）、`FCR-004`/`FCR-005` 全部闭环，无回归。 |
| 独立黑盒验收（实机） | `验收通过`（7/7 AC） | `15a25ae` 复验 | **验收通过** | 完整核验 CLI（含 `15a25ae` 精确 `--scope` 与无关 WIP 隔离）、`next start` 实时 HTTP/安全头/权限隔离、Chrome 真实浏览器交互（桌面/平板/移动端、深浅色、键盘 `Tab`/`Enter`、0 控制台/页面/网络报错），详见 [acceptance.html](./acceptance.html)。 |

---

## 4. 待人工确认与归档前提醒

- **归档前待办（待人工验收通过后执行）**：
  1. 等待前置依赖 `service-hosting-and-read-perf`（PR #7）合入 `develop` 后，将 `change/doc-prototypes` 变基对齐最新 `develop`。
  2. 同步长期 Specs（`docs/project/specs/workbench/spec.md`、`trails-tracking/spec.md`、`spec-trail/{spec,config-demos,cli-io.zh}.md`），再执行 `cli change archive`。
- **已知非阻断边界**：外部 `url` 原型若目标站点响应 `X-Frame-Options: DENY` 或严格 `frame-ancestors`，浏览器内嵌框会被目标站点拦截，界面已提供「在新标签页打开」兜底入口。
