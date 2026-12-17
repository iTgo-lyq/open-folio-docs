# Codex App SSH 中选择 SpecTrail

在 Codex 桌面端的 SSH 项目里，用输入框动态 @ 引用取代 Antigravity 的内联卡片，同时保留每个对话独立打开的侧面板。用户已选择这两个入口。Codex 不提供 /trails、内联工具、文档预览或额外服务。Antigravity 的两入口、绑定、预取及原有安装方式继续工作。

- 在当前项目中选择 SpecTrail，根据桌面端验收反馈，任意查询均列出本地进行中的 Change、Topic、Spike 与归档待合入 Change，活跃 Change 优先。无需匹配关键词。选中结果能指代精确工作区和任务。输入阶段不运行 CLI、不发消息。
- 从会话面板空参打开，先给本地快照，再同步该仓库的 CLI。支持手动和重新可见时刷新、确认现状、检查合入、单选附加及取消。宿主未提供某个 UI 能力时隐藏对应操作。同步报错时说明原因并保留快照。
- 目录从 SSH 线程定位。两个 worktree 同名任务互不串用。非 SpecTrail 项目不退回插件所在仓库，禁止扫描常用目录或借用 Antigravity 会话。
- 验收需区分 stdio、app-server 和桌面真实交互。开发机已验证 app-server 可从线程工作目录启动外部 MCP 及读取 HTML，未证实具体桌面版本对 SSH 的两个原生入口均可见。
