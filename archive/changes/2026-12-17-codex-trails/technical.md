# 宿主适配

沿用 esbuild，将两种宿主的 MCP 注册分开，共享现有快照、TrailItem、CLI 执行与错误解析、页面模板和浏览器代码。Antigravity 保留现有命令、输出目录、元数据及 Hook。Codex 独立输出可由本地 marketplace 发现的插件和 stdio 配置，支持独立 MCP 注册验证。入口定位自身资源，不将进程 cwd 固定为插件目录。不读取或写入 Antigravity 的缓存和会话。

Codex 使用当前进程工作目录向上定位最近的 SpecTrail，遇到无配置的 Git 根即停。工具不接收工作区路径，不通过没有定位信息的会话猜测仓库。非 SpecTrail 面板提示、搜索为空。工作区取决于每个线程的 stdio cwd，安装产物需用真实 app-server 分两个目录验证这一前提。

## 引用

按 [OpenAI MCP Extensions](https://github.com/openai/mcp-extensions/blob/main/docs/spec.md#composer-at-mentions) 声明 capabilities.extensions["openai/mentions"]，searchTool 为 search_trails，接收 {query: string}，返回 content: [] 和 structuredContent.items 的 resource_link 数组。保持 query 字符串契约，忽略其内容，直接将当前快照按原顺序映射为全部候选。空串、空白、任意输入结果一致。searchHint 提示“任务（任输一字列出全部）”，Tab、空输入是否发起请求以及候选展示由宿主控制。每次读取本地快照，不联网。资源名标明类型、ID、标题和阶段，描述给出相对位置。自定义 spectrail:// URI 含工作区摘要、类型、分组和任务身份，读取时只在当前工作区快照中按生成的 URI 精确匹配，返回精简文本。禁止从传入 URI 拼接文件路径，过期引用明确报错。

## Thread 面板

按 [Thread entrypoint](https://github.com/openai/mcp-extensions/blob/main/docs/spec.md#thread-entrypoint) 注册 open_trails_pane 的 _meta["openai/ui"].entrypoints 为 [{type:"thread"}]，关联 ui://spectrail/pane.html。只对 App 提供面板和 sync_trails，后者在当前工作区调用本仓库 status --json（可能同步写回文档仓，不能标为只读）。复用客户端初次、手动、可见刷新和防并发逻辑。客户端按宿主能力发送 ui/message 或 ui/update-model-context，文本块通过 openai/title 标题标注。没有服务端工具能力时标明仅本地快照。两入口互不依赖。无新持久化协议，移除 Codex 注册即可回退。

协议和 [插件分发说明](https://developers.openai.com/plugins/build/plugins) 查阅于 2026-12-16。SSH 客户端实际菜单展示和交互需独立实机验收。

## 审查收敛

- 工作区摘要与实际 Trail 相对目录共同区分同 ID、不同归档日期的记录。Codex 行键包含真实目录。旧链接失效后不可按 ID 猜测其他记录。
- 普通项目的同步保持空参数，不碰预取文件。缺失 CLI、离线、工具返回 isError 或没有结构化结果时保留本地数据并显示原因。
- 面板从初始化及 host-context-changed 的 openai/modelContext 恢复单选或清除已被用户移除的引用。真实安装的多线程隔离和客户端通知分别验证。

## 新聊天草稿的项目定位

当前 SSH app-server 上临时线程的 cwd 是主目录，projectId 为空，没有声明 MCP roots。真实项目线程仍通过独立 cwd 工作。面板仅在主目录无工作区时启用草稿处理。若宿主声明 roots 并返回一个明确本地项目根，可识别相符的已信任项目并只读预览。否则返回 unbound，不猜项目。非主目录的未接入项目保持 not_spectrail。

只在草稿面板读取 CODEX_HOME（默认 ~/.codex）下 config.toml 的 projects。用 smol-toml 解析，不复制凭据或回传原始配置、异常。仅列出绝对、明确 trusted、真实路径与信任路径一致且根下有 .spectrail/workflow.json 的项目。禁止遍历工作区、查看其他会话或读取 Antigravity 数据。缺配置或无候选时提示在项目内发首条消息后重开面板。用既有工作区摘要作为 previewId，复用项目选择按钮和现有同步工具。只接受可选 previewId，拒绝 workspacePath。每次请求重新查验受信清单，失效时重选。任何草稿请求均不运行项目 CLI。

草稿中点选后面板显示项目名及本地快照，可刷新和重选。选中 ID 仅保存在当前面板，服务器不记忆。保留显式附加和发送操作，检查指令带项目路径并要求确认工作区。切换时清理该面板自己的附加，避免遗留。真实项目线程优先自身工作区，不允许预览参数切换仓库。@ 动态引用仍只使用真实线程 cwd，不为全局草稿共享选择。

open_trails_pane 仍为空参。仅 sync_trails 接受可选 previewId。显式 ID 失效只返回 unbound 和重选列表。预览行键采用所选项目的摘要。只接受宿主声明的唯一明确匹配受信清单的本地根。向 stdio 传递 CODEX_HOME 变量名，避免读取其他配置。切换及失效时等待清理本面板附加，禁用并发操作。没有 serverTools 时只引导先发消息。

## 共享线程引用范围（第 5 项）

服务端输入框和资源读取使用同一套来源判断。已有 SpecTrail 工作区仅允许自身，普通非主目录没有仓库时返回空。仅进程位于主目录且无项目时复用草稿的受信根清单，若有可确认的唯一受信 MCP 根则限于该项目，否则按用户选择列出全部受信项目；不读取面板临时选择，不记忆上次对话。名称带项目名，重名项目用完整路径区分。跨项目仍然活跃 Change 优先，保持输入无关的确定顺序。无额外 CLI、网络或写入。

保持 spectrail://trails/{workspace}/{group}/{kind}/{directory} 不变。搜索时以各个项目自己的摘要生成链接。读取时从当前允许范围里按摘要找项目，仅加载对应快照，精确匹配完整链接；过期、撤销信任或伪造路径均拒绝。资源内容继续带工作区绝对路径和 Trail 相对路径。不允许普通项目线程读取其他项目。

对声明 MCP roots 的客户端收窄范围。无 roots 能力或成功返回空根时才聚合；唯一受信根只允许该根，多根、无效或不受信的根、请求失败均不给出候选，读取引用同样处理。撤销信任后不得退回其他项目。侧栏选仓逻辑保持独立。

## 无项目范围的两个入口（第 6、7 项，覆盖第 3、4 项的过滤和选仓规则）

沿用工作区识别和受信边界。普通项目线程仅显示自身，明确未接入的目录保持未接入。仅在无项目的主目录共享线程且无 roots 能力或成功返回空根时直接汇总已信任的 SpecTrail 项目。宿主的唯一受信根只展示该项目，多根、无效、不可读或撤信的根均不扩展范围。每次查询、读取引用、打开或刷新面板重新核验，不读项目级参数或上次选择。

两个入口复用项目清单、同名区分和本地条目读取。按项目根目录名做 query.trim().toLowerCase() 子串匹配，不匹配任务标题或路径；若匹配的项目没有候选或查询为空，返回当前允许范围内全部候选。使用原有全局顺序、项目标签及 URI，读取资源时不依赖查询。更新 searchHint。

共享侧栏不保存选择，open_trails_pane 和 sync_trails 均严格空参。移除仅用于旧版选仓的 previewId。按项目顺序生成扁平 items，每行保留本项目 URI、来源标签 projectLabel（同名用绝对路径）、带路径校验的检查指令和附加标题。客户端在不同来源开始处渲染转义的非折叠标题，使用原有行操作。无范围时 preview 的 workspacePath 和 workspaceName 均为空，顶部标出全部项目及本地快照；明确单根时保留预览路径。无可用范围或无受信项目时提示，无任务时展示空态。可见及手动刷新只重读快照，撤信或任务消失时清除失效附加。不影响 Antigravity 选仓和正常项目线程 CLI 同步。

安装按 SSH 实测边界处理。撤销 open-folio 试装的本地配置、市场、插件和缓存，保留原文件以备安装失败恢复。安装审查通过的新构建到用户级本地市场，核对主目录及项目线程。无需新配置、端口、环境变量或持久化数据。
