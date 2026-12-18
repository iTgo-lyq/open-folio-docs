# 验收结论：Markdown 支持外部 HTTPS 图片渲染与原型模块匿名分享

## 实际交付范围

1. **Markdown 外部 HTTPS 图片渲染**：
   - 在 `apps/web/src/lib/markdown.ts` 新增无凭据 `https:` URL 校验 `resolveExternalHttpsImageUrl`，放开工作台 Specs、Trail 正文、`DocumentSheet` 与匿名 Trail 分享页的外部 HTTPS 图片直连加载，拒绝 `http:`、`data:`、`javascript:`、`blob:` 与含凭据 URL。
   - `DocumentImage`（内联 `<img>` 与 Lightbox `carousel.imageProps`）统一附带 `referrerPolicy="no-referrer"`，并提供行内 `<span>` 失败降级提示；Agent 文本分享原样保留外部 HTTPS 图片 URL。
2. **「原型」模块匿名只读分享**：
   - 扩展 `ShareTarget` / `ShareLinks` / `readSharedTarget` / `POST /api/share-links` 为按 `kind` 判别的短链体系（完全兼容既有 Trail 短链与哈希），在「原型」分组/叶子页顶栏新增 `PrototypeShareManager` 生成 `/s/<shortId>` 网页短链；`/s/<id>/agent` 命中原型短链返回 `404 SHARE_AGENT_UNSUPPORTED`。
   - 新增 `/api/shared-prototypes/index`（仅接受持久 `shortId`，白名单脱敏投影整棵 `prototypes.json` 目录）与 `/api/shared-prototypes/trail-files/[shortId]/[snapshotId]/[leafId]/[...filePath]`（按公开 `leafId` 服务端映射真实目录，禁止 `change.json`/`topic.json`/`spike.json` 与 `*.md`/`*.markdown` 返回 `403 SHARE_FILE_FORBIDDEN`，图片型叶子仅放行视口配置路径，超限错误脱敏不泄露内部路径），并在 `next.config.ts` 豁免其 `X-Frame-Options: SAMEORIGIN`。
   - 新增 `SharedPrototypesProvider`、`SharedPrototypesPage` 与共享同步状态组件，复用 `PublicShell` 与 `Prototypes`（支持初始定位 `p`/`vp`、整棵原型树切换、失效节点恢复不回灌旧视口、PC/iPad/手机视口与浅/深色双链接切换、HTML 全幅渲染与手动刷新重载）。
3. **Specs 同步**：已更新 `docs/project/specs/workbench/spec.md` 与 `docs/project/specs/workbench/specs-reading/spec.md`。

## 自动化验证证据

- `pnpm typecheck`：全仓 TypeScript 严格检查通过（0 errors）。
- `pnpm test`：全仓（core / cli / plugin / web，含新增的外部 HTTPS 图片校验、原型短链创建、白名单脱敏、静态代理越权/403/404/409、热快照文档仓失权与解绑撤销测试）全部通过。
- `pnpm build:web`：Next.js 16 生产构建通过，确认 `/api/shared-prototypes/[...segments]` 与 `/s/[id]` 动态路由正常产出。

## 独立代码审查结论

- **独立白盒代码审查**：初审检出 2 项 P1（`CR-001` 失效节点恢复回灌旧视口、`CR-002` `LIMIT_EXCEEDED` 透传内部路径）、1 项 P2（`CR-003` 卸载后定时器重挂）与 1 项 P3 清理，全部修复后复审结论 **`Go`**（无未关闭发现）。
- **独立前端代码审查**：初审检出 1 项 P1（`FCR-001` 同 `CR-001`）与 2 项 P2（`FCR-002` Lightbox `referrerPolicy` 属性补齐、`FCR-003` Hook 原始类型依赖收敛），全部修复后复审结论 **`Go`**（无未关闭发现）。

## 独立黑盒验收结论

- **结论**：**有条件通过（Conditionally Accepted）** — 初验 7/8 AC 通过、1 项降级（`AC-8` 因隔离测试环境使用本地 GitHub HTTPS 桩服务替代线上 GitHub PAT 撤权）；修复后定向复验 **9/9 项全通过**（含失效节点「返回原型目录」不回灌 `vp`、Lightbox DOM `referrerPolicy="no-referrer"` 与全套安全回归）。
- **完整可视化证据报告**：[acceptance.html](./acceptance.html)（全部 21 张运行截图已上传 R2 对象存储，无二进制图片落入文档仓）。

## 残余风险与待人工确认项

- 浏览器直连外部 `https://` 图片会向第三方图床暴露访客 IP/User-Agent（为避免服务端 SSRF 的既定取舍，`no-referrer` 已阻断来源 URL 泄露）。
- `AC-8` 的远程 GitHub.com 多工作台 PAT 实时撤权未直接对公网 GitHub 执行，已通过本地 HTTPS 桩服务 + 单测热快照失权回归充分覆盖；待人工验收确认后即可归档并合入 `develop`（合入后按约定执行 `pnpm service:restart`）。
