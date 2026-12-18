# 2026-W51 · 让大模型带着条文查规程：大模型读电力标准

> 标签：#大模型 #电力标准 #RAG ｜ 阅读时长：约 5 分钟

## 本周读了什么
- **并网规程检索（GridCodex）**：通用 RAG 查电网并网导则容易漏条文；引入多阶段查询改写与 RAPTOR 分层检索后，作者称答题质量提升 26.4%、召回率提高 10 倍以上。
- **规程本体 + 求解器分工（Grid Agents）**：用 Grid Ontology 管理持续更新的法规与标准，要求回答附条款出处，数值校验交给成熟求解器，最终决策留给工程师。
- **把 IEC 标准嵌进助手（CONDUCTOR）**：单靠设备命名让大模型猜角色易出错；接入 IEC CIM/CGMES 标准语义层并标明事实来源后，37 项中压与 30 节点任务准确率从 55% 升至 97%。
- 共同趋势：大模型读规程的核心不是"背条款"，而是检索留痕、标准对齐与求解器兜底。

## 课堂一句带过
> 「大模型读电力规程就像开卷考：必须先翻到条文标出出处，算数值交给专业软件，不能靠记忆拍脑袋。」

## 链接
1. [GridCodex: A RAG-Driven AI Framework for Power Grid Code Reasoning and Compliance](https://arxiv.org/abs/2508.12682) — arXiv / 2025
2. [An Agentic Framework for Automated Power System Studies and Grid Connection Assessment](https://arxiv.org/abs/2611.03534) — arXiv / 2026
3. [The Grid's Own Language: A Common Information Model Layer for LLM Grid Assistants](https://arxiv.org/abs/2611.20026) — arXiv / 2026

## 我的一点想法
讲供配电或并网规范时，不妨提醒学生：用 AI 查国标、行标时一定要让它给条款编号并回原文核对，防止"一本正经编标准"。
