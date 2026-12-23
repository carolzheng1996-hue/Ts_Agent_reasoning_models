# 时间序列研究晨间简报｜2026-12-23

检索时间：2026-12-23 08:07 CST；窗口：2026-09-23 至 2026-12-23。论文为预印本，效果为作者报告，尚需独立复现。GitHub 日期为 API 返回的 UTC 时间；项目描述不代表已验证运行。

## 基础模型

- **FlexCast**｜2026-11-13 首发｜[arXiv](https://arxiv.org/abs/2611.17862)：通过随机可见上下文与遮蔽目标训练，在统一接口中支持一步预测与迭代细化；作者报告有竞争力的零样本精度及更低推理延迟。**相关性：高**，为 Agent 按延迟与精度选择预测策略提供基础模型候选。

## Agent 与 reasoning

- **CastFSR v3**｜2026-11-08 修订，2026-08-04 首发｜[arXiv](https://arxiv.org/abs/2608.03031)：快速预测形成先验，慢速推理引入上下文，反思阶段检验约束，并以轨迹蒸馏及强化学习训练协调器。**相关性：高**；纳入依据是窗口内修订，不能视为新首发，实验采用历史上下文离线评估。
- **TimeAgent**｜2026-12，期刊卷期｜[IEEE TKDE](https://ieeexplore.ieee.org/abstract/document/11702530)：免训练 Agent 搜索基础模型和输入窗口组合并构建预测集成。**相关性：高**，直接面向模型选择与可解释预测；具体在线发表日未确认，按卷期标注。

## GitHub 新项目

- **langgraph-time-series-forecasting**｜创建及推送 2026-12-19 UTC｜[GitHub](https://github.com/0ut-lier/langgraph-time-series-forecasting)：项目自述使用 LangGraph 和本地 Llama，将回测、模型路由和诊断串成五节点工作流。**相关性：高**，可参考轻量 Agent harness；成熟度与运行效果未经验证。
- **aws-sagemaker-automlv2-forecasting**｜创建 2026-12-16，推送 2026-12-20 UTC｜[GitHub](https://github.com/tamzid2001/aws-sagemaker-automlv2-forecasting)：面向 SageMaker AutoML V2 的时间序列预测和 Agent 编排示例。**相关性：中高**，适合研究托管 AutoML 工具调用及资源清理。
- **baku-air-quality**｜创建 2026-12-18，推送 2026-12-21 UTC｜[GitHub](https://github.com/fardiab/baku-air-quality)：PM2.5 预测项目，结合 XGBoost、时间特征、SHAP、API 与 Agent 集成。**相关性：中**，可作为领域预测工具链案例。

## 检索说明

检索 arXiv 官方页面、IEEE、网页搜索及 GitHub 仓库搜索/API；未确认本次检索发现窗口内全新 reasoning 专项论文，故列出与推理直接相关的 CastFSR 修订。TimeThink 首发为 9 月 11 日，超出窗口；搜索结果中 PipelineTS 和 data-science-mcp 的 GitHub API 推送日期也早于窗口，均已排除。项目创建或推送不等同于正式发布，搜索结果并非穷尽。
