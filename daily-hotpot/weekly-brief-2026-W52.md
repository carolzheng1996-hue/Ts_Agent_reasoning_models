# 时间序列研究周报｜2026-W52

覆盖 12 月 21–25 日工作日晨报；整理时间 2026-12-25（Asia/Shanghai）。论文为作者报告，预印本未经独立复现；日期为首发日，另有说明除外。

## 本周研究重点

- **基础模型｜2026-12-17｜[不规则时间序列预测](https://arxiv.org/abs/2612.29573)**：以事件值与间隔构造冻结 TSFM 输入，预测下一事件数值和时间。**相关性：高**，适用于不规则采样传感器，需检验采样机制。
- **基础模型｜2026-12-08｜[TimeH2O](https://arxiv.org/abs/2612.13597)**：真实数据与合成时序因果模型混合训练零样本概率预测。**相关性：高**，可作为能源预测基线。
- **Agent｜2026-12 卷期｜[TimeAgent](https://ieeexplore.ieee.org/abstract/document/11702530)**：免训练搜索基础模型及上下文窗口并集成预测。**相关性：高**；在线发表具体日期未确认。
- **Reasoning｜2026-12-16｜[Context as Action](https://arxiv.org/abs/2612.26681)**：将语言上下文作为时序世界模型的可组合干预。**相关性：高**，可研究情景预测，须避免未来信息泄漏。
- **Reasoning｜2026-11-09｜[CastReasoner](https://arxiv.org/abs/2611.12285)**：筛选多教师推理轨迹并使用细粒度奖励训练。**相关性：高**，直接面向证据驱动预测。
- **评测｜2026-10-19｜[WhatIf-Bench](https://arxiv.org/abs/2610.26582)**：以多个领域模拟器评测干预预测。**相关性：高**，可检验 Agent 的情景泛化。

## 本周晨报新增收录 GitHub 项目

以下创建、推送日期均为 UTC；新增收录不代表本周创建或发布，功能来自项目自述，未经运行验证。

- **2026-11-29 创建，12-21 推送｜[audit-papers](https://github.com/LHFalcao/audit-papers)**：多 Agent 规划、编码和审查预测研究。**相关性：高**，适合参考实验审计。
- **2026-12-19 创建及推送｜[langgraph-time-series-forecasting](https://github.com/0ut-lier/langgraph-time-series-forecasting)**：以 LangGraph 编排预测、回测和模型路由。**相关性：高**，可参考 Agent harness。
- **2026-12-20 创建，12-21 推送｜[falak-validate](https://github.com/mohamadtarabulsi/falak-validate)**：预测回测、比较和区间校准。**相关性：高**，可作为评测工具候选。
- **2026-12-16 创建，12-20 推送｜[aws-sagemaker-automlv2-forecasting](https://github.com/tamzid2001/aws-sagemaker-automlv2-forecasting)**：托管 AutoML 预测和 Agent 编排示例。**相关性：中**，可参考云端工具集成。
- **2026-12-18 创建，12-21 推送｜[baku-air-quality](https://github.com/fardiab/baku-air-quality)**：空气质量预测结合特征解释、API 和 Agent 集成。**相关性：中**，提供领域案例。
- **2026-10-04 创建，11-23 推送｜[ephemeris-mcp](https://github.com/TensorLink-AI/ephemeris-mcp)**：提供时序基础模型预测 MCP 接口。**相关性：高**，可参考工具层设计。

来源为本周 [21 日](2026-12-21-morning-brief.md)、[22 日](2026-12-22-morning-brief.md)、[23 日](2026-12-23-morning-brief.md)、[24 日](2026-12-24-morning-brief.md)及 [25 日](2026-12-25-morning-brief.md)晨报；检索并非穷尽，推送日期不等同版本发布。
