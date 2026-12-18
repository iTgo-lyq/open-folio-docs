# 需求说明：Markdown 支持外部 HTTPS 图片渲染与原型模块匿名分享

## 目标与背景

- 当前 OpenFolio Markdown 阅读器仅允许渲染同一 Git 提交内的仓库图片，导致通过 `cli media upload` 上传至对象存储（如 R2）并在 Specs / Trail 文档中引用的 `https://` 图片无法正常显示。
- 当前匿名只读分享仅覆盖 Trail（Topic / Change / Spike），「原型」模块尚缺少免登录只读分享入口，无法直接将系统原型页面或原型目录分享给外部协作者。

## 初步范围（待澄清收敛）

1. **Markdown 外部 HTTPS 图片渲染**：
   - 放开 Specs、Trail 文档与匿名分享页中 Markdown 正文的外部 `https://` 图片渲染，复用现有 `DocumentImage` 与 Lightbox 放大体验，保持安全边界（如 `no-referrer`、拒绝凭据 URL、不引入服务端代理 SSRF）。
2. **「原型」模块匿名只读分享**：
   - 在登录工作台「原型」顶栏提供分享入口，复用现有短链持久化、双仓权限校验、凭据故障切换与 `PublicShell` 只读外壳，支持图片型（外链或文档仓）及 HTML 型（外链或文档仓 `trail-files` 代理）原型的免登录只读预览与视口/明暗切换。

## 待拍板取舍

- 外部 HTTPS 图片放开范围（任意合法 `https://` vs 域名白名单）。
- 原型分享的访问粒度（整棵 `prototypes.json` 目录定位到当前节点 vs 严格单节点/单分组隔离）。
- 原型分享入口形态（仅复用 `/s/<id>` 网页短链 vs 同时支持无状态长链 / Agent 入口 / CLI）。
