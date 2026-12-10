# 2026-12-10 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-10 09:25 CST（Asia/Shanghai）。
- 时间窗口：**2026-09-10 至 2026-12-10**（含首尾）。论文日期优先采用 arXiv v1；代码/项目采用 GitHub API 的 `created_at` 和 `pushed_at`。未能在原始页面确认的日期会标注为不确定，不作为“最新”依据。
- 今日判断：新增的高优先级信号是 **TimeH2O**（12 月 8 日提交）：它用“真实序列 + 时序因果模型先验”的混合训练做零样本概率预测。工程侧应优先跟踪 **tsfm-trl** 与 **CastWorld**，前者可用于统一后训练/评测 TSFM，后者可用于检验 Agent 的过程、成本与可信行为，避免只比较最终误差。

## 1. 时间序列基础模型最新研究

- **2026-12-08｜[TimeH2O: A Foundation Model for Time Series Forecasting](https://arxiv.org/abs/2612.13597)**
  - 摘要：以真实时间序列和由时序因果模型先验采样的序列混合训练，输出零样本分位数预测；另有适配器接收预测期已知协变量。论文报告其在 fev-bench 与 GIFT-Eval 上的评测结果。
  - 相关性判断：**高（TSFM / Agent 数值执行器）**。可作为 Agent 调用的概率预测工具；接入时应将“历史可见、未来已知、未来未知”协变量分栏，并独立复现滚动回测与校准，不能仅据排行榜选型。

- **2026-11-23｜[Time Series Foundation Models on the Edge](https://arxiv.org/abs/2611.30404)**
  - 摘要：比较九种 TSFM 配置的流式更新、延迟、内存和长上下文精度；论文强调因果模型可复用状态，而 KV cache 会随历史增长，并报告 TiRex-2 在其设置中同时满足常数资源与长流精度要求。
  - 相关性判断：**高（部署约束）**。给 Agent/harness 补上“逐点刷新成本、峰值内存、上下文截断”三个可测约束；不应把离线单次预测成绩直接外推到边缘流式部署。

- **2026-09-21｜[$t_0$: A Time-Series Foundation Model for Forecasting with Context](https://arxiv.org/abs/2609.24559)**
  - 摘要：开源权重多变量上下文 TSFM，交替沿时间和变量维度建模，以目标历史、过去协变量和已知未来协变量生成分位数预测。
  - 相关性判断：**高（多变量 TSFM）**。适合验证 Agent 的协变量权限与输入契约；最重要的审计点是禁止将事后变量伪装为预测时刻已知输入。

## 2. 时间序列建模 Agent 最新研究

- **2026-12-03｜[LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors](https://arxiv.org/abs/2612.05082)**
  - 摘要：让 LLM 根据参考前缀生成、验证并持久化系列专属 Python 异常检测程序，线上连续运行数值程序而非每次重新推理。
  - 相关性判断：**高（编译式时序 Agent）**。把成本高、难复现的 LLM 推理收敛到设计期，线上可回放；建议保留提示、生成代码、依赖版本与时间顺序验证记录。

- **2026-11-03｜[GlucoAgent: Personalized Glucose Forecasting from Multimodal Personal Context](https://arxiv.org/abs/2611.04126)**
  - 摘要：根据连续监测、饮食与健康上下文检索相似案例，编写并执行程序、拟合及回测模型，再提供带证据的个体预测。
  - 相关性判断：**高（工具增强工作流）**。其“诊断—代码—回测—报告”闭环可迁移到一般预测任务；医疗场景的结果不可直接外推到能源、零售或金融。

- **2026-09-21｜[When Tomorrow Becomes Today: Self-Evolving Policies for Agentic Time-Series Forecasting](https://arxiv.org/abs/2609.24862)**
  - 摘要：提出 TimEvolve：在预测时提交数值专家和 Agent 路径，待真实值到达后按严格时间顺序更新专家信任、路径选择与干预强度。
  - 相关性判断：**高（在线策略学习）**。直接对应“预测—揭示—更新”的延迟反馈机制；harness 必须冻结每一预测原点的候选，防止使用未来标签进行路径选择。

## 3. 时间序列 reasoning 模型与评测最新研究

- **2026-12-01｜[L-TSF: A Time Series Forecasting Model Designed via Logical Reasoning](https://arxiv.org/abs/2612.01977)**
  - 摘要：以假设空间表达性、经验有效性和原子不可约性组织预测逻辑，并通过全参微调、参数敏感性估计和受限重训练构建 LLM 预测框架。
  - 相关性判断：**中高（reasoning 启发建模）**。这是逻辑化训练/适配方案，非工具调用 Agent；参数筛选必须在每个训练折内完成，避免验证集泄漏。

- **2026-10-12｜[ChronoScribe: Semantic-Numerical Specialization for Instruction-Driven Time Series Forecasting](https://arxiv.org/abs/2610.16345)**
  - 摘要：将指令理解、路径/上下文长度选择与冻结 TSFM 的分位数预测分离，语言模型处理语义决策，数值模块输出预测。
  - 相关性判断：**高（reasoning 边界）**。是“LLM 规划、TSFM 计算”的清晰模板；需要对文本时间戳、信息可得性和滚动评测作显式审计。

- **2026-09-23｜[Forecast Workflow Bench (FWBench): Evaluating Language-Model Decisions with Budgeted Forecast Tools](https://arxiv.org/abs/2609.27385)**
  - 摘要：固定预测工具并施加模拟预算，让 Agent 为电力、共享单车等案例选择模型、历史窗口和预测期，以误差与成本联合评分。
  - 相关性判断：**高（reasoning / harness）**。可作为评价“何时调用何种预测工具”的起点；领域覆盖仍有限，不能替代业务数据上的滚动回测。

## 4. 光伏功率预测最新研究

- **2026-11-19｜[Explainable AI for Solar PV Power Forecasting: From Model Selection to Trustworthy, Reproducible Deployment](https://arxiv.org/abs/2611.25894)**
  - 摘要：面向日前光伏功率预测，比较自动模型搜索与可解释性工作流；在葡萄牙公开电站数据上，论文报告最佳模型的 nRMSE 为装机容量的 11.6%，并以保序时间切分与共形校准检查区间覆盖率。
  - 相关性判断：**高（光伏预测 / Agent 评测协议）**。其关键价值是把特征可得性、基线、时间切分与校准放入同一可复现流程，适合作为光伏预测 Agent 的 harness 约束；单站结果不应直接外推到跨区域泛化。

- **2026-11-01｜[Uncertainty-Aware Joint Generative Modeling of Fault Event Sequences and Sensor Time Series in Solar PV Plants](https://arxiv.org/abs/2611.01425)**
  - 摘要：联合建模太阳能电站故障事件序列与传感器时序，以条件扩散生成未来传感器轨迹、以点过程生成后续事件，用于预测维护与故障预警。
  - 相关性判断：**中（光伏运行时序）**。并非直接功率预测，但适合把功率预测 Agent 扩展到“发电量—设备状态—维护”联合决策；需区分仿真质量和真实告警收益。

- **2026-10-29｜[IMPACT: Inverter-Informed Multimodal Learning for Photovoltaic Generation Forecasting](https://arxiv.org/abs/2610.40418)**
  - 摘要：针对 10–110 分钟预测期，融合电站历史、逆变器空间云动力、未来可知太阳几何与当前气象，以分位数预测并用在线自适应共形校准修正不确定性。
  - 相关性判断：**高（短临光伏 / 概率预测）**。为 Agent 提供“按预测原点区分已知未来物理量与未知天气量”的输入模板；需以同一站点、同一气象可得性和滚动预测期复核其比较。

- **2026-10-20｜[Foundation-Style Pretraining for Scalable and Transferable Distributed PV Forecasting](https://arxiv.org/abs/2610.27763)**
  - 摘要：用 479 个分布式光伏站点预训练跨站、多预测期模型，把历史功率、观测气象、未来数值天气预报（NWP）和时间编码统一为序列补全，并在空间留出站点上评测零样本泛化。
  - 相关性判断：**高（领域 TSFM / 冷启动）**。这是将基础模型思路落到光伏的直接候选；Agent 应显式记录 NWP 发布时刻与版本，避免把事后修订的天气资料泄漏到预测中。

- **2026-10-12｜[Constructed regional photovoltaic generation fields improve ultra-short-term distributed solar forecasting](https://arxiv.org/abs/2610.16110)**
  - 摘要：将离散电站读数构造成区域光伏发电场，再结合未来卫星短波辐射与气象预报进行区域到站点预测；论文在其留出站点评测中报告相对最佳单站时间模型约 10% 的 MAE 降幅。
  - 相关性判断：**中高（空间协同 / 工具选择）**。提示 Agent 在站点密集、云团快速移动时可选择区域场模型；必须检验卫星产品的实时时延与目标站点是否真正空间留出。

## 5. GitHub 和 HuggingFace 上值得跟踪的新项目

> 日期来自 GitHub REST API；项目描述来自仓库元数据/README，尚未逐一复现实验。零 star 或无发布物的项目仅作线索，不作为能力证据。

### 时间序列

- **2026-11-22 创建、2026-12-09 推送｜[DobricLilujun/tsfm-trl](https://github.com/DobricLilujun/tsfm-trl)**
  - 摘要：宣称提供面向 46 个开源 TSFM 的统一 API、兼容性矩阵、效果扫描与 reward/RL 后训练 benchmark harness。
  - 相关性判断：**高（TSFM harness / 后训练）**。很适合检查统一适配层是否掩盖模型差异，以及奖励是否按严格时间切分计算；当前社区信号较弱，先验证可运行性、许可证与数据协议。

- **2026-11-13 创建、2026-12-07 推送｜[CastWorld-Bench/CastWorld](https://github.com/CastWorld-Bench/CastWorld)**
  - 摘要：上下文感知的 Agentic 时序预测基准，仓库描述称覆盖 25 个数据集、八个领域，并衡量预测质量、执行过程、行为可信度和资源效率。
  - 相关性判断：**高（Agent 评测 / harness）**。其多维评分比单一 MAE 更贴近实际 Agent；优先核对上下文材料的时间边界、工具访问权限和隐藏测试集隔离。

- **2026-11-17 创建、2026-12-08 推送｜[PoorOtterBob/Time-Series-Agents-Survey](https://github.com/PoorOtterBob/Time-Series-Agents-Survey)**
  - 摘要：维护时序 Agent、harness 与评测的来源卡片、论文清单，并提供面向 Claude Code/Codex 的 Agent skill。
  - 相关性判断：**中（研究发现索引）**。适合扩展候选文献和系统图谱；它是二级汇编，日期、性能与代码可用性仍须回到论文/官方仓库核查。

- **2026-12-03 创建、2026-12-09 推送｜[Navjot-Bains/EvoML](https://github.com/Navjot-Bains/EvoML)**
  - 摘要：自述为通过实验改进机器学习模型的自治 Agent。
  - 相关性判断：**低到中（通用 AutoML 线索）**。与时序领域并非直接对应，只有在其支持时间序列切分、预测期协议和可复现实验账本后，才值得纳入时序 AutoML 候选。

### 光伏功率预测

- 本轮以 `photovoltaic / solar + forecasting / prediction` 检索 GitHub 新建仓库，并检查论文页是否提供官方代码；截至检索时刻，**未发现能确认在窗口内新建、且有明确光伏功率预测实现与可复现实验说明的高优先级 GitHub 或 HuggingFace 项目**。搜索结果中的“solar system”、泛化销售预测与无说明仓库已剔除，避免将关键词命中误写成光伏预测项目。

## 覆盖、筛选与下一步

- 本轮检索了 arXiv、OpenReview、项目/论文主页、GitHub Search 与 GitHub REST API；并复核了 [Awesome Time Series Forecasting](https://github.com/TongjiFinLab/awesome-time-series-forecasting) 和 [Awesome Time Series Papers](https://github.com/TSCenter/awesome-time-series-papers) 作为发现入口。清单站不是日期或性能的唯一证据。
- **DailyArXiv 补检结论**：已检查 [zezhishao/DailyArXiv README 的 Time Series 栏](https://github.com/zezhishao/DailyArXiv#time-series)。该 README 自报最后更新为 **2026-11-06**，故不能作为 11 月 6 日后的发现依据；不过其近窗条目中确有 **GlucoAgent（2026-11-03）** 与太阳能电站事件/传感器时序论文（2026-11-01，已补入第 4 节）。原稿的 TimeH2O、LLMDP-U、TimEvolve、ChronoScribe、FWBench 均不在该快照中，原因是其首发日晚于快照或该关键词索引未收录，并非“无相关论文”。
- 已过滤首发早于 2026-09-10 的论文与仓库；会议录用但无法确认近窗公开日期的条目没有作为“最新研究”纳入。未发现 12 月 10 日当天可由原始来源确认的高相关论文首发。
- 建议下一步：用同一滚动时间切分，对 **TimeH2O / t0 / Chronos-2** 做概率预测与校准比较；随后以 **FWBench 或 CastWorld 的过程指标** 约束 Agent 的模型选择、预算和未来信息隔离。
