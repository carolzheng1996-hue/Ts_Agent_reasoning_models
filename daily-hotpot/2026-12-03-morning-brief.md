# 2026-12-03 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-03 09:59 CST（Asia/Shanghai）。
- 时间窗口：2026-09-03 至 2026-12-03（含首尾）。论文日期采用 arXiv v1 submitted；代码项目采用 GitHub `created_at` / `pushed_at`。
- 纳入原则：优先使用 arXiv 原始页和 GitHub 官方仓库；项目 README 中的结果均视为作者自述，未做本地复现。日期无法从原始页确认的命中不纳入主体。

## 今日结论

1. **TSFM 的可用性正从单序列零样本转向多变量、协变量和概率预测。** Chronos-2、Timer-M1 和 `$t_0$` 都把跨变量/未来协变量纳入建模；评测必须冻结 `available_at`，并将未来协变量缺失、变量重排和滚动预测分开报告。
2. **reasoning 评测的关键漏洞是“预对齐捷径”。** 最新的 Timestamps Matter 以干预实验证明：若事件已按时间序列对齐且有序，准确率不足以说明模型真的用日期把外部世界映射到观测。
3. **本期 GitHub 信号更偏向可审计 harness。** NeuralTrimmer 提供权重编辑 Agent 的封闭测试及副作用面板；audit.papers 把计划、代码、运行、度量和结论拆入带人工审批的谱系链，但其真实数据 pilot 尚未执行。

## 1. 时间序列基础模型最新研究

