# Relay 空闲超时配置

`acpx` 0.27.1 的原生 TTL 默认是 300 秒。项目与全局配置合并后，`acpx config show` 只返回生效值，无法区分显式 `300` 与默认值。因此 Relay 在排队前只检查传入的 `cwd` 下 `.acpxrc.json` 以及 `~/.acpx/config.json` 是否声明 `ttl`。缺失和 `null` 视为未设置，显式 `0` 和 `300` 视为已设置。两处都没有声明时传 `--ttl 1800`，有声明时由 `acpx` 解析生效值及优先级。文件和字段校验仍由 `acpx` 负责，Relay 保留现有失败路径。

排队仍传 `--approve-all`。项目配置示例保留 `defaultPermissions: "approve-all"`，用于会话初始化和原生调用。`sessions ensure`、会话绑定、日志和附件用原有路径与协议。已运行的队列进程在启动时已固定 TTL，升级无需改写磁盘会话状态。Setup 提醒传话筒 `PATH` 需要可解析宿主机的 `acpx`，并使用项目示例明确 TTL 的单位和 `0` 的含义。

构建分发脚本后，用 Relay 现有进程级替身验证默认、全局与项目配置、显式 `0` 和 `300`、`null`、权限参数和多个项目的选择。使用隔离目录和真实 `acpx` 搭配测试 ACP Agent，用短 TTL 验证进程退出及下一轮续接，并检查无效 JSON 在消息入队前失败。保持中英文 Setup 与 Specs 一致，并比较构建前后的 token 数。
