# 08 Agent 应用扩展（Browser / Computer-Use）

> **定位**：Agent 能力边界外推。当前成功率不高、慢、贵，但是字节 UI-TARS、Anthropic Computer Use 这些项目都在卷。优先级 P3（Month 2-3）。

## 1. 一句话定位

Browser Agent 用浏览器操作网页（DOM / 视觉）；Computer-Use Agent 进一步控制整个操作系统。能不能用，关键看任务能不能拆成稳定的"动作 → 观察"循环。

## 2. 知识地图

1. **Browser Agent vs Computer-Use Agent 区别**
2. **浏览器操作**：**Playwright** / **browser-use** / **CDP 协议**
3. **视觉模型**：CLIP / GPT-4V / Claude Vision / 字节 **UI-TARS**
4. **动作空间设计**：click / type / scroll / screenshot / extract
5. **失败恢复**：元素定位失败 / 页面变化 / 弹窗 / 加载超时
6. **评测**：**WebArena** / VisualWebArena / OSWorld
7. **安全边界**：登录敏感账号 / 不越权 / 不绕规则

## 3. 学习深度

- [ ] 理解 Browser Agent 的动作空间设计
- [ ] 能用 Playwright 或 browser-use 写一个简单浏览器任务
- [ ] 知道视觉操作 vs DOM 操作各自适合什么场景
- [ ] 能讨论 Computer-Use 当前的能力边界（成功率不高、慢、贵）
- [ ] 能解释 WebArena 评测体系和当前 SOTA 水位
- [ ] 能讨论 Browser Agent 的安全边界（怎么 gate 危险操作）

## 4. 高频面试题（10）

1. Browser Agent 和普通 API Tool 区别？什么场景必须用浏览器？
2. 视觉操作 vs DOM 操作各自的优缺点？
3. browser-use / Playwright / CDP 怎么选？
4. 页面变化、元素定位失败、动态加载怎么处理？
5. Anthropic Computer Use / 字节 UI-TARS / browser-use 对比
6. Computer-Use 当前的瓶颈在哪？（速度 / 成功率 / 成本）
7. Browser Agent 的安全边界怎么设计？怎么防止越权？
8. WebArena 评测体系是什么？当前 SOTA 大概多少？
9. 多模态 LLM 在 Browser Agent 里的角色是什么？
10. 如何给 Browser Agent 设计 trace 和 replay 机制？

## 5. 跟项目的关系

- **FinSight 扩展**：用 Browser Agent 抓东方财富/同花顺的财报（API 拿不到的部分）—— 这是 v2 候选话题
- **arXiv 自动化 pipeline**（你的旧项目，已用 CDP）：直接背书"懂 Browser Agent"
- **被问到 Browser Agent**：先把 arXiv pipeline 当 case，再讨论 FinSight 的扩展计划

## 6. 推荐资料

- Anthropic **Computer Use** 文档
- GitHub **browser-use**
- 字节 **UI-TARS-desktop**
- **WebArena** 论文
- *Cognitive Architectures for Language Agents* 论文

## 7. 公众号选题候选

- Anthropic Computer Use 到底能做什么不能做什么（实测）
- Browser Agent vs Computer-Use Agent 谁是未来
- 字节 UI-TARS 拆解：国产 Computer-Use 的当前水位

## 8. 学习 checklist

- [ ] 跑通一次 browser-use 的官方 demo
- [ ] 跑通一次 Anthropic Computer Use 的 demo（可选，要钱）
- [ ] 10 道面试题进 90 题库
- [ ] 整理 arXiv pipeline 的 STAR 故事（CDP + 视觉理解）
- [ ] （可选）给 FinSight 加 Browser Agent 子模块抓研报
