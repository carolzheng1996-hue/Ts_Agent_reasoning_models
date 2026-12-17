# 2026-12-17 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-17 09:12–10:18 CST（Asia/Shanghai；10:18 复检 arXiv 新批次）。
- 时间窗口：**2026-09-17 至 2026-12-17**（含首尾）。论文日期采用 arXiv v1 提交日；项目日期采用 GitHub API 的创建、推送或仓库更新时间。只有可由一手页面确认日期的条目列为主条目。
- 本日结论：**本轮最值得跟进的是从“逐点预测”走向“物理状态表征与路径级不确定性”的 TSFM 能力。** Saturn 显式追求对物理动态的紧凑表示；AskTwice 以额外一次查询把冻结分位数预测器变成路径生成器。10:18 的 arXiv 复检还发现 Context as Action：它将语言干预编译为时间序列 world model 的可组合上下文，值得作为受约束 reasoning 候选，而非直接当作通用 Agent 结论。

## 今日要点

1. **TSFM 的评测对象正在扩展。** 除逐点误差外，物理状态、漂移/事件和整段路径的风险都应作为模型路由的目标；只按 MSE 选模型不足以支撑生产 Agent。
2. **reasoning 应受可验证工件约束。** AskTwice 的相关结构来自模型的两次数值输出，LLMDP-U 则把一次性 LLM 推理编译为可审计检测程序；两者都比“只给解释文本”更容易离线复核。
3. **项目关注点是评测纪律而不是仓库热度。** 新项目 `timeseries-harness`、持续更新的 RigorML 与 Chronos/AutoGluon 都可提供候选工具面，但必须固定数据版本、forecast origin、checkpoint 与预算后再比较。

## 1. 时间序列基础模型最新研究

