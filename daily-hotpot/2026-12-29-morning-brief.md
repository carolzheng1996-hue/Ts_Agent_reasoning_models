# 时间序列 Agent / Reasoning 晨间简报｜2026-12-29

检索时间：2026-12-29（北京时间）；窗口：2026-09-29 至 2026-12-29。论文日期为 arXiv 首次提交日期（UTC）；GitHub 日期标明创建或最近代码推送日期。以下是窗口内值得跟踪的工作，并非均为今日新增；论文效果为作者报告，尚需独立复现。

## 时间序列基础模型最新研究

- **2026-12-08｜TimeH2O**｜[arXiv](https://arxiv.org/abs/2612.13597)。混合真实序列与时间因果模型合成数据，训练零样本概率预测模型，并以单独适配器引入已知未来协变量。**相关性：高**；可作为 Agent 调用的概率预测骨干，需在光伏功率与天气协变量上独立回测。

## 时间序列建模 Agent 最新研究

- **2026-12-01｜AdaCast：One Forecast, One World**｜[arXiv](https://arxiv.org/abs/2612.01737) · [代码](https://github.com/Xiaoyu-Tao/AdaCast)。维护预测状态，逐步诊断证据缺口并决定检索、筛选、整合、验证及停止。**相关性：高**；直接涉及时序预测 Agent 和按实例选择上下文，可对比固定检索策略的成本与误差。

## 时间序列 reasoning 模型最新研究

- **2026-11-09｜CastReasoner**｜[arXiv](https://arxiv.org/abs/2611.12285)。用结构化推理从上下文提取证据、推断动态并与预测先验比较，通过监督微调和强化学习训练。**相关性：高**；适合研究文本证据何时应改变数值预测，推理可靠性及跨域泛化需要验证。

## 光伏功率预测最新研究

- **2026-12-15｜SolarJEPA**｜[arXiv](https://arxiv.org/abs/2612.24096)。以云动态条件化潜在状态预测，并用时间加权对齐处理云变化与辐照度、光伏功率响应间的不确定延迟；作者在三个基准评估完整输入、缺失输入和跨站点迁移。**相关性：高**；可用于研究多模态光伏短期预测与跨站点泛化。

## GitHub 和 HuggingFace 上值得跟踪的项目

日期是 GitHub API 记录的最近推送时间；它不代表项目首次发布或指定功能上线，项目成熟度未经复现验证。

### 时间序列

- **2026-11-03 最近推送｜TSFLab**｜[GitHub](https://github.com/D2I-Group/TSFLab)。面向 coding agent 的时序预测研究工作台，包含模型目录、数据与实验运行器。**相关性：高**；可借鉴 Agent harness 的知识组织与基准复现流程。仓库创建于 2026-03-25，属于窗口内活跃的已有项目。
- **2026-11-02 最近推送｜Time Series Forecasting Agent**｜[GitHub](https://github.com/bmfmancini/timeseries_forecasting_agent)。仓库介绍多阶段数据校验、统计分析、模型选择、预测及审查工作流。**相关性：高**；可参考多 Agent 编排和滚动验证；创建于 2026-06-02，属于窗口内活跃的已有项目。

### 光伏功率预测

本次未核实到创建或推送日期在窗口内、且可确认与光伏功率预测直接相关的新项目；这不代表不存在相关项目。

## DailyArXiv 补检

- **2026-11-04｜激活策略校准**｜[DailyArXiv Time Series 栏](https://github.com/zezhishao/DailyArXiv#time-series) · [arXiv](https://arxiv.org/abs/2611.06559)。根据历史实验为不同任务选择激活函数与位置，证据不足时保留默认设置。**相关性：中**；可作为时序 AutoML 或 Agent 配置决策参考，非 Agent 本身。DailyArXiv 标注日期与 arXiv v1 一致，属于窗口内。
- **2026-11-03｜TSFM Meets LLM: Context as Covariates**｜[DailyArXiv Time Series 栏](https://github.com/zezhishao/DailyArXiv#time-series)。CoCo 将语言模型对文本的推理提炼为预测及置信度协变量供 TSFM 使用。**相关性：高**；连接上下文推理和数值预测。该日期为 DailyArXiv 栏目标注，论文版本及首次提交日期本次未再次核实，因此优先级低于已核实原始日期的条目。

已直接检查 [DailyArXiv master README](https://github.com/zezhishao/DailyArXiv/blob/master/README.md) 的 Time Series 栏；README 标注最后更新 2026-11-06，不能视为覆盖 11 月之后的新论文。栏目还包含较早论文的后续版本，不能仅凭栏目日期认定其首次发表在窗口内。

## 检索范围与限制

本次搜索了 arXiv 网页及索引、GitHub 仓库和 API，并检查 DailyArXiv README；关键词涵盖 time series foundation model、agent、reasoning、forecasting 和 solar/photovoltaic forecasting。未系统检索全部会议、OpenReview、HuggingFace 或 GitHub Trending；未发现不等于不存在。历史简报已介绍过部分条目，本次保留其作为跨方向参照。

---

## 08:12 补充检索

检索时间：2026-12-29 08:12（北京时间）；覆盖窗口：2026-09-29 至 2026-12-29。论文日期为首次提交日期；GitHub 创建和推送日期为 UTC。窗口内补充不代表今天首发；论文结论为作者报告，尚未经独立复现。

## 基础模型：设计选择存在任务权衡

- **Deconstructing Time-Series Foundation Model: From Architecture to Attribution**｜2026-12-21｜[arXiv](https://arxiv.org/abs/2612.35789)。在固定计算预算与统一预训练方案下，逐项比较 tokenizer、位置编码、跨通道注意力、训练目标与合成数据。作者发现，部分卷积 tokenizer 和潜空间预测目标改善分类及异常检测，却增加零样本预测误差。**相关性：高**；提醒 Agent 挑选基础模型时按任务评估，不能只看预测榜单。

## 时间序列 Agent 与推理

本轮未核实到此前晨报未覆盖、且日期在窗口内的新 Agent 或 reasoning 论文。最近值得继续跟踪的两项工作可在 [12 月 28 日晨报](2026-12-28-morning-brief.md) 的 AdaCast 和 [12 月 18 日晨报](2026-12-18-morning-brief.md) 的 Timestamps Matter 查阅；这两项不是本轮新增。前者研究自适应检索与停止，后者检验模型是否真正利用时间戳对齐事件；均需关注可复现性。

## GitHub：Agent、AutoML 与 harness

日期来自 GitHub API；推送只表示仓库有更新，不证明下列功能在该日新增。描述主要依据仓库自述，未运行代码或验证性能。

- **Autonomous-AI-Data-Scientist**｜创建 2026-12-27，推送 2026-12-27｜[GitHub](https://github.com/chaudharyabhay516-png/Autonomous-AI-Data-Scientist)。项目介绍涵盖 AutoML、超参优化、时间序列交叉验证、数据漂移监控与自动报告。**相关性：中**；可作通用数据科学 Agent 和时序验证流程参考，具体实现和成熟度待核验。
- **aws-sagemaker-automlv2-forecasting**｜创建 2026-12-16，推送 2026-12-20｜[GitHub](https://github.com/tamzid2001/aws-sagemaker-automlv2-forecasting)。项目介绍称通过 SageMaker AutoML V2 完成时间序列预测，并面向 Agent 编排与成本清理。**相关性：中高**；适合考察 AutoML 作为 Agent 工具的接入方式，云服务成本与实际功能需自行核实。
- **oceangpt-dsh**｜创建 2026-12-16，推送 2026-12-27｜[GitHub](https://github.com/Ylr9933/oceangpt-dsh)。仓库介绍为 DeepSeek Harness 的海洋数据插件，支持探索数据、绘制 NetCDF 场和评估预测。**相关性：中**；属于时空科学数据的 harness 工具参考，并非通用时序 Agent 基准。
- **skforecast-ai**｜创建 2026-04-29，推送 2026-12-28｜[GitHub](https://github.com/skforecast/skforecast-ai)。较早创建的项目在窗口内仍有代码推送：仓库介绍支持确定性预测流程、生成运行脚本、可选 LLM 解释及 MCP 服务。**相关性：高**；有助于研究 Agent 工具接口和可复现回测；不能仅凭推送时间断言具体功能最近上线。

## 检索与局限

检索了 [arXiv](https://arxiv.org/)、[OpenReview](https://openreview.net/) 搜索索引及 [GitHub 仓库搜索](https://github.com/search?q=time+series+agent&type=repositories)，关键词包括 time series、foundation model、agent、reasoning、forecasting、AutoML 和 harness；GitHub 同时查询创建日期及近期更新。未取得 GitHub Trending 的时间序列专门榜单，上述项目不代表趋势排名。搜索索引有覆盖和时效限制，未发现不等于不存在。
