# 对外官网视觉与模拟展示界面原型（Spike Notes）

## 探索目标

验证以下两项核心假设，并在投入正式 Change 前对齐官网视觉气质、节奏编排与模拟工作台还原度：

1. 在 Monorepo 内新增纯静态子包 `apps/site`（Vite 8 + React 19 + Tailwind CSS v4），**直接消费 `@open-folio/ui` 与根 `DESIGN.md` Token**，不依赖 `apps/web` 的 Next.js / 服务端上下文；
2. 用同一套模拟工作台组件同时服务 **官网实时交互展示（支持中英切换 + 明暗主题）** 与 **README 零脱敏 2x 截图导出（`?capture=<view>&theme=<light|dark>&lang=<zh|en>&bare=1`）**。

## 关键验证结论

- **构建与隔离可行**：`@open-folio/site` 复用仓内已有依赖，零新增外部重型包，`tsc --noEmit && vite build` 实测耗时 ~280ms，产物约 16 KB CSS + 122 KB JS（gzip），完全适配 GitHub Pages 纯静态托管。
- **v2 视觉与叙事升级（打破文档说明书式「太正经」排版）**：
  - **清理实现细节术语**：移除模拟工作台与文案中的 `SWR` 等底层实现词，侧栏与真实 `apps/web` 保持一致仅呈现「已同步 / Synced」状态；
  - **首屏与空间纵深**：引入浅淡绘图点阵底纹 + 居中大字阶强宣言标题 + 深色实体终端安装胶囊（内置 `Claude / AGY` 与 `Codex` 切换）+ `DESIGN.md` 毛玻璃悬浮胶囊切换器（`.of-glass-capsule`）直连高纵深实时工作台；
  - **叙事反差与交互节奏**：以「对话式改代码常见翻车」轻倾斜卡片对照「人只盯关键拍板，机器严守工程轨道」，四阶段闭环改为可点击交互轨道 + 右侧实时深色 CLI 终端读数；
  - **全幅黑曜石剧场区**：6 个工程 Skill 置于全幅深色剧场对比带，顶部配「禁止自审」宣言引文 + 硬件按键风格 Skill 选择台，与上下暖石区形成强明暗节奏；
  - **有性格的收尾**：适用边界改为清爽双栏对照，底部加入带 GitHub Star 与「给正在读此页的 AI Agent」终端彩蛋的收官区。

## v2 原型视觉预览

### 1. 官网首屏与悬浮工作台舞台（浅色中文 / 深色英文）

![v2 官网首屏浅色中文](https://pub-cc623a99ce8e4606a3491cc2d4b4436c.r2.dev/open-folio/spikes/2026-12-20-official-site-prototype/assets/v2-hero-light-zh.png)

![v2 官网首屏深色英文](https://pub-cc623a99ce8e4606a3491cc2d4b4436c.r2.dev/open-folio/spikes/2026-12-20-official-site-prototype/assets/v2-hero-dark-en.png)

### 2. 交互式四阶段轨道 + 实时 CLI 终端读数

![v2 四阶段交互轨道与终端](https://pub-cc623a99ce8e4606a3491cc2d4b4436c.r2.dev/open-folio/spikes/2026-12-20-official-site-prototype/assets/v2-loop-light-zh.png)

### 3. 全幅深色剧场区：6 个工程 Skill 控制台

![v2 深色剧场区 Skill 控制台](https://pub-cc623a99ce8e4606a3491cc2d4b4436c.r2.dev/open-folio/spikes/2026-12-20-official-site-prototype/assets/v2-skills-theater-zh.png)

### 4. 纯净截图画框（零 SWR 术语、零脱敏直接给 README 使用）

![v2 Trails 四阶段看板纯净截图](https://pub-cc623a99ce8e4606a3491cc2d4b4436c.r2.dev/open-folio/spikes/2026-12-20-official-site-prototype/assets/v2-capture-trails-light-zh.png)

## 转正式 Change 时的生产化要点

- Spike 代码仅作视觉与交互参考，转正式 Change 时重新审视生产结构：
  1. 将 `apps/site` 纳入根 `package.json` 脚本（`dev:site` / `build:site` / `typecheck`）与 GitHub Actions 自动部署至 GitHub Pages（`master` 发布触发）；
  2. 补齐仓内可复现的截图导出脚本（自动起预览并导出浅/深色中英配图，配合 `cli media upload` 更新 R2 外链）；
  3. 同步改写 `README.md` 与 `README.en.md`，接入新截图、官网入口与 `v1.11` 完整能力叙事；
  4. 补充响应式交互细节、无障碍与 SEO 元信息（Open Graph / 站点描述），并通过独立前端白盒评审与黑盒验收。
