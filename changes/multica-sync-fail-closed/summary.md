# 一屏决策摘要：开启 Multica 协作时失败阻断与熔断锁机制

## 核心机制

- **全接口 fail-closed**：启用 `.spectrail/docs/multica.json` 后，任意 Multica 配置错误、CLI/接口报错（含标签、PR 关联、绑定属性、metadata、父子依赖查询及多条未认领匹配）均直接抛错中止，不再降级告警继续推进；仅保留“父项/依赖未同步、主仓 PR 未登记、本地相对路径”三类非接口业务提示。
- **按动作分化的执行顺序**：将 `change/topic cancel --mode delete`（先删 Multica 再删 Trail/分支）、`cli status` 自动标 `merged`（文档仓锁内先翻 Multica `done` 再提交 `merged`，失败退出码 `1`）、`change update --urgency`（先同步 Multica 再重置远端分支）调整为 Multica 前置；其余 5 类写命令保留在 `beforeCommit` 事务边界内，失败自动回滚预提交改动。
- **全局熔断锁 + 实测解锁**：任意 Multica 同步失败后，立即在主工作区 `.spectrail/` 下创建锁文件；此后所有 CLI 动作（含任意 worktree 与 `hook pre-push`，仅豁免 `--help`/`version`/`multica verify`）执行前均检查主工作区与当前工作区 `.spectrail/`，存在锁文件即严厉拒绝，且报错文案严辞强调禁止跳过。新增无跳过参数的 `cli multica verify`，仅在校验 `multica.json` 且真实只读探测全部已配置项目通过后才自动删除锁文件。

## 关键权衡与非目标

- **不做一刀切“全动作最前置”**：避免 `change rename` / `spike start` / `change stage` 解归档在本地门禁或分支创建前就产生 Multica 孤单或失去防合入竞态保护。
- **不改 `SKILL.md` 正文加极端防诱导规则**：按确认意见保持 `SKILL.md` 简洁，将严辞防跳过约束集中在 CLI 报错输出，并以无绕过参数的 `cli multica verify` 做硬代码兜底。
- **不扩展本地离线草稿命令与传话筒脚本**：`change create`、`topic create` 等本地草稿命令与 `relay.mjs link-trail` 保持现状；不新建 Multica Topic。

## 风险、不可逆影响与恢复

- **既有行为收紧（破坏性语义变更）**：原本 Multica 不可达时仍可“带告警继续交付”的团队将改为硬阻断，直至环境修复。
- **锁文件防误提交**：统一落盘在主工作区 `.spectrail/`，避免在 Change worktree 中被误 `git add` 带入业务 PR；若人工误把锁文件提交到分支，CI/本地 CLI 检查同样会拦截提醒。
- **恢复路径**：用户修复 `multica` CLI 登录、网络或 `multica.json` 后，执行 `cli multica verify` 实测通过即可自动清锁恢复。

## 待拍板决策 / 关键假设

- 无阻断项；请确认上述需求理解一致后，我将进入技术设计与执行计划阶段（`technical.md` / `plan.md`）。
