# Relay 空闲超时配置

`acpx` 0.27.1 的原生 TTL 默认是 300 秒。项目与全局配置合并后，`acpx config show` 只返回生效值，无法区分显式 `300` 与默认值。因此 Relay 在排队前只检查传入的 `cwd` 下 `.acpxrc.json` 以及 `~/.acpx/config.json` 是否声明非空 `ttl`。两处都没有声明时传 `--ttl 1800`，有声明时由 `acpx` 解析生效值及优先级。JSON 读取和校验错误沿用 `acpx` 自己的诊断，Relay 不打印配置内容。

排队仍传 `--approve-all`。`sessions ensure`、会话绑定、日志和附件用原有路径与协议。已运行的队列进程在启动时已固定 TTL，升级无需改写磁盘会话状态。Setup 提醒传话筒 `PATH` 需要可解析宿主机的 `acpx`，并使用项目示例明确 TTL 的单位和 `0` 的含义。

构建分发脚本后，用 Relay 现有进程级替身验证默认、全局与项目配置、显式 `0`、权限参数和多个项目的选择。使用隔离目录和真实 `acpx` 搭配测试 ACP Agent，用短 TTL 验证进程退出及下一轮续接。保留中英文 Setup 与对应 Specs 一致，并比较构建前后的 token 数。
