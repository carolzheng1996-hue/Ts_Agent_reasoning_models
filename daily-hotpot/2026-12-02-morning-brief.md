# 2026-12-02 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-02 09:30 CST（Asia/Shanghai）。
- 时间窗口：2026-09-02 至 2026-12-02（含首尾）。论文日期采用 arXiv v1 submitted；项目日期采用 GitHub `created_at` / `pushed_at`。
- 纳入原则：仅保留日期可核验且在窗口内的原始论文页、官方仓库或官方发布；条目按日期由近及远排列。

## 今日结论

1. **近期 TSFM 更强调“上下文是否真正被使用”。** `t_0` 把已知未来协变量纳入零样本概率预测，Timer-M1 则面向多变量表征；落地评测不能只看总体误差，必须做协变量可得性和移除/扰动消融。
2. **reasoning 的新重心是可追溯的预测证据。** CastReasoner 明确把上下文抽取、未来动态推断和与 forecast prior 的比对拆开，适合作为 Agent 轨迹与奖励设计的参考。
3. **工程上应优先评估 TSFLab 与 Ephemeris MCP。** 前者提供研究 harness，后者封装多 TSFM 的 MCP 路由；两者均应先审计许可证、数据外发、rolling-origin 切分与版本固定。

## 1. 时间序列基础模型最新研究

