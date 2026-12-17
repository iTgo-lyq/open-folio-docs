# Summary: doc-prototypes

- **当前阶段**：`execute`（需求澄清与技术方案已完成 3 轮独立设计评审，均确认 `Human review not needed`，进入代码实现阶段）
- **基线与依赖**：已登记 `dependsOn: ["service-hosting-and-read-perf"]`，工作树 `/home/tiger/workspace/open-folio-worktrees/change-doc-prototypes` 已变基至其最新分支代码 `884d5e1`（单仓共享 bare Git `repositories-v3/<sourceKey>/docs.git`）。
- **核心设计要点**：
  1. **文档仓原型清单与 CLI 联动**：新增 `.spectrail/docs/prototypes.json`（`schemaVersion: 2`，互斥分组/叶子递归树、全树唯一 ID、深度 ≤16 / 节点 ≤500）与 `workflow.json.maxTrailSizeMb`（默认 20 MB）；扩展 `cli doc publish --scope prototypes`、发布与变基体积/死链校验、按原始引用签名差异建立关联脏边；归档/解归档/取消同步改写 `source.id` 与删除取消前精确阻断。
  2. **OpenFolio 纯只读 Bare Git 静态代理与索引**：新增路径鉴权静态路由 `/api/repositories/[key]/trail-files/[ctx]/[snapshot]/[trailScope]/[...filePath]`，通过无 `mkdtemp` 纯只读流式 `readBareBlob` 直读 `docs.git`（绝不触碰 `docs.git/config`、严格校验文档仓读权限、防 `%2F` 解码穿越）；升级 `scanTree` 与 `indexTrails` 仅收录 Trail 第一层材料（含 `.html` 与不可预览类型）并产出 `Snapshot.prototypes`。
  3. **OpenFolio 原型工作台与 Trail HTML 渲染**：仅当文档仓存在 `prototypes.json` 时展示第 4 导航位「原型」；扩展 `Reader` `layout="canvas"` 支撑 PC 满宽原型与宽幅 HTML；分组多状态网格使用前端 CSS 缩放 mini `<iframe>`（无服务端截图）；升级 `TrailDetail` 与 `DocumentSheet` 完整渲染第一层材料与 HTML 相对路径资源。
  4. **Skill 精简提示**：在 `skills/spec-trail/SKILL.md` / `SKILL.zh.md` 补充 Trail 第一层资料约定一句话提示并重建 `.agents/skills/spec-trail/`。
- **详细文档**：
  - [requirement.md](./requirement.md)
  - [technical.md](./technical.md)
  - [plan.md](./plan.md)
