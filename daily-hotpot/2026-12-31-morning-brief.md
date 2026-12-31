# 时间序列 Agent / Reasoning 晨间简报｜2026-12-31

检索时间：2026-12-31 07:50–08:00（北京时间）；窗口：2026-09-30 至 2026-12-31。按所标日期由近及远排序：论文日期为 arXiv 首次提交日期；项目日期为最近代码推送日期（UTC），不代表功能在当天发布。部分工作已在此前晨报出现，今日补充能源方向并保留重要参照。论文效果均为作者报告，未独立复现。

## 论文与开源项目

- **2026-12-25｜FinnTS｜AutoML / Agent 项目**｜[GitHub](https://github.com/microsoft/finnts) · [仓库元数据](https://api.github.com/repos/microsoft/finnts)。微软财务时间序列预测框架，README 描述自动特征工程、回测、模型选择以及供编码 Agent 调用的技能。**相关性：高**；可参考预测工作流与 Agent 的接口设计。仓库创建于 2021 年，最近推送仅表示仓库活动，具体功能上线时间未核验，未运行代码。
- **2026-12-21｜Deconstructing Time-Series Foundation Model｜基础模型**｜[arXiv](https://arxiv.org/abs/2612.35789)。在统一训练方案下比较 tokenizer、位置编码、跨通道注意力和预训练目标；不同设计对预测、分类和异常检测的影响不同。**相关性：高**；模型选择应按 Agent 实际任务分别验证。
- **2026-12-17｜Time Series Foundation Models Can Be Effective Forecasters for Irregular Time Series｜基础模型**｜[arXiv](https://arxiv.org/abs/2612.29573)。用事件值与事件间隔表示不规则序列，冻结基础模型预测下一个事件的值与时间。**相关性：高**；为处理不规则观测的预测 Agent 提供输入接口选项。
- **2026-12-15｜SolarJEPA｜光伏预测**｜[arXiv](https://arxiv.org/abs/2612.24096)。以云动态条件化潜在状态预测，并用时间加权对齐处理云变化与光伏响应之间的不确定延迟。**相关性：高**；值得评估跨站点迁移、缺失模态及短期功率预测。
- **2026-12-10｜Context in Periods, Not Steps｜光伏 / 基础模型**｜[arXiv](https://arxiv.org/abs/2612.37067)。研究零样本模型的上下文覆盖周期数，并以晴空指数等已知包络进行免训练去趋势。作者报告短上下文三小时误差在两个能源领域下降 27%–46%。**相关性：高**；为冷启动光伏预测设计上下文和预处理提供可检验基线。
- **2026-12-08｜TimeH2O｜基础模型**｜[arXiv](https://arxiv.org/abs/2612.13597)。结合真实序列和时间因果模型生成的合成序列，训练零样本概率预测模型，并以适配器引入未来协变量。**相关性：高**；可作为 Agent 预测工具，与天气协变量驱动的光伏方案比较。
- **2026-12-07｜VOLT｜电力基础模型 / 光伏**｜[arXiv](https://arxiv.org/abs/2612.10678)。利用目标相关协变量进行负荷、光伏和风电零样本预测，支持不同分辨率和预测长度；作者报告其光伏 RMSE 较第二名基础模型降低 13.4%。**相关性：高**；适合比较气象协变量利用与跨站点泛化。
- **2026-12-01｜AdaCast: One Forecast, One World｜预测 Agent / reasoning**｜[arXiv](https://arxiv.org/abs/2612.01737) · [代码](https://github.com/Xiaoyu-Tao/AdaCast)。维护预测状态、识别证据缺口并自适应检索和验证。**相关性：高**；可比较自适应检索对预测准确度和成本的影响。
- **2026-11-23｜Ephemeris MCP｜Agent 工具 / harness**｜[GitHub](https://github.com/TensorLink-AI/ephemeris-mcp) · [仓库元数据](https://api.github.com/repos/TensorLink-AI/ephemeris-mcp)。项目提供面向 Agent 的概率时序预测 MCP 服务，描述支持基础模型路由或集成。**相关性：高**；可研究工具接口和多模型选择。仓库创建于 2026-10-04；最近推送日期不等于功能发布日期，服务与模型未实测。
- **2026-11-04｜From Fixed Defaults to Calibrated Activation Policies｜AutoML**｜[arXiv](https://arxiv.org/abs/2611.06559v1) · [DailyArXiv](https://github.com/zezhishao/DailyArXiv#time-series)。利用历史实验选择预测模型的激活函数及位置，证据不足时保留默认值。**相关性：中**；为预测 Agent 的配置策略提供思路，论文并非 Agent 系统。
- **2026-11-02｜Time Series Forecasting Agent｜Agent 项目**｜[GitHub](https://github.com/bmfmancini/timeseries_forecasting_agent) · [仓库元数据](https://api.github.com/repos/bmfmancini/timeseries_forecasting_agent)。README 描述数据校验、统计分析、模型选择、滚动回测和结果复核的多阶段预测流程。**相关性：高**；可参考 Agent 与确定性统计工具的分工。项目创建于 2026-06-02，最近推送在窗口内；未运行验证。
- **2026-10-20｜Foundation-Style Pretraining for Scalable and Transferable Distributed PV Forecasting｜光伏基础模型**｜[arXiv](https://arxiv.org/abs/2610.27763)。将历史功率、气象观测及未来数值天气预报统一为序列补全任务，以多站点、多时域数据预训练。**相关性：高**；与通用 TSFM 比较时应关注新站点迁移和天气预报可得性。
- **2026-10-14｜TimeOmni-o1｜时序 reasoning**｜[arXiv](https://arxiv.org/abs/2611.12902)。连接时间序列基础模型与语言模型，支持文本和序列的联合理解与生成。**相关性：高**；可研究数值预测与语言推理的信息交换；日期采用 arXiv 首次提交日期，编号月份不等同首发月份。

## DailyArXiv 补检

直接读取 [DailyArXiv master README 的 Time Series 栏](https://github.com/zezhishao/DailyArXiv/blob/master/README.md#time-series)，确认窗口内含上述激活策略论文，栏目日期与其 v1 一致；还包含与光伏运维相关的 [故障事件与传感器联合生成研究](https://arxiv.org/abs/2611.01425v1)（栏目日期 2026-11-01），但它侧重故障场景生成而非直接功率预测，优先级中。栏目最新所标日期为 2026-11-04，不能视为覆盖其后的全部研究；部分条目链接后续版本，栏目日期不能一概当作首次发表日期。

## 检索范围与局限

本次检索 arXiv、GitHub 搜索和仓库 API，并直接检查 DailyArXiv README；关键词覆盖基础模型、Agent、reasoning、AutoML、MCP 和光伏预测。未全面遍历 OpenReview、各会议论文集、Hugging Face 或 GitHub Trending；未发现不代表不存在。项目功能以仓库说明为准，未实际运行。今天为周四，按计划无需生成周报。
