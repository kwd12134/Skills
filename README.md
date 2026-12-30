# Skills

本仓库维护七个可以独立使用的 Codex 技能。每个目录中的 `SKILL.md` 说明适用场景和具体规则。

| 技能 | 何时使用 |
| --- | --- |
| [编码与 Git 交付规范](coding-and-git-workflow/SKILL.md) | 核对修改范围、调用链与工作区，按来源手工移植，审核验证并按授权提交推送 |
| [架构分工与现场离线调试](architecture-guided-implementation/SKILL.md) | 确定实现分工、梳理关键调用链，或为现场调试留下依据 |
| [AI 主导技术方案与实现](ai-leader-implementation/SKILL.md) | 仅当用户为当前项目点名启用时，AI 承担技术选型、实现和验证 |
| [C# 编码规范](csharp-practical-guidelines/SKILL.md) | 编写、修改、移植或审查 C# 代码时配合编码工作流使用，涵盖命名、复用、失败处理、注释、数据处理和 WPF 等规则 |
| [清晰技术表达](clear-technical-communication/SKILL.md) | 用中文解释代码、报告审查结论或润色技术文档 |
| [项目记忆](project-memory/SKILL.md) | 接手任务时查阅已有决定，或整理会影响后续判断的项目约定和资料入口 |
| [心缓，事快](steady-work/SKILL.md) | 按需用「批判与自我批判」复盘双方判断的依据。用户要求提醒或明确表达焦急等情况时，给出一个具体动作。同一件事只主动提醒一次，正常催进度、纠错或质疑不触发提醒 |

现有现场项目默认由用户主导架构和现场关键实现。要为某个项目切换分工，在该项目的聊天中说“本项目使用 `$ai-leader-implementation`，由我定业务目标、运行环境和验收标准”。若希望以后在该项目的新聊天中沿用，可将这句指定写入该项目的 `AGENTS.md`。是否启用由用户决定，项目采用的语言或框架不触发切换。

新增或修改技能时，同步桌面版和 Codex 安装版，校验后使用中文提交信息推送到本仓库。技能正文、调用配置和随附资料均纳入版本管理，现场案例按本地原文同步，包括 [MES 颜色选择流程案例](coding-and-git-workflow/references/mes-color-flow-case.md)。
