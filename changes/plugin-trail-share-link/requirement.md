# 插件点击 Trail 通过 share link 跳转 OpenFolio 详情页

## 目标与背景

当前 SpecTrail 插件（Antigravity / Codex 统一构建）仅支持查看任务列表、单选 `@ 附加` 与发送「确认现状 / 检查合入」指令，点击 Trail 本身无详情跳转能力。用户希望点击 Trail 后能直接跳转到对应的 OpenFolio 详情页，且插件自身不重复实现文档渲染，优先复用后台 OpenFolio 服务的分享详情页，并通过目标仓库的 `cli share link` 生成跳转链接。

## 初步范围与方案方向（待澄清收敛）

- **链接生成**：点击 Trail 时按需调用目标仓库探测到的 CLI `node <cli> share link --id <trailRef> --kind <kind> --json` 离线生成 `webUrl`（同时兼容活跃 `<id>` 与待合入归档 `YYYY-MM-DD-<id>`，并尊重下游 fork 的 `cliPriority` 与自定义 share 规则）。
- **待确认事项**：
  1. 跳转打开方式：直接通过标准 `ui/open-link` 在外部浏览器打开，还是在 Antigravity 侧栏优先尝试内置 `browserView`（失败再降级外部浏览器）；
  2. 生效视图范围：仅侧边面板，还是同步覆盖 Antigravity 内联卡片与 Codex 线程面板。
