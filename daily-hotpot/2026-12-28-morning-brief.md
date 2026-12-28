# 时间序列研究晨间简报｜2026-12-28

检索时间：2026-12-28（北京时间）；范围：2026-09-28 至 2026-12-28。论文日期为 arXiv 首次提交日期，GitHub 日期为 UTC；论文结论均为作者报告，尚需独立验证。本次是窗口内补充，不代表均为今日发布。

## 基础模型

- **UniTFU**｜2026-11-24｜[arXiv](https://arxiv.org/abs/2611.31921)。从多尺度片段提取可复用的局部动态单元，用组合共享规律改善跨领域预测，并以少量目标数据适配。**相关性：高**，直接研究基础模型跨域泛化；七个数据集上的效果仍需外部复现。
- **C2LoRA-TS**｜2026-11-25｜[arXiv / NeurIPS 2026 FMTS workshop](https://arxiv.org/abs/2611.34206)。用文本生成冻结时间序列基础模型的临时 LoRA 参数，在 Time-MMD 的九个领域和三种骨干上评估。**相关性：高**，为 Agent 将文本证据转化为数值预测提供可研究的接口。

## Agent 与推理

- **AdaCast：One Forecast, One World**｜2026-12-01｜[arXiv](https://arxiv.org/abs/2612.01737) · [代码](https://github.com/Xiaoyu-Tao/AdaCast)。维护显式预测状态，通过循环诊断证据缺口，决定检索、过滤、整合、验证与停止。**相关性：高**，同时覆盖预测 Agent 与实例级证据推理；自适应停止及证据选择值得对照回测。

## GitHub 项目观察

以下日期来自 GitHub API，推送日期不等于项目首次发布或特定功能上线；描述依据仓库元数据，成熟度和复现性未验证。

- **generative-agent**｜创建 2026-12-26，最近推送 2026-12-28｜[GitHub](https://github.com/dstark713-oss/generative-agent)。面向金融时间序列的 LLM Agent 与生成模型研究。**相关性：高**，可观察金融序列 Agent 的实验设计；功能细节待核验。
- **ChronoScribe**｜创建 2026-10-11，最近推送 2026-12-27｜[GitHub](https://github.com/Thekigs/ChronoScribe)。仓库介绍称结合语言控制器与专用预测模型，生成结构化计划和有证据支撑的预测。**相关性：高**，适合研究模型编排与证据记录；性能声明尚未独立验证。
- **econometric-skills**｜创建 2026-10-17，最近推送 2026-12-28｜[GitHub](https://github.com/FabianCornejo/econometric-skills)。面向 Agent 的计量分析技能，涵盖时间序列、回归诊断及因果方法。**相关性：中**，可作为分析 Agent 的工具与评估设计参考，并非专门的时间序列基础模型。
- **时间序列预测工作坊**｜创建 2026-12-24，最近推送 2026-12-28｜[GitHub](https://github.com/Zakaria-Karboua/WS_Time-Series-Forecasting-with-RNN-LSTM-GRU-and-AI-Agents)。仓库介绍聚焦 RNN、LSTM、GRU 与 AI Agent。**相关性：中**，可作入门工作流参考，工程成熟度待核验。

## 检索说明

检索了 arXiv 网页及搜索索引、GitHub 仓库搜索 API；关键词包括 time series foundation model、agent、reasoning 和 forecasting。此次未核实到可单独列出的新 harness 或 AutoML 项目，并不意味着窗口内没有相关工作。GitHub 搜索按近期推送排序，不能视为 trending 排名。
