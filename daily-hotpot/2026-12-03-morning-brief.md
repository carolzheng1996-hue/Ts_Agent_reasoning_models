# 2026-12-03 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-03 09:15 CST（Asia/Shanghai）。
- 时间窗口：2026-09-03 至 2026-12-03（含首尾）。论文日期采用 arXiv v1 submitted；GitHub 项目采用 `created_at` / `pushed_at`。
- 纳入规则：日期可核验、处于窗口内的原始论文页或官方仓库；各栏目按日期由近及远排列。搜索结果中的个人/演示仓库均明确降权，不将 README 声称当作独立实证。

## 今日要点

1. **从“预测更准”转向“决策更优”。** DARL 直接针对量化预测所诱发的决策成本后训练 TSFM，是将预测模型纳入 Agent 决策闭环的近期清晰范式。
2. **Agent 轨迹的核心变量是证据与时间。** AdaCast 将检索、过滤、验证及停止建模为逐实例循环；时间戳诊断工作则指出，高分并不证明模型真正完成了事件—观测对齐。
3. **PV 方向暂无 12 月初直接功率预测的新原始论文命中。** 应持续跟踪 10 月 IMPACT 这类具有已知未来协变量、空间云动态和校准模块的可调用基线，并把“无新增”与“无研究”区分开。

## 1. 时间序列基础模型最新研究

