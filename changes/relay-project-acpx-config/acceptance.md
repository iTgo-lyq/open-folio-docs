# 按项目配置 acpx 验收

独立黑盒验收 10 项全部通过。[运行证据](./acceptance.html)

- 用真实 acpx 0.27.1 和隔离的测试 ACP Agent 验证项目优先、全局回退、缺省 1800 秒、显式 0 和 300 秒、项目 `null`、多项目共用用户级存储。项目设置 `deny-all` 时，Relay 提交消息仍通过 `--approve-all` 批准测试权限请求。
- 用项目 TTL 1 秒验证空闲退出。下一条消息启动了新队列和 Agent 进程，复用同一 acpx 记录和 ACP 会话，跨轮计数从 1 增至 2。
- 无效项目 JSON 在消息入队前失败，Relay 的错误输出沿用已有行为。30 分钟默认值通过实际启动参数验证，空闲计时使用短 TTL。

独立代码审查结论为 Go。审查发现项目 `ttl: null` 的断言需要覆盖全局未设置的情形，补充回归断言后已复核。全仓 `pnpm typecheck` 与 `pnpm test` 通过，共 82 项自动化测试。

`pnpm build:skill` 已更新英文 Setup 和 Relay 分发产物。`pnpm token-report` 的 Setup 英文从 2863 增至 2904（+41），中文从 3327 增至 3401（+74），英文分发增加 41 tokens。
