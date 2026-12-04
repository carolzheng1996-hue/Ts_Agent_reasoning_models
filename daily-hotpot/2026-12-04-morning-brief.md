# 2026-12-04 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-04 09:20 CST（Asia/Shanghai）。
- 时间窗口：2026-09-04 至 2026-12-04（含首尾）。论文日期取 arXiv v1；项目日期取 GitHub API 的 `created_at` / `pushed_at`。日期无法由原始页确认的搜索命中未纳入。
- 增量口径：相对 2026-12-03 简报，优先补充此前未记录且仍在窗口内的可核验条目；不把 README 自述当作性能证据。

## 今日要点

1. **Agent 研究的可操作增量是“预测后才更新策略”。** TimEvolve 用已揭示的未来结果，更新数值专家信任、轨迹选择和干预强度；这是比单轮 reflection 更接近部署闭环的设计。
2. **TSFM 正在被放进上下文与决策接口。** `t_0` 将上下文纳入预训练预测，DARL（昨日收录）将下游成本接入后训练；二者都要求严格锁定预测原点可获得的信息。
3. **工程侧应把时序工具与通用 harness 分层。** `ts-agents`/MetaCaster 适合研究时序任务与小模型，LongHorizon-Harness/autoharness 则提供持久状态与经验沉淀；组合前须先定义数据泄漏门禁和 rolling-origin 评测。

## 1. 时间序列基础模型最新研究

