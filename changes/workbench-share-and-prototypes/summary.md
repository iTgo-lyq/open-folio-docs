# 一屏决策摘要：恢复工作台与 CLI 只读分享能力并补充系统原型

- **Core Mechanism**
  - **工作台匿名只读分享（全 Trail 覆盖）**：参考 `open-folio-v1` 恢复匿名网页分享（长链 `/share?...` + 持久化内容哈希短链 `/s/<id>`）与 Agent 文本分享（`/share/agent?...` + `/s/<id>/agent`），扩展覆盖 `Change` / `Topic` / `Spike` 全部 Trail 类型，新增单 Trail 范围的匿名 `trail-files` HTML/静态代理与顶部「分享」弹层（复制网页短链、Agent 文本短链、打开分享页）。
  - **CLI 分享命令与默认输出**：新增独立命令 `cli share link`（按 `workflow.json.openfolioUrl` 与 `origin` 离线拼接网页与 Agent 链接，支持指定 Trail 与可选文档路径），并在 `change create`、`topic create`、`spike start` 与 `status <id>` 聚焦时输出分享链接提示，同步更新 `skills/spec-trail` 与分发产物。
  - **补充 OpenFolio 系统原型**：等待 `media-storage-cli` 合入并 rebase 后，采用新的文档仓防膨胀媒体存储方案捕获当前运行中的 OpenFolio 核心界面（PC + Mobile × light/dark 双套截图，辅以 HTML 样例）并登记至 `.spectrail/docs/prototypes.json`。
- **Key Trade-offs & Non-Goals**
  - v2 全量使用独立文档仓，匿名分享放开 v1 对外置文档仓的限制，要求所选已绑定工作台凭据同时具备代码仓与文档仓读权限，仍严格白名单投影单条 Trail 内容。
  - 系统原型采用实拍多端明暗截图（`type: "image"`）为主，与当前生产 UI 100% 一致，借助 Change 1 的 `light`/`dark` 双链接能力自动随系统主题切换。
- **Risks, Irreversible Impact & Recovery**
  - `OPENFOLIO_DATA_DIR/share-links/` 为长期持久化短链映射，不存凭据与正文；权限复核仍在每次读取时实时执行，解绑或失权立即阻断。
  - 系统原型登记强依赖 `media-storage-cli` 合入（需先等待其合入并 rebase 后再执行媒体落盘与 `prototypes.json` 登记）。
- **Decisions Needed / Key Assumptions**
  - 需求边界与 Q4/Q5 已由用户确认；Change 1 合入后将基于最新 `develop` 细化本 Change 的 `technical.md` 与 `plan.md` 并进入实施。
