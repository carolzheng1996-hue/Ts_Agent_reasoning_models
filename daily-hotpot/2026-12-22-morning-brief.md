# 时间序列研究晨间简报｜2026-12-22

检索时间：2026-12-22（中国标准时间）；范围：2026-09-22 至 2026-12-22。来源包括 arXiv、GitHub 仓库搜索及项目页；论文结论为作者报告，预印本尚待独立验证。本期补充近期值得关注的研究，不代表均在昨日首次发布。

## 基础模型

- **Time Series Foundation Models on the Edge**｜2026-11-23，[arXiv](https://arxiv.org/abs/2611.30404)，NeurIPS 2026 TS-LIMITS workshop。比较九种基础模型配置的流式刷新、精度和资源开销；作者报告 TiRex-2 在所测配置中兼顾三项要求。**相关性：高**，为边缘 Agent 选择可持续刷新预测工具提供部署证据；结论限于论文实验。

## Agent 与推理研究

- **TimeOmni-o1**｜2026-10-14，[arXiv](https://arxiv.org/abs/2611.12902)。双向连接时间序列基础模型与 LLM，让基础模型编码序列、LLM 结合文本推理，再以推理结果条件化预测；提出跨 12 个领域的 MMTR 数据集。**相关性：高**，直接连接多模态推理与基础模型预测。
- **Perceive, Solve, Reason**｜2026-10-16，[arXiv](https://arxiv.org/abs/2610.23521)。研究专用序列编码器与感知、求解、推理的分阶段训练；作者报告按阶段训练在其评测中优于混合训练。**相关性：高**，为时间序列 reasoning 能力训练与评估提供方法。
- **L-TSF**｜2026-12-01，[arXiv](https://arxiv.org/abs/2612.01977)。以逻辑启发的形式组织预测假设和适配，先全量微调，再按参数敏感度选择部分参数重训。**相关性：中**，主要是逻辑启发的模型设计，并非证明模型具备显式推理能力。

## GitHub 项目

以下日期为 GitHub API 返回的创建或最近推送时间（UTC），推送不等于新版本发布；项目功能依据仓库描述，未进行代码审计。

- **[audit-papers](https://github.com/LHFalcao/audit-papers)**｜创建 2026-11-29，推送 2026-12-21。面向时间序列预测研究的多 Agent 规划、编码和审查，强调实验及论断可追溯。**相关性：高**，可作为研究 Agent 的审计工作流参考。
- **[langgraph-time-series-forecasting](https://github.com/0ut-lier/langgraph-time-series-forecasting)**｜创建及推送 2026-12-19。描述为基于 LangGraph 与本地 Llama 的多 Agent 预测系统，包含模型路由和回测。**相关性：高**，适合观察 Agent 编排与评测接口；成熟度待验证。
- **[falak-validate](https://github.com/mohamadtarabulsi/falak-validate)**｜创建 2026-12-20，推送 2026-12-21。提供预测比较、避免未来信息泄漏的回测与区间校准。**相关性：高**，可作为预测 Agent 的验证 harness 候选，实际实现与质量需自行核查。
- **[aws-sagemaker-automlv2-forecasting](https://github.com/tamzid2001/aws-sagemaker-automlv2-forecasting)**｜创建 2026-12-16，推送 2026-12-20。SageMaker AutoML V2 时间序列预测示例，包含面向 Agent 的编排。**相关性：中**，提供云端 AutoML 集成思路，使用涉及云资源成本。

检索提示：本期未确认近三个月内可单独归为新发布的时间序列 Agent 论文；上述 Agent 研究条目侧重可用于 Agent 的推理模型，项目则独立列出。GitHub 项目近期推送不代表成熟或经过同行评审。
