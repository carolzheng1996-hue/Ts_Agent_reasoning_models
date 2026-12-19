# 2026-12-19 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-19 15:31–15:40 CST（Asia/Shanghai）。
- 时间窗口：**2026-09-19 至 2026-12-19**（含首尾）。论文日期采用 arXiv v1 提交日；GitHub 日期采用 REST API 的 `created_at` / `pushed_at`。未能由一手页面确认发布日期的候选不作为“最新”结论。
- 本日结论：截至本轮可访问的 arXiv 最新批次（2026-12-17），没有发现比昨日已记录条目更晚、且直接针对 TSFM、时序 Agent 或时序 reasoning 的首发论文。今天可验证的增量集中在 GitHub：`ChronoForge` 作为时序研究 Agent，及两个带有时间锁定/工况诊断取向的预测项目，值得以代码审查而非 README 声明作为下一步门槛。

## 今日要点

1. **研究面暂无可核验的直接新增。** 近期最值得继续跟踪的仍是连续时间表征、上下文感知 Agent 评测和时间戳 reasoning 诊断；均须在真实滚动切分下复验。
2. **时序 Agent 先验正在工程化，但证据不足。** 新出现的 `ChronoForge` 明确自称时序研究 Agent；应先检查其工具调用、数据版本固定和预测封存，而不是按项目自述判断能力。
3. **光伏预测的生产关键仍是边界与可用时点。** 零发电/容量边界、天气预报版本和 SCADA 数据的 origin-time 对齐，应优先于再增加模型复杂度。

## 1. 时间序列基础模型最新研究

