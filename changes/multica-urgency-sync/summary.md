# 一屏决策摘要：同步 Change 优先级（urgency）到 Multica

## 核心机制

- **5 态 1:1 原生映射**：`Change.urgency` 直通 Multica 原生 `priority`（`urgent`↔`urgent`、`high`↔`high`、`normal`↔`medium`、`low`↔`low`、缺省↔`none`），无需预建标签或新增 `multica.json` 配置。
- **建单透传**：首次创建 Multica Issue 时若本地已设 `urgency` 则附带 `--priority`；缺省时不传（平台默认 `none`）。
- **常规同步静默回写**：在现有写/发布同步点（`doc publish`、`change stage` 含 `substage` 快路径、`change archive`、`change rename`、解归档回流）发现两边不一致时，以 Multica 为准静默更新/删除 `change.json` 的 `urgency` 并纳入本次原子提交。
- **主动更新冲突拦截与即时推送**：`cli change update --urgency` 对已绑定 Change 实时比对远端当前值与本地旧值；不一致且未传 `--force` 时返回 `GATE_FAILED` 警告中止（不改本地与远端）；一致或带 `--force` 时立即带 `--no-start` 更新 Multica 并自动定向提交推送 `change.json`（复用 `change stage --substage` 模式）。
- **文档更新**：`setup.md` / `setup.zh.md` 补充看板 Display 勾选 **Priority** 的建议及双向同步规则说明。

## 关键取舍与不做边界

- **选原生 `priority` 而非预建 Label**：零平台预建、无双标签冲突、复用看板原生图标/筛选/排序且不挤占标签栏（仅视觉为图标而非彩色胶囊）。
- **主动更新即时核对推送**：不维护额外的“上次同步基线快照”，避免状态矩阵与三方冲突复杂度。
- **不做边界**：不同步 `types`；不扩展 `Topic` / `Spike`；`cli status` 不拉取/不回写活跃 Change 优先级；不新增顶层 CLI 命令或配置字段；不改 OpenFolio Web schema。

## 风险、不可逆影响与回退路径

- **主动更新遇 Multica 不可达**：为避免本地改完下次 `doc publish` 被远端静默冲掉，已绑定 Change 的 `--urgency` 更新会直接报错中止（可重试），不退化为纯本地修改；未配置或未绑定 Change 保持纯本地更新零回归。
- **历史只读保护**：已 `merged` / `cancelled` 的归档 Change 不执行回写，避免篡改历史档案。
- **循环唤醒防护与回退**：所有 Multica 写操作继续携带 `--no-start`；如需停用，移除 `.spectrail/docs/multica.json` 即可完全关闭同步。

## 待拍板决策 / 关键假设

- 无阻塞决策项；设计评审（`Human review not needed`）已收口并进入实施：
  1. 混合参数（`--title`/`--parent`/`--topic`/`--depends-on` + `--urgency`）或更新前已有脏 `change.json` 时，先更新远端 `priority` 再复用 `syncMulticaEntities` 避免非 `urgency` 字段漏同步。
  2. 分支改挂的远端 CAS 重置推迟至 `beforeCommit` 内 `priority` 写入成功后执行，未提交前失败连同 JSON 与远端分支一并回滚；主动更新错误统一映射为 `CONFIG_ERROR`/`PLATFORM_ERROR`。
