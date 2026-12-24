# AI 协作编码模板

为 Claude Code、Codex 及其他编码工具提供共享的开发规则、技能和交接规范。

## 使用方式

1. 复制模板到目标项目，填写 [项目事实](docs/project.md)，按需更新根目录的 AGENTS.md。
2. 启动 Agent 时先要求读取 [AGENTS.md](AGENTS.md)，说明角色和任务。主 Agent 按风险选择流程。
3. 常规任务复制 [任务模板](docs/templates/task.md) 到 work/<任务编号>/task.md。复杂任务可增加验证、审查和交接附件。
4. designer 设计，implementer 实现及自测，tester 独立验证，reviewer 分别检查规格和质量。主 Agent 整理结果并交还维护者。

跨工具示例派工提示：

> 先读仓库根目录 AGENTS.md。担任 implementer，读取 work/T-01/task.md，按已确认的规格版本和写入范围实现，返回变更、测试证据和未解决问题。

旧版或未自动加载 AGENTS.md 的客户端也可通过这条提示接入。

## 规范与模板

- [设计与优化方案](docs/ai-coding-template-design.md)
- [开发与交接流程](docs/workflow.md)
- [项目事实](docs/project.md)
- [任务模板](docs/templates/task.md)
- [架构决策](docs/decisions/README.md)
- 技能位于 .agents/skills/，从 AGENTS.md 按角色导航。

默认由维护者决定是否提交。格式技能留空，供项目维护者后续定义。
