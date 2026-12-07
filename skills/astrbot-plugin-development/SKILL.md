---
name: astrbot-plugin-development
description: 开发、升级或审查 AstrBot 插件的入口、元数据和配置 Schema。
---

# 开发、升级或审查 AstrBot 插件的入口、元数据和配置 Schema

状态为初版。依据既有 AstrBot 代码、测试或运维材料整理，尚未完成人工工作流实测。

## 执行

对照真实部署的框架版本和官方插件开发文档，核验 metadata.yaml 的 name、author、version、desc。保留已部署插件的标识，以免断开数据和配置目录。逐项检查 Schema 默认值与运行代码的读取类型，用最小模拟事件确认钩子被触发。缺少框架版本证据时，注明需要在真实版本下复测。

## 验收

入口可加载，配置缺省与旧配置均可解析，兼容性声明能追溯到具体框架版本。

