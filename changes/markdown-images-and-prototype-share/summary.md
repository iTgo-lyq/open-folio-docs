# 一屏决策摘要：Markdown 外部 HTTPS 图片渲染与原型模块匿名分享

## 核心机制
- **Markdown 外链图片**：在 `markdown.ts` 新增无凭据 `https:` URL 校验，工作台与匿名分享页共用 `DocumentImage`（强制 `no-referrer`、支持 Lightbox、加载失败按 `src` 降级提示），不经服务端代理。
- **原型匿名分享**：将 `ShareTarget` / `ShareLinks` 扩展为判别联合（新增 `kind: "prototypes"`，完全兼容既有 Trail 短链），在「原型」顶栏提供「分享」弹层生成 `/s/<shortId>` 网页短链。
- **匿名只读接口与前端复用**：新增 `/api/shared-prototypes/index`（仅接受 `shortId`，白名单脱敏投影整棵 `prototypes.json` 目录）与 `/api/shared-prototypes/trail-files/<shortId>/<snapshot>/<leafId>/<...path>`（服务端按公开 `leafId` 映射真实目录），前端通过 `SharedPrototypesProvider` + `PublicShell` 直接复用 `Prototypes` 组件。

## 关键取舍与不做项
- **不做域名白名单与图片代理**：放开所有合法 `https://` 图片（拒绝 `http:`/`data:`/`javascript:` 与含凭据 URL），与 `prototypes.json` 外链策略一致且零配置负担。
- **整棵原型目录可浏览、初始定位到当前节点与视口**：访客打开即落当前页且可切换其他原型，同时严格剥离内部 `trailKey`/`source.id`/文档仓路径，完全隔离 Specs、Trail 正文与账号信息。
- **仅网页短链，不做 Agent 文本入口/无状态长链/CLI 命令**：`/s/<prototypeShortId>/agent` 明确返回 `404`；不提供按任意 `repository` 查询串枚举未分享仓库原型的接口。

## 风险、不可逆影响与恢复
- **短链兼容性**：`share-links/<id>.json` 为不可变内容哈希文件，Trail 既有结构与哈希保持零变更，无迁移风险；如回滚仅影响新创建的 `kind: "prototypes"` 短链。
- **静态资源越权防线**：Trail 来源 HTML 原型允许加载同目录相对静态资源（CSS/JS/JSON/图），但严格拒绝 `change.json`/`topic.json`/`spike.json` 与 `*.md`/`*.markdown`；图片型叶子仅放行视口配置内精确路径；所有匿名接口交付前均复验双仓读权。

## 待拍板项 / 关键假设
- 无阻断项；3 项产品取舍（全 `https://` 图片、整棵原型目录定位当前节点、仅 `/s/<id>` 网页短链）已确认，进入独立设计评审与开发实施。
