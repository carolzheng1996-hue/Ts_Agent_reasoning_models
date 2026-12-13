# 2026-12-13 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-13 11:33 CST（Asia/Shanghai）。
- 时间窗口：**2026-09-13 至 2026-12-13**（含首尾）。论文日期为 arXiv v1 提交时间；项目日期为 GitHub REST API 的创建/推送时间。日期无法由一手来源确认的候选不作为“最新”结论。
- 本日判断：12 月 9–10 日的增量集中在 **TSFM 的部署效率与真实场景评测**，以及 **光伏预测的模型/气象输入**；没有发现同等新近且直接面向时序建模 Agent 的新论文。近期应将 Agent 的评价从单一误差扩展到时间边界、刷新延迟、内存、校准和可复放轨迹。

## 今日要点

1. **TSFM 进入流式推理约束。** Rolling KV cache 将滑动窗口中的缓存复用变成有误差预算的控制问题，适合成为 Agent 路由时的延迟/精度约束，而非纯工程优化。
2. **“零样本更好”高度依赖可用协变量。** 非洲季前产量评测中，TSFM 对纯历史序列有小幅优势；一旦获得当季卫星协变量，TabPFN 反而最好。Agent 应先判断信息可得性，再挑选基础模型。
3. **光伏端应把上游气象修正纳入系统。** HIAC 显示电站级天气校正可改善下游太阳能功率指标；而量子读出 Reservoir Computing 仍是单数据集预印本，暂宜作为低优先级基线候选。

## 1. 时间序列基础模型最新研究

