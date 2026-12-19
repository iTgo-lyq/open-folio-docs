# 验收结论：Multica 任务状态自动流转与协作同步

## 交付范围摘要

- **文档仓配置与 Schema**：新增 `.spectrail/docs/multica.json` 校验与 `multica` 白名单 scope（三类对象 `topic` / `change` / `spike` 项目 ID 强制互不相同；`projects.change` 支持可选 `agentLabelId` / `blockedLabelId` 原生看板标签 UUID，两项不可相同）；扩展 `topic.json` / `change.json` / `spike.json` 可选 `multica: { id, identifier, url }` 引用。
- **核心同步引擎（`packages/core/src/multica/`）**：实现 `config.ts` / `client.ts` / `description.ts` / `sync.ts`，覆盖跨项目父子挂靠、`dependsOn` ↔ `blocked-by` 差集（保留人工外部 blocker）、4 个自定义 Change 状态（`discuss` / `execute` / `accept` / `pending_merge`）加内置 `done`/`cancelled`、`Agent Working`（`substage: "agent"`）与 `疑似阻塞`（`active/execute` 非 `agent`）原生看板标签自动同步（不触碰人工标签）、TipTap 兼容受管区块（`## SpecTrail` … `*Managed by SpecTrail*`）、可配置文档摘要优先回退、`issue metadata` 驱动的 `acceptance.html` `!file` 附件幂等上传与相对路径资源提示、单/多 PR 关联（Topic 建单 `--pr-auto-complete off`）、`cancel --mode delete` 删单（含同名归档 ID 未发布草稿防误删保护）及全链路非阻塞降级。
- **CLI 生命周期接入（零新增顶层命令）**：通过 `publishDocScopes` 的 `beforeCommit` 合并写回单次提交，接入 `doc publish`、`change stage`（已绑定 `substage` 走轻量 `get` + 按需 `status --no-start` / `label add|remove` 快路径）、`change archive`、`change rename`、`change/topic cancel --mode delete`、`spike start` 与 `status`（PR 合入只读翻 `done` 并清理受管标签）。
- **OpenFolio Web 与文档**：同步放行 Web 端三类严格 Zod Schema，在 Trail 详情页头部渲染可新标签跳转的 Multica Issue 徽章（Topic / Change / Spike 与分享视图共享）；更新 `skills-src/spec-trail/references/setup.{md,zh.md}`（使用 `workflow create` 内联 `new_status` 保持内置 `Default` 工作流不被修改）、`SKILL.{md,zh.md}`、`docs/project/specs/` 并重建 `.agents/skills/`。

## Token 变化报告（`o200k_base`）

- `skills-src/spec-trail/SKILL.md`：EN `2667 -> 2709`（`+42`），ZH `3282 -> 3334`（`+52`）
- `skills-src/spec-trail/references/setup.md`：EN `923 -> 1930`（`+1007`），ZH `1073 -> 2221`（`+1148`）
  - *（相对上版 `5c9206e` 的标签精简调整：EN `1957 -> 1930` `-27`，ZH `2227 -> 2221` `-6`）*
- `spec-trail` 分发包总计：`4321 -> 5370`（`+1049` tokens，主要位于按需加载的 `references/setup.md`）；`.agents/skills/spec-trail/cli.mjs`：`405.7 KB -> 468.1 KB`（零新增第三方依赖）。

## 白盒代码审查结论

- **结论**：**Go**（初审发现 1 项 P0、2 项 P1、3 项 P2，均已修复；验收期改为原生看板标签方案后的 `verification` 复审同样为 **Go**，零缺陷、零回归）。
- **已闭环关键修复**：
  - `CR-001`（P0）：未发布草稿复用历史归档 ID 走 `cancel --mode delete` 时禁止属性兜底删单；属性兜底查重与 `status` 合入同步均排除已认领 ID 并在多匹配时告警中止。
  - `CR-002`（P1）：`doc publish` 按所属 Trail 状态 JSON 存在性推导同步目标，确保仅删除 `acceptance.html` / `summary.md` 时仍触发同步并清理过时卡片。
  - `CR-003`（P1）：拓扑排序 `visited` 改按 `relDir` 去重，归档查找改为最新优先。
  - `CR-004` ~ `CR-006`（P2）：`acceptance.html` 卡片提取兼容相对路径与外部 URL、禁用父对象类型时不清空远端手动 parent、受管区块正则兼容 `\r\n`；并保留更新响应缺省时的 `description_revision`/`metadata`。

