# 时间序列 Agent / Reasoning 周报｜2026-W52

汇总范围：2026-12-21 至 2026-12-25 工作日晨报；整理时间：2026-12-25 07:42 CST。以下研究按各晨报所记日期排列，研究结论为作者报告，尚需复现。

## 本周重点

- **2026-12-17｜[不规则序列基础模型](https://arxiv.org/abs/2612.29573)**：通过事件值和间隔调用冻结 TSFM，为不规则采样传感器预测提供接口。
- **2026-12-16｜[Context as Action](https://arxiv.org/abs/2612.26681)**：用语言描述干预，为天气、检修等上下文条件预测提供思路。
- **2026-12-08｜[TimeH2O](https://arxiv.org/abs/2612.13597)**：真实及合成时序数据结合，支持零样本概率预测和已知未来协变量。
- **2026-12-04｜[RuleCast](https://arxiv.org/abs/2612.07602)**：将语言规则转译到冻结 TSFM 接口，用历史回测决定是否采纳。
- **2026-12-01｜[光伏离散—连续扩散预测](https://arxiv.org/abs/2612.01749)**：分开处理零发电与正功率分布，聚焦非负约束和概率校准。
- **2026-11-09｜[CastReasoner](https://arxiv.org/abs/2611.12285)**：训练证据驱动的上下文推理，值得与纯数值基线比较。
- **2026-10-19 首发｜[WhatIf-Bench](https://arxiv.org/abs/2610.26582)**：通过模拟器评估未见干预的情景预测，对闭环 Agent 测试有参考价值。

## 本周晨报发现的 GitHub 项目

按创建日期倒序；创建不代表本周发布，项目功能取自自述，未实测。

- **2026-12-20｜[falak-validate](https://github.com/mohamadtarabulsi/falak-validate)**：预测回测与区间校准，可作为评估 harness 候选。
- **2026-12-19｜[langgraph-time-series-forecasting](https://github.com/0ut-lier/langgraph-time-series-forecasting)**：LangGraph 多 Agent 预测、路由与回测。
- **2026-12-18｜[baku-air-quality](https://github.com/fardiab/baku-air-quality)**：空气质量预测和 Agent 集成案例。
- **2026-12-16｜[aws-sagemaker-automlv2-forecasting](https://github.com/tamzid2001/aws-sagemaker-automlv2-forecasting)**：托管 AutoML 预测与 Agent 编排示例。
- **2026-11-29｜[audit-papers](https://github.com/LHFalcao/audit-papers)**：研究规划、编码和审查工作流。
- **2026-10-04｜[ephemeris-mcp](https://github.com/TensorLink-AI/ephemeris-mcp)**：为 Agent 提供基础模型预测工具接口。

来源：本周仓库内五份晨报、论文原文及 GitHub 项目页。项目成熟度和论文效果均需独立验证。
