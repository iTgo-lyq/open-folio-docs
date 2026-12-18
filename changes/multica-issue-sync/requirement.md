# Multica 任务状态自动流转与协作同步

## 背景与目标

在 SpecTrail v2（`Topic` / `Change` / `Spike` 与 `discuss -> execute <-> accept -> archive` 四阶段模型）下，需要打通 SpecTrail 与开源协作平台 Multica 的双向任务协同能力，使本地或外部纯血 Agent 推进研发时，Multica 看板上的 Issue 状态、需求正文/链接、关联 PR 以及执行期过程评论能自动保持一致。

本 Change 聚焦状态流转与协作 CLI 能力；Multica 传话筒派发纯血 Agent 的链路在独立 Change `multica-pure-agent-relay` 中推进。

## 初步范围与共识方向

- **配置存放于独立文档仓**：相较于代码仓 `.spectrail/workflow.json`，Multica 的工作区、项目、绑定属性、默认智能体等协作配置更适合随流程状态一起存放在独立文档仓（`.spectrail/docs/`），避免污染业务代码仓并在各 worktree 间天然同步。
- **核心协作能力（候选）**：
  - **上下文探测（`context`）**：判断当前项目是否已接入 Multica、识别本地/平台运行环境及底层 `multica` CLI 就绪态，并支持查询指定 Change 绑定的任务链接；未接入时静默跳过。
  - **父 Issue 绑定与状态自动流转**：通过唯一绑定属性关联 Change 与 Multica 父 Issue，在 `cli doc publish`（及必要的 Git 推送检查点）时自动同步阶段状态、描述受管理区块（如摘要/需求与 OpenFolio 分享链接），以及取消（留存/彻底删除）时的联动清理。
  - **PR 关联（`link-mr` / `link-pr`）**：登记或推送交付 PR 后自动将其幂等关联到绑定的 Multica 父 Issue，复用 Multica 工作区原生的 PR 合入状态联动设置。
  - **过程评论与读评论（`comment` / `comments`）**：支持在执行/验收/评审/阻塞/返工等关键节点向绑定任务同步过程进展、隐患留痕与附件，并支持读取平台评论与成员反馈（与平台内已有流程提示词不冲突，失败不阻断交付）。
  - **本地需求交接（`handoff`）**：支持从本地会话按用户确认将新 Change 交接给 Multica 平台智能体。

## 待继续讨论与定稿项

- 文档仓内 Multica 配置文件的精确路径、Schema 校验及多仓库/多站点兼容性。
- SpecTrail v2 新对象与状态的精确映射规则：
  - Change 四阶段（`discuss` / `execute` / `accept` / `archive`）及 `substage: agent`、`merged` 如何映射到 Multica 工作流状态；
  - `Topic`、`Spike` 与父子 Change 是否需要映射或关联 Multica Issue。
- v2 取消强制 `T1/T2` 任务 JSON 后，过程评论（`comment`）的建楼与回复组织方式。
- CLI 架构分层与扩展边界：如何复用 `packages/core` 的平台适配抽象，兼容 GitHub PR 与下游自定义托管平台（如企业内部 MR），并保持 `cli.mjs` 产物精简自包含。
- 与 `multica-pure-agent-relay` 传话筒并存时的防重复评论、防状态冲突策略。
