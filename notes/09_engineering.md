# 09 工程化与落地

> **定位**：区分"会调 API"和"能做真实系统"的关键。面试时要能讲"这个系统怎么上线、怎么评估、怎么控成本、怎么排查问题"。优先级 P1（Week 3 后半 + Month 2）。

## 1. 一句话定位

LLM 应用从 demo 到生产，差的不是模型，是工程：observability、eval、cost-routing、多租户、安全边界。这一块是 Agent 工程岗和 prompt 工程师的真正分水岭。

## 2. 知识地图

1. **LLM 应用架构**：前端 / 后端 / **LLM gateway** / tool service / vector db / database / queue / cache
2. **Observability**：logs / **traces** / metrics / prompt logging / token usage / latency tracking / error tracking
3. **Evaluation**：offline / online / **golden dataset** / regression test / human eval / A/B test
4. **LLM/Agent 评测体系**：MMLU / HumanEval / MT-Bench / **AgentBench** / **WebArena** / **SWE-Bench** / GAIA
5. **Cost-Latency**：token cost / **model routing** / cache / batching / streaming / fallback model
6. **模型部署**：**vLLM** / TGI / Ollama / llama.cpp
7. **多租户**：tenant isolation / quota / rate limit / permission / billing / audit log
8. **安全与合规**：**prompt injection** / data leakage / PII / sandbox / tool permission
9. **部署技术栈**：Docker / FastAPI / PostgreSQL / Redis / Celery / CI/CD
10. **产品化**：用户反馈 / 任务成功率 / 留存 / 转化 / ROI

## 3. 学习深度

- [ ] 能设计一个 LLM 应用的后端架构（画图）
- [ ] 能讲清 Agent 系统的 observability 应该埋哪些点
- [ ] 能设计 eval dataset（golden set 大小、构造方法）
- [ ] 能讲清 regression test 怎么做
- [ ] 能监控 token 成本和响应延迟
- [ ] 能解释 model routing 的价值（什么场景路由到便宜模型）
- [ ] 能区分 vLLM / TGI / Ollama 的适用场景
- [ ] 能讲清多租户 LLM 应用的隔离 + billing
- [ ] 能解释 Prompt Injection 的三层防御
- [ ] 能把技术方案映射到业务指标（任务成功率、ROI）
- [ ] 能讲清 MVP 和生产级系统的差异

## 4. 高频面试题（15）

1. LLM 应用后端架构画一张图
2. 一个 Agent 系统的 observability 应该埋哪些点？
3. Eval dataset 怎么构造？golden set 多大合适？
4. Regression test 怎么做？prompt 改动后怎么保证不退化？
5. Online eval 和 offline eval 差异？什么场景用哪个？
6. Model Routing 怎么设计？什么场景路由到便宜模型？
7. RouteLLM 和 LiteLLM 差异？
8. Token cost / latency 怎么监控？什么指标必须看？
9. Prompt Caching 怎么和 model routing 配合？
10. vLLM 和 TGI 各自适合什么场景？
11. 多租户 LLM 应用怎么设计隔离和 billing？
12. Prompt Injection 怎么防御？三层防御策略？
13. Agent 工具调用怎么做权限边界？危险操作 HITL 怎么设计？
14. AgentBench / WebArena / SWE-Bench / GAIA 各自评测什么？
15. 一个 demo Agent 升级到生产系统，要补哪些工程？

## 5. 跟项目的关系

- **FinSight 的 JSONL Observability** 是这块的现成案例
- **可扩展**：加 RAGAS eval + cost dashboard + model routing —— Week 3 主任务
- **被问"从 demo 到生产的差距"**：用 FinSight 当 case 讲 8 件事（trace / eval / routing / cache / permission / HITL / audit / regression）

## 6. 推荐资料

- **LangSmith 文档**（observability + eval）
- **AgentBench** / **SWE-Bench** / **GAIA** 论文
- **vLLM** / **TGI** 官方文档
- **LiteLLM** / **RouteLLM** 文档
- **OWASP LLM Top 10**（安全）

## 7. 公众号选题候选

- 从 demo 到生产：Agent 工程化必补的 8 件事
- LLM 应用成本失控？三层 model routing 救你
- AgentBench / WebArena / SWE-Bench 怎么选评测集

## 8. Week 3 后半 + Month 2 落地任务

- D20 Observability（LangSmith）+ Eval（RAGAS / AgentBench）+ Cost-Latency
- **FinSight 升级 v2**：JSONL trace 接入 LangSmith / RAGAS eval / 加 model routing（cheap path 用 Haiku，贵 path 用 Opus）
- **公众号草稿 ×1**：《从 demo 到生产：Agent 工程化必补的 8 件事》—— 是这套学习体系最值钱的一篇

## 9. 必背"8 件事"清单（面试默写）

从 MVP Agent 升到生产系统要补：

1. **Trace** — 每一步 LLM call / tool call 都要可回放
2. **Eval** — golden set + 回归测试，prompt 改一行也要跑
3. **Cost monitoring** — 实时 token / 美金消耗 dashboard
4. **Model routing** — 简单任务路由小模型，省 80%+ 成本
5. **Permission boundary** — 工具调用分级，危险操作 HITL
6. **Cache** — prompt caching + 结果 cache + embedding cache 三层
7. **Audit log** — 谁在什么时候用了什么 tool，可追溯
8. **Regression test** — 每次发版自动跑 50-200 个 golden case