- **2026-10-08｜[Timer-M1: A Multivariate Time Series Foundation Model via Learning Primitives](https://arxiv.org/abs/2610.11734)**
  - 摘要：提出面向多变量时间序列的基础模型，通过学习 primitives 组织跨变量信息，瞄准跨域预训练和零样本预测。
  - 相关性判断：**高（TSFM 骨干）**。可作为多变量候选骨干；Agent/harness 应额外报告变量缺失、变量重排及未来协变量泄漏压力测试。

- **2026-09-21｜[$t_0$: A Time-Series Foundation Model for Forecasting with Context](https://arxiv.org/abs/2609.24559)**
  - 摘要：发布 102M/256M 开放权重模型，以时间维与变量维交替注意力处理目标历史、过去协变量与已知未来协变量，并输出分位数预测；论文在 GIFT-Eval 与 fev-bench 报告零样本结果。
  - 相关性判断：**高（上下文 TSFM）**。适合检验 Agent 何时应调用外生信息；必须将协变量的 `available_at`、版本和不确定性写入预测记录。

- **2026-08-28 发布（窗口边界前，未纳入主体）｜[TimesFM 3.0 官方发布](https://github.com/google-research/timesfm/releases/tag/v3.0.0)**
  - 摘要：官方版本在本窗口前发布，因而不列入“近三个月”研究主体；其后续仓库文档说明原生多变量、过去/未来协变量与分位数接口。
  - 相关性判断：**背景参考，不计入本期新增**。用于选型时还需注意开源权重与商业使用条款的边界。

## 2. 时间序列建模 Agent 最新研究

- **2026-11-02｜[Detect, Repair and Audit: A Hierarchical Multi-Agent Defense Against Adversarial Attacks in Energy Forecasting](https://arxiv.org/abs/2611.02310)｜[DailyArXiv Time Series 条目](https://github.com/zezhishao/DailyArXiv#time-series)**
  - 摘要：面向能源负荷预测的分层防御框架：本地控制中心以多智能体强化学习检测输入攻击并修复信号，审计关键虚拟电厂场景再由具有人在回路的、证据驱动 LLM 审计 Agent 复核。
  - 相关性判断：**中高（能源预测 Agent / 安全 harness）**。可将“检测—修复—审计”的职责隔离用于时序 Agent 评测；需在严格时间截断下报告攻击延迟、修复对预测误差的副作用与人工复核成本。

- **2026-10-29｜[TSFLab: A Self-Improving Agent-Agnostic Workbench for Time Series Forecasting Research](https://arxiv.org/abs/2610.40901)｜[官方代码](https://github.com/D2I-Group/TSFLab)**
  - 摘要：提出面向编码 Agent 的共享时序研究工作台，提供方法/数据目录、实验运行器和可持续维护机制；论文覆盖复现、基准和 Agent 驱动方法开发，并报告较基线更高的完成率和更低的新 token 消耗。
  - 相关性判断：**高（Agent harness）**。最直接的可复现研究基础设施候选；先将其默认切分、模型实现来源、许可证和 GPU/数据访问隔离纳入审计。

- **2026-09-23｜[TimeEvo: Failure-Driven Self-Evolution of a Time Series Agent](https://arxiv.org/abs/2609.27277)｜[代码](https://github.com/Muyiiiii/TimeEvo)**
  - 摘要：从任务失败中归纳能力缺口、合成候选工具，并以成对准入评测决定工具是否入库，以避免通用自修订损害既有任务。
  - 相关性判断：**高（工具演化 Agent）**。适合借鉴“冻结候选—时间截断—配对准入”；还应报告成本、拒绝率和跨域迁移，而非只报任务均分。

## 3. 时间序列 reasoning 模型最新研究

- **2026-11-09｜[Learning Evidence-Grounded Reasoning for Context-Aware Time Series Forecasting](https://arxiv.org/abs/2611.12285)**
  - 摘要：CastReasoner 用结构化 CoT 提取上下文中的预测证据、推断未来动态并与 forecast prior 对比，再以 SFT+RL 两阶段后训练和细粒度多目标奖励联合优化推理与预测。
  - 相关性判断：**高（evidence-grounded reasoning）**。很适合作为 Agent 轨迹格式和奖励分解的参考；上线评测应遮蔽未来发布的事件，并对证据来源、日期和反事实扰动打分。

- **2026-08-03（窗口外，背景参考）｜[ReasonCast: Towards Explainable Time Series Forecasting with Reasoning](https://arxiv.org/abs/2608.01875)**
  - 摘要：将预测与可验证的文本解释在同一自回归输出中联合生成，并提供 ReasonTS-Bench。
  - 相关性判断：**背景参考，不计入本期新增**。可与 CastReasoner 对照“单段联合生成”与“证据分阶段推断”的可审计性。

## 4. GitHub：timeseries Agent、harness、machine learning、AutoML 项目

### 时间序列

- **2026-10-04 创建、2026-11-23 推送｜[TensorLink-AI/ephemeris-mcp](https://github.com/TensorLink-AI/ephemeris-mcp)**
  - 摘要：为 MCP 客户端提供 Chronos-2、TimesFM 2.5、Toto 2、TiRex-2、IBM Granite 等 TSFM 的概率预测与集成路由接口。
  - 相关性判断：**高（TSFM 工具调用）**。可快速做 Agent tool 原型；先验证服务端模型版本、数据保留策略、路由基准和许可，不应把宣传分数视作独立复现。

- **2026-03-25 创建、2026-11-03 推送｜[D2I-Group/TSFLab](https://github.com/D2I-Group/TSFLab)**
  - 摘要：Agent-first 时序预测工作台，提供结构化目录、统一实验、实时 tracks 和 leaderboard；本期可核验到 11 月维护活动。
  - 相关性判断：**高（harness）**。适合优先做最小 rolling-origin 复现；仓库标注 `NOASSERTION`，使用前须澄清许可证。

- **2026-09-01 创建、2026-09-02 推送｜[Iamdevair/timesfm3-mcp](https://github.com/Iamdevair/timesfm3-mcp)**
  - 摘要：将 TimesFM-3 的单变量/联合多变量预测、q10–q90 和可选协变量封装为 MCP 服务。
  - 相关性判断：**中高（TSFM MCP 适配层）**。接口更窄、便于对照 Ephemeris；需处理 TimesFM 权重非商业限制以及仓库 `NOASSERTION` 许可证。

### AutoML / 通用 ML

- **2026-08-22 创建、2026-11-03 推送｜[D2I-Group/metacaster](https://github.com/D2I-Group/metacaster)**
  - 摘要：多 Agent 的少样本轻量时序预测框架；其中 HPAgent 优化数据生成 harness，MGAgent 生成任务自适应样本，FTAgent 训练并选择轻量 forecaster。
  - 相关性判断：**高（AutoML + harness）**。将 Agent 留在训练阶段、推理时仅部署选中模型的设计具有实用性；建议复查其 few-shot 切分是否严格按预测原点隔离。

## 5. 光伏功率预测最新研究

- **2026-11-01｜[Uncertainty-Aware Joint Generative Modeling of Fault Event Sequences and Sensor Time Series in Solar PV Plants](https://arxiv.org/abs/2611.01425)｜[DailyArXiv Time Series 条目](https://github.com/zezhishao/DailyArXiv#time-series)**
  - 摘要：用 Transformer Hawkes Process 编码故障事件、iTransformer 编码传感器时序，经 co-attention 融合，再分别生成未来传感器轨迹和故障事件；应用聚焦光伏电站的预测性维护与能量优化。
  - 相关性判断：**中（PV 运行时序，非直接功率预测）**。可作为“功率预测 + 故障/可用率”多模态 Agent 的数据与不确定性建模线索；不应与直接光伏功率点/分位数预测混报。

- **2026-11-16｜[Weather-aware contrastive state-space learning for probabilistic photovoltaic power forecasting under high irradiance variability](https://www.nature.com/articles/s41598-026-78434-0)**
  - 摘要：以天气感知对比学习和状态空间建模进行概率光伏预测，针对高辐照波动条件；论文给出正式发布日期和不确定性量化语境。
  - 相关性判断：**中高（PV 时序预测）**。可作为非 Transformer 对照；要在跨站点、不同天气季节和校准覆盖率下复验。

- **2026-10-29｜[IMPACT: Inverter-Informed Multimodal Learning for Photovoltaic Generation Forecasting](https://arxiv.org/abs/2610.40418)**
  - 摘要：融合电站历史、inverter 级空间云动态、已知未来太阳几何与气象信息，以分位数预测和在线自适应保序校准处理 10–110 分钟预测。
  - 相关性判断：**高（PV 多模态工具候选）**。适合转化为 Agent 可调用基线；应记录气象发布时刻、inverter 缺失和跨季节校准漂移。

## 6. 检索范围与限制

- 来源包括 arXiv 原始论文页、官方 GitHub 仓库/Release、期刊原始页面和项目 README；未将日期不确定的搜索命中写入主体。
- GitHub 活跃度为 2026-12-02 检索快照，项目描述和论文摘要不等于独立复现实证；本次未执行第三方代码。
- 已按项目规则补检光伏功率预测；DailyArXiv 的公开 `Time Series` 板块最后更新于 2026-11-06，发现并补入两篇窗口内条目（2026-11-02 的能源预测多 Agent 安全/审计、2026-11-01 的太阳能 PV 多模态生成时序）。该板块未列出 Timer-M1、TimeEvo、TSFLab、CastReasoner、`t_0` 或 IMPACT；对其后的 11 月中下旬研究不应据此推断不存在，故仍以 arXiv 原始页为主证据。
