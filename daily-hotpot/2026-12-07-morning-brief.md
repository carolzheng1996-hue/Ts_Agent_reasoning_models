# 2026-12-07 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-07 09:12 CST（Asia/Shanghai）。
- 时间窗口：2026-09-07 至 2026-12-07（含首尾）。论文日期采用 arXiv v1 提交时间；代码/项目日期采用 GitHub API 的创建或最近推送时间。只纳入原始论文页、官方代码仓库或官方项目页可核验日期的条目。
- 增量说明：相对 2026-12-06 晨报，本轮新增 12 月 3 日可核验预印本及 GitHub 项目观察项；未发现 12 月 4—7 日新提交、且直接属于四个主题的论文。GitHub star 数和 README 声明会变化，均未作为实验结论。

## 今日要点

1. **TSFM 的“泛化”正在被拆解。** 新工作分别讨论词表粒度、年度低频领域偏移和干预式多变量预测，提示 Agent 不能只按总榜单选择基础模型。
2. **Agent 化更接近“编译一次、数值执行多次”。** LLMDP-U 将 LLM 的一次性分析编译为可保存的异常检测程序，降低逐点调用成本，也让审计与回放成为可能。
3. **工程侧应优先跟踪可验证的 harness。** Ephemeris MCP 暴露多个零样本预测器；LongHorizon-Harness 则提供可恢复、可审计的长程 Agent 外壳。二者需在严格时间切分下二次验证。
4. **光伏预测的近期证据更强调物理约束与校准。** 三篇近窗预印本分别聚焦可复现实验协议、逆变器级空间信息和物理残差建模；它们尚未提供可直接复用的 Agent 结论。

## 1. 时间序列基础模型最新研究

