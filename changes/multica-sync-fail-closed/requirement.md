# 需求草案：开启 Multica 协作时先同步且失败阻断后续操作

## 目标与背景

当文档仓启用 Multica 协作（存在 `.spectrail/docs/multica.json`）时，当前 CLI 同步实现多为“最佳努力（best-effort）+ 告警降级”，且部分命令在改动文档仓、代码分支或 PR 状态之后才尝试同步或删单。一旦 Multica 不可达、配置损坏或接口失败，会出现文档仓/代码仓状态已变更而 Multica 看板失步的问题。

目标：在开启 Multica 协作的情况下，执行顺序上优先尝试 Multica 同步；若同步失败，明确拒绝并中止后续操作，避免继续提交/推送文档仓或产生其他远端副作用。

## 待确认范围与边界（澄清中）

1. **失败阻断粒度**：哪些 Multica 异常需要硬阻断（如配置损坏、CLI 缺失/未登录、核心建单/改状态/改描述/删单、以及 PR 关联/标签/附件 metadata/绑定属性等子步骤），以及“非接口故障的业务提示”（如父项/依赖尚未同步、本地相对路径提示）如何处理。
2. **`cli status` 自动标 `merged` 行为**：在 `cli status` 检测到 PR 已合入时，改为先同步 Multica 再提交文档仓；若 Multica 同步失败，是仅阻止该条 Change 翻 `merged`（保留 `status` 正常渲染并输出阻断提示），还是整条 `cli status` 报错退出。
3. **执行顺序前置范围**：除 `doc publish`、`change stage`、`change archive` 已有提交前同步外，对 `change cancel --mode delete`、`topic cancel --mode delete`、`change stage`（解归档退回草稿）、`change rename`、`spike start`、`change update --urgency` 等存在其他远端副作用（建/删分支、建 worktree、改 PR 草稿态）的命令，统一调整为先完成 Multica 同步再执行后续副作用。
4. **是否需要纳入 Topic**：近期已有多次 Multica 协作相关 Change，待确认是否新建 Topic 聚合或保持独立 Change。
