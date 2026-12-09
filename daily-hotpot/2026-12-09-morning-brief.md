# 2026-12-09 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-09 09:32 CST（Asia/Shanghai）。
- 时间窗口：**2026-09-09 至 2026-12-09**（含首尾）。论文以 arXiv v1 日期为准；项目以 GitHub API `created_at` / `pushed_at` 为准；无法确认精确发表日的会议条目会明确降级。
- 今日结论：未发现 12 月 9 日新提交的高相关论文；本轮补齐了光伏功率预测研究与项目，并重新核查了 DailyArXiv。近期优先验证“LLM 负责决策/上下文、数值模型负责预测”的分工，以及 PV 任务中物理约束、时序切分和不确定性校准。

## 1. 时间序列基础模型最新研究

- **2026-12-03｜[Multivariate Time Series Causal Foundation Model with In-Context Learning](https://arxiv.org/abs/2612.05159)**
  - 摘要：以结构因果模型生成轨迹预训练，面向历史、相似上下文和计划干预预测多变量未来。
  - 相关性判断：**高（TSFM / 干预感知）**。适合给需要记录行动与外生变量的 Agent 提供候选工具；合成预训练本身不等于真实业务因果识别。

- **2026-11-03｜[TSFM Meets LLM: Context as Covariates](https://arxiv.org/abs/2611.05515)**
  - 摘要：让 LLM 把文本上下文压缩为数值化预测与置信协变量，再由 TSFM 预测；使用与协变量改善相关的 GRPO 奖励对齐。
  - 相关性判断：**高（TSFM + 受控 reasoning）**。是将文本 reasoning 接入预测、而不让 LLM 直接编造数值的清晰设计；需单独验证文本时间戳和未来信息隔离。

- **2026-10-30｜[Chronos-2: A Foundation Model for Multivariate Time Series Forecasting](https://arxiv.org/abs/2610.41956)**
  - 摘要：支持多变量与异质协变量的零样本概率预测，并从历史上下文推断变量关系。
  - 相关性判断：**高（Agent 工具底座）**。适合作为“选模型—传协变量—回测”的数值执行器；Agent 必须显式声明每个协变量在预测时点是否可得。

- **2026-09-21｜[$t_0$: A Time-Series Foundation Model for Forecasting with Context](https://arxiv.org/abs/2609.24559)**
  - 摘要：开放权重模型以目标历史、过去协变量和已知未来协变量进行零样本概率预测，并交替建模时间和变量维度。
  - 相关性判断：**高（多变量 TSFM）**。可用于检验 Agent 的协变量许可机制；尤其应防止把事后变量当作未来已知输入。

## 2. 时间序列建模 Agent 最新研究

- **2026-12-03｜[LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors](https://arxiv.org/abs/2612.05082)**
  - 摘要：LLM 以参考前缀生成并验证系列专属 Python 异常检测程序，部署时由持久数值程序连续打分。
  - 相关性判断：**高（编译式时序 Agent）**。把昂贵推理限制在设计阶段、线上流程变为可回放代码；应保存提示、代码和非传导验证记录。

- **2026-11-03｜[GlucoAgent: Personalized Glucose Forecasting from Multimodal Personal Context](https://arxiv.org/abs/2611.04126)**
  - 摘要：Agent 按个体写并执行程序，从连续监测、饮食与健康上下文中检索相似案例、拟合及回测模型，再给出证据化预测。
  - 相关性判断：**高（工具增强 Agent）**。其“诊断—代码—回测—报告”流程可迁移至通用时序；医疗结果不能直接外推到能源或金融。

- **2026-09（录用月，精确日不确定）｜[Nuwa: Evaluation-Grounded Agentic Construction of Time Series Forecasting Systems](https://openreview.net/forum?id=M7a9vo8Nj6)｜[代码（2026-12-05 创建）](https://github.com/Oryxo/NUWA)**
  - 摘要：在模块、外生变量与超参数设计空间内，以预算化评测、归因和设计记忆进行迭代构建。
  - 相关性判断：**高（时序 AutoML Agent / harness）**。最值得复用的是“评测—归因—记忆”闭环；会议精确日期与新仓库成熟度均未充分确认，故不据此断言可复现性能。

## 3. 时间序列 reasoning 模型与评测最新研究

- **2026-12-01｜[L-TSF: A Time Series Forecasting Model Designed via Logical Reasoning](https://arxiv.org/abs/2612.01977)**
  - 摘要：以“假设空间表达性、经验有效性、原子不可约性”组织预测逻辑，并用参数敏感性筛选后再训练 LLM 预测框架。
  - 相关性判断：**中高（reasoning 启发的建模）**。它是逻辑化训练/适配框架而非能调用工具的 Agent；应检查不同数据切分下的参数选择稳定性。

- **2026-10-12｜[ChronoScribe: Semantic-Numerical Specialization for Instruction-Driven Time Series Forecasting](https://arxiv.org/abs/2610.16345)**
  - 摘要：LoRA LLM 解释指令、选择执行路径和上下文长度，冻结 TSFM 输出分位数预测，LLM 不直接修改数值。
  - 相关性判断：**高（reasoning 边界）**。是“语义规划与数值预测分离”的直接模板；仍须在目标数据上做滚动回测与未来信息审计。

- **2026-09-23｜[Forecast Workflow Bench (FWBench): Evaluating Language-Model Decisions with Budgeted Forecast Tools](https://arxiv.org/abs/2609.27385)**
  - 摘要：固定预测工具与模拟容量合约，让 Agent 在电力、共享单车等案例中选择模型、历史窗口和预测期，并按损失—成本评分。
  - 相关性判断：**高（reasoning / harness）**。直接测量“何时调用何种预测工具”；领域覆盖有限，不能替代业务滚动回测。

## 4. 光伏功率预测最新研究

- **2026-11-19｜[Explainable AI for Solar PV Power Forecasting: From Model Selection to Trustworthy, Reproducible Deployment](https://arxiv.org/abs/2611.25894)**
  - 摘要：综述并实测自动模型搜索、可解释性和校准的可复现工作流；在葡萄牙 16.32 kWp 电站日 ahead 任务上比较特征、模型和切分策略。
  - 相关性判断：**高（PV 预测 / Agent 评测准则）**。强调特征影响常大于强模型间差异，随机切分偏乐观；适合约束 PV Agent 必须用时间切分、基线和区间校准。

- **2026-10-12｜[Constructed Regional Photovoltaic Generation Fields Improve Ultra-Short-Term Distributed Solar Forecasting](https://arxiv.org/abs/2610.16110)**
  - 摘要：将分布式 PV 测量构造成区域发电场，并结合卫星短波辐射与气象预报做区域到站点的超短期预测。
  - 相关性判断：**高（PV 时空预测）**。给多站点 Agent 提供“先区域场、后站点”的可检验建模选项；迁移前须核验目标区域的站点密度与外部观测可用性。

- **2026-09-29｜[Physics-Informed State Space Models for Day-Ahead Photovoltaic Power Forecasting](https://arxiv.org/abs/2610.14014)**
  - 摘要：用太阳几何、辐照、温度和逆变器限制形成物理基线，再以状态空间模型从 NWP 学习残差。
  - 相关性判断：**高（物理约束 PV 预测）**。适合把物理可行性作为 Agent 的自动质检/回退模型；文中单一公用事业数据的增益应在跨站点条件下复核。

## 5. GitHub 和 HuggingFace 上值得跟踪的新项目

### 时间序列

- **2026-12-05 创建｜[Oryxo/NUWA](https://github.com/Oryxo/NUWA)**
  - 摘要：与 Nuwa 论文关联的评测驱动时序预测系统构建仓库。
  - 相关性判断：**高（timeseries Agent / AutoML）**。优先检查实验配置、隐藏评测隔离、设计记忆格式与许可证；新仓库暂无充分社区使用信号。

- **2026-12-03 创建｜[jimoruchen/timeseries_research_agent](https://github.com/jimoruchen/timeseries_research_agent)**
  - 摘要：GitHub Search 检出的时序研究 Agent 仓库；仓库描述为空，最近推送为 12 月 5 日。
  - 相关性判断：**低（待核验）**。仅将其作为发现线索，不把空描述与有限活动视作研究或性能证据。

- **2026-11-22 创建｜[kenseiAmit/agentquant-timeseries-pipeline](https://github.com/kenseiAmit/agentquant-timeseries-pipeline)**
  - 摘要：以 Semantic Kernel 和 Azure OpenAI 编排六个量化时序分析 Agent，含 HITL 审批和绘图执行自修复。
  - 相关性判断：**中（多 Agent 工作流）**。审批与失败恢复可借鉴；金融回测还须检查成本、滑点和未来数据泄漏。

- **2026-10-04 创建、2026-11-23 最近推送｜[TensorLink-AI/ephemeris-mcp](https://github.com/TensorLink-AI/ephemeris-mcp)**
  - 摘要：为 Agent 提供多个零样本 TSFM 的概率预测、路由与集成 MCP/API 层。
  - 相关性判断：**高（TSFM 工具层）**。适合接入受控工具调用；上线前逐模型核对许可证、延迟与滚动窗口效果。

### 光伏功率预测

- **2026-12-06 创建｜[Eamocrud/ireland-solar-pv-forecast](https://github.com/Eamocrud/ireland-solar-pv-forecast)**
  - 摘要：使用 Met Éireann 点位预报与 pvlib，为爱尔兰家庭生成 PV 输出预测及全国空间图的开源 GIS 应用。
  - 相关性判断：**中高（PV 工程基线）**。适合检视天气驱动的物理基线和可视化实现；MSc 项目性质，须独立验证预测评估。

- **2026-12-05 创建｜[wszyytd/pv-periodic-forecast](https://github.com/wszyytd/pv-periodic-forecast)**
  - 摘要：铁心桥多周期光伏预测项目。
  - 相关性判断：**低（待核验）**。公开说明有限，先检查数据许可、时间切分和可执行脚本后再纳入候选基线。

- **2026-11-24 创建｜[KrissV89/sm-cfhr](https://github.com/KrissV89/sm-cfhr)**
  - 摘要：面向多电站光伏能源预测的物理约束稳健回归实现。
  - 相关性判断：**中高（PV 多站点 / 可复现）**。与物理约束研究方向一致；需核验实现与论文/数据的对应关系。

## DailyArXiv 补检、覆盖与后续动作

- 已检查 [zezhishao/DailyArXiv](https://github.com/zezhishao/DailyArXiv) 的 `master` 分支 README 与抓取代码：代码关键词明确包含 `Time Series`，README 的 Time Series 栏有 83 条。仓库 README 标注最后更新为 **2026-11-06**，最近自动更新提交为 **2026-11-05**，因此不能用它判断 11 月 6 日之后的“今日新增”。
- 在其近窗条目中发现并补充了 **TSFM Meets LLM: Context as Covariates**、**GlucoAgent** 等直接相关论文；README 亦含 Chronos-2 与 TSFM 不确定性校准等条目。其余仅含泛化“time series”关键词或非预测领域的条目未纳入，以避免主题漂移。
- 本轮覆盖 arXiv、OpenReview、DailyArXiv、GitHub Search/API 与项目主页；HuggingFace 搜索仅作为发现渠道，未以其聚合页单独证明日期或结论。未能确认精确日期的项目/会议项已降优先级标记。
- 下一轮优先：核验 Nuwa 是否发布可执行基准与许可证；在 PV 数据上统一比较物理基线、TSFM 与 Agent 编排，并强制滚动时间切分、天气可用性审计和预测区间覆盖率报告。
