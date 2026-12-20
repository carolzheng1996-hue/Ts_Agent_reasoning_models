# 2026-12-20 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-20 12:05–12:18 CST（Asia/Shanghai）。
- 时间窗口：**2026-09-20 至 2026-12-20**（含首尾）；论文采用 arXiv v1 提交时间，项目采用 GitHub REST API 的创建/发布/更新元数据。日期无法由一手页确认的候选不进入高优先级结论。
- 本日结论：最近一批可访问 arXiv（12 月 17 日）集中出现不规则多变量预测、概率预测和 power-system foundation model 综述；时序 Agent 的可核验新增主要来自 GitHub，仍应先审计可复跑 harness，不能以 README 当作性能证据。

## 今日要点

1. **TSFM 正在向不规则、多变量和带协变量预测收敛。** Query-Structured Diffusion、TimeH2O 和 Chronos v3 都强调这三项能力，但评估必须按 forecast origin 固定外生变量可用版本。
2. **reasoning 的关键是可证伪的时间对齐。** 对 Agent 应持续采用时间戳错位、未来信息注入和滚动回测三类测试，而不是只评价文字解释质量。
3. **光伏预测仍优先处理物理边界与决策目标。** 零功率/容量约束、天气预报 origin-time、校准与 ramp 风险是引入新模型前的首要 harness 条件。

## 1. 时间序列基础模型最新研究