- **2026-12-03｜[Multivariate Time Series Causal Foundation Model with In-Context Learning](https://arxiv.org/abs/2612.05159)**
  - 摘要：MTS-CFM 以时序结构因果模型合成轨迹进行预训练，给定历史、相似轨迹上下文和计划干预后，一次前向预测结果变量及协变量的整段未来，无需任务微调。
  - 相关性判断：**高（基础模型 + 干预预测）**。它把预测对象从“给定历史的延伸”扩展到“给定行动的反事实轨迹”；Agent 使用时须明确干预可执行性、混杂假设及上下文检索边界。

- **2026-12-03｜[The Price of a Vocabulary: Finite-Sample Laws for Time-Series Tokenization](https://arxiv.org/abs/2612.05476)｜[官方代码](https://github.com/Ringhu/price-of-a-vocabulary)**
  - 摘要：从有限样本角度分析连续数值离散为 token 时的输入/输出词表规模，提出按真实上下文占用率而非最坏情况选择粒度，并给出合成与多数据集实验。
  - 相关性判断：**高（TSFM 架构/压缩选择）**。可让 Agent 将 token 化粒度纳入预算化搜索；论文结论不等于所有连续表征模型都适用，仍需以目标频率和 CRPS/点预测指标复验。

- **2026-12-03｜[The Price of Generality in Time Series Foundation Models: GRAIN for Yearly Forecasting](https://arxiv.org/abs/2612.05032)**
  - 摘要：将预训练看作由语料诱导的经验贝叶斯先验，说明通用 TSFM 在样本很短、训练分布稀缺的年度序列上可能出现额外风险，并提出专用 PFN GRAIN。
  - 相关性判断：**中高（TSFM 路由）**。支持 Agent 在频率/历史长度等元数据驱动下选择专用或通用模型，而非把全局榜单第一视为默认解。

- **2026-10-30｜[Chronos-2: A foundation model for multivariate time series forecasting](https://arxiv.org/abs/2610.41956v1)｜[官方代码](https://github.com/amazon-science/chronos-forecasting)**
  - 摘要：针对多变量序列与异构协变量的零样本概率预测基础模型；[DailyArXiv Time Series](https://github.com/zezhishao/DailyArXiv#time-series) 于 11 月 4 日收录的是扩展版本，包含科学案例、校准分析及额外基线。
  - 相关性判断：**高（多变量 TSFM）**。可作为有协变量的预测工具候选；其汇总性能不替代目标业务的时间切分评测，也不应从论文案例推断因果干预能力。

## 2. 时间序列建模 Agent 最新研究

- **2026-12-03｜[LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors](https://arxiv.org/abs/2612.05082)**
  - 摘要：LLM 根据参考前缀的统计画像生成并验证系列专属 Python 检测程序；后续连续异常分数由该程序计算，不再反复调用 LLM，并以固定的无标签融合完成判定。
  - 相关性判断：**高（时序 Agent 的编译式执行）**。适合作为“昂贵推理—持久数值工具”模式的候选；部署时应保存生成程序、提示词、验证轨迹，并在真正在线/非传导式设定重测。

- **2026-12-03｜[MARPA: A Multi-Agent Large Language Model Framework Grounding Personalised Physical Activity Recommendations in Temporal Wearable Data](https://arxiv.org/abs/2612.04820)**
  - 摘要：该多 Agent 框架将可解释的时序活动分析、饮食和用户情境结合，生成个性化活动建议，并由 20 位专家比较不同 Agent 配置的报告质量。
  - 相关性判断：**中高（多 Agent 时序解释）**。价值在于把时序特征解释接入行动建议；其结果针对可穿戴健康场景与专家主观评估，不能直接外推为通用预测 Agent 的精度证据。

- **2026-11-03｜[TSFM Meets LLM: Context as Covariates](https://arxiv.org/abs/2611.05515v1)**
  - 摘要：LLM 将文本上下文压缩为数值化的预测与置信度协变量来引导 TSFM；[DailyArXiv Time Series](https://github.com/zezhishao/DailyArXiv#time-series) 于 11 月 3 日收录该版本。
  - 相关性判断：**高（语言 reasoning → 时序预测接口）**。它将自然语言推断限制为可由数值预测效果检验的中间变量，适合作为 Agent 的可审计接口；合成多模态语料与报告的跨域泛化仍须独立验证。

## 3. 时间序列 reasoning 模型最新研究

- **2026-12-03｜[Fit2Mix: Zero-Shot Time Series Forecasting with 2k Parameters](https://arxiv.org/abs/2612.04974)**
  - 摘要：Fit2Mix 在可见历史内拟合局部动态候选轨迹，再以多预测原点回测得到可靠性特征，并学习不同候选的全预测跨度混合权重；共享参数约 2.4K。
  - 相关性判断：**中高（可检查的预测推理）**。其“候选—历史回测—混合”链条比端到端黑箱更容易被 Agent 检查，但仍属数值决策流程，不应被误称为具备语言式因果推理。

- **2026-12-03｜[TS-Edit: A Model Editing Framework for Adversarial Defense in Time-Series Foundation Models](https://arxiv.org/abs/2612.04835)**
  - 摘要：将因果追踪与 ROME/MEMIT 等模型编辑方法迁移到 TimesFM 2.5，定位对抗扰动影响的前馈层，并以低秩更新修复受损预测。
  - 相关性判断：**中（推理/可解释性安全）**。对 Agent 而言，它提供“定位—修复—检查干净输入漂移”的审计结构；白盒攻击、单模型和基准内设定限制了实际稳健性结论。

## 4. 光伏功率预测最新研究

- **2026-11-19｜[Explainable AI for Solar PV Power Forecasting: From Model Selection to Trustworthy, Reproducible Deployment](https://arxiv.org/abs/2611.25894)**
  - 摘要：围绕日前 PV 功率预测给出自动化模型搜索、时间切分、保序校准与 XAI 的可复现工作流；在 Porto 16.32 kWp 数据上，特征选择的影响大于强算法之间的选择，并指出打乱交叉验证会偏乐观。
  - 相关性判断：**高（光伏预测评测/AutoML）**。可作为 Agent 选择模型与解释输出的评测约束，但单站点、单一气象网格的实验不足以证明跨区域泛化。

- **2026-10-29｜[IMPACT: Inverter-Informed Multimodal Learning for Photovoltaic Generation Forecasting](https://arxiv.org/abs/2610.40418)**
  - 摘要：以历史功率、逆变器级空间云动态、太阳几何和气象状态为四路输入，预测 10–110 分钟的概率 PV 功率，并用在线自适应保序校准修正区间。
  - 相关性判断：**高（多变量/概率光伏预测）**。逆变器级输入可启发 Agent 的特征可用性检查；其报告的优势仍需在不同电站、传感器密度与滚动切分下复验。

- **日期不确定（检索页为 2026-09-29，arXiv 编号为 2610.14014）｜[Physics-Informed State Space Models for Day-Ahead Photovoltaic Power Forecasting](https://arxiv.org/abs/2610.14014)**
  - 摘要：将太阳几何、辐照度、温度与逆变器限制构成的可微物理基线，与选择性状态空间模型对 NWP 残差的修正结合，用于 24 小时日前预测。
  - 相关性判断：**中高（物理约束 TSFM 候选）**。适合放入 Agent 的“物理基线—残差模型”工具链；结果基于一年的单一公用事业级数据，外推与部署鲁棒性待验证。

## 5. GitHub 和 HuggingFace 上值得跟踪的新项目

### 时间序列

- **2026-10-04 创建、2026-11-23 最近推送｜[TensorLink-AI/ephemeris-mcp](https://github.com/TensorLink-AI/ephemeris-mcp)**
  - 摘要：面向 MCP 客户端提供多个零样本时序基础模型的概率预测、模型路由和集成接口；项目 README 列出 Chronos-2、TimesFM、Toto 等模型。
  - 相关性判断：**高（timeseries Agent 工具层）**。可作为 Agent 调用预测器的原型，但路由/集成的比较必须按目标业务的滚动时间切分、延迟和许可逐一验证。

- **2026-03-25 创建、2026-11-03 最近推送｜[D2I-Group/TSFLab](https://github.com/D2I-Group/TSFLab)**
  - 摘要：Agent-first 的时序预测研究工作台，提供已复现模型目录、统一实验运行器、实时滚动轨道和公开排行榜；README 明确该项目不自带 Agent，而为外部 coding agent 提供资源与评测约束。
  - 相关性判断：**高（timeseries harness）**。非常贴合“Agent 保持自身模型/编排，工作台提供可比较实验”的分层；采用前需锁定版本、数据许可证和排行榜的未来信息隔离规则。

- **2026-08-04 创建、2026-12-01 最近推送｜[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)**
  - 摘要：长程计算机使用 Agent 的开源 harness，强调新鲜上下文、持久的验证状态、独立审计和可恢复进度，并支持 Codex/Claude Code 等入口。
  - 相关性判断：**中高（通用 Agent harness）**。非时序专用，却可承载多轮数据检查、实验与报告流程；需自行补齐时序滚动回测、泄漏检查和指标门控。

- **2026-04-02 创建、2026-11-25 最近推送｜[thirdlayerinc/autoagent](https://github.com/thirdlayerinc/autoagent)**
  - 摘要：用于自主改进 Agent harness 的项目：迭代系统提示、工具、配置与编排，在基准评分后保留或丢弃改动。
  - 相关性判断：**中（AutoML/harness 方法论）**。可借鉴其“变更—评测—接受/拒绝”闭环；若用于时序任务，评测器必须是按时间滚动的隐藏验证集，否则会把反复试验优化成回测泄漏。

### 光伏功率预测

- **2024-11-26 创建、2026-09-30 最近推送｜[jerryppeng/HelioTAF](https://github.com/jerryppeng/HelioTAF)**
  - 摘要：论文配套实现，融合天空图像序列、气象特征与时间注意力，用于短期 PV 功率预测。
  - 相关性判断：**中（光伏多模态基线）**。仓库仍在三个月窗口内有推送，适合用作图像/气象融合的复现实验起点；创建时间较早且提交较少，未把它当作成熟 Agent/harness。

## 6. DailyArXiv 补检、检索限制与后续关注

- **DailyArXiv 补检（2026-12-07）**：已核查 [zezhishao/DailyArXiv 的 README「Time Series」板块](https://github.com/zezhishao/DailyArXiv#time-series)及其最新自动更新提交（2026-11-05 22:11 UTC）。该板块最后条目日期为 **2026-11-04**，落在本期三个月窗口内但索引滞后，不能覆盖 12 月的新预印本。
- **补入/去重结论**：其中的 [Chronos-2](https://arxiv.org/abs/2610.41956v1) 与 [TSFM Meets LLM: Context as Covariates](https://arxiv.org/abs/2611.05515v1) 已补入对应栏目，日期分别为 10 月 30 日和 11 月 3 日；[Graph Foundation Models Can Become Effective Multivariate Time Series Anomaly Detectors](https://arxiv.org/abs/2611.06441v1) 相关但偏异常检测适配，暂列观察而未抢占本期重点。另有 [Uncertainty-Aware Joint Generative Modeling of Fault Event Sequences and Sensor Time Series in Solar PV Plants](https://arxiv.org/abs/2611.01425v1)，其为 PV 运维/故障预测而非功率预测，故降为低优先级观察项。

- arXiv 原始 API 的本轮主题检索最新命中为 2026-12-03；12 月 4—7 日没有发现日期可核验、直接相关的新预印本。该结论只代表本次检索覆盖，不代表所有会议网站已完成索引。
- Physics-Informed State Space Models 的搜索结果日期与 arXiv 编号月份不一致，已按日期不确定处理并降低其优先级；下轮应以 arXiv 原始元数据复核后再排序。
- GitHub 检索同时按 `time-series/timeseries + agent` 及 `harness/AutoML + machine learning` 过滤；大量新建的课程、作品集或无实验协议仓库已剔除。
- 下轮优先复查 LLMDP-U 的代码、MTS-CFM 是否公开实现，以及 Ephemeris MCP 的版本/许可证变化；所有“性能”主张仍应与独立复现和目标业务基线对照。
