# 2026-W53 · 让网络"认得"电网的连线：图神经网络与电网拓扑

> 标签：#图神经网络 #电网拓扑 #潮流计算 ｜ 阅读时长：约 5 分钟

## 本周读了什么
- **拓扑变了，模型别失灵**：固定母线–支路图训练的潮流代理模型，遇到线路停运常会失准。TDD–HBGNN 按实际拓扑把电网拆成基本单元、电压簇和骨干子网，先用灵敏度线性先验求一阶响应，再由分层 GNN 学残差；作者在 IEEE 118 节点和波兰 2746 节点系统未见过的 N–1/N–2 事故下测试，称全网相角误差比六种基线低 2.47–4.20 倍，单例前向耗时 0.161–1.793 ms。
- **局部消息传递"看不远"**：交流潮流雅可比逆阵一般是稠密的，一处注入会影响远处电压。另一篇加一个"全局虚拟节点"，让所有母线两跳可达；作者称在 IEEE 14/39 节点上，5 层模型的 PQ 节点相角 MAE 比 7 层、9 层基线分别低 30.08%、70.19%。
- **落到配电网应用**：国网江苏电科院团队用消息传递 GNN 学节点拓扑特征，再用 GRU 描述不同拓扑间的时序切换，快速评估分布式光伏最大可接入容量。

## 课堂一句带过
> 「电网本来就是一张图——母线是节点、线路是边，图神经网络就是让模型按这张图去'传话'，拓扑一改，话的传法也跟着改。」

## 链接
1. [Hierarchical Graph Neural Network for Probabilistic Power Flow with Grid Topology Contingencies](https://arxiv.org/abs/2610.13495) — arXiv / 2026
2. [Global Virtual Node-Enhanced Graph Neural Networks for AC Power Flow Prediction](https://arxiv.org/abs/2612.45963) — arXiv / 2026
3. [Assessing Distributed Photovoltaic Integration Capacity in Distribution Networks: A Graph-Neural Network-Driven Approach](https://www.techscience.com/energy/v124n3/73434) — Energy Engineering / 2026

## 我的一点想法
讲节点导纳矩阵时可顺带一提：导纳矩阵的稀疏结构就是 GNN 的邻接矩阵，这是学生从"电路图"走向"图学习"最自然的桥。
