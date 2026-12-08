# 2026-12-08 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-08 08:32 CST（Asia/Shanghai）。
- 时间窗口：**2026-09-08 至 2026-12-08**（含首尾）。论文日期为 arXiv v1 提交日；项目日期为 GitHub API 的 `created_at` 或最近 `pushed_at`。仅保留来源页可核验的条目；日期无法确认者降级。
- 增量结论：相对 12 月 7 日，未检出 12 月 4—8 日新提交的、直接命中 TSFM / 时序 Agent / 时序 reasoning 的 arXiv 条目；新增一篇 12 月 4 日的时序 AutoML 方法论文，并复核了有近期活动的代码项目。

## 今日要点

1. **近期研究的主要增量仍在 12 月 3 日。** 因果多变量 TSFM、tokenization 样本规律和年度频率的专用先验，表明 Agent 的模型路由需要依赖频率、协变量和干预可用性，而非通用排行榜。
2. **Agent 的可审计执行链正在成形。** LLMDP-U 将一次 LLM 分析编译成持久的异常检测程序；新发现的时间序列 AutoML 工作则以冻结评测器约束代码改动。两者都适合做“提议—回测—接受”的闭环，而非把语言模型直接当预测器。
3. **GitHub 项目以工具与 harness 为主。** Ephemeris MCP 是 TSFM 调用层；`ts-agents` 提供时序工作流与模型 smoke test；LongHorizon-Harness、AutoAgent 适合承载实验回放，但均需外接严格的滚动时间切分和泄漏门控。

## 1. 时间序列基础模型

