# 01 神经网络基础

> **定位**：整个 LLM/Agent 体系的底座。不需要系统学完深度学习课，但被问到不能卡壳。优先级 P3（用到再补）。

## 1. 一句话定位

LLM 的底层是堆叠的神经网络层，理解 forward / backward / 优化器 / 归一化 / 残差，才能听懂为什么现代 LLM 用 SwiGLU 不用 ReLU、用 RMSNorm 不用 LayerNorm、用 AdamW 不用 Adam。

## 2. 知识地图

1. **MLP 与前向/反向传播**：链式法则、计算图
2. **激活函数**：Sigmoid / Tanh / ReLU / GeLU / **SwiGLU**（现代 LLM 标配）
3. **Normalization**：BatchNorm / LayerNorm / **RMSNorm**（LLaMA 系列）
4. **优化器**：SGD / Momentum / Adam / **AdamW**（decoupled weight decay）
5. **梯度问题**：消失 / 爆炸 / 残差连接 / Gradient Clipping
6. **权重初始化**：Xavier / He
7. **Dropout**：训练 vs 推理差异
8. **混合精度**：fp16 / **bf16** / loss scaling
9. **RNN / LSTM / GRU** 及其被 Transformer 取代的原因
10. **Pre-LN vs Post-LN**：现代大模型都用 Pre-LN
11. **学习率 schedule**：warmup / cosine / linear decay
12. **Gradient Checkpointing**：拿计算换显存

## 3. 学习深度

要能做到：

- [ ] 能手推一遍 MLP 的反向传播
- [ ] 能讲清链式法则在 NN 中的作用
- [ ] 能解释为什么 ReLU 缓解梯度消失
- [ ] 能解释为什么现代 LLM 偏好 SwiGLU
- [ ] 能区分 BatchNorm / LayerNorm / RMSNorm，并知道为什么 LLaMA 选 RMSNorm
- [ ] 能解释 Adam 与 AdamW 的差异（decoupled weight decay）
- [ ] 能解释梯度消失/爆炸为什么发生
- [ ] 能解释 LSTM 和残差连接如何缓解梯度问题
- [ ] 能解释 fp16 vs bf16 的差异以及为什么大模型偏好 bf16
- [ ] 能解释 Pre-LN vs Post-LN 为什么 Pre-LN 更稳定

## 4. 高频面试题（15）

1. 推一遍 MLP 的反向传播（链式法则）
2. ReLU / GeLU / SwiGLU 区别？为什么大模型偏好 SwiGLU？
3. BatchNorm / LayerNorm / RMSNorm 区别？为什么 Transformer 用 LayerNorm？
4. 为什么 LLaMA 系列用 RMSNorm 不用 LayerNorm？
5. Adam 和 AdamW 区别？为什么大模型必须 decouple weight decay？
6. 梯度消失/爆炸为什么发生？怎么缓解？
7. 残差连接（skip connection）为什么有效？数学直觉是什么？
8. fp16 vs bf16 区别？为什么现代大模型训练偏好 bf16？
9. 混合精度训练里 loss scaling 解决什么问题？
10. RNN / LSTM 为什么被 Transformer 取代？
11. Dropout 训练和推理时为什么不同？
12. Xavier 和 He 初始化区别？怎么选？
13. 学习率 warmup 为什么有效？warmup steps 怎么定？
14. Pre-LN vs Post-LN：为什么大模型用 Pre-LN？
15. Gradient Checkpointing 用计算换显存的逻辑是什么？

## 5. 跟项目的关系

- **FinSight**：几乎不直接用，但讨论 embedding 模型 / 微调小模型选型时会被问
- **焊接缺陷检测项目**：背书"懂底层 NN"
- **被问到时**：把这块知识当成"地基"，不深入展开，快速带过到 Transformer / RAG / Agent

## 6. 推荐资料

- 3Blue1Brown 神经网络系列（直觉建立，1-2 小时）
- 李沐《动手学深度学习》第 4-9 章
- DeepLearning.ai 第一门课（Andrew Ng，选学）
- LLaMA 论文（RMSNorm 章节）
- AdamW 论文（Decoupled Weight Decay Regularization）

## 7. 公众号选题候选

- 为什么现代 LLM 都用 SwiGLU 而不是 ReLU
- LayerNorm vs RMSNorm vs BatchNorm 一篇讲透
- AdamW 比 Adam 强在哪里？大模型训练必选项

## 8. 学习 checklist

- [ ] 写完 3 张最重要的卡片：SwiGLU、RMSNorm、AdamW
- [ ] 把 15 道面试题进飞书 90 面试题库
- [ ] 选 1 个公众号选题写出来
- [ ] 在 FinSight README 加一段「为什么没微调小模型」的论证（顺便练这块）

## 9. 可跳过

- CNN 细节（ResNet / EfficientNet / MobileNet）
- 经典 ML（SVM / 决策树 / XGBoost）
- 系统数学补课（线代 / 概率 / 信息论完整课程）

用到再查即可。