- **2026-12-02｜[Decision-Aligned Reinforcement Learning for Time-Series Foundation Models](https://arxiv.org/abs/2612.03928)**
  - 摘要：DARL 以既有决策系统作为黑箱，直接按量化输出诱发的成本对 TSFM 做强化学习后训练；通过量化引导探索生成可训练的样本路径。在呼叫中心排班、云资源与机组组合实验中，论文报告相对预训练模型平均降低 25.8% 决策成本。
  - 相关性判断：**高（TSFM→决策 Agent 闭环）**。适合用作“forecast loss 不等于 business loss”的评测对照；应在固定决策器、滚动预测原点和成本函数披露下复验，避免由模拟器或未来信息造成乐观偏差。

- **2026-12-01｜[TimeCanary: Randomized Training Data Attribution for Time Series Foundation Models](https://arxiv.org/abs/2612.00890)**
  - 摘要：在数据发布前随机嵌入秘密标记，以配对训练和诊断检查测试 TSFM 是否使用了某数据源，而不只比较预测分数。
  - 相关性判断：**中高（TSFM 数据治理）**。Agent/harness 若汇集公开序列，应将来源、许可和污染审计作为与精度并列的验收项。

- **2026-11-30｜[Don't Forecast the Noise: Latent-Space Pretraining for Time-Series Foundation Models](https://arxiv.org/abs/2611.41588)**
  - 摘要：提出 Latent Forecasting，在潜在 patch 空间而非数值空间预测下一段，并用 EMA teacher、对比损失和正则项训练；在 GIFT-Eval 上报告与同规模值空间模型相近的 GM-MASE。
  - 相关性判断：**中高（TSFM 训练目标）**。值得作为噪声/不确定性敏感场景的训练路线候选，但不能仅凭单一聚合指标推断对尖峰功率或极端天气有效。

## 2. 时间序列建模 Agent 最新研究

- **2026-12-01｜[SmartGridBench: MCP-Based Industrial Agent Benchmarking for Smart Grid Transformer Operations](https://arxiv.org/abs/2612.00963)**
  - 摘要：基于合成变压器机群构造 36 个维护场景，统一暴露 IoT 遥测、故障/维护标准、时间序列预测和工单四类工具，并对 direct-call、MCP、Plan-Execute 等编排方式进行重复轨迹评测。
  - 相关性判断：**高（能源时序 Agent harness）**。其将协议传输开销与编排策略拆分的设计可迁移到功率预测 Agent；结论目前仍是特定模型、合成资产和 judged trajectory 下的证据。

- **2026-12-01｜[One Forecast, One World: Adaptive Evidence Reasoning for Context-Aware Time Series Forecasting](https://arxiv.org/abs/2612.01737)｜[代码](https://github.com/Xiaoyu-Tao/AdaCast)**
  - 摘要：AdaCast 构造时间特征、演化规则和推理经验组成的候选证据空间，维护显式状态并循环判断检索、过滤、整合、验证和停止时机，以适配不同预测实例的证据需求。
  - 相关性判断：**高（agentic forecasting）**。适合参考证据选择与早停轨迹；评测须对所有外部证据执行 `available_at` 截断，并测量工具调用成本和错误证据下的退化。

- **2026-11-02｜[Detect, Repair and Audit: A Hierarchical Multi-Agent Defense Against Adversarial Attacks in Energy Forecasting](https://arxiv.org/abs/2611.02310)**
  - 摘要：面向能源预测的分层框架以多智能体 RL 进行攻击检测与信号修复，再用人机协同、证据驱动的 LLM 审计关键场景。
  - 相关性判断：**中高（能源预测 Agent 安全）**。可作为“检测—修复—审计”隔离的安全 harness 参照；应单独报告攻击延迟、修复后的误差及人工复核成本。

## 3. 时间序列 reasoning 模型最新研究

- **2026-12-01｜[L-TSF: A Time Series Forecasting Model Designed via Logical Reasoning](https://arxiv.org/abs/2612.01977)**
  - 摘要：以逻辑启发的假设空间、经验有效性和参数不可约性组织预测，并通过全参微调、零置损失差估计和选择性重训构建 LLM 时序预测框架。
  - 相关性判断：**中（reasoning 启发的适配）**。其主要贡献是参数选择/训练论证，并非可审计的多步工具推理；需用同计算预算与非 LLM TSFM 对照验证。

- **2026-11-25｜[Put the World Back: Timestamps Matter in Time Series Reasoning](https://arxiv.org/abs/2611.34848)｜[代码](https://github.com/tingrui-huang/timestamps-matter)**
  - 摘要：提出诊断协议，区分真正依靠时间戳将外部事件与数值观测对齐的推理，和利用已排序/预对齐上下文的相关性捷径；310 个受控问题显示高准确率可在移除时间戳时持续存在。
  - 相关性判断：**高（reasoning 评测有效性）**。时间序列 Agent 应在乱序、错误日期、事件错配和未来事件遮蔽下报告结果，而不只给常规准确率。

## 4. GitHub 和 HuggingFace 上值得跟踪的新项目

### 时间序列

- **2026-11-22 创建、2026-11-28 推送｜[kenseiAmit/agentquant-timeseries-pipeline](https://github.com/kenseiAmit/agentquant-timeseries-pipeline)**
  - 摘要：公开 README 描述一个基于 Semantic Kernel/Azure OpenAI 的量化时序分析工作流，协调六个专门 Agent、分三段群聊，并设置人工审批与绘图自修复。
  - 相关性判断：**中（工程样例，低证据优先级）**。可借鉴 HITL 与工具失败恢复的接口，但尚未见可比较基准或论文，不能作为性能基线。

- **2026-10-04 创建、2026-11-23 推送｜[TensorLink-AI/ephemeris-mcp](https://github.com/TensorLink-AI/ephemeris-mcp)**
  - 摘要：MCP/API 适配层，README 声称提供 Chronos-2、TimesFM、Toto、TiRex-2、Granite 等零样本模型的概率预测与路由。
  - 相关性判断：**高（TSFM 工具调用候选）**。可用于最小 Agent 原型；先锁定服务端模型版本、许可、数据保留策略及 rolling-origin 基准。

### 光伏功率预测

- **2026-10-21 创建、2026-11-05 推送｜[SLAI-wanxiang-automl/Wanxiang](https://github.com/SLAI-wanxiang-automl/Wanxiang)**
  - 摘要：仓库将自身定位为新能源出力预测 Agent，并同时提供 harness 与 agentic workflow 路线。
  - 相关性判断：**中高（新能源预测工程候选）**。与 PV/风电调度相邻；应先核对其数据集、滚动切分、复现实验及许可证，再据此判断是否能外推到光伏功率。

## 5. 光伏功率预测最新研究

- **2026-10-29｜[IMPACT: Inverter-Informed Multimodal Learning for Photovoltaic Generation Forecasting](https://arxiv.org/abs/2610.40418)**
  - 摘要：融合电站历史、逆变器级空间云动态、已知未来太阳几何和气象信息，以分位数预测和在线自适应保序校准覆盖 10–110 分钟预测。
  - 相关性判断：**高（PV 多模态基线）**。可直接映射为 Agent 的数据/模型工具；务必记录气象发布时间、逆变器缺失机制与跨季节校准漂移。

- **2026-11-16｜[Weather-aware contrastive state-space learning for probabilistic photovoltaic power forecasting under high irradiance variability](https://www.nature.com/articles/s41598-026-78434-0)**
  - 摘要：以天气感知对比学习与状态空间建模进行概率 PV 功率预测，关注高辐照波动和不确定性量化。
  - 相关性判断：**中高（概率 PV 预测）**。可与 Transformer/TSFM 路线构成非 Transformer 对照，重点复验跨站点、季节与预测区间校准。

## 6. DailyArXiv 补检、范围与限制

- 已复核 [DailyArXiv `master/README.md` 的 Time Series 区块](https://github.com/zezhishao/DailyArXiv#time-series)：页面标注的最后更新时间为 **2026-11-06**。其窗口内相关条目包括 2026-11-02 的能源预测分层多 Agent 防御与 2026-11-01 的光伏电站故障事件—传感器联合生成；前者已纳入本简报。
- 该清单因更新时间早于 11 月下旬与 12 月的新论文，未收录本期的 DARL、AdaCast、SmartGridBench、L-TSF、TimeCanary 或时间戳诊断；这是清单滞后，**不表示这些主题不存在**，故以 arXiv 原始页为准且不降低新论文优先级。
- 本轮未发现可核验、12 月初新提交的“直接光伏功率预测”原始论文；这只是检索快照的空结果，非该方向无进展。所有 GitHub 描述均为仓库自述，尚未执行第三方代码或独立复现。
