# 03 微调、对齐与压缩

> **定位**：理解"模型怎么变成可用助手"。面试时要能讲清"为什么要微调、怎么微调、微调和 RAG 怎么选"。优先级 P2。

## 1. 一句话定位

Pretrain → SFT → RLHF/DPO 是模型从「会接话」到「能用」的标准链路；LoRA/QLoRA 让微调能在 24G/48G 显存做；什么时候该微调 vs RAG vs Prompt，是工程岗的核心决策题。

## 2. 知识地图

1. **Pretraining**：next-token-prediction / Scaling Law / Chinchilla
2. **SFT**：instruction tuning / 多轮对话格式
3. **RLHF**：Reward Model / **PPO** / KL 约束
4. **DPO**：Direct Preference Optimization，不显式训练 reward model
5. **GRPO**：DeepSeek-R1 用的 group relative policy optimization
6. **RFT**：Reinforcement Fine-Tuning / Verifiable Reward
7. **RLAIF**：AI Feedback / Constitutional AI
8. **PEFT**：**LoRA** / **QLoRA** / Prefix Tuning / Adapter
9. **蒸馏（Distillation）**：DistilBERT / DeepSeek-R1-Distill
10. **量化部署**：INT8 / INT4 / **GPTQ** / **AWQ**
11. **剪枝（Pruning）**：结构化 vs 非结构化
12. **数据工程**：指令数据 / 偏好数据 / 清洗 / 去重 / 质量评估
13. **决策框架**：微调 vs RAG vs Prompt 怎么选

## 3. 学习深度

- [ ] 能讲清 Pretrain / SFT / RLHF / DPO 四阶段的关系
- [ ] 能说清 SFT 解决什么问题
- [ ] 能说清 RLHF 为什么需要 reward model
- [ ] 能解释 PPO 在 RLHF 中的角色（KL 约束防偏）
- [ ] 能解释 DPO 为什么更简单（loss 直觉）
- [ ] 能解释 LoRA 的低秩矩阵思想
- [ ] 能解释 QLoRA 为什么能降显存（4-bit 量化 + LoRA）
- [ ] 能讲清「什么时候微调 vs RAG vs Prompt」的决策框架
- [ ] 能设计一份 SFT 数据格式
- [ ] 能讲清微调风险：数据质量、灾难性遗忘、过拟合、评估不稳定

## 4. 高频面试题（18）

1. Pretrain / SFT / RLHF / DPO 四阶段分别解决什么问题？
2. SFT 数据集是怎么构造的？多轮对话怎么处理？
3. RLHF 为什么需要 reward model？数据怎么来？
4. PPO 在 RLHF 里干什么？KL 约束起什么作用？
5. DPO 为什么不需要 reward model？loss 直觉是什么？
6. DPO 和 RLHF 各自的优缺点？现在主流选哪个？
7. GRPO 比 PPO 改进了什么？（DeepSeek-R1）
8. RFT 和 RLHF 的核心区别？
9. RLAIF 和 RLHF 的差别？什么时候用 RLAIF？
10. LoRA 的低秩矩阵思想？秩 r 怎么选？
11. QLoRA 为什么能降显存？4-bit 量化怎么和 LoRA 配合？
12. 蒸馏（Distillation）的原理？soft label vs hard label？
13. INT8 / INT4 量化原理？GPTQ 和 AWQ 区别？
14. 什么时候选微调 vs RAG vs Prompt？（决策框架）
15. 灾难性遗忘是什么？怎么缓解？
16. 微调后效果不如基础模型，可能是什么原因？
17. 偏好数据怎么构造？chosen / rejected 怎么收集？
18. 指令数据的质量怎么评估？

## 5. 跟项目的关系

- **FinSight 没用微调**（Prompt + RAG），面试时主动讲"为什么没必要微调"：成本、灵活性、知识时效性、可解释性
- **潜在 v2 升级**：为 FinSight 微调一个专门的"金融报告生成"小模型（候选话题）
- **被问"会不会微调"时**：用 LoRA/QLoRA 实操过一次小项目就能背书（推荐用 HuggingFace TRL）

## 6. 推荐资料

- *DPO* 论文（Direct Preference Optimization）
- *DeepSeek-R1* 论文（GRPO）
- *LoRA* / *QLoRA* 论文
- Anthropic *Constitutional AI* 论文
- HuggingFace **TRL** 库文档（最实用的微调框架）

## 7. 公众号选题候选

- DPO vs RLHF：为什么 DPO 成了微调新主流
- LoRA 系列演进：从 LoRA 到 QLoRA 到 DoRA
- 什么时候微调，什么时候 RAG，什么时候只要 Prompt：一个决策框架

## 8. 学习 checklist

- [ ] 写 3 张核心卡片：SFT、DPO、LoRA
- [ ] 决策框架文章（微调 vs RAG vs Prompt）—— 这是高 ROI 公众号选题
- [ ] 18 道面试题进 90 题库
- [ ] 准备好"为什么 FinSight 没微调"的标准答法（120 字）
- [ ] （可选）跑一遍 LoRA 微调 Qwen2.5-7B 的 demo，能讲实操体感
