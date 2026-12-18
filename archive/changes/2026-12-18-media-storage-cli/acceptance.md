# 验收记录：CLI 对象存储媒体上传与文档仓防膨胀门禁

- **Draft PR**：https://github.com/iTgo-lyq/open-folio/pull/9
- **目标分支**：`develop`（提交：`92a0b0d`）
- **版本**：`package.json` & `.agents/skills/spec-trail/version.json` 升为 `1.3.0`

## 1. 实际改动范围

- **轻量存储薄边界与零依赖 R2 适配**（`packages/core/src/storage/`、`validation.ts`、`media.ts`、`git.ts`、`schema.ts`、`types.ts`）：
  - 抽象极薄 `MediaStorageAdapter` 接口与单点工厂，集中按 `process.env > <主工作区>/.env.local > <主工作区>/.env` 加载凭据（R2 仅需 `R2_ACCOUNT_ID`、`R2_ACCESS_KEY_ID`、`R2_SECRET_ACCESS_KEY` 3 项，任意 worktree 自动复用主工作区 `.env`）。
  - 零第三方依赖实现 Cloudflare R2 SigV4 签名 + `fetch`（`If-None-Match: "*"` 防覆盖、`Cache-Control: public, no-cache`、公开链接 `Accept-Encoding: identity` 回读校验、`ListObjectsV2` 分页与 XML 反转义）；`.agents/skills/spec-trail/cli.mjs` 仅从 `309 KB` 增至 `357.3 KB`。
  - 对象路径按 `<repo>/<kind-plural>/<YYYY-MM-DD>-<id>/<trail内路径>` 隔离；活跃 Trail 经 `HEAD` 存在性校验 + 创建提交时间推导北京时间日期，防止复用同名 ID 撞旧归档日期。
- **CLI 命令与 `doc publish` 门禁**（`packages/cli/src/commands/media.ts`、`doc.ts`、`help.ts`、`packages/core/src/publish.ts`）：
  - 新增 `cli media upload|update|list|info`（批量预校验、`--rm` 仅成功删除、`completedSteps` 保留）。
  - `cli doc publish` 新增 `--allow-media` 与二进制媒体门禁（提交前检查待提交改动及 `${remoteRef}...HEAD` 未推送提交；经 `HEAD` blob SHA-1 比对自动豁免 `spike/topic archive`、`cancel --mode keep` 等纯目录移动；放行 `.svg`/`.html` 及删除操作；凭据缺失时强制要求 Agent 先向用户确认）。
- **Web 兼容、仓库接入、Specs 与 Skill 同步**：
  - `apps/web/src/server/schema.ts` 与 `apps/web/src/lib/model.ts` 兼容可选 `mediaStorage`（透传非空 `provider` 对象）。
  - `cli status`：仅当仓库配置了 `mediaStorage` 时，按需输出媒体存储开启提示与外链优先指引（`workflow.mediaStorage` 同步暴露于 `--json`）。
  - 同步 `.spectrail/workflow.json`、`.env.example`、`AGENTS.md`、`docs/project/specs/spec-trail/`（含 39 组逐字 `--help` 契约）、`skills/spec-trail/SKILL.md` & `SKILL.zh.md`，并重建 `.agents/skills/spec-trail/`。
  - **Skill Token 变化（`gpt-tokenizer` / `o200k_base`）**：
    - `skills/spec-trail/SKILL.md`：`2555 -> 2569`（`+14` tokens）
    - `skills/spec-trail/SKILL.zh.md`：`3164 -> 3179`（`+15` tokens）

## 2. 自动化与真实环境验证证据

- **类型检查与全量测试**：
  - `pnpm typecheck`：全仓 5 个包（`core` / `cli` / `plugin` / `ui` / `web`）全部通过。
  - `pnpm test`（含 `pnpm build:skill`）：`40/40` Core/CLI/Plugin 测试通过（含新增基于本地 `node:http` S3/公开回读 stub server 的 `packages/cli/test/media.test.mjs` 与 39 组 `--help` 逐字契约校验）+ `11/11` `apps/web` 测试通过（含 `parseWorkflowV2` 放行 `mediaStorage` 回归）。
- **真实 Cloudflare R2 端到端实测**（在无 `.env` 的独立 worktree 中自动读取主工作区 `/home/tiger/workspace/open-folio/.env`）：
  1. 放入测试图片 `.spectrail/docs/changes/media-storage-cli/assets/r2-verify.png` 并运行 `cli doc publish` → 准确拦截（`GATE_FAILED`）并输出可执行 `cli media upload ... --rm` 建议命令。
  2. `cli media upload ... --rm` → 成功上传至 `https://pub-cc623a99ce8e4606a3491cc2d4b4436c.r2.dev/open-folio/changes/2026-12-18-media-storage-cli/assets/r2-verify.png`（70 B），公网回读字节校验通过并自动删除本地文件。
  3. 重复 `cli media upload` 同路径 → 真实 R2 返回 HTTP 412，CLI 报 `ALREADY_EXISTS` 并引导使用 `cli media update`。
  4. `cli media info`（传已删除本地路径词法映射）与 `cli media list` → 准确返回对象元数据、ETag 与列表。
  5. `cli media update ... --rm`（写入不同字节 PNG）→ 成功覆盖并立即通过公网新字节回读校验（验证 `Cache-Control: public, no-cache` 生效）。

## 3. 独立白盒 Code Review 结论

- **第 1 轮（独立子 Agent，初审 `No-Go`）**：检出 2 项 P1（`CR-001` 分叉文档仓两段 diff 误拦、`CR-002` 响应体超时分类/未使用 body 释放/`completedSteps` 丢失）、2 项 P2（`CR-003` 路径遍历 fallback、`CR-004` 活跃/归档 scope 消歧）、2 项 P3（`CR-005` `.env` 读取错误吞并、`CR-006` 特殊字符路径未引号转义）。
- **第 2 轮（独立子 Agent，复审 `Go`）**：全部 6 项修复及新增回归测试已核验闭环，无新引入回归。

## 4. 遗留与上线注意事项

- 合入 `develop` 后，因本次同步修改了 `apps/web/src/server/schema.ts`，须按 `AGENTS.md` 在主工作区快进 `develop` 并执行 `pnpm service:restart` 重启常驻 OpenFolio Web 服务。
- 本机主工作区 `/home/tiger/workspace/open-folio/.env` 已迁入 3 项 `R2_*` 凭据（`chmod 600`，Git 忽略）。
