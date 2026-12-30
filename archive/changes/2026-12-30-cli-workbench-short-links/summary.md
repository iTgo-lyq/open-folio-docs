# 一屏决策摘要：CLI 默认工作台短链与显式只读分享（技术设计已定稿）

## 核心机制
- **隔离短链存储与无认证建链**：复用 `ShareLinks` 内容寻址存储并新增 `mode: "workbench"`（`/w/<shortId>` 与 `/s/<shortId>` 哈希隔离、互读返回 `404`，100% 兼容旧短链）；新增无认证 `POST /api/cli/links`（仅匹配已跟踪仓库、零外网探活、分层限流+新建令牌桶配额、拒绝 `prototypes` 与非法 `tdoc`）。
- **Web 307 重定向与全状态恢复**：新增 `/w/[id]`、`/open` 与鉴权解析接口 `POST /api/workbench-links/resolve`。已登录且活跃连接命中时直接 HTTP 307 恢复 `/?repo=...&m=trails&trail=...`（并在 `TrailDetail` 加载授权快照后自动 `replaceState` 规范化归档 `trail.key`，零服务端缓存快照泄漏）；未登录先展示 `<AccountLogin />`，等登录后会话恢复完成再自动跳转；命中同账号其他连接引导一键切换；无权或未发现则引导刷新/管理连接，绝不降级只读分享。
- **Core / CLI / Multica / Plugin 全出口统一**：新增统一异步 `resolveOpenfolioLink`（1.5s 短超时、保留子路径前缀、离线/超时/未跟踪静默回退 `/open?...` 或 `/share?...`）；用 `cli link [--share] [--offline]` 取代 `cli share link`；`create`/`rename`/`start`/`status`、Multica 同步与插件点击打开全部默认走工作台短链（插件仅对未升版旧业务仓 CLI 保留回退调用 `cli share link`）。

## 关键取舍与非目标
- **服务端重定向不读未验权快照**：直接按纯规则构造 `trailKey` 重定向，归档回退和 URL 规范化交给工作台加载授权快照后执行，避免绕过权限校验泄露归档元数据。
- **严格工作台权限边界**：`/w/[id]` 未登录时不向页面 HTML 透传服务端目标字段，且永不降级为匿名只读分享。
- **非目标**：不改变已有 `/s/<shortId>` 和 `/share?...` 只读分享行为；禁止无认证签发原型短链；不给 CLI 增加登录态；不将不涉链接的 `syncMulticaChangeMergedReadOnly` 改为异步。

## 风险、不可逆影响与恢复路径
- **破坏性 CLI 变更**：移除 `cli share link` 改为 `cli link`，同步更新 Skill、插件与文档；独立设计评审已全部闭环（`Human review not needed`）。
- **无认证写盘防护**：幂等命中先查盘不耗新建额度，新建文件受单仓 60/min、全局 200/min 令牌桶约束且限定已跟踪仓库，防止磁盘 inode 耗尽。
- **网络与竞态防护**：CLI 在线换短链设 1.5s 超时及批次降级标记；前端登录后等待 `!restoringConnection` 规避单连接自动切换引发的 `409 SESSION_CHANGED` 竞态。

## 待拍板事项 / 关键前提
- 无阻塞决策项，独立设计与计划评审已通过（`Human review not needed`），直接进入隔离工作区（`execute`）按 `T1 -> T2 -> T3 -> T4` 实施。
