# 文档仓快进异常与需求推进确认提示

`cli status` 每次只同步和检查当前工作区的 `.spectrail/docs`。无法快进时，提示暂停任务、询问用户是否先处理并等待答复。主工作区和独立 worktree 适用同一提示，命令继续返回本地诊断。

SpecTrail Skill 须明确要求：需求阶段（`discuss`）可以登记 Change 和记录需求。从需求讨论正式推进到执行（`execute`）前，必须获得用户明确授权。
