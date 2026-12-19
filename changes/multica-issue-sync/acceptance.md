# 验收结论：Multica 任务状态自动流转与协作同步

## 交付范围摘要

- **文档仓配置与 Schema**：新增 `.spectrail/docs/multica.json` 校验与 `multica` 白名单 scope（三类对象 `topic` / `change` / `spike` 项目 ID 强制互不相同）；扩展 `topic.json` / `change.json` / `spike.json` 可选 `multica: { id, identifier, url }` 引用。
- **核心同步引擎（`packages/core/src/multica/`）**：实现 `config.ts` / `client.ts` / `description.ts` / `sync.ts`，覆盖跨项目父子挂靠、`dependsOn` ↔ `blocked-by` 差集（保留人工外部 blocker）、TipTap 兼容受管区块（`## SpecTrail` … `*Managed by SpecTrail*`）、可配置文档摘要优先回退、`issue metadata` 驱动的 `acceptance.html` `!file` 附件幂等上传与相对路径资源提示、单/多 PR 关联（Topic 建单 `--pr-auto-complete off`）、`cancel --mode delete` 删单（含同名归档 ID 未发布草稿防误删保护）及全链路非阻塞降级。
- **CLI 生命周期接入（零新增顶层命令）**：通过 `publishDocScopes` 的 `beforeCommit` 合并写回单次提交，接入 `doc publish`、`change stage`（已绑定 `substage` 走单次 `issue status --no-start` 快路径）、`change archive`、`change rename`、`change/topic cancel --mode delete`、`spike start` 与 `status`（PR 合入只读翻 `done`）。
- **OpenFolio Web 与文档**：同步放行 Web 端三类严格 Zod Schema，在 Trail 详情页头部渲染可新标签跳转的 Multica Issue 徽章（Topic / Change / Spike 与分享视图共享）；更新 `skills-src/spec-trail/references/setup.{md,zh.md}`、`SKILL.{md,zh.md}`、`docs/project/specs/` 并重建 `.agents/skills/`。

## Token 变化报告（`o200k_base`）

- `skills-src/spec-trail/SKILL.md`：EN `2667 -> 2709`（`+42`），ZH `3282 -> 3334`（`+52`）
- `skills-src/spec-trail/references/setup.md`：EN `923 -> 1847`（`+924`），ZH `1073 -> 2084`（`+1011`）
- `spec-trail` 分发包总计：`4321 -> 5287`（`+966` tokens，主要位于按需加载的 `references/setup.md`）；`.agents/skills/spec-trail/cli.mjs`：`405.7 KB -> 464.0 KB`（零新增第三方依赖）。

## 白盒代码审查结论

- **结论**：**Go**（初审发现 1 项 P0、2 项 P1、3 项 P2，均已修复并经独立复审 `verification` 核验通过、无回归）。
- **已闭环关键修复**：
  - `CR-001`（P0）：未发布草稿复用历史归档 ID 走 `cancel --mode delete` 时禁止属性兜底删单；属性兜底查重与 `status` 合入同步均排除已认领 ID 并在多匹配时告警中止。
  - `CR-002`（P1）：`doc publish` 按所属 Trail 状态 JSON 存在性推导同步目标，确保仅删除 `acceptance.html` / `summary.md` 时仍触发同步并清理过时卡片。
  - `CR-003`（P1）：拓扑排序 `visited` 改按 `relDir` 去重，归档查找改为最新优先。
  - `CR-004` ~ `CR-006`（P2）：`acceptance.html` 卡片提取兼容相对路径与外部 URL、禁用父对象类型时不清空远端手动 parent、受管区块正则兼容 `\r\n`；并保留更新响应缺省时的 `description_revision`/`metadata`。

## 黑盒端到端自验结论

