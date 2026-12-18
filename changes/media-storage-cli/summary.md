# 决策摘要：CLI 对象存储媒体上传与文档仓防膨胀门禁

## Core Mechanism
- **配置拆分**：`.spectrail/workflow.json` 新增可选 `mediaStorage`（非敏感：`provider`、`bucket`、`publicBaseUrl`、可选 `prefix`）；主工作区 `.env` 仅保留 3 个键（`R2_ACCOUNT_ID`、`R2_ACCESS_KEY_ID`、`R2_SECRET_ACCESS_KEY`），任意 worktree 自动向上读取主工作区 `.env`（`process.env > .env.local > .env`）。
- **可扩展存储适配层**：在 `packages/core/src/storage/` 建立 `MediaStorageAdapter` 接口与注册表（同 PR `platform/` 模式），内置零第三方依赖的 Cloudflare R2 实现（Node 原生 SigV4 + `fetch`），下游 fork 可直接替换为内部对象存储。
- **CLI 命令（`cli media`）**：新增 `upload`（默认防覆盖 + 公网校验 + 可选 `--rm` 删本地源文件）、`update`（显式覆盖）、`list`、`info`，对象路径自动按 `<repo>/<kind-plural>/<YYYY-MM-DD>-<id>/<trail内路径>` 隔离（日期取自文档仓 Git 历史中该 Trail 首次创建提交的北京时间日期）。
- **`doc publish` 媒体门禁**：仅当配置了 `mediaStorage` 时，拦截本次新增/修改的二进制图片/视频/音频文件（放行 `.svg`/`.html` 及删除操作），提示改用 `cli media upload` 并替换引用，支持 `--allow-media` 显式跳过。

## Key Trade-offs & Non-Goals
- **不引入 `@aws-sdk/client-s3`**：避免单文件自包含 `cli.mjs` 从 ~309 KB 膨胀到数 MB；原生 SigV4 + `fetch` 仅增约几 KB。
- **不自动正则替换文档引用**：由 Agent 拿 CLI 输出的「原路径 → 公开 URL」映射精准修改，避免误改正文或代码块。
- **不改状态 JSON Schema**：不往 `change.json` / `topic.json` / `spike.json` 塞时间戳字段；不做对象删除/桶管理。

## Risks, Irreversible Impact & Recovery
- **缺凭据防绕过红线**：配置了 `mediaStorage` 但 `.env` 缺失或不全时，无论 `cli media` 还是 `doc publish` 均强制报错并明确要求 Agent **先向用户确认**（补齐 `.env` 或经用户明确授权再用 `--allow-media`），严禁 Agent 擅自跳过。
- **覆盖更新缓存一致性**：对象上传使用合理缓存头（不用 1 年 `immutable`），避免 `cli media update` 后公网持续命中旧缓存。
- **零破坏性回滚**：未配置 `mediaStorage` 的仓库行为完全不变；本仓库若需临时回退仅移除 `workflow.json` 中 `mediaStorage` 字段即可。

## Decisions Needed / Key Assumptions
- 需求与边界已全部对齐，请确认以上一屏摘要无误；确认后立即进入技术设计（`technical.md` + `plan.md`）并 `handoff` 到独立 worktree 实施。
