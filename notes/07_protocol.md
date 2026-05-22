# 07 协议层（Skills / MCP / A2A / ACP）

> **定位**：2025 年起 Agent 工程的标准化层。Skills 让能力可复用，MCP 让工具跨厂商互通，A2A 让 Agent 之间能协作。优先级 P3（Month 2 主攻）。

## 1. 一句话定位

Tool 是单点能力，Skill 是结构化能力包，MCP 是工具调用协议，A2A 是 Agent 间协议。理解这一层 = 能把 Agent 系统做成"可演化"的，而不是一坨硬编码。

## 2. 知识地图

1. **Skills**：Claude Code Skills / OpenClaw Skills / **SKILL.md 文件结构**
2. **Skill vs Tool vs Prompt 三者区别**
3. **MCP（Model Context Protocol）**：架构 / server / client / transport
4. **MCP 实战**：写一个自己的 MCP server
5. **A2A（Agent2Agent Protocol）**：Google 主推，Agent 间发现 / 通信 / 协作
6. **ACP（Agent Client Protocol）**：编辑器 / 终端 / IDE 和 agent 的统一接口
7. **协议层的工程价值**：能力复用 / 跨厂商互操作

## 3. 学习深度

- [ ] 能讲清 Skill / Tool / Prompt 三者区别
- [ ] 能写一个最小可用的 SKILL.md（含触发条件、步骤、验收）
- [ ] 能用 Python 或 TS 写一个 MCP server
- [ ] 能理解 A2A / ACP 的设计动机和应用场景
- [ ] 能讨论"为什么 MCP 比 OpenAI function calling 设计得更工程化"
- [ ] 能讲清协议化的代价（什么时候应该绕开协议直接写代码）

## 4. 高频面试题（10）

1. Skill / Tool / Prompt 三者区别？什么场景用哪个？
2. Claude Code Skills 的文件结构？触发机制怎么样？
3. MCP 的核心架构？server / client / transport 怎么交互？
4. 自己写过 MCP server 吗？讲一个具体的 case
5. MCP 解决了什么 Function Calling 没解决的问题？
6. A2A 协议适合什么场景？比 MCP 多解决了什么？
7. ACP 协议和 IDE / 编辑器集成的关系？
8. 一个 Agent 系统怎么决定用 Skill 还是 Tool 实现某个能力？
9. SKILL.md 的 smoke test 怎么写？怎么验证 skill 真的提升了任务成功率？
10. 协议化的代价是什么？什么时候应该绕开协议直接写代码？

## 5. 跟项目的关系

- **FinSight 里 Skill / Provider / Services 三层抽象** ≈ 类 Skill 设计
- **新项目**：为 FinSight 写一个 MCP server，让 Claude Code 能调用它做研究 —— 这是 Month 2 的高 ROI 升级
- **被问"你怎么看 MCP"**：用 FinSight 的 Skill 三层抽象做引子，对比 MCP 的标准化收益

## 6. 推荐资料

- Anthropic **MCP 文档 + spec**
- Claude Code **Skills 官方文档**
- Google **A2A spec**
- **ACP spec**
- **learn-claude-code** 的 Skills 章节

## 7. 公众号选题候选

- MCP 为什么是 Function Calling 的下一站
- Skill / Tool / Prompt 别再混了：三层抽象讲清楚
- 我给 FinSight 加了 MCP server 之后发生了什么（实战篇，等做完写）

## 8. 学习 checklist

- [ ] 写 SKILL.md 模板（看本仓库 lark-shared / lark-wiki 的 SKILL.md 学结构）
- [ ] 跑通一个最小 MCP server（Python 或 TS）
- [ ] 10 道面试题进 90 题库
- [ ] 等 FinSight MCP server 做完，写实战文
- [ ] 整理一份"Skill / Tool / Prompt 决策树" cheat sheet