- **2026-12-17｜[Query-Structured Diffusion for Irregular Multivariate Time Series Forecasting](https://arxiv.org/abs/2612.28196)**
  - 摘要：将预测目标表示为查询，面向不规则采样的多变量序列使用扩散生成；意在统一不同观测时间和预测位置的建模。
  - 相关性判断：**高（不规则多变量 TSFM）**。适合传感器/SCADA 缺测场景；应确认观测掩码、未来协变量与插补目标是否严格分离。

- **2026-12-17｜[Koopman-Guided Diffusion for Probabilistic Time Series Forecasting](https://arxiv.org/abs/2612.28221)**
  - 摘要：以 Koopman 动力学结构约束扩散式概率预测，试图把可解释的演化先验与多模态不确定性结合。
  - 相关性判断：**中高（结构化概率 TSFM）**。对功率 ramp 等分布预测有启发；需用 CRPS、覆盖率和极端天气分层检验，而非只比较点预测误差。

- **2026-12-08｜[TimeH2O: A Foundation Model for Time Series Forecasting](https://arxiv.org/abs/2612.13597)｜[项目页](https://timeh2o.ai/)**
  - 摘要：在真实序列和由时序因果模型先验采样出的序列上训练零样本分位数预测模型，并提供已知未来协变量适配器。
  - 相关性判断：**高（通用预测基础模型）**。其“合成因果先验+多预测原点”训练思路可用于数据稀缺的能源时序；排行榜结论仍要以本地、时间切分的复现实验为准。

## 2. 时间序列建模 Agent 最新研究

- **2026-12-19 创建｜[0ut-lier/langgraph-time-series-forecasting](https://github.com/0ut-lier/langgraph-time-series-forecasting)**
  - 摘要：GitHub 元数据显示该项目以 5 节点 LangGraph/Llama 3.2 编排自动回测、模型路由与诊断的多 Agent 预测流程。
  - 相关性判断：**中高（可审计 Agent 原型）**。其回测与路由节点值得检查；下一步应审计是否采用滚动 origin、是否将测试反馈回灌到模型选择。

- **2026-12-16 创建、12-19 更新｜[tamzid2001/aws-sagemaker-automlv2-forecasting](https://github.com/tamzid2001/aws-sagemaker-automlv2-forecasting)**
  - 摘要：维护者描述为 SageMaker AutoML V2 时序预测示例，带 agent-ready 编排和成本清理逻辑。
  - 相关性判断：**中（AutoML 工程 harness）**。可参考训练、部署和资源回收边界；尚无针对 TSFM 或 Agent 效果的独立验证。

## 3. 时间序列 reasoning 模型最新研究

- **2026-12-16｜[Context as Action: Composable Language Interventions for Time-Series World Models](https://arxiv.org/abs/2612.26681)**
  - 摘要：将语言上下文表述为可组合干预，用于时序 world model 的条件预测与反事实建模。
  - 相关性判断：**高（时序 reasoning / 事件条件化）**。适合把天气告警、检修或限电作为有时间边界的行动；必须防范文本事件在预测时点之后才公开的泄漏。

- **2026-11-25｜[Put the World Back: Timestamps Matter in Time Series Reasoning](https://arxiv.org/abs/2611.34848)｜[官方代码](https://github.com/tingrui-huang/timestamps-matter)**
  - 摘要：用删除、替换和错位时间戳的干预检验数值序列与外部事件的真实时间对齐。
  - 相关性判断：**高（reasoning 评测）**。可直接作为时序 Agent 的单元测试：乱序事件、未来公告和错误时区应显著降低/改变模型结论。

## 4. GitHub / Hugging Face 值得跟踪的新项目

- **2026-12-20 创建｜[quantlab-ai/ai-quant-trading](https://github.com/quantlab-ai/ai-quant-trading)**
  - 摘要：项目定位为 Agent、LLM、时序基础模型、MCP 数据服务和基准资料的量化交易索引。
  - 相关性判断：**中（研究雷达 / harness 索引）**。可作为线索源，但该仓库创建时间极近，且面向金融；其中任何模型或回测主张均需回到原始项目验证。

- **2026-12-04 发布｜[amazon-science/chronos-forecasting v3.0.0](https://github.com/amazon-science/chronos-forecasting/releases/tag/v3.0.0)**
  - 摘要：Chronos 官方仓库发布 v3.0.0；该项目提供预训练概率预测模型及相关工具链。
  - 相关性判断：**高（TSFM 基线/生产候选）**。适合列入统一零样本和协变量基线；上线前须检验版本依赖、显存/延迟、分位数校准和缺失数据行为。

## 5. 光功率 / 光伏功率预测最新研究

- **2026-12-17｜[The Evolution of Foundation Models for Power Systems: From Cross-Domain Foundation Models to Grid-Native Intelligence](https://arxiv.org/abs/2612.28845)**
  - 摘要：综述电力系统 foundation model 从跨域迁移到电网原生智能的演化，并讨论预测、运行与控制任务。
  - 相关性判断：**中高（电力/光伏 TSFM 路线图）**。有助于定位 PV 功率预测在电网级基础模型中的数据与安全约束；它是综述而非新的 PV 精度证据。

- **2026-12-01｜[A Discrete-Continuous Mixture Formulation for Diffusion-Based Probabilistic Forecasting of Photovoltaic Power](https://arxiv.org/abs/2612.01749)**
  - 摘要：分离夜间零发电与正功率：分类器估计零值概率，扩散模型预测正功率，以避免无界生成导致负功率。
  - 相关性判断：**高（PV 概率预测）**。对风险型调度最直接；建议按日出日落、限电、容量变更和极端 ramp 分层报告校准与 CRPS。

## 6. DailyArXiv 补检结论与检索说明

- 已直接核验 [DailyArXiv README 的 Time Series 栏](https://github.com/zezhishao/DailyArXiv#time-series)：其标明最后更新为 **2026-11-06**。栏内有窗口内相关论文（如 2026-11-04 的 *fev-bench*），但未覆盖 11 月 6 日以后的新投递，且不存在今日新增条目；因此仅作补检记录，**低优先级**。
- 本轮使用 arXiv 原页/API、GitHub REST API、GitHub 官方 release 页与 DailyArXiv README。当前可访问的 arXiv `time series` 检索最新批次为 2026-12-17；未把搜索摘要中不能由原页确认的发布日期作为结论。
- 下轮优先：检查 `langgraph-time-series-forecasting` 的时间切分实现；在统一光伏数据快照中对 Chronos、TimeH2O 类基线及离散—连续扩散模型评估校准、ramp 与 origin-time 泄漏。
