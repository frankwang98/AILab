# Agent 工程指南

本指南是 AILab 的学习与实验设计文档，不代表相关功能已经实现。

## 最小执行闭环

用户任务 → 构建上下文 → 模型决策 → 校验工具参数与权限 → 执行 → 观察结果 → 继续或终止。

模型提出动作，运行时负责执行与约束。设置最大步数、超时和成本预算；不可将模型输出直接当作可信命令。

## 工程知识

| 主题 | 实践要点 |
| --- | --- |
| LLM API | 统一消息、结构化输出与错误处理；密钥使用环境变量 |
| Prompt / Context | 区分指令与外部数据，按任务选择上下文，记录压缩边界 |
| Tool Calling | 使用明确 schema，校验参数，处理超时与幂等 |
| MCP | 学习 host/client/server、tools、resources、prompts；先实现只读工具 |
| Skills | 将任务说明、参考资料和可选脚本组织成可复用能力 |
| Harness | 组合工具、上下文、权限、沙箱、日志与评测 |
| RAG / Memory | 检索结果保留来源；持久化需明确范围与删除机制 |
| Workflow | 固定流程优先使用确定性代码；仅在需要判断时调用模型 |
| Multi-Agent / A2A | 单 Agent 不足时再引入委派与通信，限制权限传播 |

## 验证与安全

- 使用固定测试任务、模拟模型和模拟工具验证正常及失败路径。
- 记录任务成功率、工具错误、步骤数、延迟和 token 成本。
- 默认最小权限；外部内容视为不可信数据，防止提示词注入。
- 文件写入、外部发送及不可逆操作需要明确授权；日志不得泄漏密钥。
- Robotics Agent 仅从仿真和只读状态开始；任务执行经过确定性校验，不绕过机器人安全控制。

## 实验交付规范

每个实验应提供学习目标、架构、依赖、运行命令、预期输出、自动测试及已知限制。默认本地运行，不新增常驻服务或云基础设施。

## 参考入口

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Agent2Agent Protocol](https://a2a-protocol.org/)
- [Agent Skills](https://agentskills.io/)

知识研究与文章收录放在 [awesome_hub](https://github.com/frankwang98/awesome_hub)，AILab 专注可验证的工程实验。