## 黑盒端到端自验结论

- **结论**：**有条件通过（Conditionally Accepted）** — 详见交互式验收报告 [acceptance.html](./acceptance.html)。
- **统计（13 项检查）**：失败 `0` | 需人工 `1` | 降级验证 `1`（`AC-7`：测试空间未绑定 GitHub 仓库，Topic 多 PR 幂等关联由真实 `multica 0.1.44` + 本地 Mock HTTP Server 验证） | 通过 `11`（含真实 BOE `folio-test` 测试空间全链路端到端验证 + OpenFolio Web 真实生产构建与 Chrome 2x 截图验证，7 张截图均已上传 R2 外链，文档仓零二进制入库）。
- **真实 BOE `folio-test` 测试空间复验与持久化展示示例（已保留供人工抽检）**：
  - **工作流与标签就绪**：
    - `Default` 工作流已恢复为原始 7 个内置状态（`backlog → todo → in_progress → in_review → blocked → done → cancelled`），不再受污染；
    - `SpecTrail Change` 工作流精简为 4 个中文自定义状态（`discuss` 讨论中 / `execute` 开发中 / `accept` 待人工验收 / `pending_merge` 待合入 PR）+ 内置 `done`/`cancelled`（3 个旧 `*_in_progress` 状态已归档）；
    - 已创建 2 个原生看板标签：`Agent Working`（`#8b5cf6`）与 `疑似阻塞`（`#ef4444`）。
  - **已持久保留的 7 条跨项目展示示例**（经 `multica issue get --output json` 逐项核验通过）：
    - `FOLI-30`（`SpecTrail Topics`）：`in_progress`，无标签；
    - `FOLI-32`（`SpecTrail Changes`）：`discuss`，无标签，parent → `FOLI-30`；
    - `FOLI-33`（`SpecTrail Changes`）：`execute`，标签 `Agent Working`，parent → `FOLI-30`；
    - `FOLI-34`（`SpecTrail Changes`）：`execute`，标签 `疑似阻塞`，parent → `FOLI-33`，`blocked_by: ["FOLI-32"]`；
    - `FOLI-31`（`SpecTrail Changes`）：`accept`，无标签，parent → `FOLI-30`，已验证人工前置备注保留、`!file[acceptance.html]` 附件卡片与 `metadata.spectrail_acceptance_sha` 落盘；
    - `FOLI-35`（`SpecTrail Changes`）：`pending_merge`，无标签，parent → `FOLI-30`；
    - `FOLI-36`（`SpecTrail Spikes`）：`in_progress`，无标签，parent → `FOLI-33`。
- **复验已修复缺陷**：
  - `AC-3`：真实 `multica 0.1.44` 不带 `--include-closed` 会过滤 `backlog` 分类，修复为统一带 `--include-closed` 并在客户端过滤 `closed`/`cancelled`。
  - `AC-8`：附件占位符修正为 `!file[acceptance.html](<absPath>)` 且卡片提取支持相对路径 `/api/attachments/...` 及外部 URL，实测真实 BOE 往返幂等通过。

## 待人工确认项与残余风险

- **待人工确认（`HR-1`，约 5 分钟）**：可直接打开 `folio-test` 看板查看上述 7 条示例（`FOLI-30` ~ `FOLI-36`），顺带抽检：
  1. 在 Multica Web UI 卡片上确认 `Agent Working` / `疑似阻塞` 标签展示与工作流列序效果；
  2. 打开 `FOLI-31` 点击 `acceptance.html` 文件卡片确认 `<iframe srcDoc>` 预览正常，并在浏览器内编辑受管区块外正文保存后再次执行 `doc publish` 验证 TipTap 往返不破坏人工内容。
- **残余风险（低）**：
  - `publishDocScopes` 持有 `.spectrail/docs/.git/spectrail.lock` 期间同步调用 `multica` CLI（单次超时 15s），若远端极慢可能导致同机并发 SpecTrail 写命令触发可重试的 5s `LOCK_TIMEOUT`。
  - `change cancel --mode delete` Path A 若文档删除已发布但远端空分支 CAS 清理异常抛出，对应 Multica Issue 需人工清理。
  - `folio-test` 工作区暂未连接 GitHub 仓库，线上 PR 自动关联与合入触发未在该测试空间直连验证（已在本地 Mock HTTP Server 配合真实 `multica 0.1.44` 通过）。
