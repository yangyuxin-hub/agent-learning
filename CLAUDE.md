# CLAUDE.md

本目录是杨雨欣（openaiyyx@gmail.com）的 **Agent 工程岗学习与面试准备工作区**。所有学习笔记的「主存」在飞书知识库，本地目录只放：学习计划、代码实验、面试题草稿、公众号草稿、与 Claude 协作的过程产物。

## 1. 用户画像（给未来的 Claude 看）

- 身份：正在准备 **字节 / 蚂蚁 / 腾讯等 Agent 应用岗 / AI 工程岗** 面试
- 目标岗位画像：Agent 工程师，不是算法研究员
- 已有项目：
  - **FinSight**：自建 A 股研究 Agent（Orchestrator + MainAgent + Skill/Tool + Fact-Check + Commit Protocol + JSONL Observability），是简历主力，也是大部分知识点要回扣的"事实背书"
  - 焊接缺陷检测（旧项目，背书底层 NN 经验）
  - arXiv 自动化 pipeline（已用 CDP，是 Browser Agent 背书）
- 在做的新项目：
  - **竞品分析 Agent 协作系统**（字节 AI 全栈挑战赛 Topic 3，主攻 Multi-Agent）
  - **个人知识库 RAG**（飞书 + PDF + 论文，主攻 RAG 全链路）
- 公众号：**AI工程师学量化**（学一个知识点 = 同时规划 1–3 个选题）
- GitHub：`yangyuxin-hub`

## 2. 学习体系（v4，9 个模块）

按 **飞书目录顺序**（由底到顶）：

1. 神经网络基础
2. Transformer & LLM 基础
3. 微调、对齐与压缩
4. Prompt & Context Engineering
5. RAG 全链路
6. Agent 工程
7. 协议层（Skills / MCP / A2A / ACP）
8. Agent 应用扩展（Browser / Computer-Use）
9. 工程化与落地

按 **实际学习优先级**（抢面试时间）：

- **P1（先学，2–3 周内吃透）**：RAG / Agent / Prompt / 工程化
- **P2（补底层，第 4 周）**：Transformer / 微调
- **P3（用到再补）**：神经网络基础、协议层、Browser Agent

详细学习节奏见 `LEARNING_PLAN.md`。

## 3. 三个项目的定位（面试故事线）

| 项目 | 角色 | 主要承载的知识模块 |
|---|---|---|
| FinSight | 主力项目 | Agent 工程（#6）、RAG（#5）、Prompt（#4）、工程化（#9） |
| 竞品分析 Agent | 第二项目 | Multi-Agent、supervisor 模式、Workflow 编排 |
| 个人知识库 RAG | 第三项目 | RAG 全链路、Eval（RAGAS） |

面试时所有 Agent / RAG 类题目要落回 FinSight，讲「我是这么做的 + 有 X 个 trade-off」。

## 4. 四类沉淀资产

每个知识点必须产出 4 件东西，缺一不算学过：

1. **飞书知识卡片**（按 `templates/note_template.md` 写）
2. **面试问答**（≥3 题，进飞书多维表 90 面试题库）
3. **代码实验**（能跑通的小 demo，进 GitHub）
4. **公众号选题**（1–3 个标题候选）

## 5. 飞书目录（线上主存）

```
Agent 工程岗学习资料库
├── 00 总路线图
├── 01 神经网络基础
├── 02 Transformer & LLM 基础
├── 03 微调、对齐与压缩
├── 04 Prompt & Context Engineering
├── 05 RAG 全链路
├── 06 Agent 工程
├── 07 协议层
├── 08 Agent 应用扩展
├── 09 工程化与落地
├── 90 面试题库（多维表）
├── 91 代码实验记录
├── 92 项目表达素材
├── 93 公众号文章草稿
└── 94 外部资料拆解库
```

本地目录只是**草稿区 + 协作区**，最终归档以飞书为准。

## 6. 本地目录结构

```
D:\claude code\agent学习\
├── CLAUDE.md                  ← 本文件
├── LEARNING_PLAN.md           ← 30 天 + 整体节奏
├── templates/
│   ├── note_template.md       ← 飞书知识卡片模板
│   └── interview_qa.md        ← 面试题写法模板
├── notes/                     ← 待整理进飞书的草稿
├── interview/                 ← 面试题草稿（按模块分文件）
├── experiments/               ← 代码实验
└── posts/                     ← 公众号草稿
```

## 7. 给 Claude 的协作规则

### 默认行为

- **语言**：默认用中文回答
- **风格**：直接给结论 + 解释，不要客套，不要总结废话
- **针对面试场景**：每讲一个知识点都要附带「面试官会怎么问 + 我怎么答 + 怎么回扣 FinSight」三件套
- **针对项目场景**：先问清楚是 FinSight / 竞品分析 / 个人 RAG 里的哪个，再动手

### 写笔记/题/文章时

- 笔记按 `templates/note_template.md` 的 9 段式写
- 面试题按 `Q / 关键点 / 标准答法 / 加分项 / 回扣项目` 五段式写
- 公众号草稿目标读者是「面试官 + 同水位求职者」，开头要有 hook，不要堆定义

### 不要做的

- 不要主动展开成长篇大论；如果回答 >300 字，先问要不要展开
- 不要替我决定项目方向；新增项目/重写代码前先确认
- 不要把笔记直接写进飞书（飞书是终态，本地是草稿）

### 我经常会问的几类问题

1. 「这个知识点怎么准备面试」→ 给 5 道高频题 + 标准答法 + FinSight 怎么挂钩
2. 「帮我把 X 整理成飞书卡片」→ 套模板输出，我手动复制进飞书
3. 「这道题面试官想听什么」→ 拆 3 层：表层答案 / 深层意图 / 加分点
4. 「FinSight 怎么讲这块」→ 给 STAR 结构（Situation / Task / Action / Result）

## 8. 关键外部资料（避免重复推荐）

- Anthropic: Building Effective Agents、Computer Use、MCP spec、Prompt Engineering 文档
- OpenAI: Practical Guide to Building Agents
- LangGraph 文档、LlamaIndex 文档、RAGAS 论文
- GitHub: `learn-claude-code`、`claw0`、`browser-use`、字节 `UI-TARS-desktop`、字节 `DeerFlow`
- 论文：Attention Is All You Need / FlashAttention / vLLM (PagedAttention) / DPO / DeepSeek-R1 (GRPO) / LoRA / QLoRA / Lost in the Middle
- 博客：Jay Alammar (Illustrated Transformer)、Lilian Weng (LLM Agents)

## 9. 当前进度锚点

- 学习体系 v4 已定稿（见本文件 + LEARNING_PLAN.md）
- 飞书知识库目录待建
- 240 题清单待拆分
- 起点日期：2026-05-22（首 30 天 = 2026-05-22 → 2026-06-21）
