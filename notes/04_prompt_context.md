# 04 Prompt & Context Engineering

> **定位**：最贴近 Agent 应用开发的部分。你要积累自己的 Prompt 模板库和 Agent 指令设计经验。优先级 P1。

## 1. 一句话定位

Prompt Engineering 教你怎么写一段话让模型听话；Context Engineering 教你怎么管整段上下文（选什么、压什么、排什么顺序）。Agent 应用 80% 的效果差异在这一层。

## 2. 知识地图

1. **Prompt 基础**：system / user / few-shot / zero-shot / instruction following
2. **Prompt 结构**：role / task / context / constraints / format / examples / evaluation criteria
3. **推理型 Prompt**：**CoT** / Self-Consistency / Decomposition / Critique-Revise / **Reflection**
4. **Context Engineering**：上下文选择 / 压缩 / 排序 / 隔离 / 长上下文管理
5. **Tool Use**：function calling / tool schema 设计 / tool selection / tool result grounding
6. **结构化输出**：JSON Schema / XML tags / Pydantic / Output Parser / retry-repair
7. **Prompt 安全**：prompt injection / jailbreak / data leakage / tool misuse
8. **Prompt Caching**：Anthropic / OpenAI 的缓存机制，可省 90% 成本

## 3. 学习深度

- [ ] 能写一段稳定的任务型 Prompt
- [ ] 能设计复杂 Agent 的 system prompt（带 role / 边界 / 输出约束）
- [ ] 能控制输出格式（强制 JSON）
- [ ] 能处理模型跑偏、幻觉、格式错误（retry / repair）
- [ ] 能解释 Context Engineering 和 Prompt Engineering 的区别
- [ ] 能讲清上下文太长时如何压缩和筛选
- [ ] 能设计 tool calling 的 schema（字段、描述、参数验证）
- [ ] 能识别 prompt injection 风险并知道三层防御
- [ ] 能把 Prompt 调优过程沉淀成可复用模板

## 4. 高频面试题（12）

1. Prompt Engineering 和 Context Engineering 区别？
2. CoT 为什么能提升复杂推理任务的表现？
3. Self-Consistency 是什么？为什么比 single-shot CoT 好？
4. 长上下文塞不下时怎么处理？（压缩 / 摘要 / RAG）
5. 怎么设计一个稳定的 system prompt？
6. Function Calling 的 schema 怎么设计？字段命名、描述、参数验证
7. 怎么强制模型输出结构化 JSON？输出错了怎么 retry？
8. Prompt Injection 攻击有哪些形式？怎么防御？
9. Prompt Caching 怎么工作？什么场景能省 90% 成本？
10. Few-shot 例子怎么选？数量多少合适？顺序有讲究吗？
11. 上下文里信息位置（开头/中间/末尾）影响效果吗？（lost in the middle）
12. Reflection / self-critique 怎么实现？为什么有效？

## 5. 跟项目的关系

- **FinSight** 这块是主战场：
  - Orchestrator → MainAgent → Skill 各层 prompt 设计
  - Fact-Check Agent 的 critique 模式
  - Commit Protocol 的输出格式约束（JSON Schema）
  - Prompt Caching 怎么用在多轮研究里降成本
- **被问"怎么调 prompt 的"**：拿 FinSight 的 Orchestrator system prompt 来讲（结构化、有边界、有 fallback）

## 6. 推荐资料

- Anthropic *Prompt Engineering* 文档
- OpenAI *Prompt Engineering Guide*
- Lilian Weng *Prompt Engineering* 博客
- *Lost in the Middle* 论文（上下文位置影响）
- Anthropic *Prompt Caching* 文档

## 7. 公众号选题候选

- Context Engineering 不是 Prompt Engineering 2.0
- Prompt Caching 是怎么帮你省 90% token 成本的
- 为什么 LLM "lost in the middle"：长上下文的隐藏陷阱

## 8. 学习 checklist

- [ ] 积累 5 个常用 Prompt 模板（任务型 / 结构化输出 / Critique / Agent system / few-shot）
- [ ] 12 道面试题进 90 题库
- [ ] 选 1 篇公众号写出来（推荐 Context Engineering 那篇）
- [ ] 在 FinSight 项目表达里加一段「Prompt 设计原则」
- [ ] 整理一份"Prompt Injection 三层防御" cheat sheet
