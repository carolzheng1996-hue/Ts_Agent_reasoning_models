# 时间序列研究晨间简报｜2026-12-24

检索时间：2026-12-24，Asia/Shanghai；范围：2026-09-24 至今。以下为本次发现的窗口内研究，不均为过去 24 小时新发布；论文结论来自作者摘要，尚未独立复现。

## 基础模型

- **2026-11-30｜[Don't Forecast the Noise](https://arxiv.org/abs/2611.41588)**：提出在潜空间预测未来 patch 表征的预训练框架，减轻直接拟合原始噪声的压力。**相关性：高**，为时间序列基础模型预训练目标提供替代方案。
- **2026-11-30｜[Zero-Shot Long-Term Forecasting in Foundation Models for Non-Autonomous Dynamical Systems](https://arxiv.org/abs/2611.41148)**：面向带外部驱动的动力系统，研究无需重新训练的长期零样本预测，强调长期动力学性质。**相关性：高**，适合评估基础模型在长时域的稳定性。

## Agent 与评测

- **2026-10-19 首发，10-21 更新｜[WhatIf-Bench](https://arxiv.org/abs/2610.26582)**：用数据中心、电网、交通和供水模拟器构建半合成干预预测任务；作者报告模型在未见干预值上性能明显下降。**相关性：高**，可用来考察预测 Agent 对外部干预和情景变化的处理；它是评测基准，并非 Agent 系统。

## Reasoning

- **2026-11-09｜[CastReasoner：Learning Evidence-Grounded Reasoning for Context-Aware Time Series Forecasting](https://arxiv.org/abs/2611.12285)**：通过多教师生成并筛选推理轨迹，再进行细粒度奖励训练，把上下文证据与预测关联起来。**相关性：高**，直接研究证据驱动的时间序列推理；效果仍需跨数据集复核。

## GitHub：Agent / harness / AutoML

- **2026-10-04 创建，2026-11-23 最近推送（UTC）｜[ephemeris-mcp](https://github.com/TensorLink-AI/ephemeris-mcp)**：面向 Agent 的时间序列预测 MCP 服务，项目介绍支持多个零样本基础模型、路由和集成预测。**相关性：高**，可作为 Agent 调用 TSFM 的工具层；模型覆盖与性能为项目自述，尚未实测。

本次检索使用 arXiv、GitHub 项目页及 GitHub API；未将窗口外项目或无法核实日期的候选纳入。GitHub 推送日期表示仓库活动，不代表新版本发布。
