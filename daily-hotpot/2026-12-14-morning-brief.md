# 2026-12-14 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-14 09:18 CST（Asia/Shanghai）。
- 时间窗口：**2026-09-14 至 2026-12-14**（含首尾）。论文日期按 arXiv v1；项目日期按 GitHub REST API 的 `created_at` / `pushed_at`。日期不能由一手页面确认的候选不作为“最新”结论。
- 本日结论：arXiv 的“time series + agent/reasoning/foundation model”原始 API 查询（截至 09:18）没有比 12 月 10 日更晚、直接聚焦本主题的首发论文。今日的可验证增量是**异常分诊 Agent、泄漏安全 harness 与可审计实验 Agent**。它们共同把重点从“让模型给预测”移向“冻结当时信息、保留证据、事后复算”。

## 今日要点

1. **Agent 的可信度取决于可回放证据。** 新仓库 `audit.papers` 把方案、代码、执行和结论分隔并设人工闸门；`quantlab` 把假设登记与一次性锁定留出集固化。这些做法可直接成为时间序列 Agent 的实验轨迹规范。
2. **harness 应先抓未来信息，再比较分数。** `walkforward-lab` 提供 purged walk-forward、因果断言和回测过拟合统计；建议把其“未来独立性”思想移植到所有 TSFM/Agent 的数据与工具调用接口。
3. **异常 Agent 应把检测与解释分离。** 新的 Bedrock 例子仅接收检测模型标记后的异常，再结合设备读数和工程报告分类、通知。这是合理的工作流骨架，但不是异常检测精度或根因正确率的实证。

## 1. 时间序列基础模型：本日新增与仍在窗口内的重点

