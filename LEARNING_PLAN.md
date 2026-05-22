# Agent 工程岗学习计划（首 30 天 + 长期节奏）

> 起点：2026-05-22　｜　首 30 天终点：2026-06-21
> 目标：完成 P1 四模块（RAG / Agent / Prompt / 工程化）+ P2 部分（Transformer / 微调入门），积累 60–80 题面试题、4 篇公众号、2 个代码实验、FinSight v2 升级。

---

## 一、总策略

### 1. 学习不按目录顺序，按"抢面试时间"的优先级走

- **P1（Week 1–3）**：RAG → Agent → Prompt+工程化　← 面试最常问、和 FinSight 最贴
- **P2（Week 4）**：Transformer + 微调入门　← 补底层，防止被问穿
- **P3（用到再补）**：神经网络基础、协议层、Browser Agent

### 2. 学一个知识点 = 同步产出 4 件资产

| 资产 | 形态 | 归宿 |
|---|---|---|
| 知识卡片 | 9 段式 markdown | 飞书 01–09 模块下 |
| 面试问答 | ≥3 题 / 知识点 | 飞书 90 多维表 |
| 代码实验 | 跑得通的小 demo | GitHub `yangyuxin-hub` |
| 公众号选题 | 1–3 个候选标题 | 飞书 93，月内挑 1 篇写完 |

### 3. 所有知识点要能回扣 FinSight

讲不出"这个知识点在 FinSight 里怎么用 / 为什么没用"的，等于没学会。

---

## 二、首 30 天日历

### Week 1（05-22 → 05-28）── RAG 全链路

> 目标：能画 RAG 全链路、能讲清 chunk/embedding/HNSW/rerank/eval 五段

| 日 | 知识点 | 输出 |
|---|---|---|
| D1 (5-22) | RAG 总览 + 文档解析（PDF/MD/表格/OCR） | 卡片 + 3 题 |
| D2 (5-23) | Chunking（fixed/semantic/recursive/parent-child） | 卡片 + 3 题 |
| D3 (5-24) | Embedding 模型选型（BGE/E5/OpenAI/Cohere）+ 中文模型 | 卡片 + 3 题 |
| D4 (5-25) | HNSW / IVF / PQ 索引对比 | 卡片 + 3 题 |
| D5 (5-26) | Hybrid Search（BM25+dense）+ Query Rewrite / HyDE | 卡片 + 3 题 |
| D6 (5-27) | Rerank（cross-encoder / bge-reranker / Cohere / LLM rerank） | 卡片 + 3 题 |
| D7 (5-28) | RAGAS 四指标 + 周复盘 | 公众号草稿 1 |

**周末交付**
- 公众号：《RAG 效果差怎么排查：召回 / 排序 / 生成三段定位法》
- 代码实验：在 FinSight 检索模块上加 hybrid + rerank，跑 RAGAS

---

### Week 2（05-29 → 06-04）── Agent 工程

> 目标：能讲清 ReAct / Plan-Execute / Reflection、Memory、Multi-Agent、Harness

| 日 | 知识点 | 输出 |
|---|---|---|
| D8 (5-29) | Agent vs Workflow vs Chatbot + 不该用 Agent 的场景 | 卡片 + 3 题 |
| D9 (5-30) | ReAct 范式深度拆解（Thought/Action/Observation） | 卡片 + 3 题 |
| D10 (5-31) | Plan-and-Execute / Reflection / Reflexion | 卡片 + 3 题 |
| D11 (6-01) | Tool Use 设计（schema / 并行 / 错误处理 / 重试） | 卡片 + 3 题 |
| D12 (6-02) | Memory（short/long/episodic）+ mem0 / Letta | 卡片 + 3 题 |
| D13 (6-03) | Multi-Agent（supervisor / debate / handoff / swarm） | 卡片 + 3 题 |
| D14 (6-04) | Harness Engineering（拆 learn-claude-code）+ 周复盘 | 公众号草稿 2 |

**周末交付**
- 公众号：《拆解 FinSight：一个自建 Agent 的五层架构》
- 代码实验：给 FinSight 加 Memory 层（mem0 接入）

---

### Week 3（06-05 → 06-11）── Prompt + 工程化

> 目标：Prompt/Context 工程能讲透，能设计 observability + eval

| 日 | 知识点 | 输出 |
|---|---|---|
| D15 (6-05) | Prompt 基础 + system/few-shot + 结构设计模板 | 卡片 + 3 题 |
| D16 (6-06) | CoT / Self-Consistency / Reflection | 卡片 + 3 题 |
| D17 (6-07) | Context Engineering + 长上下文压缩 + Lost in the Middle | 卡片 + 3 题 |
| D18 (6-08) | Function Calling Schema + 结构化输出（JSON/Pydantic） | 卡片 + 3 题 |
| D19 (6-09) | Prompt Caching + Prompt Injection 防御 | 卡片 + 3 题 |
| D20 (6-10) | Observability（LangSmith）+ Eval（RAGAS/AgentBench）+ Cost-Latency | 卡片 + 3 题 |
| D21 (6-11) | 周复盘 + 公众号 | 公众号草稿 3 |

