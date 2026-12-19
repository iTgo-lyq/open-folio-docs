# 按项目配置 Multica Relay 的 acpx

## 目标

- 将中英文 Setup 的推荐配置移到传话筒 `cwd` 对应的 `.acpxrc.json`，让项目决定 Agent 命令和空闲超时。用户级数据目录继续共享。
- Relay 在项目和用户配置均未显式指定 `ttl` 时，空闲 30 分钟释放进程。保留显式的项目级覆盖和全局回退，包括 `ttl: 0`。Relay 继续固定传入 `--approve-all`。

## 配置约定

- Setup 用项目级 `ttl: 1800` 作示例。Relay 根据传话筒配置的 `agent` 选引擎，项目按需在 `agents` 中定义启动命令。
- 新 TTL 在队列进程启动时读取。升级时已在运行的队列进程沿用启动时的设置。

## 会话恢复实测

- 使用本机 acpx 0.27.1、隔离数据目录和支持 `session/load` 的测试 Agent。将 `ttl` 设为 1 秒，观察到空闲后进程退出。下一条消息启动新进程，沿用原 acpx 记录和 Agent 会话，跨回合计数由 1 增至 2。
- 模拟 Agent 找不到原会话时，acpx 在同一 `acpxRecordId` 下新建了一个 Agent 会话并投递消息。当前 Relay 返回 `completed` 和回复，绑定中的 `acpxSessionId` 仍是旧值，传话筒没有收到上下文已重置的信号。
- 模拟 Agent 明确拒绝恢复时，Relay 返回 `failed` 和原始错误。现有传话筒指引仅要求清理 `wakeup` 并报告失败。

## 本次范围

- 用户确认了 30 分钟默认值和固定 `approve-all`。底层会话恢复失败的识别、报告和续接流程延后。Agent 交互式提问仅核对现状。

## 验收要点

- 通过 Relay 发送消息，验证默认 TTL、全局 TTL 回退、项目 TTL 优先、显式 `0` 与固定 `--approve-all`。验证多个项目读取各自的配置并沿用用户级会话数据目录。
- 支持 `session/load` 的测试 Agent 在较短的项目 TTL 释放进程后，下一条消息应自动启动新进程并续用原会话。
