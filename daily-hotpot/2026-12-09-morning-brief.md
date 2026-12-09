# 2026-12-09 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-09 09:05 CST（Asia/Shanghai）。
- 时间窗口：**2026-09-09 至 2026-12-09**（含首尾）。论文日期采用 arXiv v1 日期；GitHub 项目采用 API 的 `created_at` 或最近 `pushed_at`。只纳入可由原始论文页、会议页或 GitHub API/仓库主页核验的条目。
- 今日增量：没有检出 12 月 9 日新提交且直接命中 TSFM、时序 Agent 或时序 reasoning 的预印本；新增确认 **Nuwa** 的公开仓库（12 月 5 日创建）及一个 12 月 7 日仍活跃的 Agentic forecasting 原型。下列为近三个月内仍值得跟踪的高相关项，不把较早论文的最近代码更新误写成新论文。

## 今日判断

1. **“评测先行”的 Agent 设计正在收敛。** Nuwa 以预算化评测、归因与设计记忆组织时序系统构建；FWBench 则把 Agent 的模型选择置于显式损失—成本约束下。两者都比“LLM 直接报一个预测值”更适合作为可审计研究流水线。
2. **语义和数值职责应分离。** ChronoScribe 的 LLM 只解释指令、选择配置和报告，冻结 TSFM 负责数值轨迹；这是一条可复用的 reasoning 边界，仍须独立滚动回测验证。
3. **GitHub 新项目的证据强弱差异很大。** Nuwa 有论文/会议关联；`agentquant-timeseries-pipeline` 与 `agentic-timeseries` 是小型原型，适合作为工程灵感和 smoke test，不应据其 README 宣称性能结论。

## 1. 时间序列基础模型