**周末交付**
- 公众号：《Context Engineering 不是 Prompt Engineering 2.0》
- 代码实验：给 FinSight 加 trace（JSONL → LangSmith 风格）+ RAGAS eval

---

### Week 4（06-12 → 06-18）── Transformer & 微调底层

> 目标：被问到底层不慌，能讲 Attention / KV Cache / FlashAttention / DPO / LoRA

| 日 | 知识点 | 输出 |
|---|---|---|
| D22 (6-12) | Transformer 总览 + Self-Attention 推导 + Multi-Head | 卡片 + 3 题 |
| D23 (6-13) | Positional Encoding + RoPE + ALiBi | 卡片 + 3 题 |
| D24 (6-14) | KV Cache + FlashAttention + PagedAttention | 卡片 + 3 题 |
| D25 (6-15) | MoE（Mixtral/DeepSeek-V3）+ Long Context | 卡片 + 3 题 |
| D26 (6-16) | Tokenizer（BPE/中文 token 成本）+ 推理加速综述 | 卡片 + 3 题 |
| D27 (6-17) | SFT / RLHF / DPO（核心三段链） | 卡片 + 3 题 |
| D28 (6-18) | LoRA / QLoRA / 蒸馏 / 量化（GPTQ/AWQ） | 卡片 + 3 题 |

**周末交付（D29–D30, 6-19 → 6-21）**
- 月度复盘
- 公众号 ×2：《KV Cache 一文讲透》、《DPO vs RLHF：为什么 DPO 成了新主流》
- **60–80 题面试题汇总**进飞书 90 多维表
- **FinSight v2**：Memory + Trace + Eval 三件套接入完毕

---

## 三、长期节奏（第 31 天起）

### 每月

- 完成 1–2 个大模块（Month 2 重点：协议层 + Multi-Agent 深化 + Browser Agent）
- 公众号 2–4 篇
- 1 个项目里程碑（如：FinSight 加 MCP server / 竞品分析 MVP / 个人 RAG 上线）
- 月度面试题汇总 60–80 题

### 每周

- 完成 1 个小模块（6–8 个知识点）
- 1 个代码实验进 GitHub
- 10–20 道面试题进飞书
- 1 篇公众号草稿（1500–2500 字）
- 项目更新简历 STAR

### 每日（工作日）

- 1 个知识点 + 1 张飞书卡片（用 `templates/note_template.md`）
- 3 道面试问答
- 1 个项目映射点（FinSight / 竞品 / RAG 怎么挂）
- 1 个公众号选题候选

### 周末合格标准（四 yes）

- [ ] 知识卡片按模板 7 张
- [ ] 面试题库 +10~20 题
- [ ] GitHub +1 个代码实验
- [ ] 公众号 +1 篇草稿
- [ ] 项目（FinSight/竞品/RAG）+1 个推进

---

## 四、240 题分配

| # | 模块 | 题量 | 计划完成周 |
|---|---|---|---|
| 1 | 神经网络基础 | 25 | Month 2 |
| 2 | Transformer & LLM 基础 | 30 | Week 4 |
| 3 | 微调、对齐与压缩 | 30 | Week 4 + Month 2 |
| 4 | Prompt & Context Engineering | 20 | Week 3 |
| 5 | RAG 全链路 | 30 | Week 1 |
| 6 | Agent 工程 | 40 | Week 2 + Month 2 |
| 7 | 协议层 | 15 | Month 2 |
| 8 | Agent 应用扩展 | 15 | Month 2–3 |
| 9 | 工程化与落地 | 35 | Week 3 + Month 2 |
| **合计** | | **240** | |

权重向 Agent 工程（#6, 40）和工程化（#9, 35）倾斜 ── 这是字节/蚂蚁/腾讯 Agent 岗最重的两块。

---

## 五、面试题写法（统一模板）

```markdown
## Q: <问题>

**关键点**：（面试官想听什么 / 这道题考什么）
- 点 1
- 点 2

**标准答法**：（120–200 字，能直接说出口）
...

**加分项**：（讲到能让面试官眼睛一亮）
- ...

**回扣 FinSight**：（怎么自然带到自己项目）
"在 FinSight 里我是这么处理的：..."

**陷阱 / 反问**：（面试官常追问什么）
- ...
```

---

## 六、风险预案

| 风险 | 触发条件 | 应对 |
|---|---|---|
| 学不完 | 周末 4-yes 没达成 | 砍掉该周代码实验，先保卡片+题+文章 |
| FinSight 卡住 | 升级出 bug 影响 demo | 立即 freeze v1，新功能开分支 |
| 公众号没素材 | 当周没产出可写的角度 | 退回写"实测对比"类（成本低、阅读高） |
| 面试突袭 | 字节临时约面 | 暂停学习，转 STAR 复盘 + 高频题串讲 |

---

## 七、立即要做的三件事

1. **建飞书目录**（按 CLAUDE.md §5 的 9 模块 + 90/91/92/93/94）
2. **拆 240 题清单**（按 §四 的分配，每题先写 Q，答案后续补）
3. **D1 开学**（2026-05-22 当晚先写 RAG 总览卡片，跑通节奏）
