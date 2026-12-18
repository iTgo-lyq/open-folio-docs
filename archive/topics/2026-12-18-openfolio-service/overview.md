# 恢复 OpenFolio 服务

## 背景与目标

围绕 SpecTrail v2 工作流模型（独立文档仓、`specsPath` 能力树、Topic / Change / Spike 统一 Trail、显式 PR 登记）在当前 Monorepo 分阶段恢复 OpenFolio 工程知识与交付协同服务，沿用旧版视觉风格与 Next.js + bare Git 快照技术路径，不兼容旧版配置与运行数据目录。

## 分阶段演进方向

1. **核心工作台与统一 Trails 视图**（`workbench-v2`）：恢复 `@open-folio/ui`、个人账号与多 Token 绑定、纯 v2 仓库发现、Specs 阅读器（含 Mermaid 沙箱与安全 SVG/图片预览），以及融合 Topic / Change / Spike 的统一 Trails 关联视图与 4 阶段看板。
2. **只读分享与 Agent 文本入口（后续独立 Change）**：按统一 Trail 模型恢复网页与 Agent 文本短链阅读能力，衔接 `.spectrail/workflow.json` 的 `openfolioUrl`。
3. **开发机长期服务与运维脚本（后续独立 Change）**：恢复单实例长期服务托管（`service:*`）、冒烟会话与按需运维配置，稳定承接日常团队协作与验收。
4. **按需增强（后续独立 Change）**：按实际使用反馈迭代 Trails 视图交互、更多 Git 托管平台适配（含内嵌 PR Diff iframe 接入）及可选扩展能力。

## 归档边界

达成 `topic.json` 声明的里程碑且旗下无活跃或待合入 Change / Spike 后归档。不设专属集成分支，各 Change 独立闭环并直接合入 `develop`。
