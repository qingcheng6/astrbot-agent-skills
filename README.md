# AstrBot Agent Skills

从考试同步、消息路由、表情排序与运维材料整理了 10 项初版技能。各条目的触发条件、执行步骤和验收标准分别见下表。

- [astrbot-plugin-development](skills/astrbot-plugin-development/SKILL.md) 开发、升级或审查 AstrBot 插件的入口、元数据和配置 Schema。
- [astrbot-server-operations](skills/astrbot-server-operations/SKILL.md) 盘点 AstrBot、QQ 网关与后台服务的部署信息，或准备隔离环境和受控变更。
- [astrbot-log-diagnostics](skills/astrbot-log-diagnostics/SKILL.md) 分析 AstrBot 模型调用、消息链路或重复回复问题的脱敏日志。
- [astrbot-plugin-testing](skills/astrbot-plugin-testing/SKILL.md) 为 AstrBot 插件运行离线测试、模拟事件与并发回归。
- [astrbot-plugin-conflict-analysis](skills/astrbot-plugin-conflict-analysis/SKILL.md) 调查 AstrBot 消息路由、表情装饰、分段、转发或防抖插件相互影响。
- [astrbot-persona-management](skills/astrbot-persona-management/SKILL.md) 核查 AstrBot 的默认人格、插件人格覆盖和记忆会话边界。
- [astrbot-meme-management](skills/astrbot-meme-management/SKILL.md) 维护 AstrBot 表情候选筛选、会话范围、素材来源和离线回归。
- [astrbot-security-audit](skills/astrbot-security-audit/SKILL.md) 对 AstrBot 插件及发布产物进行防御性审计，核查敏感数据和权限边界。
- [astrbot-backup-rollback](skills/astrbot-backup-rollback/SKILL.md) 策划或验证 AstrBot 插件、配置、考试数据与认证材料的备份恢复。
- [astrbot-release-publishing](skills/astrbot-release-publishing/SKILL.md) 准备 AstrBot 公开仓库、合规 Fork 和版本发布。

使用时把需要的技能目录添加到 Codex 读取的 skills 位置，保留目录名。当前仅完成结构校验，真实工作流尚待复测。AI Agent 辅助整理。
