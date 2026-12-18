# Summary: doc-prototypes

- **当前阶段**：`accept`（已完成开发、全量构建/单测、双路白盒评审 **Go** 及实机黑盒验收 **验收通过**，等待人工验收）
- **PR 与基线**：Draft PR [#8](https://github.com/iTgo-lyq/open-folio/pull/8)（`change/doc-prototypes@15a25ae`，`dependsOn: ["service-hosting-and-read-perf"]`）
- **核心交付**：
  1. **文档仓原型配置与 CLI 同步**：支持 `.spectrail/docs/prototypes.json`（`schemaVersion: 2`）递归树与 `workflow.json.maxTrailSizeMb`（默认 20 MB）；扩展 `cli doc publish --scope prototypes`、单 Trail 体积校验、归档/解归档/取消引用同步与删除取消前精确阻断；在 `skills/spec-trail/` 补充 Trail 第一层资料约定提示并重建产物（`SKILL.md` `+38` tokens，`SKILL.zh.md` `+48` tokens）。
  2. **OpenFolio 纯只读 Bare Git 静态代理与第一层索引**：新增路径鉴权静态路由 `/api/repositories/[key]/trail-files/[ctx]/[snapshot]/[trailScope]/[...filePath]`（直读 `docs.git`、无 checkout、不触碰 `docs.git/config`、严格文档仓权限校验与防穿越）；Trail 左侧目录仅收录第一层全部材料并原生支持 HTML 及其子目录相对资源渲染。
  3. **OpenFolio 条件第 4 导航位「原型」**：仅当文档仓存在 `prototypes.json` 时展示（桌面/收起态/移动端），提供递归目录树、分组多状态总览网格（HTML 采用前端 CSS 缩放 `inert` mini `<iframe>`，不做服务端截图）以及单原型 PC/iPad/手机视口预览与来源 Trail 双向跳转。
- **验收与详细文档**：
  - [acceptance.md](./acceptance.md) · [acceptance.html](./acceptance.html)
  - [requirement.md](./requirement.md) · [technical.md](./technical.md) · [plan.md](./plan.md)