- **2026-12-10｜[Time-Series Foundation Models for Pre-Season Yield Forecasting in Data-Sparse Sub-Saharan Africa](https://arxiv.org/abs/2612.16959)**
  - 摘要：在 15 国 1,104 条作物产量序列上，以泄漏防护的 rolling-origin 协议比较十个 checkpoint 与局部、全局、表格及气候基线。作者报告 TSFM 对仅历史信息有小幅典型误差优势；一旦当季卫星协变量可用，TabPFN 最佳。
  - 相关性判断：**高（TSFM 路由证据）**。它反驳“零样本 TSFM 永远最佳”的默认规则；Agent 应先判断协变量在 forecast origin 是否真实可得，再路由模型。结果为单论文报告，须在目标数据重跑。

- **2026-12-09｜[Rolling KV Caches for Efficient Streaming Inference of Time-Series Foundation Models](https://arxiv.org/abs/2612.14237)**
  - 摘要：为滑窗推理提出带周期性全量刷新的 ring-buffer KV cache，并把复用期限与误差预算绑定；作者在 TimesFM-3.0 及多个 checkpoint 上报告延迟下降。
  - 相关性判断：**高（部署约束）**。可作为 Agent 在延迟、缓存刷新与误差间做预算决策的候选机制；实际增益依赖硬件、上下文长度和负载。

- **2026-12-08｜[TS-ICL v2: A Continuous Time Series Foundation Model for Forecasting, Imputation and Classification](https://arxiv.org/abs/2612.13610)**
  - 摘要：39M 的时间索引 encoder–regressor 统一预测、插补和分类，并强调跨变量注意力及对缺失观测/无关协变量的鲁棒性。
  - 相关性判断：**中高（多任务 TSFM）**。适合放入“先插补、直接预测或分类”的共同候选池，但任务、缺失机制和频率仍需分别滚动验证。

## 2. 时间序列建模 Agent：本日新增

- **2026-12-11 创建、2026-12-13 最近推送｜[flaviagiammarino/agentcore-time-series-anomaly-triage](https://github.com/flaviagiammarino/agentcore-time-series-anomaly-triage)**
  - 摘要：将时序检测模型标记的设备异常与 Timestream 读数、工程报告知识库结合，分为已解释、已知和未解释三类，仅通知未解释项；README 描述了 Strands/Bedrock AgentCore、OpenTelemetry 与 CloudWatch 追踪的部署链路。
  - 相关性判断：**高（时序 Agent 工作流）**。适合参考“检测—检索—分诊—通知—追踪”的分层职责；仓库未提供独立的分诊准确率或根因评测，不能据此判断效果。

- **2026-11-29 创建、2026-12-13 最近推送｜[LHFalcao/audit-papers](https://github.com/LHFalcao/audit-papers)**
  - 摘要：面向时序预测研究的多 Agent 工作流，计划、编码、审查、运行、量化和结论各有审批/血缘记录；README 明确称真实 Agent 尚只对脚本化假 provider 运行。
  - 相关性判断：**高（研究 Agent 治理）**。其协议预注册、数据/配置/代码哈希绑定、保存预测并重算指标，正是避免 Agent 研究“事后挑选”的关键；需先完成真实模型端到端试验。

- **2026-12-09 创建、2026-12-13 最近推送｜[alessioricco/quantlab](https://github.com/alessioricco/quantlab)**
  - 摘要：市场预测/回测研究工具，提供预登记假设、全量试验计数、一次性锁定留出集、交易成本与固定判定规则；含 CLI、MCP 服务和标为 experimental 的聊天 Agent。
  - 相关性判断：**中高（时间序列实验 Agent）**。其“先写假设、后开锁留出集”的协议值得泛化到需求/负荷/PV；作者也明确聊天 Agent 尚未对真实 LLM 评测，不能把它视为成熟自治系统。

## 3. 时间序列 reasoning：本日无新首发，保留的近期待验证线索

- **2026-12-09｜[Non-Stationary Multi-Armed Bandit Algorithms with Time Series Foundation Models](https://arxiv.org/abs/2612.14283)**
  - 摘要：以预训练 TSFM 预测每个臂的下一步回报，并配合 epsilon-greedy 在部分、行动依赖反馈下决策；作者报告在合成与真实时序环境中能匹配或超过若干非平稳 bandit 基线。
  - 相关性判断：**中高（预测到行动）**。把数值预测明确接入闭环决策；评测时应把探索率、部分反馈和反事实评估与预测误差拆开审计。

- **2026-12-07｜[TRACE: Training-Free Visual Anomaly Detection and Root-Cause Explanation for Multivariate Time Series](https://arxiv.org/abs/2612.10987)**
  - 摘要：把变量依赖排序后的窗口渲染为轨迹图，以冻结视觉编码器比较正常参考，并用视觉语言模型给出变量级根因排序。
  - 相关性判断：**中高（可解释 reasoning）**。有可审查的中间视觉证据；窗口选择、变量排序与解释均应经时间戳/变量错配扰动测试。

## 4. GitHub：timeseries Agent、harness、machine learning、AutoML 的新增项目

- **2026-12-13 创建｜[yamin-choudhury/walkforward-lab](https://github.com/yamin-choudhury/walkforward-lab)**
  - 摘要：NumPy-only 的泄漏安全时序验证示例，含 purged walk-forward CV、未来独立性断言、bootstrap 置信区间、Deflated Sharpe Ratio 与回测过拟合概率（PBO）。
  - 相关性判断：**高（Agent harness）**。非常适合抽取其因果断言/时间切分思路为 TSFM 与 Agent 的回归测试；目前主要是合成数据演示，不能替代领域数据的完整协议。

- **2026-12-06 创建、2026-12-14 最近推送｜[moti4k/superml](https://github.com/moti4k/superml)**
  - 摘要：面向 Codex/Claude Code 的 ML 实验 harness，强调重建每个预测日可得信息、预留未来实体/期间、保存原模型并在相同样本上比较替代方案。
  - 相关性判断：**中高（通用 ML/AutoML harness）**。并非专用时序项目，但其信息集重建和有限拟合预算适合迁移到时序 AutoML；README 自述不能替代独立基准。

- **2026-12-05 创建｜[Oryxo/NUWA](https://github.com/Oryxo/NUWA)**
  - 摘要：项目页称其 Agent 根据数据集画像提出编码器、外生变量和超参数变更，在受控评估预算内决定接受/继续/停止，并记录跨数据集可复用的设计记忆；链接到 NeurIPS 2026 OpenReview 页面。
  - 相关性判断：**高（时序系统构建 Agent）**。与“以评测驱动搜索”的目标直接匹配；发布后尚无活动更新，需核验论文、隐藏测试集和评估预算是否防止选择偏差。

## 5. 检索范围、空窗与下步

- **2026-12-14 补检｜[zezhishao/DailyArXiv 的 Time Series 栏](https://github.com/zezhishao/DailyArXiv#time-series)**：README 标注最后更新为 **2026-11-06**，该栏目最新一批的日期为 **2026-11-04**。其中 [Graph Foundation Models Can Become Effective Multivariate Time Series Anomaly Detectors](https://arxiv.org/abs/2611.06441)（2026-11-04）直接关联时序基础模型/异常检测，及 [From Reconstruction to Imputation: Test-Time Optimization for Missing Time-Series Channels](https://arxiv.org/abs/2611.06612)（2026-11-04）关联时序补全；两者均在三个月窗口内，但不是本日新增，故只作降优先级观察项。**相关性判断：中高**——DailyArXiv 可提供主题线索，但其更新时间明显落后于本轮 arXiv 查询，不能作为本周预印本覆盖的唯一来源。
- 主检索使用 arXiv API/论文页、OpenReview、GitHub Search 与 GitHub REST API，并复核 README。12 月 14 日为周日；本轮没有发现 12 月 11–14 日由一手论文页确认的、直接属于 TSFM / 时序 Agent / 时序 reasoning 的新首发，因此未虚构日更论文条目。
- 仅保留 2026-09-14 之后的主项。GitHub 创建/推送时间是活跃度信号，不代表代码质量、论文正确性或可复现效果；README 中的性能或状态均已按作者自述处理。
- 下轮优先行动：将 `walkforward-lab` 的 future-independence 检查扩展到文本、气象与工具返回值；对 `audit.papers` / `quantlab` 验证真实 LLM 运行轨迹；对新增异常 Agent 做“报告发布时间晚于异常”与“报告—设备错配”两类泄漏测试。
