# 2026-12-06 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-06 14:11 CST（Asia/Shanghai）。
- 时间窗口：2026-09-06 至 2026-12-06（含首尾）。论文日期取 arXiv v1 submitted；项目日期取 GitHub 页面/API 的创建或推送时间。仅纳入可从原始论文页、官方代码页或机构页面核验日期的条目。
- 增量口径：相对 2026-12-04 晨报，优先收录新近可核验项目；未把仓库 README 的结果陈述视作独立复现实证。

## 今日要点

1. **近期新增集中在“可评测的系统构造”。** NUWA 把一次改动、一组固定对照与验证误差绑定，再将跨数据集经验存入设计记忆；它比只让 Agent 反思更接近可审计的 AutoML/harness。
2. **上下文和决策仍是 TSFM 的两条主线。** `$t_0$` 面向可得协变量，DARL 用下游决策成本后训练；二者都必须在每个预测原点冻结可用信息、版本和成本函数。
3. **PV 方向本轮没有新增、日期可核验的直接功率预测原始论文。** 继续以 IMPACT、PV AutoML–XAI 和分布式 PV 预训练为近期候选，不能把“本轮未命中”解释为研究停止。

## 1. 时间序列基础模型最新研究

- **2026-12-02｜[Decision-Aligned Reinforcement Learning for Time-Series Foundation Models](https://arxiv.org/abs/2612.03928)**
  - 摘要：DARL 将量化预测送入既有决策系统，并直接以所诱发的决策成本进行强化学习后训练；覆盖呼叫中心排班、云资源和机组组合。
  - 相关性判断：**高（TSFM→决策闭环）**。用于 Agent 选型时，应在固定决策器、滚动预测原点和明确成本函数下复验，防止模拟器或未来信息带来乐观偏差。

- **2026-12-01｜[TimeCanary: Randomized Training Data Attribution for Time Series Foundation Models](https://arxiv.org/abs/2612.00890)**
  - 摘要：在数据发布前插入随机秘密标记，结合配对训练与诊断检查，判断 TSFM 是否真正使用某数据来源。
  - 相关性判断：**中高（TSFM 数据治理）**。适合作为 Agent 汇集公开时序数据时的来源、许可和污染审计补充，而不是预测精度指标的替代品。

- **2026-09-21｜[$t_0$: A Time-Series Foundation Model for Forecasting with Context](https://arxiv.org/abs/2609.24559)**
  - 摘要：以时间维/变量维交替注意力联合目标历史、过去协变量和已知未来协变量，输出分位数预测。
  - 相关性判断：**高（上下文 TSFM）**。适合作为 Agent 调用骨干；每个协变量应记录 `available_at`、版本与不确定性，避免将事后资料当作未来已知量。

## 2. 时间序列建模 Agent 最新研究

- **2026-12-01｜[SmartGridBench: MCP-Based Industrial Agent Benchmarking for Smart Grid Transformer Operations](https://arxiv.org/abs/2612.00963)**
  - 摘要：用合成变压器维护场景统一暴露遥测、故障/维护标准、预测和工单工具，并比较 direct-call、MCP 与 Plan-Execute 编排。
  - 相关性判断：**高（能源时序 Agent harness）**。可迁移其“工具传输成本与编排策略拆开”的设计；证据仍局限于合成资产及论文设定。

- **2026-12-01｜[One Forecast, One World: Adaptive Evidence Reasoning for Context-Aware Time Series Forecasting](https://arxiv.org/abs/2612.01737)｜[官方代码](https://github.com/Xiaoyu-Tao/AdaCast)**
  - 摘要：AdaCast 将时间特征、演化规则和推理经验纳入候选证据空间，循环决定检索、过滤、整合、验证与停止。
  - 相关性判断：**高（agentic forecasting）**。可借鉴其证据选择和早停轨迹；外部证据必须按 `available_at` 截断，并同时报告工具成本和错误证据下的退化。

- **2026-09-21｜[When Tomorrow Becomes Today: Self-Evolving Policies for Agentic Time-Series Forecasting](https://arxiv.org/abs/2609.24862)**
  - 摘要：TimEvolve 在目标揭示后，以延迟反馈持续更新数值专家信任、路径选择和干预强度，严格按“预测—揭示—更新”推进。
  - 相关性判断：**高（在线时序 Agent）**。该顺序可直接用作部署式 harness 骨架；需单列冷启动、更新代价与同一目标反向调参风险。

## 3. 时间序列 reasoning 模型最新研究

- **2026-12-01｜[L-TSF: A Time Series Forecasting Model Designed via Logical Reasoning](https://arxiv.org/abs/2612.01977)**
  - 摘要：以逻辑启发的假设空间、经验有效性与参数不可约性组织预测，并用全参微调、零置损失差估计和选择性重训构建 LLM 时序预测框架。
  - 相关性判断：**中（reasoning 启发的适配）**。主要是参数选择/训练论证，非可审计的多步工具推理；应与同算力的非 LLM TSFM 对照。

- **2026-11-25｜[Put the World Back: Timestamps Matter in Time Series Reasoning](https://arxiv.org/abs/2611.34848)｜[代码](https://github.com/tingrui-huang/timestamps-matter)**
  - 摘要：提出受控诊断，区分真正将外部事件与观测时间戳对齐的推理，和利用预对齐上下文的相关性捷径。
  - 相关性判断：**高（reasoning 评测有效性）**。时序 Agent 应额外测试乱序、错误日期、事件错配和未来事件遮蔽，而非只报告常规准确率。

## 4. GitHub 和 HuggingFace 上值得跟踪的新项目

### 时间序列

- **2026-12-05 创建、同日推送｜[Oryxo/NUWA](https://github.com/Oryxo/NUWA)｜[NeurIPS 2026 OpenReview 页面](https://openreview.net/forum?id=M7a9vo8Nj6)**
  - 摘要：官方仓库将 Nuwa 描述为按数据集构建预测系统的 Agent：每次仅提出一项改动，在其他设置固定的受控条件下用验证误差决定接受、继续或停止，并把跨数据集的有效改动写入 design memory。README 发布了 8 个数据集共 12,893 次成功运行的结果文件。
  - 相关性判断：**高（时序 Agent + AutoML/harness）**。其“单变量改动—固定对照—记忆迁移”尤其适合复现追踪；仓库刚创建且尚无独立复现，需核验切分、搜索预算、失败运行和许可证后再采纳结论。

- **2026-12-03 创建、2026-12-05 推送｜[jimoruchen/timeseries_research_agent](https://github.com/jimoruchen/timeseries_research_agent)**
  - 摘要：GitHub 搜索命中的新建时序研究 Agent 仓库；本轮未能从官方 README 核验可比较的实验协议或论文关联。
  - 相关性判断：**低（观察项）**。仅因创建/推送时间新而保留，不能作为模型能力或 harness 基线；后续应优先确认许可证、数据访问范围和可复现实验。

### 光伏功率预测

- 本轮未发现 2026-09-06 至 2026-12-06 内新建或有实质更新、且能由官方页核验为直接服务 PV 功率预测的 GitHub/HuggingFace 项目。此为空结果检索记录，不代表该领域没有新研究。

## 5. 光伏功率预测最新研究

- **2026-11-19｜[Explainable AI for Solar PV Power Forecasting: From Model Selection to Trustworthy, Reproducible Deployment](https://arxiv.org/abs/2611.25894)**
  - 摘要：提出面向日前 PV 功率预测的可复现 AutoML–XAI 工作流，讨论时间切分、概率预测、解释与部署监控。
  - 相关性判断：**高（PV + AutoML/harness）**。适合用作 Agent 的模型筛选与审计协议参考；单站案例不应直接外推至其他气候区或调度目标。

- **2026-10-29｜[IMPACT: Inverter-Informed Multimodal Learning for Photovoltaic Generation Forecasting](https://arxiv.org/abs/2610.40418)**
  - 摘要：融合电站历史、逆变器级空间云动态、已知未来太阳几何与气象信息，通过分位数预测和在线自适应保序校准覆盖 10–110 分钟预测。
  - 相关性判断：**高（PV 多模态基线）**。可映射成 Agent 的数据/模型工具；必须记录气象发布时刻、逆变器缺失机制和跨季节校准漂移。

- **2026-10-20｜[Foundation-Style Pretraining for Scalable and Transferable Distributed PV Forecasting](https://arxiv.org/abs/2610.27763)**
  - 摘要：针对多站、多预测跨度的分布式光伏，统一历史 PV 功率、气象观测、未来 NWP 与时间编码做序列补全式预训练。
  - 相关性判断：**高（PV + TSFM）**。直接连接 TSFM 与能源预测；须明确未来 NWP 的实际发布时间与版本，防止事后分析场泄漏。

## 6. DailyArXiv 补检结论与限制

- 已检查 [zezhishao/DailyArXiv 的 `master/README.md` Time Series 区块](https://github.com/zezhishao/DailyArXiv/blob/master/README.md#time-series)：页面标注 **Last update: 2026-11-06**。窗口内与本主题相邻的已列条目包括 2026-11-02 的能源预测分层多 Agent 防御、2026-11-01 的 PV 电站故障事件—传感器联合生成，以及若干 TSFM/预测工作。
- 该区块未收录本报的 NUWA、AdaCast、SmartGridBench、L-TSF、TimeCanary 或 11 月 19 日 PV AutoML–XAI；因其最后更新时间早于这些条目的首发/项目日期，结论是**聚合清单滞后，不能据此否定近期研究**。超窗或仅有更新日期而无窗口内首发日期的条目均未作为主条目。
- 本轮还尝试通过 AI HOT 的公开论文精选接口补检近 7 日动态，但接口在检索时未返回可解析内容；故没有以它替代原始论文/项目页。GitHub 项目描述、stars 和 README 均会变化，且未执行第三方代码或独立复现。
