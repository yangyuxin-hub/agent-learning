# 06 Agent 工程

> **定位**：你的主攻方向。FinSight 是这块的绝对主战场，所有题目都要能回扣到它。优先级 P1（Week 2 主攻）。

## 1. 一句话定位

Agent = LLM + Tools + Memory + Loop。比 Workflow 更灵活但更不可控。Anthropic 反复强调："Agent 能力大半来自 Harness 而不是 Model" —— 工具、记忆、控制流、可观测性才是真正的工程。

## 2. 知识地图

1. **基本结构**：LLM / Tools / Memory / Planner / Executor / Evaluator
2. **Agent 范式**：**ReAct** / Plan-and-Execute / **Reflection** / Reflexion / Self-Ask / Tree of Thoughts / Graph of Thoughts / **CodeAct**
3. **Multi-Agent**：role-based / **supervisor-worker** / debate / collaboration / handoff / swarm
4. **Memory**：short-term / long-term / **episodic** / semantic / vector memory / 检索 / 压缩
5. **Tool Use**：search / database / **code interpreter** / browser / email / calendar / **MCP**
6. **Agent 框架**：LangChain / **LangGraph** / AutoGen / CrewAI / OpenAI Agents SDK / **自建**
7. **控制流**：state / graph / node / edge / routing / checkpoint / **human-in-the-loop**
8. **Harness Engineering**：tool registry / permission gate / session store / context compaction / trace
9. **失败模式**：死循环 / 工具误用 / 幻觉 / 任务漂移 / 上下文污染 / 成本失控 / 延迟过高

## 3. 学习深度

- [ ] 能讲清 Agent 和普通 LLM 应用的区别
- [ ] 能讲清 Agent / Workflow / Chatbot 三者，并说出"不该用 Agent 的场景"
- [ ] 能讲 ReAct 的 Thought / Action / Observation 循环
- [ ] 能解释 Plan-Execute 适合什么任务
- [ ] 能解释 Reflection 为什么能提升复杂任务表现
- [ ] 能解释 LangGraph 为什么适合有状态 Agent
- [ ] 能对比 LangGraph / AutoGen / CrewAI / 自建框架
- [ ] 能设计一个多 Agent 协作系统
- [ ] 能解释 Memory 不是简单把历史消息塞进上下文
- [ ] 能处理 Agent 的工具调用失败
- [ ] 能从工程角度控制 Agent 成本、延迟、稳定性
- [ ] 能讲 harness 的 5 大模块（tool registry / permission / session / compaction / trace）

## 4. 高频面试题（20）

1. Agent / Workflow / Chatbot / LLM 应用区别？什么时候不该用 Agent？
2. 画一个 ReAct Agent 的执行流（Thought / Action / Observation）
3. Plan-and-Execute 比 ReAct 强在哪？什么场景适合？
4. Reflection / Reflexion 为什么能提升复杂任务？
5. CodeAct（用代码做 action）vs JSON tool call 区别？为什么 smolagents 选 CodeAct？
6. Memory 是简单把历史塞 context 吗？short / long / episodic 区别？
7. mem0 / Letta 这类 memory 层方案的核心机制？
8. Tool Use 的 schema 怎么设计？字段命名、描述、参数验证、并行调用
9. Function Calling 失败（参数错、超时、空结果）怎么处理？
10. 怎么避免 Agent 死循环？怎么避免任务漂移？
11. LangChain / LangGraph / AutoGen / CrewAI 对比？什么时候自建？
12. LangGraph 的状态图相比 LangChain Chain 强在哪？
13. AutoGen 的 conversable agents 适合什么场景？
14. 多 Agent 系统的 supervisor 模式 vs debate 模式区别？
15. 多 Agent 怎么避免互相 confuse、上下文污染？
16. Harness Engineering 是什么？为什么 Anthropic 强调 harness 重要性？
17. 自建 Agent 框架的核心模块有哪些？（tool registry / permission gate / session / context compaction）
18. Context Compaction 怎么做？什么时候压缩、压什么内容？
19. Agent 成本失控怎么办？token / 调用次数 / 延迟控制
20. Human-in-the-Loop 怎么设计？危险操作怎么 gate？

## 5. 跟项目的关系

**FinSight 是这块的绝对主战场**：
- Orchestrator + MainAgent + Tool/Skill 三层
- Fact-Check Agent（Reflection 模式）
- Commit Protocol（结构化产出）
- JSONL Observability（trace）
- 自建 Agentic Loop（不是 LangChain，是 harness 自研）

所有这块题目要回到 FinSight：「我在 FinSight 里是这么做的，但有 X 个 trade-off」

**竞品分析 Agent 项目**：主攻 Multi-Agent supervisor 模式（字节 AI 全栈挑战赛 Topic 3）

## 6. 推荐资料

- **Anthropic "Building Effective Agents"**（必读）
- OpenAI *Practical Guide to Building Agents*
- **LangGraph 文档**（深读）
- GitHub **learn-claude-code**（从 0 复刻 Claude Code harness）
- GitHub **claw0**（OpenClaw 风格 gateway）
- 字节 **DeerFlow**（long-horizon agent）
- Lilian Weng *LLM Powered Autonomous Agents*

## 7. 公众号选题候选

- 为什么 Anthropic 说 Agent 能力大半来自 Harness 而不是 Model
- 拆解 FinSight：一个自建 Agent 的五层架构
- LangGraph / AutoGen / CrewAI 实测对比：从一个例子看清三者的取舍

## 8. Week 2 落地任务（按 LEARNING_PLAN）

- D8 Agent vs Workflow vs Chatbot + 不该用 Agent 的场景
- D9 ReAct 范式深度拆解
- D10 Plan-Execute / Reflection / Reflexion
- D11 Tool Use 设计
- D12 Memory（mem0 / Letta）
- D13 Multi-Agent（supervisor / debate / handoff）
- D14 Harness Engineering（拆 learn-claude-code）+ 公众号草稿《拆解 FinSight 五层架构》

**周末交付**：给 FinSight 加 Memory 层（mem0 接入）
