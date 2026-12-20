# 对外官网视觉与模拟展示界面原型（Spike Notes）

## 探索目标

验证以下两项核心假设，并在投入正式 Change 前对齐官网视觉风格、信息架构与模拟工作台还原度：

1. 在 Monorepo 内新增纯静态子包 `apps/site`（Vite 8 + React 19 + Tailwind CSS v4），**直接消费 `@open-folio/ui` 与根 `DESIGN.md` Token**，不依赖 `apps/web` 的 Next.js / 服务端上下文；
2. 用同一套模拟工作台组件同时服务 **官网实时交互展示（支持中英切换 + 明暗主题）** 与 **README 零脱敏 2x 截图导出（`?capture=<view>&theme=<light|dark>&lang=<zh|en>&bare=1`）**。

## 关键验证结论

- **构建与隔离可行**：`@open-folio/site` 复用仓内已有依赖，零新增外部重型包，`tsc --noEmit && vite build` 实测耗时 ~340ms，产物约 15 KB CSS + 120 KB JS（gzip），完全适配 GitHub Pages 纯静态托管。
- **视觉还原与零脱敏出图闭环跑通**：使用 `@open-folio/ui` 共享语义 Token、`BrandMark`、`Badge`、`Button`、`Alert`、`of-avatar-tint` 绘制的模拟界面与真实 OpenFolio 视觉语言一致；经 Playwright 无头实测，桌面（1440px）与移动端（390px）均无横向溢出与控制台报错，`?capture=...&bare=1` 可稳定输出 2x 清晰 PNG。
- **模拟场景覆盖**：
  - **三大核心全幅视图**（官网可点击交互切换 + 纯净截图导出）：`Trails 四阶段看板`、`Specs 能力阅读`、`Trail 概览与一屏决策摘要 / 只读分享`（覆盖 `Agent Working`、Git Submodule 子模块 PR、PR 变更文件数与 `+N/-M` 统计、SWR 同步状态等 `v1.11` 能力）；
  - **三大辅助局部场景**：IDE 原生插件（`@SpecTrail` 对话触发 → 内联任务卡片 → 底部 `@` 芯片上下文输入）、`acceptance.html` 黑盒验收证据卡片、`Prototypes` 多视口（PC / iPad / Mobile）实时切换预览。

## 原型视觉预览

### 1. 官网首屏与实时交互工作台（浅色中文 / 深色英文）

![官网首屏浅色中文](https://pub-cc623a99ce8e4606a3491cc2d4b4436c.r2.dev/open-folio/spikes/2026-12-20-official-site-prototype/assets/site-hero-light-zh.png)

![官网首屏深色英文](https://pub-cc623a99ce8e4606a3491cc2d4b4436c.r2.dev/open-folio/spikes/2026-12-20-official-site-prototype/assets/site-hero-dark-en.png)

### 2. 纯净截图模式产出样例（可直接用于 README 配图）

**Trails 四阶段看板（浅色中文）**

![Trails 四阶段看板模拟截图](https://pub-cc623a99ce8e4606a3491cc2d4b4436c.r2.dev/open-folio/spikes/2026-12-20-official-site-prototype/assets/capture-trails-board-light-zh.png)

**Specs 能力阅读（浅色中文）**

![Specs 能力阅读模拟截图](https://pub-cc623a99ce8e4606a3491cc2d4b4436c.r2.dev/open-folio/spikes/2026-12-20-official-site-prototype/assets/capture-specs-reader-light-zh.png)

**Trail 概览、子模块 PR 与一屏决策摘要（深色英文）**

![Trail 概览与一屏决策摘要模拟截图](https://pub-cc623a99ce8e4606a3491cc2d4b4436c.r2.dev/open-folio/spikes/2026-12-20-official-site-prototype/assets/capture-trail-overview-dark-en.png)

### 3. IDE 原生插件、黑盒验收与多端原型局部展示

![IDE 插件、黑盒验收与 Prototypes 辅助展示](https://pub-cc623a99ce8e4606a3491cc2d4b4436c.r2.dev/open-folio/spikes/2026-12-20-official-site-prototype/assets/site-aux-light-zh.png)

## 转正式 Change 时的生产化要点

- Spike 代码仅作视觉与交互参考，转正式 Change 时重新审视生产结构：
  1. 明确 `apps/site` 纳入根 `package.json` 脚本（`dev:site` / `build:site` / `typecheck`）与 GitHub Actions 自动部署至 GitHub Pages（`master` 发布触发）；
  2. 补齐仓内可复现的截图导出脚本（自动起预览并导出浅/深色中英配图，配合 `cli media upload` 更新 R2 外链）；
  3. 同步改写 `README.md` 与 `README.en.md`，接入新截图、官网入口与 `v1.11` 完整能力叙事；
  4. 补充响应式交互细节、无障碍与 SEO 元信息（Open Graph / 站点描述），并通过独立前端白盒评审与黑盒验收。
