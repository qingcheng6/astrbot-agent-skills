---
name: astrbot-release-publishing
description: 准备 AstrBot 公开仓库、合规 Fork 和版本发布。
---

# 准备 AstrBot 公开仓库、合规 Fork 和版本发布

状态为初版。依据既有 AstrBot 代码、测试或运维材料整理，尚未完成人工工作流实测。

## 执行

依次核验版权或上游许可证、目标账号和同名仓库、白名单文件、Git 历史及测试证据。受污染的私有历史留在隔离目录，上游 Fork 保留上游历史和署名。公开后检查默认分支、README、Topics 与可用的 Secret Scanning 和 Push Protection。仅在有版本证据时创建标签，遇已有分支冲突先停止该仓库。

## 验收

本地提交与已公开的远程提交一致，报告可用链接和阻塞状态。

