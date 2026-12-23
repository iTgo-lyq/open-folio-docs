# 文档仓快进异常与需求推进确认提示

`cli status` 检测到当前工作区的 `.spectrail/docs` 无法快进时，提示暂停任务、询问用户是否先处理并等待答复。主工作区和独立 worktree 适用同一提示。命令继续返回本地诊断。

`cli status` 展示需求阶段（`discuss`）的 Change 时，提示需求阶段可以登记 Change，推进到执行前必须获得用户明确授权。两条提示由 `status` 输出。
