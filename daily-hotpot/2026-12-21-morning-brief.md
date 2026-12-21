# 2026-12-21 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-21 15:35–15:38 CST；窗口：2026-09-21 至 2026-12-21（含首尾）。论文日期采用 arXiv 首次提交日期；项目注明 GitHub 创建日期。以下按日期倒序，论文结果均为作者报告，未经独立复现。
- 今日重点：冻结的时序基础模型可通过事件间隔接口处理不规则采样；Agent 的在线学习须严格区分预测、结果揭晓和策略更新。光伏预测应同时评估零发电概率和正功率分布。

## 论文与项目（按日期倒序）

- **2026-12-17｜基础模型｜[Time Series Foundation Models Can Be Effective Forecasters for Irregular Time Series](https://arxiv.org/abs/2612.29573)**：以事件值和事件间隔构造输入，使冻结的 TSFM 在无需规则网格插补时预测下一事件的数值及时间。作者报告在 85 条序列和五个 TSFM 上，数值误差优于规则网格接口。**相关性：高**；可用于缺测 SCADA / 传感器场景，需验证不同采样机制及未来信息隔离。
- **2026-12-16｜时序 reasoning｜[Context as Action: Composable Language Interventions for Time-Series World Models](https://arxiv.org/abs/2612.26681)**：研究把语言上下文作为可组合干预，用于时序世界模型的条件预测和反事实建模。**相关性：高**；对天气告警、设备检修和限电事件的条件化有启发，须核实文本在预测时点是否已知。
- **2026-12-08｜基础模型｜[TimeH2O: A Foundation Model for Time Series Forecasting](https://arxiv.org/abs/2612.13597)**：用真实序列及合成时序因果模型的样本训练零样本概率预测模型，并提供未来已知协变量适配器。**相关性：高**；可作为能源数据稀缺情形的基线，应以时间切分评估概率校准。
- **2026-12-01｜光伏预测｜[A Discrete-Continuous Mixture Formulation for Diffusion-Based Probabilistic Forecasting of Photovoltaic Power](https://arxiv.org/abs/2612.01749)**：结合零值概率和正功率的扩散分布，处理光伏数据中大量零发电观测。**相关性：高**；适合比较夜间、日出日落及功率突变下的校准和 CRPS。
- **2026-11-25｜时序 reasoning｜[Put the World Back: Timestamps Matter in Time Series Reasoning](https://arxiv.org/abs/2611.34848)**：通过时间戳干预检查数值序列与外部事件的对齐。**相关性：高**；可将时间错位、时区变化及未来事件泄漏纳入 Agent 评测。
- **2026-10-04 创建｜GitHub / Agent 工具｜[TensorLink-AI/ephemeris-mcp](https://github.com/TensorLink-AI/ephemeris-mcp)**：为 Agent 提供时序预测 MCP 服务，README 描述支持多种零样本基础模型、路由与集成。**相关性：高**；可参考工具接口和预测区间设计，模型效果与依赖需独立核验。GitHub API 显示最近代码推送为 2026-11-23；创建时间不代表本日新增。
- **2026-09-21｜时序 Agent｜[When Tomorrow Becomes Today: Self-Evolving Policies for Agentic Time-Series Forecasting](https://arxiv.org/abs/2609.24862)**：TimEvolve 使用预测结果揭晓后的延迟反馈，持续调整专家信任、Agent 路径和干预强度。**相关性：高**；对在线策略有直接价值，复现时必须按预测、揭晓、更新的时间顺序运行，避免未来标签泄漏。

## DailyArXiv 补检与来源限制

- 已直接检查 [DailyArXiv README 的 Time Series 条目](https://github.com/zezhishao/DailyArXiv#time-series)。其中收录相关窗口内论文，例如 2026-11-03 的 TEMPO 及 2026-11-02 的概率 TSFM 校准研究。README 中部分条目日期可能对应索引或版本更新，不能直接当作首发日期；需逐篇回 arXiv 核对。该栏更新滞后，作为低优先级补充，不用来断言今日无新论文。
- 本次检索 arXiv、GitHub 搜索与 API、DailyArXiv；未发现可核验的本日新论文或项目。项目 README 是维护者描述而非独立性能证据。光伏论文及若干背景条目在前次简报中已出现，保留以覆盖研究主题。
