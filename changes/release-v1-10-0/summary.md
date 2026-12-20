# v1.10.0 发布

## 核心机制
通过 release:prepare --minor 同步根版本和分发产物，合入 develop 后以发布 PR 合入 master，由发布工作流创建标签和 GitHub Release。

## 取舍与非目标
本次只发布已验收的工作区门禁。保持 Skill 说明和其他功能不变。

## 风险与恢复
此前允许的未提交或未推送代码将阻止进入验收。发布前核验版本和生成文件，发布后核对标签指向和 GitHub Release。

## 发布依据
用户已确认 [PR #32](https://github.com/iTgo-lyq/open-folio/pull/32) 验收通过，并要求合入 develop、发布 master 和清理工作区。
