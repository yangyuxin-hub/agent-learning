# 02 Transformer & LLM 基础

> **定位**：理解大模型的核心。让你看懂 LLM 推理、上下文长度、token 成本、显存占用这些工程问题。优先级 P2。

## 1. 一句话定位

Transformer 是现代 LLM 的唯一骨架。讲清 Attention / RoPE / KV Cache / FlashAttention / MoE，才能在工程上判断「为什么这个模型贵 / 慢 / 装不下」。

## 2. 知识地图

1. **整体结构**：Encoder / Decoder / Decoder-only（主流）
2. **Attention**：Self / Multi-Head / Scaled Dot-Product / Causal / Masked
3. **Positional Encoding**：绝对 / 相对 / **RoPE** / ALiBi
4. **Tokenizer**：BPE / WordPiece / SentencePiece + 中文 token 成本问题
5. **训练目标**：causal LM / masked LM
6. **KV Cache**：prefill / decode 两阶段
7. **推理加速**：**FlashAttention** / **PagedAttention** / continuous batching / **speculative decoding** / 量化
8. **LLM 架构演进**：GPT / LLaMA / DeepSeek / Qwen
9. **MoE 架构**：Mixtral / DeepSeek-V3 / MiniMax
10. **Long Context**：YaRN / Sliding Window / Linear Attention（Mamba / MiniMax-01）

## 3. 学习深度

- [ ] 能手画一个 Transformer block
- [ ] 能推 Q/K/V 的维度变换
- [ ] 能解释 Attention 复杂度 O(n²) 的来源
- [ ] 能解释为什么 Attention 要除以 √d_k
- [ ] 能解释 RoPE 相对绝对位置编码的优势
- [ ] 能讲清 tokenizer 怎么影响成本和效果
- [ ] 能解释 KV Cache 怎么省（prefill vs decode）
- [ ] 能解释 FlashAttention 解决的是显存 IO 问题
- [ ] 能解释 PagedAttention 为什么适合服务端推理
- [ ] 能解释 Decoder-only 为什么成为主流
- [ ] 能解释 MoE 怎么"扩参数不扩计算"
- [ ] 了解 Linear Attention / Mamba 的核心思想

## 4. 高频面试题（18）

1. 手画 Transformer block 并讲一遍数据流
2. 推 Multi-Head Attention 的 Q/K/V 维度变换
3. Self-Attention 为什么是 O(n²)？哪一步是瓶颈？
4. 为什么 Attention 要除以 √d_k？（数值稳定性）
5. RoPE 比绝对位置编码好在哪？为什么适合长上下文？
6. Causal Mask 是怎么实现的？为什么 decoder-only 模型需要它？
7. 解释 KV Cache 的工作机制（prefill vs decode）
8. FlashAttention 解决了什么问题？为什么能加速？（IO-aware）
9. PagedAttention 为什么适合服务端推理？（vLLM 核心）
10. Speculative Decoding 怎么工作？为什么能 2-3x 加速？
11. Tokenizer 怎么影响成本和效果？中文 token 为什么贵？
12. Decoder-only 为什么成为 LLM 主流？为什么不再用 Encoder-Decoder？
13. MoE 架构怎么"扩参数不扩计算"？激活参数 vs 总参数？
14. MoE 的负载均衡问题怎么解决？（auxiliary loss）
15. INT8 / INT4 量化原理？GPTQ vs AWQ 区别？
16. YaRN 是怎么扩展上下文长度的？
17. Linear Attention / Mamba 怎么把复杂度降到 O(n)？
18. 上下文 100K 和 1M 的模型，工程上区别在哪？

## 5. 跟项目的关系

- **FinSight**：每次调用 LLM API 都涉及这块 —— token 成本、上下文长度、推理延迟
- **讨论"为什么不微调一个小模型替代 GPT-4o-mini"**：涉及 MoE、量化、KV Cache
- **被问到长上下文（财报 100 页+）**：用 RAG + parent-child chunking，引出 KV Cache 和 long-context 模型的工程取舍

## 6. 推荐资料

- *Attention Is All You Need* 原论文
- *The Illustrated Transformer*（Jay Alammar）
- *The Annotated Transformer*（Harvard NLP）
- *FlashAttention* 论文 + *PagedAttention*（vLLM）论文
- *DeepSeek-V3* / *Mixtral* 技术报告（MoE）

## 7. 公众号选题候选

- 一文讲透 KV Cache：LLM 推理为什么这么省
- RoPE 为什么是 LLM 长上下文的胜利方案
- MoE 是怎么"扩参数不扩计算"的：从 Mixtral 到 DeepSeek-V3

## 8. 学习 checklist

- [ ] 在白纸上能默画 Transformer block（不看资料）
- [ ] 写 3 张核心卡片：Attention、KV Cache、RoPE
- [ ] 18 道面试题进 90 面试题库
- [ ] 选 1 个公众号选题（推荐 KV Cache 那篇）
- [ ] 在 FinSight 项目说明里加一段「token 成本怎么算」
