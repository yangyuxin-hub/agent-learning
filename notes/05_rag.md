# 05 RAG 全链路

> **定位**：Agent 工程岗最常见、最容易落地的技术栈。要做一个可展示的 RAG 项目，并讲清每一层为什么这么设计。优先级 P1（Week 1 主攻）。

## 1. 一句话定位

RAG = Retrieval-Augmented Generation。给 LLM 外挂"实时知识库"，是企业落地最广的方案。效果好不好 90% 看检索质量（chunk + embedding + rerank），生成只是最后一公里。

## 2. 知识地图

1. **基本流程**：query → retrieve → augment → generate
2. **文档处理**：PDF / HTML / Markdown / 表格 / OCR / metadata
3. **Chunking**：fixed / semantic / recursive / **parent-child** / sliding window / chunk overlap
4. **Embedding**：dense / sparse / 模型选型（BGE / E5 / OpenAI / Cohere）/ 维度 / 相似度
5. **向量数据库**：FAISS / Milvus / Chroma / pgvector / Elasticsearch
6. **ANN 索引**：**HNSW** / IVF / PQ / recall-latency 权衡
7. **检索策略**：dense / sparse / BM25 / **hybrid** / query rewrite / HyDE / multi-query
8. **Rerank**：cross-encoder / **bge-reranker** / Cohere / LLM rerank
9. **生成**：citation / grounded answer / refusal / source attribution
10. **评估**：**RAGAS** / DeepEval / context precision / context recall / faithfulness / answer relevancy
11. **长文档 / 大规模 RAG 的工程问题**
12. **进阶**：GraphRAG / agentic RAG

## 3. 学习深度

- [ ] 能画一遍 RAG 全链路
- [ ] 能解释 chunk size 怎么选（大 vs 小的取舍）
- [ ] 能解释 embedding 解决什么问题
- [ ] 能解释 HNSW 的核心思想
- [ ] 能解释 dense / sparse / hybrid 的区别
- [ ] 能解释 rerank 为什么通常能提升质量
- [ ] 能设计一个企业知识库 RAG 系统
- [ ] **能用三段定位法排查 RAG 效果差的问题**（召回 / 排序 / 生成）
- [ ] 能设计 RAG 评估指标（RAGAS 四指标）
- [ ] 能讲清 RAG 和微调的取舍

## 4. 高频面试题（18）

1. 画一遍 RAG 全链路
2. Chunk size 怎么选？大了和小了各有什么问题？
3. Embedding 模型怎么选？BGE / E5 / OpenAI / Cohere 怎么对比？
4. 中文 embedding 模型有什么推荐？bge-large-zh / m3e / gte？
5. HNSW 的核心思想？为什么比暴力 KNN 快？
6. HNSW vs IVF vs PQ 怎么选？
7. Dense vs Sparse vs Hybrid 检索区别？BM25 + dense 怎么融合？
8. Rerank 为什么有效？cross-encoder vs bi-encoder 区别？
9. **RAG 效果差怎么定位？**（召回 / 排序 / 生成三段排查）
10. RAGAS 的四个指标分别衡量什么？
11. 多轮对话场景下 RAG 怎么做？historical query 怎么处理？
12. Query rewrite / HyDE / multi-query 各自适合什么场景？
13. 长文档（>100 页）的 RAG 策略？parent-child chunking 怎么用？
14. RAG 里怎么处理表格？图片？OCR？
15. 怎么做 citation / source attribution？模型容易乱编 citation 怎么办？
16. RAG 系统怎么应对知识时效性（cache 失效、文档更新）？
17. RAG 和 long-context 模型怎么选？什么时候 RAG 不再必要？
18. GraphRAG 是什么？比传统 RAG 强在哪？

## 5. 跟项目的关系

- **FinSight 直接对应**：Tushare/AKShare 数据接入 + chunking + embedding + retrieval + rerank
- **个人知识库 RAG 项目**（新做，飞书 + PDF + 论文）：主攻这一块
- **评估能力**：用 RAGAS 评测 FinSight 的 answer relevancy
- **STAR 故事候选**：
  - "FinSight 早期 chunk 用 512，回答经常缺上下文，改成 parent-child（512 chunk + 2048 parent）后 faithfulness 从 0.7 → 0.85"
  - "为什么没用 long-context 模型 + 全塞"：成本、attention 退化、lost-in-the-middle

## 6. 推荐资料

- **LlamaIndex 文档**（最全的 RAG 教程）
- **RAGAS** 论文 + 文档
- **bge-reranker** / Cohere Rerank 文档
- *Lost in the Middle* 论文
- Microsoft **GraphRAG** 项目

## 7. 公众号选题候选

- RAG 效果差怎么排查？召回 / 排序 / 生成三段定位法
- BGE / E5 / OpenAI Embedding 实测对比（A 股财报场景）
- HNSW 为什么是当前向量索引的最优解

## 8. Week 1 落地任务（按 LEARNING_PLAN）

- D1 RAG 总览 + 文档解析
- D2 Chunking
- D3 Embedding
- D4 HNSW / IVF / PQ
- D5 Hybrid Search + Query Rewrite
- D6 Rerank
- D7 RAGAS + 公众号草稿《RAG 效果差怎么排查》

**周末交付**：FinSight 检索模块加 hybrid + rerank，跑 RAGAS 基线数据
