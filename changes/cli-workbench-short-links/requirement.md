# CLI 默认输出工作台短链并支持离线回退与显式只读分享

## 目标与背景

当前 SpecTrail CLI（`cli share link` 及 `change create/rename`、`topic create`、`spike start`、`status [id]`、Multica 同步等附带出口）默认仅离线拼装匿名只读分享长链（`/share?repository=...`）。日常研发与协作中，打开链接进入完整登录工作台（便于查看仓库 Specs、其他 Trails、原型与管理操作）更符合主流诉求，且长查询参数不易阅读和粘贴。

目标：
- CLI 默认生成**工作台短链**，在 Web 端打开后自动重定向恢复为标准工作台地址（`/?repo=...&m=trails&trail=...`）。
- 离线或无法连接 OpenFolio 服务时，平滑回退为离线直接拼装的长链。
- 仅在显式附加额外参数时输出**只读分享**链接。

## 待澄清边界

- 工作台短链的生成机制、权限与安全边界（无认证短链创建 vs 离线无状态路径，以及未登录/无权打开时的行为）。
- 覆盖的 CLI 出口范围（特别是 Multica 同步与 Agent 文本链接的处理）。
- 只读分享的参数形式与 `cli share link` 命令契约。