- **2026-10-30｜[Chronos-2: A foundation model for multivariate time series forecasting](https://arxiv.org/abs/2610.41956)｜[官方代码](https://github.com/amazon-science/chronos-forecasting)**
  - 摘要：面向多变量序列和异质协变量的零样本概率预测基础模型；论文在流行病学、宏观经济、碳通量和径流等场景报告跨域结果。官方仓库在 2026-11-30 仍有提交。
  - 相关性判断：**高（TSFM 骨干）**。适合做 Agent 的基础预测工具；应把协变量何时可得、模型 revision 与区间校准纳入调用日志，而不能仅比较点预测误差。

- **2026-10-08｜[Timer-M1: A Multivariate Time Series Foundation Model via Learning Primitives](https://arxiv.org/abs/2610.11734)**
  - 摘要：用时间与关系 primitives 合成/组织多变量预训练样本，并在 episode 中区分目标、过去协变量和已知未来协变量；采用二维门控 Transformer 做跨变量注意力分配。
  - 相关性判断：**高（多变量 TSFM）**。适合作为多变量基线；harness 应检查变量置换、缺失通道及已知未来协变量泄漏。

- **2026-09-21｜[$t_0$: A Time-Series Foundation Model for Forecasting with Context](https://arxiv.org/abs/2609.24559)**
  - 摘要：开源 102M/256M 模型，交替沿时间和变量维注意力，使用目标历史、过去协变量与已知未来协变量输出分位数预测；作者也报告了协变量、长预测期和缺失数据分析。
  - 相关性判断：**高（上下文 TSFM）**。可检验 Agent 是否会在正确时点选择外生信息；需要记录来源版本与发布时间，避免把事后信息带入训练/推理。

## 2. 时间序列建模 Agent 最新研究

- **2026-10-29｜[TSFLab: A Self-Improving Agent-Agnostic Workbench for Time Series Forecasting Research](https://arxiv.org/abs/2610.40901)｜[官方代码](https://github.com/D2I-Group/TSFLab)**
  - 摘要：提出面向编码 Agent 的时序研究工作台，组织方法、数据、实验运行器与评测流程，目标是持续复现和改进时序研究任务。
  - 相关性判断：**高（Agent harness）**。可作为最小研究工作台候选；先核验默认数据切分、模型实现来源、成本记录和许可证，再解释任何 Agent 完成率。

- **2026-09-23｜[TimeEvo: Failure-Driven Self-Evolution of a Time Series Agent](https://arxiv.org/abs/2609.27277)｜[代码](https://github.com/Muyiiiii/TimeEvo)**
  - 摘要：从失败任务归纳能力缺口，生成候选工具，并用成对准入评测决定是否写入工具库，以减少自我演化对既有任务的回退。
  - 相关性判断：**高（工具演化 Agent）**。可借鉴“候选冻结—时间截断—配对准入”；还需报告被拒绝工具、计算成本及跨域失败模式。

- **2026-11-02｜[Detect, Repair and Audit: A Hierarchical Multi-Agent Defense Against Adversarial Attacks in Energy Forecasting](https://arxiv.org/abs/2611.02310)**
  - 摘要：在能源预测中分层处理攻击检测、信号修复与人机协同审计；LLM 审计 Agent 对关键场景做证据驱动复核。
  - 相关性判断：**中高（预测 Agent 安全）**。可转化为“检测—修复—审计”职责隔离的 harness；需以严格时间截断报告攻击延迟、修复代价及人工复核负担。

## 3. 时间序列 reasoning 模型最新研究

- **2026-11-25｜[Put the World Back: Timestamps Matter in Time Series Reasoning](https://arxiv.org/abs/2611.34848)｜[代码与轨迹标签](https://github.com/tingrui-huang/timestamps-matter)**
  - 摘要：将时序 reasoning 表述为从世界状态投影到序列，设计诊断协议区分 timestamp-grounded reasoning 与相关性捷径；对两个任务的 310 个问题做干预后发现，预对齐输入中的高准确率不能证明模型使用了时间戳。代码仓库创建于 2026-11-20，MIT。
  - 相关性判断：**高（reasoning 评测）**。非常适合加入 Agent 测试：打乱事件顺序、替换日期、破坏对齐，并衡量结论与工具调用是否相应改变。

- **2026-11-09｜[Learning Evidence-Grounded Reasoning for Context-Aware Time Series Forecasting](https://arxiv.org/abs/2611.12285)**
  - 摘要：CastReasoner 以结构化 CoT 抽取上下文预测证据、推断未来动态、再与 forecast prior 比对，使用 SFT 与 RL 的两阶段训练及多目标奖励。
  - 相关性判断：**高（evidence-grounded reasoning）**。可借鉴其证据—推断—预测轨迹结构；上线前必须遮蔽未来发布的事件，并给证据日期、来源与反事实扰动单独计分。

## 4. GitHub：timeseries Agent、harness、machine learning、AutoML 项目

### 时间序列 / Agent / harness

- **2026-12-01 创建、同日推送｜[FH-Prevail/NeuralTrimmer](https://github.com/FH-Prevail/NeuralTrimmer)**
  - 摘要：让 LLM Agent 在沙箱 Python 内、以有限前向传播预算直接编辑 TimesFM 2.5 权重，并与 LoRA、全量微调在同一 M4 Yearly 封闭测试比较；仓库还给出其他 11 个 GIFT-Eval 数据集的副作用面板与完整工具轨迹。
  - 相关性判断：**高（TSFM Agent harness）**。比只汇报单一提升更可审计；README 自述部分编辑在其他数据集退化，故应把跨数据集回退设为硬门槛，且不要将仓库数字视为独立复现结果。

- **2026-11-29 创建、2026-12-01 推送｜[LHFalcao/audit-papers](https://github.com/LHFalcao/audit-papers)**
  - 摘要：时序预测研究的多 Agent 审计系统：计划、代码、审查、运行、度量和结论有审批关卡，声明可把每项结论追溯到预测、公式、配置、数据哈希和代码；仓库明确其真实数据 pilot 尚未运行，当前 Agent 仅接过脚本化假 provider。
  - 相关性判断：**高（可审计研究 harness）**。其数据泄漏检测、冻结协议和谱系设计值得复用；成熟度为原型，不能据此推断已验证的 Agent 科研能力。

- **2026-11-22 创建、2026-12-02 推送｜[mojtaba-arvin/demand-forecast-kit](https://github.com/mojtaba-arvin/demand-forecast-kit)**
  - 摘要：需求预测与补货工具包，提供 chronological rolling-origin 回测、分位数/校准、按 SKU 的证据化模型路由，并可选接入 Chronos-2；README 把生产可靠性与准确率主张明确标为尚未建立。
  - 相关性判断：**中高（评测与 AutoML 组件）**。可复用其“严格 forecast-origin cutoff”和回退策略；它不是 Agent 框架，适合作为 Agent 调用的确定性评测/路由层。

### 通用 ML / AutoML

- **2026-12-02 创建并推送｜[parleml/parleml](https://github.com/parleml/parleml)**
  - 摘要：面向 AI Agent 驱动的开源 AutoML 平台，仓库定位涵盖 issue、讨论、发布说明和基准；目前为极新项目，公开可核验的时序专用实验信息有限。
  - 相关性判断：**低至中（通用 AutoML 观察项）**。可持续跟踪其可复现实验与时间序列切分支持；在出现滚动回测、泄漏防护和成本/质量基线前，不宜纳入时序 Agent 主力栈。

## 5. 光伏功率预测最新研究

- **2026-11-16｜[Weather-aware contrastive state-space learning for probabilistic photovoltaic power forecasting under high irradiance variability](https://www.nature.com/articles/s41598-026-78434-0)**
  - 摘要：使用天气感知对比学习和状态空间建模进行概率光伏功率预测，聚焦高辐照波动下的不确定性量化。
  - 相关性判断：**中高（PV 时序预测）**。可作为 Transformer/TSFM 的对照；需要在跨站点、跨季节与预测区间覆盖率下复验。

- **2026-10-29｜[IMPACT: Inverter-Informed Multimodal Learning for Photovoltaic Generation Forecasting](https://arxiv.org/abs/2610.40418)**
  - 摘要：融合历史电站数据、inverter 级空间云动态、已知未来太阳几何与气象信息，以分位数预测和在线自适应保序校准处理 10–110 分钟预测。
  - 相关性判断：**高（PV 多模态候选）**。适合包装成 Agent 可调用基线；必须保存气象发布时间、inverter 缺失规则与跨季节校准漂移。

## 6. 检索范围与限制

- 本次检索覆盖 arXiv 原始页、GitHub 官方 API/README、官方项目页，以及 GitHub 近三个月仓库搜索；未将聚合网页的日期当作论文发布日期。
- GitHub 项目日期为 2026-12-03 检索快照。README 的实验数字、能力与成熟度陈述均未本地复现；新建仓库尤其应以许可证、提交历史、测试与可复现实验为准。
- 今日为周四（ISO weekday 4），因此未生成周五专用的 `weekly-brief-2026-W49.md`。
