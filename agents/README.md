# Agent Engineering

AILab 的 Agent 工程实验入口。当前为知识地图与实验规划，尚无可运行 Agent 实现。

## 知识地图

| 优先级 | 模块 | 学习目标 |
| --- | --- | --- |
| P0 | LLM API / Token | 消息、上下文窗口、成本与结构化输出 |
| P0 | Prompt / Context Engineering | 指令、上下文选择、压缩与隔离 |
| P0 | Tool Calling | 参数校验、执行、结果反馈 |
| P0 | Agent Loop | 决策、执行、观察、终止 |
| P0 | MCP / Skills | 工具资源接入与可复用任务能力 |
| P0 | Harness Engineering | 运行环境、权限、约束、测试与验证 |
| P1 | RAG / Memory | 检索、短期状态、持久记忆 |
| P1 | Workflow | 确定性编排、重试、恢复 |
| P1 | Evaluation / Security | 成功率、成本、注入防护与权限 |
| P2 | Multi-Agent / A2A | 协作、任务委派与跨 Agent 通信 |

## 实验路线（均待实现）

| 实验 | 最小验收目标 |
| --- | --- |
| MiniAgent | 使用模拟模型与工具完成任务，限制循环次数，测试失败路径 |
| MCP Server | 暴露只读工具，验证参数与错误返回 |
| Coding Agent | 在隔离工作区修改文件并运行测试，写入需授权 |
| Personal Agent | 读取授权知识库或 GitHub 数据，外部写操作需确认 |
| Robotics Agent | 连接 ROS2Drive 仿真，查询状态并在确认后提交受限任务 |

优先使用 Python 标准库和最少依赖；真实模型调用作为可选适配器，不要求服务器。实验落地后再创建子目录。

详细工程原则见 [Agent 工程指南](../docs/agent-engineering.md)。