- **2026-12-16｜[Time Is a Rotation: JEPA with Unitary Spectral Dynamics for Multivariate Time Series](https://arxiv.org/abs/2612.26644)**
  - 摘要：提出 PhaseJEPA，在复数频率 latent 空间以闭式相位旋转进行预测，面向任意连续预测步长及不规则采样输入。
  - 相关性判断：**中高（连续时间 TSFM）**。可作为高频/不规则传感器的表征候选；有效秩等表示诊断不能替代滚动回测、跨采样率迁移和成本评估。

- **2026-12-15｜[PhysFD: Synthesizing Signals from Physics for Fault Diagnosis Foundation Models](https://arxiv.org/abs/2612.24409)**
  - 摘要：用物理机制合成故障信号并做跨模态预训练，再在真实设备数据上进行少样本诊断评估。
  - 相关性判断：**高（工业 TSFM）**。对光伏逆变器、组件与传感器故障的“仿真预训练—站点适配”有参考价值；合成到现场的域差须独立验证。

## 2. 时间序列建模 Agent 最新研究

- **2026-11-11｜[CastWorld: The World Behind the Numbers — Benchmarking Context-Aware Agentic Time Series Forecasting](https://arxiv.org/abs/2611.15262)｜[代码与基准](https://github.com/CastWorld-Bench/CastWorld)**
  - 摘要：以真实多领域数据集、外部上下文和工具构成 Agentic forecasting 评测，并考察预测、执行轨迹、可信度和资源效率。
  - 相关性判断：**高（时序 Agent 评测）**。适合检验 Agent 是否查到正确资料并选对工具；应额外审计上下文发布时间、工具返回时间戳与最终测试集封存。

- **2026-12-19 最近推送｜[TalidLeeRyder/ChronoForge](https://github.com/TalidLeeRyder/ChronoForge)**（2026-11-25 创建）
  - 摘要：GitHub API 将其描述为“An agent system for TimeSeries Research”，本轮检索到最近推送为 2026-12-19。
  - 相关性判断：**中（早期时序研究 Agent）**。值得追踪其问题分解和实验编排设计；目前仅能确认仓库元数据/维护者描述，未将其视为效果证据。

## 3. 时间序列 reasoning 模型最新研究

- **2026-11-25｜[Put the World Back: Timestamps Matter in Time Series Reasoning](https://arxiv.org/abs/2611.34848)｜[官方代码](https://github.com/tingrui-huang/timestamps-matter)**
  - 摘要：给外部事件与数值序列显式加时间戳，并以删除、替换、错位时间戳的干预来检查模型是否真的完成时间对齐。
  - 相关性判断：**高（reasoning 有效性诊断）**。事件驱动预测 Agent 应至少加入错日期、乱序和未来公告注入三类对照，避免将文本相关性误认作时序推理。

- **2026-12-05｜[Chatting with the Earth: Seismic Data Processing via Multimodal Time-Series Language Models](https://arxiv.org/abs/2612.08456)**
  - 摘要：把三分量地震波形编码为多模态 token，与语言模型对齐，覆盖分类、相位拾取和震级估计，并输出文字说明。
  - 相关性判断：**中高（物理时序多模态 reasoning）**。提供“波形+语言”接口案例；理由文本仍应与可复算数值指标分开评分。

## 4. GitHub / Hugging Face 值得跟踪的新项目

- **2026-12-19 最近推送｜[DeltaRule/omni-timeseries-wasm-v3](https://github.com/DeltaRule/omni-timeseries-wasm-v3)**（2026-12-14 创建）
  - 摘要：GitHub 描述为 Rust/WASM 的时序分析器，API 显示最近推送在 2026-12-19。
  - 相关性判断：**低到中（边缘时序工具）**。可能适合作为浏览器侧诊断组件；尚未看到与 TSFM、Agent 或基准评测直接相关的可核验材料。

- **2026-12-19 最近推送｜[Me-AU/telemetry-baselines](https://github.com/Me-AU/telemetry-baselines)**（2026-12-13 创建）
  - 摘要：仓库说明围绕太阳能电站 SCADA digital twin，并分开检验预测时点与运行估计时点；本轮 GitHub API 显示当天仍有推送。
  - 相关性判断：**中高（光伏数据治理 / harness）**。其“预测与估计时间分离”原则适用于防止未来泄漏；需查看数据许可、切分实现和可复跑基线。

- **2026-12-18｜[Chau-V/ArthaSignal-agentic-quant-regime-engine](https://github.com/Chau-V/ArthaSignal-agentic-quant-regime-engine)**（2026-12-09 创建）
  - 摘要：维护者描述为将 LLM reasoning 与确定性量化内核以 JSON 契约分离、并采用状态机门控的非平稳时序 Agent。
  - 相关性判断：**中（通用时序 Agent 架构）**。结构化契约对预测 Agent 可取；金融描述、策略回测和真实泛化不可直接外推到能源/PV。

## 5. 光功率 / 光伏功率预测最新研究

- **2026-12-01｜[A Discrete-Continuous Mixture Formulation for Diffusion-Based Probabilistic Forecasting of Photovoltaic Power](https://arxiv.org/abs/2612.01749)**
  - 摘要：把夜间零发电与正发电分开：分类器估计零值概率，扩散模型拟合经变换后的正功率，以避免无界生成产生负功率。
  - 相关性判断：**高（PV 概率预测 / 风险型 Agent）**。有助于把零值、容量边界和路径风险纳入调度；应在限电、容量变化、天气预报版本及极端 ramp 下检验校准。

## 6. DailyArXiv 补检结论与检索说明

- 已核验 [DailyArXiv README 的 Time Series 栏](https://github.com/zezhishao/DailyArXiv#time-series)：仓库页面显示最后更新为 **2026-11-06**。其中有窗口内条目（例如 2026-11-04 的 *fev-bench: A Realistic Benchmark for Time Series Forecasting*），但它不属于本日新增；README 未覆盖 11-06 之后的近期投递。因此不将其列为 12-19 新发现，优先级降低。
- 本轮使用 arXiv 论文原页/查询接口、GitHub REST API 元数据、项目官方页和 DailyArXiv README 交叉核验。AI HOT 公共 API 在本次调用时返回 HTTP 567，未把无法读取的结果作为证据。
- 下轮优先：检查 `ChronoForge` 与 `telemetry-baselines` 的实际代码、数据版本和滚动回测；在 PV 场景联合评估零功率边界、分位数校准、ramp 风险和 origin-time 数据快照。
