# 历史归档能还原哪些迭代信息

取样于 2026-12-26，代码仓 `develop@a648c92`、`master@80a7d6e`，文档仓 `main@95fde2a`。日期按北京时间。以下为本仓样本，供选择浏览方式时参考。

## 从实际记录看三种分组

- **按时间**能覆盖全部 39 条归档。12 月 20 日当天有 11 个 Change，分属 6 版（v1.8.0 到 v1.12.0）。同一天的归档目前默认按 ID 排列，看不出哪些工作一起交付。
- **按 Topic**能串起「恢复 OpenFolio 服务」的 7 个 Change，另有 29 个 Change 独立。两个 Spike 都有对应 Change，分别是官网原型与同步提速实验。
- **按发版**可追溯 36 个已合入 Change 中的 34 个。另两个已进入 develop，最新一版 v1.14.0 尚未包含。15 次发版里，14 次首次包含至少一个归档 Change。

## 可复核的例子

| 场景 | 本仓证据 | 对展示的影响 |
| --- | --- | --- |
| 同日归档和发版 | 12 月 16 日 v1.0.0 的 [#2](https://github.com/iTgo-lyq/open-folio/pull/2) 先合入，工作台 [#1](https://github.com/iTgo-lyq/open-folio/pull/1) 随后合入 develop，首次进入 v1.4.0 | 按归档日期或 PR 编号会误判。v1.0.0 没有对应的归档 Change |
| 同版包含多个主题来源 | v1.4.0 的 [#14](https://github.com/iTgo-lyq/open-folio/pull/14) 包含上述 Topic 的 7 项工作及 5 个独立 Change | 可同时核对一版交付总量与主题内的工作 |
| 探索先于交付 | v1.12.0 的 [#43](https://github.com/iTgo-lyq/open-folio/pull/43) 包含官网 [#41](https://github.com/iTgo-lyq/open-folio/pull/41) 和子模块护栏 [#42](https://github.com/iTgo-lyq/open-folio/pull/42)。官网原型 Spike 关联 #41 | 能回看原型结论，交付仍为两个 Change |
| 合入后尚未发版 | [#51](https://github.com/iTgo-lyq/open-folio/pull/51) 关联提速实验，[#52](https://github.com/iTgo-lyq/open-folio/pull/52) 独立。两者均晚于 [#50](https://github.com/iTgo-lyq/open-folio/pull/50) | 已有归档和探索可以阅读，不能归进 v1.14.0 |

## 数据边界

本次用文档仓登记的主仓 PR 对照 develop 第一父链上的合入提交，再沿 master 第一父链逐版检查提交首次可达的位置，版本名取对应 Tag。该方法依赖本仓的提交历史与命名习惯，只用于核对样本。当前样本没有父子 Change、跨版本 Topic、取消项或独立 Spike，不能据此假设每个归档都能归入某版。

工作台已有筛选、详情链接和三类对象的关联。现有代码仓只浅拉集成分支，PR 信息包含分支及合入时间，缺少发版序列和提交包含关系。若按发版展示，需要补充可验证的归属证据。取不到证据与确认尚未发布是两种情况。
