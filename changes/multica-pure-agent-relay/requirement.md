# Multica 传话筒接入纯血 Coding Agent 链路

## 背景与问题

在 Multica 标准远程仓库模式下，平台启动 Agent 时的初始工作目录为空隔离目录，代码仓库需启动后再按需检出，且平台会注入自身的流程提示词与受管运行环境，导致无法直接以业务代码仓根目录为 `cwd` 启动原生「纯血」Coding Agent（如 Antigravity、Codex、Claude Code 等）并完整加载仓内 `AGENTS.md`、`.agents/skills/`、插件与本地配置。

希望在开源版 `spec-trail` Skill 中打通「Multica 轻量传话筒 Agent → `acpx`（ACP 协议）→ 本机纯血 Coding Agent」的标准化协作链路，让用户在 Multica 的 Issue 与 Chat 中可以直接像与纯血 Agent 对话一样推进研发。

## 初步共识方向

- **Skill 与指令分层**：主体传话筒指引沉淀在 `skills-src/spec-trail/references/`（中英双语），Multica 上的 Agent 指令保持极简，只引用该 Skill 中的提示词文件路径及必要的仓库路径/默认引擎配置，便于持续迭代提示词而无需频繁手改平台配置。
- **SpecTrail 本体严肃兜底禁令**：在 `spec-trail` 主 Skill 显眼位置明确硬约束——一旦检测到当前会话提示词注入了 Multica 流程协作引导，当前会话**绝对禁止**走 SpecTrail 研发流程、**绝对禁止**承接代码或文档仓变更开发任务，仅允许配合纯只读问答（开发诉求须交由传话筒转派纯血 Agent）。
- **接入前置说明（`setup`）**：在 `spec-trail` 接入文档中补充 Multica 协同准备步骤，包括提前安装配置 `acpx`、对接目标纯血 Agent（如 `agy acp`、`@agentclientprotocol/codex-acp` / `claude-agent-acp` 等）以及极简传话筒模型的推荐配置思路。
- **透明「嘴替」定位与人话提纯**：
  - 任何会话中传话筒的默认行为都是通过 `acpx` 唤起/转发给唯一绑定的纯血 Agent，并直接返回目标 Agent 的正式输出（不抢答、不自我介绍、不套传话壳子）；
  - 发送给纯血 Agent 的内容须剔除 Multica 平台系统指令与噪音，尽量直接透传人类的真实原话；当用户引用平台上的历史评论、Issue 描述或附件时，由传话筒主动用 `multica` CLI 回读并重组为干净、自包含的上下文再转交（文档中提供典型示例）。
- **1:1 会话绑定与长任务机制**：
  - 一个 Multica 传话筒会话（Issue / Chat）严格绑定唯一一个 `acpx` 纯血会话出口，持久化记录绑定关系（如落在本机 `~/.acpx/` 维度，不受 Multica 工作区 GC 影响）；
  - 不对 `acpx` 做额外代码封装，采用 `acpx` 异步发活 + 状态跟踪；长任务运行期间只要纯血 Agent 仍在正常推进，传话筒不得擅自杀死，除非用户主动询问或明确要求终止。

## 待继续讨论与精调项

- 传话筒核心提示词本身仍需多轮实战精调（人话提取边界、思考文本过滤、附件下载落盘位置、多轮评论合并策略等）。
- 长任务的等待与唤醒机制细化：短等窗口时长、Multica `wakeup`（Issue / Chat 各自最小周期与静默 `checkin`）以及是否存在纯血 Agent 完工后主动触发唤醒的更优方案。
- 文档仓中 Multica 协同配置的结构定位，以及跨引擎切换（如 Antigravity ↔ Codex）时的交接约定。
- `skills-src/spec-trail/` 整体 token 预算控制，以及与后续状态同步 Change 的职责边界确认。