- **结论**：**有条件通过（Conditionally Accepted）** — 详见交互式验收报告 [acceptance.html](./acceptance.html)。
- **统计（13 项检查）**：失败 `0` | 需人工 `1` | 降级验证 `1`（`AC-7`：测试空间未绑定 GitHub 仓库，Topic 多 PR 幂等关联由真实 `multica 0.1.44` + 本地 Mock HTTP Server 验证） | 通过 `11`（含真实 BOE `folio-test` 测试空间全链路端到端验证 + OpenFolio Web 真实生产构建与 Chrome 2x 截图验证，7 张截图均已上传 R2 外链，文档仓零二进制入库）。
- **真实 BOE `folio-test` 测试空间实测（7 / 7 通过）**：
  - `setup.md` 命令全部零修改执行通过（创建自定义属性 `SpecTrail`、7 个自定义 Change 状态、`SpecTrail Change` 工作流并绑定至 3 个独立项目 `SpecTrail Topics` / `SpecTrail Changes` / `SpecTrail Spikes`）。
    - *平台实测备注（非阻断）*：服务端将 `--category backlog/unstarted` 归一化为 `todo`、`started` 归一化为 `in_progress`，并在工作流步骤中自动前置 `todo`、将 `done`/`cancelled` 置于 `execute` 之后（实际顺序：`todo → discuss → discuss_in_progress → execute_in_progress → accept_in_progress → accept → pending_merge → execute → done → cancelled`）。
  - `BOE-1`（`AC-3a`）：自动建单、写入 `SpecTrail` 属性与 `requirement.md` 兜底正文，单次提交回写 `change.json`，文档仓干净、0 告警。
  - `BOE-2`（`AC-3b`）：预先在 BOE 建好 `discuss` 状态同属性 Issue，再次 `doc publish` 精准命中绑定、保留人工正文、零重复建单。
  - `BOE-3`（`AC-4`）：受管区块外人工前后缀文字与自定义 `metadata` 在 `summary.md` 切换覆盖时原样保留，`description_revision` 正常递增，`acceptance.md` 未被同步进描述。
  - `BOE-4`（`AC-5`）：三类对象跨项目父子挂靠（`Topic ← 父 Change ← 子 Change ← Spike`、`Topic ← Spike`、独立 `Spike`）、`blocked_by` 增删、`change rename` 更新属性及 Spike 归档（`settled -> done` / `dropped -> cancelled`）均通过。
  - `BOE-5`（`AC-6`）：7 步阶段 / `substage: agent` 状态流转（`discuss_in_progress → execute_in_progress → execute → accept_in_progress → accept → pending_merge → done`）全部带 `--no-start` 执行通过、无误触发运行；关联未同步 GitHub 仓库的 PR 时非阻塞降级告警（退出码 0）。
  - `BOE-6`（`AC-8`）：`!file[acceptance.html](...)` 在真实服务端原位改写为附件卡片并持久化 `spectrail_acceptance_sha` / `spectrail_acceptance_card`；连续 4 次发布实测为：首次上传 → 无改动保留同一附件 UUID（0 重传）→ 修改后含相对路径告警并原位替换新卡片 → 删除 `acceptance.html` 后清理卡片与小节。
  - `BOE-7`（`AC-9` + 同名 ID 复用保护）：`cancel --mode keep` 翻 `cancelled`、`cancel --mode delete` 彻底删单，复用历史已合入 ID 的未发布草稿 `cancel --mode delete` 未误删历史 `done` Issue。
  - 验收完成后已清理测试空间中全部 11 条临时测试 Issue（3 个测试项目剩余 Issue 数：`0`），保留 `SpecTrail` 属性、工作流与 3 个独立项目。
- **复验已修复缺陷**：
  - `AC-3`：真实 `multica 0.1.44` 不带 `--include-closed` 会过滤 `backlog` 分类，修复为统一带 `--include-closed` 并在客户端过滤 `closed`/`cancelled`，复验 `discuss` 既有单 100% 命中无重复建单。
  - `AC-8`：附件占位符修正为 `!file[acceptance.html](<absPath>)` 且卡片提取支持相对路径 `/api/attachments/...` 及外部 URL，实测真实 BOE 往返幂等通过。

## 待人工确认项与残余风险

- **待人工确认（`HR-1`，约 5 分钟）**：CLI 与接口侧已在真实 BOE `folio-test` 全量通过；仅剩 Multica Web UI 浏览器内 SSO 视觉抽检：
  1. 在 Multica Web UI 中编辑受管区块外正文保存后，再次执行 `doc publish` 验证浏览器端 TipTap 往返不破坏人工内容；
  2. 点击上传后的 `acceptance.html` 文件卡片，确认 `<iframe srcDoc>` 预览正常渲染。
- **残余风险（低）**：
  - `publishDocScopes` 持有 `.spectrail/docs/.git/spectrail.lock` 期间同步调用 `multica` CLI（单次超时 15s），若远端极慢可能导致同机并发 SpecTrail 写命令触发可重试的 5s `LOCK_TIMEOUT`。
  - `change cancel --mode delete` Path A 若文档删除已发布但远端空分支 CAS 清理异常抛出，对应 Multica Issue 需人工清理。
  - `folio-test` 工作区暂未连接 GitHub 仓库，线上 PR 自动关联与合入触发未在该测试空间直连验证（已在本地 Mock HTTP Server 配合真实 `multica 0.1.44` 通过）。
