# 2026-W52 · 把 AI 塞进逆变器控制板：逆变器端侧 AI

> 标签：#逆变器 #端侧AI #TinyML ｜ 阅读时长：约 5 分钟

## 本周读了什么
- **事件驱动 SNN 查开路故障**：三相逆变器控制板功耗预算常低于 1 W；将电流轨迹 CNN 转为脉冲网络（SNN）按需计算，作者称单次诊断仅耗 11 μJ（比 GPU 降 382 倍）且准确率 100%。
- **策略蒸馏压缩 DRL**：用波动区加权蒸馏把重型强化学习策略压成轻量网络，在千瓦级逆变器平台将推理压至微秒级。
- **亚瓦芯片看“内存墙”**：10 款亚瓦级 MCU/NPU 实测表明，NPU 延迟受访存流量制约（r ≥ 0.98），不能只看 MAC 数。

## 课堂一句带过
> 「给逆变器装 AI 不是搬进机房，而是在微秒节拍和不到 1 瓦功耗里抠出识别与控制能力。」

## 链接
1. [Ultra-Low-Energy Open-Circuit Fault Diagnosis for Three-Phase Inverters](https://arxiv.org/abs/2607.25037) — arXiv / 2026
2. [Model-Free DRL Control for Power Inverters: From Policy Learning to Real-Time Implementation via Knowledge Distillation](https://arxiv.org/abs/2603.07964) — arXiv / 2026
3. [TinyML Hits the Memory Wall: A Benchmark of Ten Sub-Watt Edge Devices](https://arxiv.org/abs/2611.03392) — arXiv / 2026

## 我的一点想法
讲电力电子或单片机时可顺带提醒：离线再准的模型，上控制板也得过微秒周期、片上内存与功耗三关。
