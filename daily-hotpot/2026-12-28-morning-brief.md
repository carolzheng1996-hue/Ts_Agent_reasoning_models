# 时间序列 Agent / Reasoning 晨报｜2026-12-28

检索时间：2026-12-28（北京时间）；窗口：2026-09-28 至 2026-12-28。按论文首发或项目最近推送日期倒序；项目推送不代表新建或特定功能新增。论文效果均为作者报告。近期未确认新的合格条目，下列是窗口内值得持续关注的工作及本次补检。

- **2026-12-08｜TimeH2O，基础模型**｜[arXiv](https://arxiv.org/abs/2612.13597)：用真实序列与时间因果模型先验生成序列训练零样本概率预测模型。**相关性高**：可作为预测 Agent 的候选基础模型。
- **2026-12-04｜RuleCast，推理与基础模型**｜[arXiv](https://arxiv.org/abs/2612.07602)：将语言模型提出的规则转为冻结预测模型的输入、输出或协变量操作，再用历史回测筛选。**相关性高**：提供从语言推理到数值预测的可验证接口。
- **2026-12-01｜光伏概率预测的离散—连续扩散混合模型**｜[arXiv](https://arxiv.org/abs/2612.01749)：分别建模零发电概率和正发电分布；三座电站 CRPS 相对无界扩散基线改善 11–14%，但另一数据集的模型排序未保持。**相关性高**：直接处理光伏零值和物理边界。
- **2026-11-04｜自适应激活策略**｜[arXiv](https://arxiv.org/abs/2611.06559)：从以往实验学习默认配置，并按数据和预测跨度选择激活函数；作者在 Informer 实验中报告平均 MSE 下降 7.86%。**相关性中**：可启发时序 AutoML 的配置选择；不是 Agent 或基础模型。DailyArXiv 栏目收录该论文。
- **2026-11-03｜CoCo：Context as Covariates**｜[arXiv](https://arxiv.org/abs/2611.05515)：LLM 将文本推理提炼成数值预测和置信度协变量，供时序基础模型使用。**相关性高**：连接多模态推理与预测；DailyArXiv 时序栏目收录。
- **2026-11-03｜TSFLab 项目最近推送**｜[GitHub](https://github.com/D2I-Group/TSFLab) · [仓库元数据](https://api.github.com/repos/D2I-Group/TSFLab)：为编码 Agent 提供时序预测模型、数据集及统一实验工具。**相关性高**：适合作为时序研究 harness 候选；仓库创建于 2026-03-25，推送日期不证明窗口内新建。
- **2026-11-02｜timeseries_forecasting_agent 最近推送**｜[GitHub](https://github.com/bmfmancini/timeseries_forecasting_agent) · [仓库元数据](https://api.github.com/repos/bmfmancini/timeseries_forecasting_agent)：多 Agent 串联数据校验、统计分析、预测和评审。**相关性高**：提供端到端时序 Agent 工作流；仓库创建于 2026-06-02，非窗口内新建。

## DailyArXiv 补检

本次成功读取 [master README 的 Time Series 栏目](https://raw.githubusercontent.com/zezhishao/DailyArXiv/master/README.md)，确认包含上述 11 月 4 日激活策略与 11 月 3 日 CoCo，均在窗口内且与 arXiv 首发日一致。栏目中也有旧论文的新版本，例如 [短期负荷预测](https://arxiv.org/abs/2602.09220) 标为 11 月 3 日版本更新，但首发早于窗口，因此不列为窗口内新论文。栏目并非实时全面索引。

## 检索范围与限制

检索了 arXiv、GitHub 搜索及仓库元数据、DailyArXiv README；未确认窗口内新的光功率或光伏项目可补充。GitHub API 的 pushed_at 仅说明仓库发生推送，需查看具体提交才能判断内容。本文延续此前晨报中仍处窗口内的重点，避免把旧结果误称为今日新发布。