- **2026-09-21｜[$t_0$: A Time-Series Foundation Model for Forecasting with Context](https://arxiv.org/abs/2609.24559)**
  - 摘要：提出以外部上下文辅助预测的时间序列基础模型，强调在预测时结合序列外的任务/环境信息。
  - 相关性判断：**高（TSFM + 上下文接口）**。可作为 Agent 调用基础模型时的上下文设计候选；需逐字段记录 `available_at`，否则上下文会成为未来信息泄漏入口。

## 2. 时间序列建模 Agent 最新研究

- **2026-09-21｜[When Tomorrow Becomes Today: Self-Evolving Policies for Agentic Time-Series Forecasting](https://arxiv.org/abs/2609.24862)**
  - 摘要：TimEvolve 冻结预测 backbone，在每个预测原点预先提交数值专家预测与候选 Agent 路径；当目标随后揭示时，用延迟反馈持久更新专家信任、路径选择和干预强度。论文在八个 Time-MMD 领域比较 15 个方法，报告平均 MSE/MAE 排名最佳。
  - 相关性判断：**高（在线时序 Agent）**。其“predict → reveal → update”顺序是可复用的 harness 骨架；复现时必须按时间推进、禁止以同一目标反向调参，并报告冷启动和更新成本。

- **2026-11-17 推送｜[TimeClaw: A Time-Series AI Agent with Exploratory Execution Learning](https://github.com/HankLiu10/TimeClaw)**
  - 摘要：NeurIPS 2026 官方实现仓库，自述通过探索替代工具路径、从执行结果学习并复用经验来做通用时序分析。
  - 相关性判断：**中高（工具路径学习）**。是 TimEvolve 的工程互补候选；目前应先核验任务集、轨迹日志与不可用工具下的退化，不能把仓库自述等同于独立实验结论。

## 3. 时间序列 reasoning 模型最新研究

- **2026-09-22（最后修改）｜[Time Series Reasoning via Process-Verifiable Thinking Data Synthesis and Scheduling for Tailored LLM Reasoning](https://openreview.net/forum?id=l3QW42g6u3)**
  - 摘要：ICML 2026 的工作以可验证过程数据合成与调度，面向时间序列推理定制 LLM 训练；OpenReview 原始记录显示论文发布于 2026-04-30、最近修改于 2026-09-22。
  - 相关性判断：**中高（reasoning 训练/验证）**。更新在窗口内，但首发不在窗口内，故降为补充观察；适合借鉴“过程可验证”而非只以最终答案打分的思想。

## 4. GitHub：近期活跃项目（时间序列）

- **2026-12-03 推送｜[tigerless-labs/autoharness](https://github.com/tigerless-labs/autoharness)**
  - 摘要：自述为从实际工作中学习技能的自学习 Agent 层，近期仍有提交。
  - 相关性判断：**中（通用 harness）**。可用于把时序 Agent 的成功/失败轨迹固化为可复用技能；先隔离数据访问凭据，并为每项技能加时序切分回归测试。

- **2026-12-01 推送｜[AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness)**
  - 摘要：面向跨 CLI/桌面应用的长程 Agent，提供持久任务状态、独立审计和可恢复进度。
  - 相关性判断：**中高（实验编排 harness）**。适合组织多轮 TS 实验、保留证据与断点恢复；不包含时序评测协议，仍需外接 rolling-origin、数据版本和泄漏检查。

- **2026-11-06 推送｜[fnauman/ts-agents](https://github.com/fnauman/ts-agents)**
  - 摘要：CLI-first 时序工具箱，README 提供可插拔 sandbox、工具注册表及 `foundation-smoke` 零样本基础模型循环，支持 Chronos-2、TimesFM 2.5 等候选。
  - 相关性判断：**高（可调用 TS 工具层）**。可快速搭建受控的 Agent 工具面；它自 11 月 6 日后无推送，纳入观察而非“今日新增”。

- **2026-11-03 推送｜[D2I-Group/metacaster](https://github.com/D2I-Group/metacaster)**
  - 摘要：EMNLP 2026 MetaCaster 官方代码，定位为针对轻量时序预测器的端到端 few-shot 元 harness 优化 Agent。
  - 相关性判断：**高（AutoML/小模型选择）**。可与大 TSFM 路线形成成本—性能对照；需复查少样本任务划分是否按时间隔离、元训练任务是否与测试任务重叠。

### 光伏功率预测项目

- 本轮未核验到在 2026-09-04 至 2026-12-04 内新建或新增实质推送、且直接服务于 PV 功率预测的 GitHub/HuggingFace 官方项目。下列论文的代码可用性未由原始页确认，因此不以搜索摘要或非官方镜像替代项目条目。

## 5. 光伏功率预测最新研究

- **2026-11-19｜[Explainable AI for Solar PV Power Forecasting: From Model Selection to Trustworthy, Reproducible Deployment](https://arxiv.org/abs/2611.25894)**
  - 摘要：提出面向日前 PV 功率预测的可复现 AutoML–XAI 流程，并以葡萄牙 Porto 的 16.32 kWp 电站和 4 km 数值天气预报格点作案例；文中同时讨论时序切分、概率预测、解释与部署监控。
  - 相关性判断：**高（PV + AutoML/harness）**。更适合作为 Agent 在模型筛选、审计和解释环节的协议参考，不能将单站案例的结果直接外推至其他气候区或调度目标。

- **2026-10-20｜[Foundation-Style Pretraining for Scalable and Transferable Distributed PV Forecasting](https://arxiv.org/abs/2610.27763)**
  - 摘要：针对多站、多预测跨度的分布式光伏，引入共享的 foundation-style 预训练，把历史 PV 功率、气象观测、未来 NWP 与时间编码统一为序列补全；报告混合预训练目标在准确度、退化 NWP 和下游适配间取得较均衡表现。
  - 相关性判断：**高（PV + TSFM）**。直接连接 TSFM 与能源预测；接入 Agent 时要明确未来 NWP 的发布时间与版本，避免将事后气象分析场误作可得协变量。

- **2026-10-12｜[Constructed regional photovoltaic generation fields improve ultra-short-term distributed solar forecasting](https://arxiv.org/abs/2610.16110)**
  - 摘要：将分散站点预测改写为区域光伏发电场预测，结合历史区域场、卫星短波辐射引导和气象预报，再为单站提供空间引导；作者在 496 个分布式 PV 系统上报告，相对最佳单站时序基线 MAE 降约 10.0%。
  - 相关性判断：**高（PV + 多站时空预测）**。适合 Agent 选择“单站/区域场”建模路径时作候选；增益依赖源站密度与未来卫星/气象输入的可得性，应以跨区域滚动留出复核。

## 6. DailyArXiv 补检结论

- 已直接检查 [`zezhishao/DailyArXiv` 的 `master` README `Time Series` 栏](https://github.com/zezhishao/DailyArXiv/blob/master/README.md#time-series)：页面仍标注 **Last update: 2026-11-06**。其中有窗口内的 TSFM/时序条目（如 `Decouple to Reuse`、`TEMPO`），但未见本报新增的 11 月 19 日 PV AutoML–XAI 工作，也未覆盖 11 月 7 日后的近期时序 Agent/reasoning 进展。
- 结论：该栏本轮没有提供需新增到主清单的、日期可由 arXiv v1 核验的 Agent/reasoning/PV 条目；其聚合日期与 arXiv 首发日期不可互换，且更新滞后，故降为补检证据而非排序依据。

## 7. 检索与限制

- 原始论文优先检索 arXiv、OpenReview；项目时间以 GitHub REST API 快照（2026-12-04）为准。GitHub 的 star/README 会变动，故未将其作为研究有效性的证据。
- 本轮未发现 2026-12-04 当日新提交且能同时满足“时间序列 + reasoning”的原始论文；这是一份检索快照的空结果，不表示该方向无进展。