- **2026-09-21｜[$t_0$: A Time-Series Foundation Model for Forecasting with Context](https://arxiv.org/abs/2609.24559)**
  - 摘要：开放权重 TSFM，以目标历史、过去协变量和已知未来协变量进行零样本概率预测，并在时间维与变量维交替注意力。
  - 相关性判断：**高（多变量 TSFM / Agent 工具）**。适合成为 Agent 的“协变量可用性—模型调用”工具；Agent 必须阻止把实际未来才可知的协变量错误传入。

- **2026-10-05｜[FreSia: Frequency-Semantic Instantiation and Alignment for Multivariate Time Series Analysis](https://arxiv.org/abs/2610.05726)**
  - 摘要：将频域结构与语义表征结合用于多变量时序分析，关注频率信息和跨变量语义的对齐。
  - 相关性判断：**中高（表示学习 / TSFM 候选）**。可为 Agent 的数据诊断提供频谱与变量关系特征；不是端到端 Agent，也不等同于已验证的通用预测基础模型。

- **2026-12-03｜[Multivariate Time Series Causal Foundation Model with In-Context Learning](https://arxiv.org/abs/2612.05159)**
  - 摘要：以结构因果模型合成轨迹预训练，在给定历史、相似上下文及计划干预时预测多变量未来。
  - 相关性判断：**高（TSFM + 干预预测）**。对需要登记行动与外生干预的时序 Agent 很有价值；合成预训练不构成真实业务因果识别保证。

## 2. 时间序列建模 Agent

- **2026-09（NeurIPS 2026 录用月；来源未给出具体日）｜[Nuwa: Evaluation-Grounded Agentic Construction of Time Series Forecasting Systems](https://openreview.net/forum?id=M7a9vo8Nj6)｜[官方代码，2026-12-05 创建](https://github.com/Oryxo/NUWA)**
  - 摘要：在模块、外生变量和超参数组成的设计空间中，以预算化评测循环提出、测试、归因与保留改动，并将证据写入可复用设计记忆。
  - 相关性判断：**高（时序 AutoML Agent / harness）**。最值得复用的是“评测—归因—记忆”闭环；代码仓库新建且星标为 0，日期精度与工程成熟度均需后续复核，故不据此判断其复现完成度。

- **2026-12-03｜[LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors](https://arxiv.org/abs/2612.05082)**
  - 摘要：LLM 根据参考前缀生成并验证系列专属 Python 异常检测程序，随后通过持久数值程序连续打分，避免逐点调用模型。
  - 相关性判断：**高（编译式时序 Agent）**。适合把昂贵推理限制在设计阶段、把线上判断变成可回放代码；应保存提示、生成代码与非传导式验证证据。

- **2026-12-07 最近推送｜[sriixz/agentic-timeseries](https://github.com/sriixz/agentic-timeseries)**
  - 摘要：研究原型，组合 LLM 规划、确定性分析、FluSight 预测及 NeuralForecast 调参。
  - 相关性判断：**中高（工程原型）**。可借鉴 LLM 与确定性工具分工；项目创建于 2026-08-22、仅 2 星，且不是同行评审结果，应先审查数据切分和可重复脚本。

## 3. 时间序列 reasoning / 评测

- **2026-09-23｜[Forecast Workflow Bench (FWBench): Evaluating Language-Model Decisions with Budgeted Forecast Tools](https://arxiv.org/abs/2609.27385)**
  - 摘要：在 1,251 个电力与共享单车案例中，固定预测工具与模拟容量合约，让 Agent 选择模型、历史窗口和预测期，并按损失—成本目标评分。
  - 相关性判断：**高（reasoning / harness）**。它直接评估“何时买哪种预测”而非单看误差；适合做工具调用策略的基线，但覆盖领域有限，不能替代真实业务回测。

- **2026-10-12｜[ChronoScribe: Semantic-Numerical Specialization for Instruction-Driven Time Series Forecasting](https://arxiv.org/abs/2610.16345)**
  - 摘要：LoRA LLM 解析指令并提出执行路径与上下文长度，确定性规则完成配置；冻结 TSFM 产生分位数预测，LLM 不生成或修改数值预测值。
  - 相关性判断：**高（reasoning 边界 / TSFM 编排）**。可作为 Agent 设计的职责隔离模板；报告的比较仍应以目标数据、未来信息隔离及滚动切分重验。

- **2026-12-03｜[Fit2Mix: Zero-Shot Time Series Forecasting with 2k Parameters](https://arxiv.org/abs/2612.04974)**
  - 摘要：拟合局部动态候选轨迹，以多预测原点回测生成可靠性特征，并学习全预测区间的混合权重。
  - 相关性判断：**中高（可检查的数值 reasoning）**。虽非语言 reasoning 模型，其“候选—回测—混合”链条可被 Agent 审计和复现。

## 4. GitHub 项目观察

- **2026-12-05 创建｜[Oryxo/NUWA](https://github.com/Oryxo/NUWA)**
  - 摘要：NeurIPS 2026 Nuwa 的公开仓库，定位为以评测为依据的 Agentic 时序预测系统构建。
  - 相关性判断：**高（timeseries Agent / AutoML）**。优先拉取并检查实验配置、隐藏评测隔离和设计记忆格式；新仓库目前没有社区使用信号。

- **2026-11-22 创建｜[kenseiAmit/agentquant-timeseries-pipeline](https://github.com/kenseiAmit/agentquant-timeseries-pipeline)**
  - 摘要：以 Semantic Kernel 和 Azure OpenAI 编排六个量化时序分析 Agent，包含 HITL 审批门及绘图执行自修复。
  - 相关性判断：**中（多 Agent 工作流）**。其审批与失败恢复值得参考；仓库尚无星标，且金融回测必须另做成本、滑点与未来数据泄漏审查。

- **2026-12-07 最近推送｜[sriixz/agentic-timeseries](https://github.com/sriixz/agentic-timeseries)**
  - 摘要：以 LLM 计划驱动确定性分析、FluSight 预测和 NeuralForecast 调参的时序研究实验。
  - 相关性判断：**中高（timeseries Agent）**。适合比较计划器与确定性工具边界；创建日期早于窗口（2026-08-22），本项因近窗提交活动而列为“活动项目”，不是新建项目。

- **2026-10-04 创建、2026-11-23 最近推送｜[TensorLink-AI/ephemeris-mcp](https://github.com/TensorLink-AI/ephemeris-mcp)**
  - 摘要：为 Agent 提供 7 个零样本 TSFM 的概率预测、路由与集成 MCP/API 层。
  - 相关性判断：**高（TSFM 工具层）**。很适合接入 Agent 作受控工具调用；上线前要逐模型核对许可证、延迟以及按滚动窗口的真实效果。

## 检索覆盖、日期处理与后续动作

- 本轮检索：arXiv、OpenReview/NeurIPS 关联页、GitHub Search/API（按 `created_at` 与 `pushed_at`）、项目 README，以及 AI HOT 精选论文接口。AI HOT 仅作发现渠道，未单独作为事实性来源。
- 未确认发布日期的论文不按“今日新增”表述：Nuwa 的会议来源只能确认 2026-09 的录用月，故已明确标注日期精度；其代码创建日可由 GitHub API 确认。
- 下一轮优先：核验 Nuwa 仓库是否包含可执行基准与许可；追踪 FWBench 是否公开 harness；对 `agentic-timeseries` 与 `agentquant-timeseries-pipeline` 进行未来信息泄漏、滚动回测和依赖安全审查。
