# 2026-12-01 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-01 15:39 CST（Asia/Shanghai）。
- 时间窗口：2026-09-01 至 2026-12-01（含首尾）；论文日期均为 arXiv v1 submitted，项目日期为 GitHub `created_at` / `pushed_at`。
- 本次修订：纠正早间版本对 GitHub 限流的误判，并补入 11 月 29–30 日的 TSFM 论文；条目由近及远排列。

## 今日结论

1. **TSFM 本周的重点从“更大预训练”转向“可预测信息与条件变量是否真的被使用”。** 新的 latent-space 预训练工作试图避开观测噪声；配套诊断显示跨通道/协变量并不一定被现有 TSFM 有效利用。
2. **时序 Agent 仍缺少 10 月后的直接新首发；**TimeEvo 仍是三个月窗口里最直接的 agent 论文。其核心启示是把工具演化置于成对准入评测，而非泛化的自我反思。
3. **光伏预测研究更强调物理、空间和不确定性。** Inverter 级空间云动态、已知未来太阳几何与在线校准，是目前更可落地的组合；BIPV 视觉方法目前只在模拟数据上验证，应降低证据权重。

## 1. 时间序列基础模型最新研究

- **2026-11-30｜[Don't Forecast the Noise: Latent-Space Pretraining for Time-Series Foundation Models](https://arxiv.org/abs/2611.41588)**
  - 摘要：提出 latent forecasting：联合训练 patch embedding、encoder 和因果预测器来预测下一 patch 的 latent，并用 EMA teacher、对比损失与 SIGReg 抑制坍塌；在 GIFT-Eval 上，以约 20%预训练语料取得 GM-MASE 0.93，接近同规模 value-space Moirai 式模型的 0.94。
  - 相关性判断：**高（TSFM 训练目标）**。对 Agent/harness 而言，需同时保存 latent-to-value 映射和最终业务指标，避免只以 latent 代理目标选择模型。

- **2026-11-29｜[When Time Series Foundation Models Fail Under Cross-Channel Dependence](https://arxiv.org/abs/2611.39397)**
  - 摘要：用合成及真实预测任务检查 TSFM 的跨通道依赖、已知未来条件和协变量可靠性；发现有用跨通道关系并不稳定地反映在预测中，而冗余/条件无关输入仍可能影响结果。传播协变量不确定性可恢复部分量化损失和区间覆盖。
  - 相关性判断：**高（TSFM 可靠性）**。Agent 应显式记录每个协变量的预测时可得性和不确定性，不能将模型自身的点预测当作确定的已知未来输入。

- **2026-11-25｜[How much does pretraining contamination help time series foundation models?](https://arxiv.org/abs/2611.35071)**
  - 摘要：针对时间序列基础模型的预训练数据污染提出量化问题，提醒评测分数可能吸收基准/相邻数据的重复信息。
  - 相关性判断：**高（评测 harness）**。应为训练语料、测试集、派生版本建立谱系和重叠检查，而非仅记录模型名与分数。

## 2. 时间序列建模 Agent 最新研究

- **2026-09-23｜[TimeEvo: Failure-Driven Self-Evolution of a Time Series Agent](https://arxiv.org/abs/2609.27277)｜[代码](https://github.com/Muyiiiii/TimeEvo)**
  - 摘要：作者指出固定专家工具库会在部分任务伤害性能，而一次通用自我修订会改坏部分答案；TimeEvo 从诊断失败中聚类能力缺口、合成仅证据工具，并通过成对准入门槛决定是否收录。十个时序 QA 任务和三种 backbone 均有提升。
  - 相关性判断：**高（时序 Agent）**。值得复现其“冻结候选工具—预测原点后计分—配对准入”的协议，并补报成本、失败率与跨数据域迁移。

- **2026-09-21｜[When Tomorrow Becomes Today: Self-Evolving Policies for Agentic Time-Series Forecasting](https://arxiv.org/abs/2609.24862)**
  - 摘要：研究 agentic forecasting 的自演化策略，强调以历史反馈持续调整策略而非固定编排。
  - 相关性判断：**中高（Agent 策略）**。适合作为 TimeEvo 的对照：策略更新必须严格晚于预测目标揭晓，防止未来泄漏。

## 3. 时间序列 reasoning 模型最新研究

- **2026-11-25｜[Put the World Back: Timestamps Matter in Time Series Reasoning](https://arxiv.org/abs/2611.34848)｜[代码与轨迹标签](https://github.com/tingrui-huang/timestamps-matter)**
  - 摘要：把时间戳视作连接数值观测与外部事件的世界状态索引；在 310 个受控问题上，预对齐输入下即使删除/替换时间戳也能保持高分，而打断事件—序列对齐会系统性失败，说明准确率不能单独证明 grounded reasoning。
  - 相关性判断：**高（reasoning 评测）**。harness 应纳入日期扰动、事件错配、顺序打乱与未来信息遮蔽；同时记录模型是否意识到时间戳错误。

- **2026-10-15｜[Twice Upon a Time: Complementary Representations for Time-Series Reasoning](https://arxiv.org/abs/2610.22327)**
  - 摘要：以互补表征处理时间序列 reasoning，属于窗口内的直接研究线索。
  - 相关性判断：**中高（reasoning 表征）**。优先核验其任务定义与训练/测试切分，再与时间戳诊断一起评估。

## 4. GitHub：timeseries Agent、harness、machine learning、AutoML 项目

### 时间序列

- **2026-11-22 创建、2026-11-28 推送｜[kenseiAmit/agentquant-timeseries-pipeline](https://github.com/kenseiAmit/agentquant-timeseries-pipeline)**
  - 摘要：基于 Microsoft Semantic Kernel 与 Azure OpenAI 的六 agent 三阶段量化时序分析工作流，包含人审门槛与绘图执行自修复。
  - 相关性判断：**中（Agent 工程候选）**。直接相关但尚无 stars；先检查数据版本、预测原点和回测防泄漏，再决定是否复用。

- **2026-11-20 创建、2026-12-01 推送｜[Lelekhoa1812/prophet](https://github.com/Lelekhoa1812/prophet)**
  - 摘要：自述为用于时序预测的 AI agent 项目。
  - 相关性判断：**低（低活跃度候选）**。仅 1 star，缺少可审计基准和方法细节；保留为搜索命中，不建议直接采用。

### harness / AutoML

- **2026-11-24 创建、2026-12-01 推送｜[thedeepakreddy/DataScienceEngine](https://github.com/thedeepakreddy/DataScienceEngine)**
  - 摘要：自托管数据科学 HTTP API，包含 AutoML、预测与 MLOps 功能；搜索元数据显示 1 star。
  - 相关性判断：**低到中（AutoML 候选）**。覆盖 forecasting，但未证明时序切分、回测和泄漏审计的正确性；不应作为基准 harness。

- **2026-11-07 创建、2026-12-01 推送｜[RyanJBush/Retrieval-Evaluation-Harness](https://github.com/RyanJBush/Retrieval-Evaluation-Harness)**
  - 摘要：用于 BM25 与语义检索对比的可复现实验 harness，报告 Recall@k、MRR 与 CPU 延迟。
  - 相关性判断：**中（通用 harness 模式）**。不是时序项目，但“可复现指标 + 延迟”可迁移；仍需补充预测原点、滚动回测和数据谱系。

## 5. 光伏功率预测最新研究

- **2026-11-15｜[Edge-Adaptive Hiera-Seg Model for Building-Integrated Photovoltaic Power Forecasting](https://arxiv.org/abs/2611.21680)**
  - 摘要：把 facade/RGB 图像、可选热成像、辐照度、温度、朝向、遮挡与设备状态对齐到同步窗口，用分层分割与 edge-adaptive 模块处理缺帧、延迟和局部遮阴；报告解释性证据与置信区间。
  - 相关性判断：**中（BIPV 多模态）**。问题设定高度相关，但实验为模拟多建筑数据；必须在真实站点、未知建筑/朝向与边缘延迟条件下验证。

- **2026-10-29｜[IMPACT: Inverter-Informed Multimodal Learning for Photovoltaic Generation Forecasting](https://arxiv.org/abs/2610.40418)**
  - 摘要：面向 10–110 分钟概率预测，融合电站历史、inverter 级空间云动态图注意力、已知未来太阳几何和当前气象；以 smart persistence 为锚做 horizon-conditioned 修正，并在线做核加权自适应保序校准。
  - 相关性判断：**高（PV 预测）**。适合作为 Agent 的候选基线与工具调用模板；需核验气象发布时间、inverter 缺失和校准在跨季节/跨站点时的稳定性。

- **2026-10-13｜[PING: physics informed graph neural network for advection-diffusion processes with applications to solar power forecasting](https://arxiv.org/abs/2610.18280)**
  - 摘要：以物理约束图神经网络处理平流—扩散过程，并应用于太阳能功率预测。
  - 相关性判断：**中高（物理先验）**。可与纯数据驱动 TSFM 对照，重点检查物理约束在天气/站点分布外条件下的收益。

## 6. DailyArXiv 补检结论

- **2026-12-01｜[zezhishao/DailyArXiv：Time Series](https://github.com/zezhishao/DailyArXiv/blob/master/README.md#time-series)**：README 标注 `Last update: 2026-11-06`。该栏最新条目中未发现直接对应本窗口的 TSFM、time-series Agent、time-series reasoning 或光伏功率预测主题。
- 结论：DailyArXiv 仍可用作补充发现源，但更新滞后，不能据此作空结果判断。本报的日期与论文摘要以 arXiv 原始条目为准；DailyArXiv 中相关但超窗或仅泛指 time series 的条目已降优先级、未重复收录。

## 7. 检索范围与限制

- 主证据：arXiv 论文页与 Atom API、GitHub Repository Search、项目页和 DailyArXiv README。GitHub 本次 API 查询可用；项目活跃度/星标为检索时点快照，不能替代代码审查。
- 已按 AI HOT 技能尝试其公开日报接口；返回结果未能形成可引用的时序专题证据，故没有将其用作结论来源。
- 未运行论文代码或第三方仓库；以上是公开摘要、项目描述与元数据可支持的研究雷达，不构成复现结论。