- **2026-12-16｜[READit: Rapid and Efficient Attention-based Distillation for Irregularly Sampled Light Curves](https://arxiv.org/abs/2612.26645)**
  - 摘要：面向异步多波段观测序列，采用教师—学生自蒸馏、时间锚定和物理启发的数据增强，在约 210 万条光变曲线上预训练；作者报告其训练开销低于对比式目标，并在分类、零样本/少样本迁移上优于所比较的时序和天文基线。
  - 相关性判断：**中高（不规则采样 TSFM）**。对光伏站传感器缺失、不同采样频率的表征学习有方法学价值；领域从天文到能源的迁移仍须以时间顺序和站点隔离验证，不能由论文内基准直接推断。

- **2026-12-15｜[Saturn: the frontier time-series foundation model for physical systems](https://arxiv.org/abs/2612.23735)**
  - 摘要：提出 CAFE 基准，以 46 个公开传感器数据集评估冻结表征对运行状态、漂移和事件的支持能力；Saturn 以时间拉伸预测和对比目标学习物理动态表示，作者报告 10M/20M 模型在该基准的 Elo 领先于更大的通用预测器。
  - 相关性判断：**高（物理系统 TSFM）**。适合制造、机器人、能源等 Agent 的“状态识别—异常/事件处理”前置表征；但 CAFE 的任务构造与合成预训练数据都需要在目标传感器、故障定义和未来可得协变量下重新验证。

- **2026-12-14｜[MTSFM: A Manufacturing Time-Series Foundation Model from Heterogeneous Industrial Data](https://arxiv.org/abs/2612.21660)**
  - 摘要：以 11 个制造领域的异构工业数据做持续预训练，覆盖过程预测与故障分类；作者报告相对通用 backbone 的预测和分类改善。
  - 相关性判断：**高（领域 TSFM）**。可比较“通用 checkpoint + 行业适配”与从头训练；Agent 仍须按产线、工况与时间做隔离切分，不能只依赖随机切分平均分。

- **2026-12-12｜[Predictive Sparse Autoencoders: A JEPA Objective for Mechanistic Interpretability of Time-Series Foundation Models](https://arxiv.org/abs/2612.19921)**
  - 摘要：用 JEPA 风格目标从 TSFM 激活中提取稀疏字典，目标是分离斜率、极值、尖峰、趋势和季节性等可解码概念。
  - 相关性判断：**中高（TSFM 可审计性）**。可为 Agent 的模型选择和报警提供中间证据，但不应把激活可解释性当作预测可靠性或因果有效性的替代指标。

## 2. 时间序列建模 Agent 最新研究

- **2026-12-10｜[WindSage: An Agentic Sequential Expert Fusion Framework for Wind Power Forecasting under Extreme Weather](https://arxiv.org/abs/2612.16954)**
  - 摘要：将多个风电预测器视为工具专家，让 LLM 按时点分配融合权重；先以数值监督建立工具使用，再按自身执行结果迭代策略。作者在六座电站报告优于最佳单专家和若干 Agent 基线。
  - 相关性判断：**高（能源时序 Agent）**。对光伏/负荷 Agent 的启发是把“模型权重”作为受监督、可回放的动作；每次融合必须保存当时气象版本、专家预测、动作和标签揭晓后的评分。

- **2026-12-05｜[Nuwa: Evaluation-Grounded Agentic Construction of Time Series Forecasting Systems](https://openreview.net/forum?id=M7a9vo8Nj6)｜[官方代码](https://github.com/Oryxo/NUWA)**
  - 摘要：Agent 在受控空间修改编码器、外生变量或超参数，依据验证误差决定接受、继续或停止；官方仓库公开 forecasting run 记录。
  - 相关性判断：**高（评测驱动建模 Agent）**。Design Memory 应只读取验证证据，最终测试集必须完全隔离，否则自进化会退化为对测试集搜索。

- **2026-12-04｜[Beyond Brute-Force AutoML: An AI-Driven Autonomous Method for Time-Series Model Discovery](https://arxiv.org/abs/2612.07372)**
  - 摘要：LLM 修改预测函数、运行冻结评测，只保留改进；论文同时承认单一留出窗口可能产生选择偏差。
  - 相关性判断：**高（AutoML Agent）**。可借鉴“可变代码 + 不可变评测”边界；实践中应补 rolling-origin、封存终测集和实验预算上限。

## 3. 时间序列 reasoning 模型最新研究

- **2026-12-16｜[Context as Action: Composable Language Interventions for Time-Series World Models](https://arxiv.org/abs/2612.26681)｜[官方代码与基准](https://github.com/AAU-Multimodal-Reasoning-Research-Group/context-as-action)**
  - 摘要：把语言描述的干预表示为可组合的上下文动作，并用于条件化时间序列 world model；论文标注为 AAAI 2027 主会录用，代码和基准已公开。
  - 相关性判断：**高（受约束时序 reasoning / world model）**。适合研究“文字规则或操作如何改变未来轨迹”，但应把语言干预映射到可审计、可执行的变量变更，并对未见干预、反事实有效性及文本—数值对齐逐项复核；它不是完整的自治建模 Agent。

- **2026-12-14｜[Ask Twice: Turning a Frozen Quantile Forecaster into a Path Generator](https://arxiv.org/abs/2612.23306)**
  - 摘要：对同一冻结预测器分别查询原序列与一阶差分，以两次输出推导未来相邻时点相关性，在保持分位数边际的同时采样整段路径；作者在 32 个发布后目标来源上报告峰值 CRPS 相对历史 AR(1) copula 降低。
  - 相关性判断：**高（路径级 reasoning / 风险决策）**。可支持超阈值、到峰时间等路径决策；应独立检验边际校准、相关性稳定性、极端天气/突变和额外一次前向计算的延迟成本。

- **2026-12-06｜[RECAST: Context-Aware Forecast Revision via Large Language Models](https://arxiv.org/abs/2612.09949)**
  - 摘要：比较 TSFM 选择、代码生成和直接修订三类 LLM 增强方式，并提出以文本上下文修订 TSFM 数值预测。
  - 相关性判断：**高（TSFM+文本 reasoning）**。适合评估 Agent 是该“选模型”还是“改预测”；文本必须按 forecast origin 的发布时间过滤，以防新闻或报告泄漏未来。

- **2026-12-03｜[LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors](https://arxiv.org/abs/2612.05082)**
  - 摘要：LLM 基于参考前缀生成并验证序列专用 Python 检测程序，后续数值评分不再调用 LLM；作者的主要结果包含 transductive 设置。
  - 相关性判断：**高（可执行 reasoning 工件）**。适合接入 sandbox、静态扫描和复跑 harness；transductive 结果不能直接外推为在线检测能力。

## 4. GitHub / Hugging Face 值得跟踪的新项目

### 4.1 时间序列

- **2026-12-15 最近推送｜[arav7781/timeseries-harness](https://github.com/arav7781/timeseries-harness)**（2026-12-14 创建）
  - 摘要：供应链预测/计划 Agent harness；README 与首个发布提交说明 LLM 只负责规划/解释，数值由确定性代码计算并由 numeric verifier 检查，同时新增运行报告、事故和部署文档。
  - 相关性判断：**高（时序 Agent/harness）**。数字溯源、审批与报告链值得借鉴；项目极新（0 star），功能与效果均应以隔离数据、时间安全回测和故障注入独立验证。

- **2026-12-15 最近推送｜[amazon-science/chronos-forecasting](https://github.com/amazon-science/chronos-forecasting)**
  - 摘要：官方 Chronos 预训练预测模型仓库仍有近期推送，是多变量、协变量和概率预测候选的上游实现之一。
  - 相关性判断：**高（TSFM 模型池）**。适合纳入统一 rolling-origin 比较；Agent 需锁定 commit/checkpoint、缩放和缺失值策略，避免上游更新悄然改变回测结论。

### 4.2 Agent / harness / AutoML

- **2026-12-16 最近推送｜[moti4k/RigorML](https://github.com/moti4k/RigorML)**（2026-12-06 创建）
  - 摘要：面向 Codex/Claude Code 的 ML 实验 harness，声明提供固定基线、同切分比较、导出预测核验和可复现运行记录。
  - 相关性判断：**中高（通用 ML/AutoML harness）**。其切分固定、预算控制与预测导出核验可迁移到时序 AutoML；须审计数据版本、泄漏检查和指标实现后再采纳。

- **2026-12-16 最近推送｜[autogluon/autogluon](https://github.com/autogluon/autogluon)｜[v1.5.0 release](https://github.com/autogluon/autogluon/releases/tag/v1.5.0)**
  - 摘要：官方发布说明称 v1.5.0 的时间序列模块加入 Chronos-2 支持，包括动态协变量、跨 item 学习和多步分位数预测。
  - 相关性判断：**中高（AutoML 接入层）**。可用于快速建立强基线与模型候选池；不应将包级支持误读为目标领域的零样本最优，需校验协变量发布时间、训练预算和区间校准。

### 4.3 光伏功率预测

- **本日未发现可确认的新开源专用项目。** 对 GitHub 搜索结果以创建/推送时间过滤后，未找到 2026-09-17 后创建、专门面向 PV 功率预测且有可核验近期活动的项目；不以未注明日期的聚合页补足。

## 5. 光伏功率预测最新研究

- **2026-12-01｜[A Discrete-Continuous Mixture Formulation for Diffusion-Based Probabilistic Forecasting of Photovoltaic Power](https://arxiv.org/abs/2612.01749)**
  - 摘要：把零功率和容量边界显式纳入扩散概率预测，在 GEFCom2014 三个站点的历史气象条件下评估。
  - 相关性判断：**高（受约束概率预测）**。分布输出适合 Agent 做风险敏感调度；仍应检查容量变化、限电、传感器缺失和气象预报修订。

- **2026-11-19｜[Explainable AI for Solar PV Power Forecasting: From Model Selection to Trustworthy, Reproducible Deployment](https://arxiv.org/abs/2611.25894)**
  - 摘要：总结并实测“AutoML + XAI + 时间安全验证 + conformal 校准”的 PV 日前预测流程，强调随机切分和无基准报告会高估效果。
  - 相关性判断：**高（PV Agent 评测规范）**。应优先吸收 smart-persistence、rolling-origin 与特征可用性检查，而不是将 SHAP 直接视为因果解释。

## 6. 检索范围、空窗与方法说明

- 本轮用 [arXiv API](https://info.arxiv.org/help/api/)、论文原页、[GitHub REST API](https://docs.github.com/rest) 的仓库/提交元数据、官方发布页及 [DailyArXiv Time Series 栏](https://github.com/zezhishao/DailyArXiv#time-series) 交叉检索。DailyArXiv 公开 README 的 **Last update 为 2026-11-06**，其 Time Series 栏没有本轮 12 月条目；这是超窗/日期不一致的补检结论，故不以它确认本期新增，仅作低优先级线索。
- 10:18 CST 的 arXiv API 复检返回 2026-12-16 的新增投递，已补入 READit 与 Context as Action；其余 12 月 16 日泛时序论文（如不规则多变量预测、PhaseOT）因不直接覆盖 TSFM、Agent/reasoning 或 PV 重点而未列为主条目。GitHub/Hugging Face 在本轮复检中未找到可由一手元数据确认、比已列项目更晚的专用时序 Agent/harness/PV 新项目。所有性能数字均为作者或维护者陈述，尚非独立复现。
- 下轮优先：复查 Saturn 的 CAFE 协议是否覆盖现实中的缺失/不规则采样；比较 AskTwice 在 PV 超阈值和 ramp 事件上的校准；把 WindSage 的动作、天气数据版本、专家预测与揭晓标签纳入同一 origin-time 审计表。
