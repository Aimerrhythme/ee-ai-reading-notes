# 2026-W49 · 电池还剩几成"元气"：机器学习估计 SOH

> 标签：#储能 #电池管理 #机器学习 ｜ 阅读时长：约 5 分钟

## 本周读了什么
- SOH（健康状态）一般用"当前可用容量 / 额定容量"表示，难点在于现场很少做完整满充满放，测不到真实容量。
- 只给一段放电曲线也行：有研究从任意电压区间截取的不完整放电段估计 SOH，把退化动力学作为物理约束写进网络，MAPE 低于 4%，还能在线识别老化"拐点"。
- 标签少怎么办：先用无标签数据做"循环先后排序"的自监督预训练（CNN-GRU），让模型学会"越老越靠后"，再用仅 1% 且分布不均的标注微调，测试电芯 MAE 1.718%、RMSE 2.329%。
- 从一个数走向一条带区间的曲线：FlowBatt 用流匹配 + 扩散 Transformer，以早期循环容量为条件生成多条可能的 SOH 轨迹，在 5 个公开数据集上轨迹误差低于 2.5%，并给出经验预测区间。

## 课堂一句带过
> 「SOH 就像电池的体检报告：AI 不用把电池'跑一圈马拉松'，看一小段放电曲线就能估出它还剩几成元气。」

## 链接
1. [Real-Time State-of-Health Estimation and Online Degradation Prognosis from Partial Battery Discharge Using Physics-Informed Neural Networks](https://arxiv.org/abs/2608.14764) — arXiv / 2026
2. [Degradation-Aligned Self-Supervised Learning for State of Health Estimation of Lithium-Ion Batteries under Label Sparsity](https://arxiv.org/abs/2608.16612) — arXiv / 2026
3. [FlowBatt: Flow Matching for Probabilistic Battery Degradation Prediction](https://arxiv.org/abs/2611.03150) — arXiv / 2026

## 我的一点想法
讲储能与 BMS 时，先用安时积分和容量衰减曲线让学生理解 SOH 定义，再点出 AI 要解决的三道坎："数据不完整、标签少、要给不确定度"。
