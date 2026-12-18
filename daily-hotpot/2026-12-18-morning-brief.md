# 2026-12-18 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-18 08:03–08:11 CST（Asia/Shanghai）。
- 时间窗口：**2026-09-18 至 2026-12-18**（含首尾）。论文日期为 arXiv v1 提交日；项目日期采用 GitHub REST API 的 `created_at` / `pushed_at`。无法由一手页面确认日期的候选不作为“最新”结论。
- 本日结论：arXiv 最新公开批次仍停在 **2026-12-16**，未检出比昨日简报更晚、直接覆盖 TSFM、时序 Agent 或 reasoning 的首发论文。可验证的增量是把物理生成数据预训练、时间戳对齐诊断与“先锁定预测、后揭晓打分”的项目连接起来：它们共同指向一个原则——**Agent 的每次动作应绑定 origin-time 数据快照，并在标签揭晓后才评价和更新。**

## 今日要点

1. **物理先验可补足工业 TSFM 的长尾故障数据。** PhysFD 以物理机制合成信号进行跨模态预训练，但合成—现场的域差仍须按设备与工况隔离检验。
2. **“模型答对”不等于正确利用时间。** Timestamps Matter 的干预测试显示，预对齐事件会掩盖模型是否真的用日期将外部事件与数值序列同步；这应成为文本增强 Agent 的必测项。
3. **新项目先看预测是否被时间锁定。** `forecast-arena` 与 `solar-generation-forecast` 是本日可核验的近期仓库；前者值得跟踪其公开揭晓/统计评分机制，后者仅适合作为小型 PV 工程样例，不能据 README 推断泛化能力。

## 1. 时间序列基础模型最新研究

