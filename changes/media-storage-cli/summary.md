# 决策摘要：CLI 对象存储媒体上传与文档仓防膨胀门禁

## Core Mechanism
- **配置拆分与 Web 兼容**：`.spectrail/workflow.json` 新增可选 `mediaStorage`（非敏感：`provider` 及 provider 专属字段；内置 `r2` 为 `bucket`、`publicBaseUrl`、可选 `prefix`/`endpoint`）；同步更新 `apps/web` `workflowV2Schema` 放行 `mediaStorage`。主工作区 `.env` 仅留 3 个键（`R2_ACCOUNT_ID`、`R2_ACCESS_KEY_ID`、`R2_SECRET_ACCESS_KEY`），由存储工厂集中加载（`process.env > .env.local > .env`），任意 worktree 自动复用。
- **轻量可替换存储边界**：`packages/core/src/storage/` 保持薄接口 + 单点工厂（无重型注册表，无循环依赖），内置零第三方依赖的 Cloudflare R2 实现（Node 原生 SigV4 + `fetch`）；下游 fork 可直接替换 `storage/` 或连同 `media` 命令重写。
- **CLI 命令（`cli media`）**：新增 `upload`（批量预校验 + `If-None-Match: "*"` 防覆盖 + 公网 `Accept-Encoding: identity` 回读校验 + 可选 `--rm`）、`update`（upsert 覆盖）、`list`（分页列举）、`info`（元数据查询）；对象路径按 `<repo>/<kind-plural>/<YYYY-MM-DD>-<id>/<trail内路径>` 隔离（活跃 Trail 从 `HEAD` 存在性校验 + 文档仓创建提交推导北京时间日期，未提交新建复用 ID 自动取当日不撞旧归档）。
- **`doc publish` 媒体门禁**：仅当配置了 `mediaStorage` 且未传 `--allow-media` 时，在提交前统一检查待提交改动与未推送提交中的二进制图片/视频/音频文件；通过 `HEAD` blob SHA-1 比对自动豁免 `spike/topic archive`、`cancel --mode keep` 等纯目录移动，放行 `.svg`/`.html` 与删除操作。

## Key Trade-offs & Non-Goals
- **不引入 `@aws-sdk/client-s3`**：维持单文件自包含 `.agents/skills/spec-trail/cli.mjs` 精简体积；原生 SigV4 + `fetch` 仅增数 KB。
- **不自动正则替换文档引用**：由 Agent 拿 CLI 输出的「原路径 → 公开 URL」映射精准修改，避免误改正文或代码块。
- **不改状态 JSON Schema**：不往 `change.json` / `topic.json` / `spike.json` 塞时间戳字段；不做对象删除或桶管理。

## Risks, Irreversible Impact & Recovery
- **缺凭据防绕过红线**：配置了 `mediaStorage` 但 `.env` 缺失或不全时，`cli media` 与 `doc publish` 均以明确指引报错并要求 Agent **先向用户确认**（补齐 `.env` 或经用户明确授权再用 `--allow-media`），严禁 Agent 擅自跳过。
- **覆盖更新缓存一致性**：R2 对象使用 `Cache-Control: public, no-cache`，兼顾条件缓存与 `update` 后即时可见。
- **零破坏性回滚 & 服务重启**：未配置 `mediaStorage` 的仓库行为完全不变；因同步修改了 `apps/web` 校验 Schema，合入 `develop` 后须执行 `pnpm service:restart`。

## Decisions Needed / Key Assumptions
- 已完成实施、独立白盒 Code Review 复审（`Go`）、全量测试（40/40 Core/CLI/Plugin + 11/11 Web）及真实 Cloudflare R2 端到端实测，现进入 `accept` 等待人工验收。
- Draft PR：https://github.com/iTgo-lyq/open-folio/pull/9（验收通过后归档并合入 `develop`，随后按 `AGENTS.md` 执行 `pnpm service:restart`）。