- **2026-12-10｜[Time-Series Foundation Models for Pre-Season Yield Forecasting in Data-Sparse Sub-Saharan Africa](https://arxiv.org/abs/2612.16959)**
  - 摘要：在 15 国、1,104 条作物产量序列的泄漏防护 rolling-origin 评测中，对比十个 checkpoint、局部/全局/表格和气候基线。TSFM 在典型误差上略领先传统时序模型，但 RMSE 未稳定领先；有当季卫星协变量时，TabPFN 最佳。
  - 相关性判断：**高（TSFM 的场景化评测）**。为 Agent 的“数据可用性 → 模型路由”提供直接反例：不能把零样本 TSFM 设为默认胜者，应比较历史长度、协变量发布时间和风险指标。

- **2026-12-09｜[Rolling KV Caches for Efficient Streaming Inference of Time-Series Foundation Models](https://arxiv.org/abs/2612.14237)**
  - 摘要：针对滑窗输入导致旧 patch 状态失效的问题，提出带周期性全量刷新的 ring-buffer KV cache，并将复用期限绑定到误差预算。论文在 TimesFM-3.0 上报告 5.2–6.6 倍延迟下降，跨九个 checkpoint 的速度提升为 1.4–5.2 倍。
  - 相关性判断：**高（TSFM 部署/Agent 预算）**。可被 Agent 用作“按序列选择刷新周期”的可执行策略；速度和误差均为论文设定下的报告值，接入前需在目标硬件、窗口与负载下复现。

- **2026-12-08｜[TS-ICL v2: A Continuous Time Series Foundation Model for Forecasting, Imputation and Classification](https://arxiv.org/abs/2612.13610)**
  - 摘要：39M 的时间索引 encoder–regressor 统一预测、插补和表征分类，强化跨变量注意力及合成因果协变量先验，并报告对缺失观测/无关协变量的鲁棒性。
  - 相关性判断：**中高（多任务 TSFM）**。适合作为 Agent 在“先插补还是直接预测”之间的共同候选；SOTA 主张应按任务、缺失机制与数据频率分别验证。

## 2. 时间序列建模 Agent 最新研究

- **本轮未发现 2026-12-11 至 12-13 可由原始论文页确认、且直接属于时序建模 Agent 的新首发。** 最近仍应优先跟踪 [RECAST](https://arxiv.org/abs/2612.09949)（2026-12-06）：LLM 处理文本情境、TSFM 提供数值锚点并修订预测。
  - 相关性判断：**高（Agent 分工）**。新增空窗不代表研究停滞；RECAST 类工作部署时应冻结文本截止时刻，保存修订前后预测和工具调用轨迹，防止情境文本携带未来信息。

- **2026-12-07｜[A Sovereign LLM Agent for Natural-Language Queries over a Wearable Analytics Platform](https://arxiv.org/abs/2612.11377)**
  - 摘要：在机构内部部署开源模型，经 MCP 式窄连接器访问可穿戴时序聚合与患者查询工具，强调数据不出院及端到端原型验证。
  - 相关性判断：**中（时序 Agent 系统设计）**。非预测 Agent，却提供了最小暴露数据接口、工具权限收窄和本地部署的工程模板；临床效果仍待注册研究验证。

## 3. 时间序列 reasoning 模型与评测

- **2026-12-09｜[Non-Stationary Multi-Armed Bandit Algorithms with Time Series Foundation Models](https://arxiv.org/abs/2612.14283)**
  - 摘要：将预训练 TSFM 对各臂下一步回报的预测接入 epsilon-greedy 决策，在合成和真实时序环境中与非平稳 bandit 基线比较，目标是在缺乏环境专属调参时稳健决策。
  - 相关性判断：**中高（预测到行动的 reasoning）**。它把基础模型输出明确接到序贯选择，适合研究预测 Agent 的闭环；部分反馈、探索率和反事实评估应与预测误差分开审计。

- **2026-12-07｜[TRACE: Training-Free Visual Anomaly Detection and Root-Cause Explanation for Multivariate Time Series](https://arxiv.org/abs/2612.10987)**
  - 摘要：将变量依赖排序后的时间窗口渲染为轨迹图，用冻结视觉编码器做正常参考比对，再以视觉语言模型给出变量级根因排序，无需任务专属训练。
  - 相关性判断：**中高（可解释时序 reasoning）**。为 Agent 输出“报警 + 证据变量”提供可审查中间物；其渲染、参考窗口选择和 VLM 解释都应接受时间戳/变量错配扰动测试。

## 4. 光功率 / 光伏功率预测最新研究

- **2026-12-10｜[HIAC: Historical Innovation-Aware Correction for Grid-to-Station Weather Forecasting](https://arxiv.org/abs/2612.16952)**
  - 摘要：以区域天气基础模型为背景场，再从历史站点观测的创新残差中按预报时效检索校正；在江西案例中，论文报告其气象输入使下游太阳能功率预测 R² 相比 Pangu 输入最高提高 2.66%。
  - 相关性判断：**高（光伏系统的上游时空输入）**。应让光伏 Agent 管理“天气背景—站点校正—功率模型”的时间链；改进值来自特定区域/设置，不能外推为通用光伏精度。

- **2026-12-10｜[Leveraging Quantum Game Readouts in Reservoir Computing for Robust Photovoltaic Output Forecasting](https://arxiv.org/abs/2612.16625)**
  - 摘要：将双并行经典 reservoir 的时序状态接入 Quantum Kernel Ridge Regression 读出，以量子博弈特征映射表达非线性关系；作者在真实太阳能数据和多种时间切分上与线性/RBF 读出比较。
  - 相关性判断：**中（光伏模型候选）**。有时间切分意识，但目前是单一预印本，量子特征的运行成本、可复现性和跨电站泛化尚未确认，不应直接纳入生产模型池。

- **2026-12-07｜[VOLT: A Foundation Model for Universal Time-Series Forecasting of Power Systems](https://arxiv.org/abs/2612.10678)**
  - 摘要：面向负荷、PV 和风电的协变量感知 TSFM，支持变长输入/输出和不同协变量数；论文报告其在零样本 PV 预测上优于对比 TSFM。
  - 相关性判断：**高（电力/光伏领域 TSFM）**。很适合与通用 TSFM 共同进入路由候选；必须审计未来气象协变量在每个 forecast origin 的实际可得版本。

## 5. GitHub：timeseries Agent、harness、machine learning、AutoML 项目

- **2026-12-11 最近推送｜[francescogabrieli/forecast_anything](https://github.com/francescogabrieli/forecast_anything)**（2026-10-24 创建）
  - 摘要：本地 MCP 时序预测工具，强调保存预测证据并在真实值到达后复核。
  - 相关性判断：**中高（时序 Agent 工具层）**。其“预测—留存—事后评分”闭环值得借鉴；star 较少且未经代码审计，先检查时间切分、模型版本与数据落盘边界。

- **2026-11-28 最近推送｜[TensorLink-AI/ephemeris-mcp](https://github.com/TensorLink-AI/ephemeris-mcp)**（2026-10-04 创建）
  - 摘要：向 MCP 客户端提供多种开源零样本 TSFM 的概率预测、模型路由与集成接口，README 列出 Chronos-2、TimesFM、Toto、TiRex-2、Timestral 等。
  - 相关性判断：**高（TSFM Agent 工具层）**。适合快速验证多模型路由，但 README 的榜单与性能描述不是独立结论；引入前应逐项核对许可证、版本、滚动回测、延迟和区间校准。

- **2026-12-13 检索结论｜GitHub Search / REST API**
  - 摘要：以 `time-series/timeseries + agent/harness/AutoML`、创建时间窗口和近期推送过滤；本轮未发现同时具有明确时序 Agent 定位、可复现实验说明且较上述两项更成熟的新仓库。课程作业、无时间切分说明和泛 AI harness 已剔除。
  - 相关性判断：**高（信息质量）**。仓库创建/推送是活跃度信号，不构成效果证据；应优先复用可审计的 benchmark harness，而非追逐关键词命中。

## 6. DailyArXiv 补检结论、范围与限制

- 已核查 [zezhishao/DailyArXiv README 的 Time Series 栏](https://github.com/zezhishao/DailyArXiv#time-series)。该栏显示的最新条目批次仍为 **2026-11-04**，在本三个月窗口内但明显滞后，故只能作线索源，不能覆盖本周预印本。
- 其中 [Control Foundation Models across Changing Block Diagrams](https://arxiv.org/abs/2611.02900)（README 标 2026-11-02）与 [Graph Foundation Models Can Become Effective Multivariate Time Series Anomaly Detectors](https://arxiv.org/abs/2611.06441)（2026-11-04）与本主题相关，但均已非本期新增，降为观察项；[AdaMamba](https://arxiv.org/abs/2604.23239) 在 README 中为 v2 更新、v1 超出窗口，不纳入本期重点。
- 主检索覆盖 arXiv API/原始论文页、GitHub Search/REST API、DailyArXiv README、官方项目 README；条目按论文或项目相关事件日期由近及远排序。论文的作者报告性能、GitHub README 声明与本简报的相关性判断均不等同于独立复现。
- 下轮优先核验：HIAC 的太阳能功率下游实验协议、VOLT 对未来协变量的可用性、Rolling KV cache 在目标 TSFM/hardware 上的可复现性；对所有 Agent 候选补充时间戳错配、文本截止时间和滚动回测审计。