- **2026-12-16｜[Time Is a Rotation: JEPA with Unitary Spectral Dynamics for Multivariate Time Series](https://arxiv.org/abs/2612.26644)**
  - 摘要：提出 PhaseJEPA，以复数频率 latent 上的闭式相位旋转替代黑箱预测器，支持任意连续预测步长与不规则采样输入；作者在真实/模拟系统上将有效秩作为相对线性基线的诊断信号。
  - 相关性判断：**中高（连续时间 TSFM 表征）**。适合高频或不规则传感器 Agent 的候选表征层；论文也显示高有效秩并不自动带来下游增益，部署前应分别回测精度、跨采样率迁移和推理成本。

- **2026-12-15｜[PhysFD: Synthesizing Signals from Physics for Fault Diagnosis Foundation Models](https://arxiv.org/abs/2612.24409)｜AAAI 2027 录用说明见论文页**
  - 摘要：将旋转机械故障机理与物理条件空间采样结合，生成带物理公式的配对信号，用跨模态对齐预训练故障诊断基础模型；作者在 20 个真实数据集的少样本实验中报告优于比较方法。
  - 相关性判断：**高（物理工业 TSFM）**。可作为“仿真/合成预训练—现场少样本适配”的模型池候选；Agent 需把合成比例、故障先验和真实站点留出写入实验工件，不能将作者平均指标直接视为目标设备收益。

## 2. 时间序列建模 Agent 最新研究

- **2026-11-11｜[CastWorld: The World Behind the Numbers -- Benchmarking Context-Aware Agentic Time Series Forecasting](https://arxiv.org/abs/2611.15262)｜[官方代码与基准](https://github.com/CastWorld-Bench/CastWorld)**
  - 摘要：以 25 个真实数据集、八个领域的外生变量/事件/领域知识构建 context-aware forecasting 基准，提供 49 个工具、状态自适应循环、预测版本记录，并同时评估预测、过程执行、行为可信度与资源效率。
  - 相关性判断：**高（时序 Agent 评测基座）**。适合审查 Agent 是否会持续取证、选对工具和选出最佳预测版本；上下文的发布时间、工具返回值的时间戳及最终封存测试集仍须独立审计。

## 3. 时间序列 reasoning 模型最新研究

- **2026-11-25｜[Put the World Back: Timestamps Matter in Time Series Reasoning](https://arxiv.org/abs/2611.34848)｜[官方代码](https://github.com/tingrui-huang/timestamps-matter)**
  - 摘要：提出用时间戳显式连接外部事件与序列观测的诊断协议；在 310 个受控问题上，作者发现预对齐输入时高分可能在删除/替换时间戳后仍维持，而打破事件—序列对齐会显著失败。
  - 相关性判断：**高（reasoning 有效性诊断）**。这是检验“文本上下文确实按时间生效”而非仅相关匹配的直接工具；对事件驱动预测应增加乱序、错误日期和未来公告注入三类对照。

- **2026-12-05｜[Chatting with the Earth: Seismic Data Processing via Multimodal Time-Series Language Models](https://arxiv.org/abs/2612.08456)**
  - 摘要：以 patched 三分量地震波形作为多模态 token，与 LLaMa 3.2 1B 对齐，并用 LoRA 做分类、相位拾取和震级估计；作者报告同时生成文字理由与数值结果的实验。
  - 相关性判断：**中高（物理时序多模态 reasoning）**。展示连续波形与语言输出的联合接口，但 CoT 文本不能替代数值校准或物理定位验证；应将理由与可复算拾取/定位结果分开评分。

## 4. GitHub / Hugging Face 值得跟踪的新项目

### 4.1 时间序列

- **2026-12-17 最近推送｜[JASHD12/forecast-arena](https://github.com/JASHD12/forecast-arena)**（2026-11-12 创建）
  - 摘要：仓库声明以 time-locked predictions、公开数据和统计评价比较 AI Agent 与传统机器学习预测；GitHub API 显示本次检索前最近推送为 2026-12-17。
  - 相关性判断：**中高（forecasting Agent 评测）**。若其预测提交、揭晓时间和评分日志都可复跑，可用于验证在线 Agent；当前 0 star 且内容尚早期，必须先核查实际数据来源、锁定机制与基线。

- **2026-12-10 最近推送｜[DobricLilujun/tsfm-trl](https://github.com/DobricLilujun/tsfm-trl)**（2026-11-22 创建）
  - 摘要：README 声明统一接入 46 个开源 TSFM 的兼容性/效果评测，并包含奖励/RL 后训练接口；GitHub API 可确认创建与最近推送日期。
  - 相关性判断：**中高（TSFM 模型池与 harness）**。适合快速枚举候选模型，但“46 个模型”不代表在同一数据版本、预测长度和预算下可比；接入前应检查切分、缩放、协变量和 checkpoint 固定方式。

### 4.2 Agent / harness / AutoML

- **2026-12-17 最近推送｜[moti4k/RigorML](https://github.com/moti4k/RigorML)**（2026-12-06 创建）
  - 摘要：面向 Codex/Claude Code 的 ML 实验 harness，声明支持从任务说明到证据化实验、模型和预测核验；GitHub API 显示最近推送在本次检索前不足一天。
  - 相关性判断：**中高（通用 AutoML/实验治理）**。固定基线、导出预测与证据链的思路适合迁移到时序 Agent；须自行验证是否实施 rolling-origin、数据版本与泄漏检测。

### 4.3 光伏功率预测

- **2026-12-17｜[davidlafuentem/solar-generation-forecast](https://github.com/davidlafuentem/solar-generation-forecast)**（同日创建与最近推送）
  - 摘要：教育性 PV 发电预测原型，README 描述以西班牙 REE、Open-Meteo、SQLite 与 Streamlit 串起 ETL 和预测展示。
  - 相关性判断：**中（PV 工程参考）**。可参考气象—发电数据接入与展示骨架；没有可核验的滚动回测、概率校准或跨站点评估，不应作为模型效果证据。

## 5. 光伏功率预测最新研究

- **2026-12-01｜[A Discrete-Continuous Mixture Formulation for Diffusion-Based Probabilistic Forecasting of Photovoltaic Power](https://arxiv.org/abs/2612.01749)**
  - 摘要：将夜间零发电与正发电分开建模：分类器预测零值概率，logit 变换后的扩散模型拟合正值，以避免无界扩散产生负功率；作者在 GEFCom2014 三站点和第二个十站点数据集上报告边界处理结果。
  - 相关性判断：**高（PV 概率预测 / 风险型 Agent）**。适合把零功率、容量边界与路径风险纳入调度；须验证限电、容量变更、天气预报版本及极端 ramp 下的校准。

## 6. 检索范围、空窗与方法说明

- 本轮以 [arXiv API](https://info.arxiv.org/help/api/)、arXiv 论文原页、[GitHub REST API](https://docs.github.com/rest) 的仓库元数据、官方代码页与 [DailyArXiv Time Series 栏](https://github.com/zezhishao/DailyArXiv#time-series) 交叉检索。arXiv 查询响应于 2026-12-18 00:03 UTC 更新，但直接相关的最新投递仍为 2026-12-16；因此不虚构 12 月 17–18 日论文增量。
- GitHub 搜索按 `created_at` / `pushed_at` 过滤至窗口内。条目仅表示仓库元数据与维护者声明，不代表独立复现、代码安全或效果背书。DailyArXiv README 的公开更新时间仍早于本轮窗口末段，未作为本日新增确认源。
- 下轮优先：复核 CastWorld 的上下文时间戳和状态循环是否可防未来泄漏；以 timestamp ablation 审计 Context as Action/RECAST 类系统；在 PV 数据上联合检验零值边界、分位数校准与 ramp 风险。
