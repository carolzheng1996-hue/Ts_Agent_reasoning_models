# 时间序列 Agent / Reasoning 晨间简报｜2026-12-30

检索时间：2026-12-30 07:35（北京时间）；窗口：2026-09-30 至 2026-12-30。下列条目按所标日期从近到远排列，论文日期为 arXiv 首次提交日期，项目日期为 GitHub 最近代码推送日期（UTC）。窗口内并不意味着今日首次发布；论文效果为作者报告，尚未独立复现。此前晨报已介绍部分工作，本次结合最新检索保留跨方向参照。

## 论文与项目

- **2026-12-29｜skforecast-ai｜Agent / harness 项目**｜[GitHub](https://github.com/skforecast/skforecast-ai) · [仓库元数据](https://api.github.com/repos/skforecast/skforecast-ai)。仓库介绍以 skforecast 构建预测助手，包含确定性决策、运行脚本、可选 LLM 解释及 MCP 服务。**相关性：高**；可参考如何将预测与可复现脚本封装为 Agent 工具。创建于 2026-04-29；最近推送不代表上述功能当天上线，未运行代码。
- **2026-12-28｜Chronos forecasting｜基础模型项目**｜[GitHub](https://github.com/amazon-science/chronos-forecasting) · [仓库元数据](https://api.github.com/repos/amazon-science/chronos-forecasting)。Chronos 系列预训练预测模型的官方代码库，支持将基础模型接入预测工作流。**相关性：高**；可作为 Agent 的概率预测工具候选。仓库创建于 2024-02-23；推送仅证明仓库活动，不能据此认定模型或功能当天发布。
- **2026-12-21｜Deconstructing Time-Series Foundation Model｜基础模型**｜[arXiv](https://arxiv.org/abs/2612.35789)。统一预训练方案下比较 tokenizer、位置编码、跨通道注意力、预训练目标和合成数据对不同任务的影响。**相关性：高**；提示 Agent 选模型时应按预测、分类或异常检测分别评估，而非只依赖单一榜单。
- **2026-12-15｜SolarJEPA｜光伏预测**｜[arXiv](https://arxiv.org/abs/2612.24096)。以云动态条件化潜在状态预测，并以时间加权对齐处理云变化与辐照度、光伏功率响应之间的延迟。**相关性：高**；适合关注多模态短期光伏预测、缺失输入与跨站点迁移。
- **2026-12-08｜TimeH2O｜基础模型**｜[arXiv](https://arxiv.org/abs/2612.13597)。混合真实序列与时间因果模型合成数据，训练零样本概率预测模型，另用适配器处理已知未来协变量。**相关性：高**；可用于评估天气协变量驱动的光伏预测及 Agent 概率预测工具。
- **2026-12-01｜AdaCast：One Forecast, One World｜Agent / reasoning**｜[arXiv](https://arxiv.org/abs/2612.01737) · [代码](https://github.com/Xiaoyu-Tao/AdaCast)。维护预测状态，诊断证据缺口并自适应检索、整合、验证与停止。**相关性：高**；直接关联上下文预测 Agent，可对比固定检索策略的误差与成本。
- **2026-11-04｜From Fixed Defaults to Calibrated Activation Policies｜AutoML**｜[arXiv](https://arxiv.org/abs/2611.06559) · [DailyArXiv 时序栏目](https://github.com/zezhishao/DailyArXiv#time-series)。根据历史实验为预测任务选择激活函数及位置，证据不足时保留默认配置。**相关性：中**；为 Agent 或 AutoML 的实验配置策略提供参考，论文并非 Agent 研究；DailyArXiv 日期与 v1 一致。
- **2026-11-01｜Uncertainty-Aware Joint Generative Modeling of Fault Events and Sensor Time Series in Solar PV Plants｜光伏运维**｜[arXiv](https://arxiv.org/abs/2611.01425) · [DailyArXiv 时序栏目](https://github.com/zezhishao/DailyArXiv#time-series)。融合故障事件与传感器序列，联合生成未来传感器轨迹和事件场景。**相关性：中**；可辅助光伏场景模拟和预测性维护，但并非直接研究光伏功率预测；栏目日期与 v1 一致。
- **2026-10-14｜TimeOmni-o1｜时序 reasoning**｜[arXiv](https://arxiv.org/abs/2611.12902)。双向连接时间序列基础模型与 LLM，使模型读取并生成文本和序列，支持多模态理解与预测。**相关性：高**；可考察文本推理与数值预测之间的信息交换。以 arXiv 页面首次提交日期为准，不能从编号月份推断首发日期。

## DailyArXiv 补检结论

已直接读取 [DailyArXiv master README](https://github.com/zezhishao/DailyArXiv/blob/master/README.md) 的 Time Series 栏；栏目中有窗口内相关论文，上文列出激活策略及光伏场站研究。栏目还收录 [CoCo](https://arxiv.org/abs/2611.05515v1)（标注 2026-11-03），涉及把文本上下文转换为预测协变量；其首次提交日期本次未重新核验，故暂列低优先级。栏目中也有旧论文的后续版本，例如 [Chronos-2](https://arxiv.org/abs/2610.41956v1) 条目日期和项目历史可能引起混淆；应逐篇核查首次提交及版本，不能将栏目日期一律当作首次发表日期。README 时序栏目目前最新条目标注 2026-11-04，不能视为覆盖此后所有论文。

## 检索范围与局限

本次检索 arXiv、ACL Anthology、GitHub 搜索及仓库 API，并直接补检 DailyArXiv README；关键词覆盖 time series foundation model、forecasting、agent、reasoning、AutoML、harness 与 photovoltaic。未全面遍历 OpenReview、各会议论文集、Hugging Face 或 GitHub Trending；未发现不代表不存在。GitHub 项目描述以仓库自述为准，功能与成熟度未经代码运行验证。

## 08:06 补充检索

- **2026-12-17｜不规则序列的基础模型接口**｜[arXiv](https://arxiv.org/abs/2612.29573)。将每次事件表示为观测值与相邻事件间隔，让冻结的 TSFM 同时预测下一事件的值和时间，无须先插值到规则网格。作者报告在 Time-IMM 的五个 TSFM 上，事件接口的归一化值误差均低于规则网格接口。**相关性：高**；为时序 Agent 处理稀疏、不规则输入提供工具接口选择，结果尚需独立复现。
- **2026-12-03｜Fit2Mix**｜[arXiv](https://arxiv.org/abs/2612.04974)。使用局部拟合与历史多起点回测生成候选预测和组合权重，共享预训练参数仅 2,430 个。**相关性：高**；可作为资源受限环境下 Agent 的轻量预测候选；参数规模不包含每次请求中的局部拟合工作，性能为作者报告。
- **2026-12-02 首发，12-14 修订｜Decision-Aligned Reinforcement Learning**｜[arXiv](https://arxiv.org/abs/2612.03928)。以决策成本而非单纯预测误差优化时序基础模型，研究排班、云资源和发电机组调度。**相关性：高**；为预测 Agent 的下游评价提供成本导向视角，论文并非 Agent 系统，效果为作者报告。
- **2026-12-24 创建，12-29 最近推送（UTC）｜Time Series Forecasting with RNN, LSTM, GRU, and AI Agents**｜[GitHub](https://github.com/Zakaria-Karboua/WS_Time-Series-Forecasting-with-RNN-LSTM-GRU-and-AI-Agents) · [元数据](https://api.github.com/repos/Zakaria-Karboua/WS_Time-Series-Forecasting-with-RNN-LSTM-GRU-and-AI-Agents)。仓库描述关注循环神经网络与 AI Agent 时间序列预测。**相关性：中**；可作为教学或原型线索，成熟度及 Agent 实现未核验，最近推送不代表功能发布。
- **2026-12-04 创建，12-29 最近推送（UTC）｜AI4TS**｜[GitHub](https://github.com/TimeSeries-AI/AI4TS) · [元数据](https://api.github.com/repos/TimeSeries-AI/AI4TS)。仓库描述面向人和 Agent 提供时间序列分析开放数据与评估协议。**相关性：高**；值得检查其数据和评估协议是否适合构建时序 Agent 基准，具体内容及可用性尚未运行验证。

补充检索时间：2026-12-30 08:06（北京时间）；使用 arXiv 页面和 GitHub 仓库搜索 API。新增条目均处于三个月窗口，项目日期分别指创建和最近推送，不等同于功能发布日期。