- **2026-12-03｜[Multivariate Time Series Causal Foundation Model with In-Context Learning](https://arxiv.org/abs/2612.05159)**
  - 摘要：以结构因果模型合成轨迹预训练，给定历史、相似上下文和计划干预后预测多变量未来。
  - 相关性判断：**高（TSFM + 干预预测）**。适合让 Agent 显式登记行动、混杂假设和可用协变量；不应将合成预训练结果直接视作真实业务因果保证。

- **2026-12-03｜[The Price of a Vocabulary: Finite-Sample Laws for Time-Series Tokenization](https://arxiv.org/abs/2612.05476)｜[代码](https://github.com/Ringhu/price-of-a-vocabulary)**
  - 摘要：分析连续数值离散成 token 时输入/输出词表大小的有限样本规律，提出按有效上下文占用率选粒度。
  - 相关性判断：**高（TSFM 设计/Agent 搜索空间）**。可成为预算化配置搜索的一维；仍需按采样频率和目标指标独立复验。

- **2026-12-03｜[The Price of Generality in Time Series Foundation Models: GRAIN for Yearly Forecasting](https://arxiv.org/abs/2612.05032)**
  - 摘要：将预训练理解为经验贝叶斯先验，讨论通用模型在短、稀缺的年度序列上的额外风险，并给出专用 PFN。
  - 相关性判断：**中高（TSFM 路由）**。支持以频率和历史长度选择专用或通用模型；不是通用 TSFM 必然失效的证据。

## 2. 时间序列建模 Agent

- **2026-12-03｜[LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors](https://arxiv.org/abs/2612.05082)**
  - 摘要：LLM 根据参考前缀生成、验证系列专属 Python 检测程序，后续分数由数值程序持续计算，减少逐点调用。
  - 相关性判断：**高（编译式时序 Agent）**。值得复用“昂贵推理一次、可回放数值执行多次”的模式；上线应保留提示、生成代码及非传导式验证轨迹。

- **2026-12-03｜[MARPA: A Multi-Agent Large Language Model Framework Grounding Personalised Physical Activity Recommendations in Temporal Wearable Data](https://arxiv.org/abs/2612.04820)**
  - 摘要：多 Agent 结合可穿戴时序解释、饮食与用户情境，形成个性化活动建议并以专家评估报告质量。
  - 相关性判断：**中高（时序解释到行动建议）**。结构可借鉴；健康场景、专家主观评测不能外推为通用预测精度。

## 3. 时间序列 reasoning / 自动建模

- **2026-12-03｜[Fit2Mix: Zero-Shot Time Series Forecasting with 2k Parameters](https://arxiv.org/abs/2612.04974)**
  - 摘要：先拟合局部动态候选轨迹，再由多预测原点回测取得可靠性特征，学习全预测区间的混合权重。
  - 相关性判断：**中高（可检查的数值推理）**。候选—回测—混合链条可供 Agent 审计；它不是语言式或因果 reasoning 模型。

- **2026-12-04｜[Beyond Brute-Force AutoML: An AI-Driven Autonomous Method for Time-Series Model Discovery](https://borowiecki.dev/pdf/2612.07372)**
  - 摘要：用 LLM 提议并修改统一的 `predict()` 实现，只有在冻结的隐藏评测流水线上提升时才保留改动；将数据/评测、可变训练脚本和研究指令拆分。
  - 相关性判断：**高（时序 AutoML Agent / harness）**。评测冻结与接受/拒绝闭环很契合研究 Agent；当前来源为作者论文页，建议下轮以 arXiv/代码页补核作者、版本和许可后再提高优先级。

## 4. 光伏功率预测最新研究

- **2026-11-19｜[Explainable AI for Solar PV Power Forecasting: From Model Selection to Trustworthy, Reproducible Deployment](https://arxiv.org/abs/2611.25894)**
  - 摘要：面向日前 PV 功率预测提出包含自动化模型搜索、严格时间切分、保序校准和 XAI 的可复现工作流；论文强调特征选择与验证协议会显著影响结论。
  - 相关性判断：**高（光伏预测评测 / AutoML）**。可作为 Agent 做模型选择与解释输出的约束；目前证据主要来自单站点实验，不能据此断言跨区域泛化。

- **2026-10-29｜[IMPACT: Inverter-Informed Multimodal Learning for Photovoltaic Generation Forecasting](https://arxiv.org/abs/2610.40418)**
  - 摘要：融合历史功率、逆变器级空间云动态、太阳几何和气象状态，进行 10--110 分钟概率 PV 功率预测，并采用在线自适应保序校准。
  - 相关性判断：**高（多变量 / 概率光伏预测）**。逆变器级输入可启发 Agent 做特征可用性检查；不同电站、传感器密度和滚动时间切分下的稳健性仍待复验。

- **2026-09-29｜[Physics-Informed State Space Models for Day-Ahead Photovoltaic Power Forecasting](https://arxiv.org/abs/2610.14014)**
  - 摘要：把太阳几何、辐照度、温度与逆变器限制构成的可微物理基线，与选择性状态空间模型对 NWP 残差的修正结合，用于 24 小时日前预测。
  - 相关性判断：**中高（物理约束建模）**。适合进入 Agent 的“物理基线—残差模型”工具链；论文基于单一公用事业级站点的一年数据，外推能力尚不确定。

## 5. GitHub 项目观察

### 时间序列

- **2026-10-04 创建、2026-11-23 推送｜[TensorLink-AI/ephemeris-mcp](https://github.com/TensorLink-AI/ephemeris-mcp)**
  - 摘要：为 MCP 客户端提供多个零样本时序基础模型的概率预测、路由与集成接口。
  - 相关性判断：**高（timeseries Agent 工具层）**。适合作为工具原型；模型路由、延迟、许可和滚动切分必须单独评测。

- **2026-03-04 创建、2026-11-06 推送｜[fnauman/ts-agents](https://github.com/fnauman/ts-agents)**
  - 摘要：CLI 优先的时序分析工具包，包含可插拔 sandbox、可复用技能、多 Agent 工作流，以及 Chronos-2/TimesFM 等基础模型的 smoke test。
  - 相关性判断：**高（时序 Agent/harness）**。比单一 notebook 更接近可执行研究循环；仓库 star 较少，需先做安全与结果复现审查。

- **2026-08-04 创建、2026-12-01 推送｜[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)**
  - 摘要：长程计算机使用 Agent 的状态持久化、审计和恢复 harness，支持多种 coding-agent 入口。
  - 相关性判断：**中高（通用实验 harness）**。可承载多轮数据检查与报告；它不是时序专用系统，须补充未来信息隔离和指标门禁。

- **2026-04-02 创建、2026-11-25 推送｜[thirdlayerinc/autoagent](https://github.com/thirdlayerinc/autoagent)**
  - 摘要：自主优化 Agent harness 的工程，迭代提示、工具与编排并通过基准评分决定是否保留。
  - 相关性判断：**中（AutoML/harness 方法）**。可借鉴变更—评测—接受/拒绝机制；在时序任务中必须使用未见未来的隐藏滚动验证集。

### 光伏功率预测

- **2024-11-26 创建、2026-09-30 最近推送｜[jerryppeng/HelioTAF](https://github.com/jerryppeng/HelioTAF)**
  - 摘要：论文配套实现，结合天空图像序列、气象特征与时间注意力，面向短期 PV 功率预测。
  - 相关性判断：**中（光伏多模态基线）**。仓库在三个月窗口内有可核验推送，适合作为图像/气象融合复现起点；其创建较早、并非 Agent 或通用 harness，故降为观察项。

## 6. DailyArXiv 补检、检索覆盖与待办

- **DailyArXiv 补检（2026-12-08）**：已检查 [zezhishao/DailyArXiv 的 README「Time Series」板块](https://github.com/zezhishao/DailyArXiv#time-series)及其 README 最新自动更新提交（2026-11-05 22:11 UTC；默认分支为 `master`）。该板块最后条目日期为 **2026-11-04**，虽处于本期三个月窗口内但索引已停滞，不能覆盖 12 月新增预印本。
- **补入/日期一致性结论**：[Chronos-2](https://arxiv.org/abs/2610.41956v1) 与 [TSFM Meets LLM: Context as Covariates](https://arxiv.org/abs/2611.05515v1) 为板块内的相关近窗条目，已在 12 月 7 日简报补入并在本日去重；[Graph Foundation Models Can Become Effective Multivariate Time Series Anomaly Detectors](https://arxiv.org/abs/2611.06441v1) 相关但偏异常检测适配，维持低优先级观察。DailyArXiv 的展示日期是索引日期，故本简报始终以 arXiv v1 日期排序。
- 已检查 arXiv API、作者论文页、GitHub 项目主页/API 元数据及 AI HOT 最新接口；AI HOT 本轮返回异常状态，未将其作为任何事实性条目来源。
- 12 月 4—8 日未发现可确认日期的直接新预印本；该结论只表示本轮覆盖，非领域完备性声明。
- 下轮优先补核 `Beyond Brute-Force AutoML` 的正式预印本和代码，跟踪 LLMDP-U、MTS-CFM 是否开放实现，并按目标数据集的滚动 backtest 验证所有工具项目。
