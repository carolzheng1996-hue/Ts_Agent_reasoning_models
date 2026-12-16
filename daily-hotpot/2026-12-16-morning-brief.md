# 2026-12-16 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-16 09:09–09:16 CST（Asia/Shanghai）。
- 时间窗口：**2026-09-16 至 2026-12-16**（含首尾）。论文日期为 arXiv v1 提交日；项目日期为 GitHub API 的创建/最近推送时间。无法由一手页面确认日期的线索未作为主条目。
- 本日结论：截至检索时，arXiv 按提交日排序的公开 API 未返回 12 月 15–16 日直接相关的新增论文；近期值得追踪的增量是制造业 TSFM、TSFM 的流式 KV 缓存和针对真实业务部署的评测。项目侧出现了新建的可审计异常检测仓库，并有 ML 实验 harness 的持续推送。

## 今日要点

1. **TSFM 正从“零样本分数”走向“可用性”。** MTSFM 以行业数据持续预训练；UseCast、Rolling KV Cache 分别把业务规则/路径质量和流式推理成本变成可测试问题。
2. **时序 Agent 的核心仍是评测隔离。** Nuwa、TimEvolve 与 RigorML 都依靠验证反馈决定后续动作；必须让 origin-time 信息集、验证集与最终测试集彼此隔离。
3. **项目发现优先看可复跑证据。** 新项目 OST-Fuse 明示时间顺序训练验证切分并提供日志；其结果仍属作者实现，尚未独立复现。

## 1. 时间序列基础模型最新研究

- **2026-12-14｜[MTSFM: A Manufacturing Time-Series Foundation Model from Heterogeneous Industrial Data](https://arxiv.org/abs/2612.21660)**
  - 摘要：以 11 个制造领域的异构工业数据持续预训练，覆盖过程预测与故障分类；作者报告相对通用 backbone 的预测和分类改进。
  - 相关性判断：**高（领域 TSFM）**。适合比较“通用 checkpoint + 行业适配”与从头训练；Agent 应按产线/工况做严格时间切分，不能仅以随机切分的平均分路由模型。

- **2026-12-10｜[Time-Series Foundation Models for Pre-Season Yield Forecasting in Data-Sparse Sub-Saharan Africa](https://arxiv.org/abs/2612.16959)**
  - 摘要：在 1,104 个玉米产量序列上评估冻结 TSFM 的零样本预季预测，重点是短、非规则且噪声大的真实世界历史。
  - 相关性判断：**中高（低资源 TSFM 外推）**。为 Agent 何时信任零样本模型提供了比常规长基准更贴近业务的压力测试；应同时记录缺失率和可用协变量。

- **2026-12-09｜[Rolling KV Caches for Efficient Streaming Inference of Time-Series Foundation Models](https://arxiv.org/abs/2612.14237)**
  - 摘要：针对滑动窗口会使旧 KV 状态失真的问题，提出环形缓冲与有界陈旧度的滚动 KV 缓存，以减少流式 TSFM 重编码。
  - 相关性判断：**高（TSFM 服务层）**。适合作为高频 Agent 调用预测器的性能候选，但需同时回归缓存近似误差、延迟和断流恢复后的数值一致性。

## 2. 时间序列建模 Agent 最新研究

- **2026-12-05｜[Nuwa: Evaluation-Grounded Agentic Construction of Time Series Forecasting Systems](https://openreview.net/forum?id=M7a9vo8Nj6)｜[官方代码](https://github.com/Oryxo/NUWA)**
  - 摘要：Agent 在受控空间内修改编码器、外生变量或超参数，依据验证误差决定接受、继续或停止；仓库公开了大量 forecasting run 记录。
  - 相关性判断：**高（评测驱动建模 Agent）**。其 Design Memory 需只读取验证证据，最终测试集必须对 Agent 隔离；否则“自进化”会退化为测试集搜索。

- **2026-12-04｜[Beyond Brute-Force AutoML: An AI-Driven Autonomous Method for Time-Series Model Discovery](https://arxiv.org/abs/2612.07372)**
  - 摘要：LLM 修改单一预测函数、运行冻结评测，并只保留改进；论文也指出单一留出窗口仍有选择偏差风险。
  - 相关性判断：**高（AutoML Agent）**。可借鉴其“可变代码 + 不可变评测”边界；实践上应补 rolling-origin 验证、封存终测和实验预算上限。

- **2026-09-21｜[When Tomorrow Becomes Today: Self-Evolving Policies for Agentic Time-Series Forecasting](https://arxiv.org/abs/2609.24862)**
  - 摘要：TimEvolve 使用 predict–reveal–update，在真实标签揭晓后更新专家信任、路径选择与干预力度。
  - 相关性判断：**高（在线时序 Agent）**。关键价值是延迟监督；实现时必须为每个预测 origin 冻结特征与工具输出，防止未来信息回流。

## 3. 时间序列 reasoning 模型最新研究

- **2026-12-06｜[RECAST: Context-Aware Forecast Revision via Large Language Models](https://arxiv.org/abs/2612.09949)**
  - 摘要：系统比较 TSFM 选择、代码生成和直接修订三类 LLM 增强方式，并提出用文本上下文直接修订 TSFM 预测。
  - 相关性判断：**高（TSFM+文本 reasoning）**。适合研究 Agent 是否应“改预测”还是“选模型”；所有文本必须按发布时间过滤，以防新闻或报告泄漏未来。

- **2026-12-04｜[RuleCast: Translating Language-Model Judgments of Real-World Rules into Time Series Foundation Models](https://arxiv.org/abs/2612.07602)**
  - 摘要：把 LLM 对业务规则的判断转换为冻结 TSFM 可接收的输入/约束，并强调规则判断本身可能出错。
  - 相关性判断：**高（可验证 reasoning）**。比自由文本解释更接近可执行约束；应对每条规则保存来源、适用范围、违例率与回退策略。

- **2026-12-01｜[One Forecast, One World: Adaptive Evidence Reasoning for Context-Aware Time Series Forecasting](https://arxiv.org/abs/2612.01737)**
  - 摘要：检验“更多上下文一定更好”的隐含假设，并以实例级证据选择处理上下文异质性。
  - 相关性判断：**中高（上下文选择 reasoning）**。可用于 Agent 的检索门控；要在每个 forecast origin 记录未选/已选证据和增益，避免事后叙事。

## 4. GitHub / Hugging Face 值得跟踪的新项目

### 4.1 时间序列

- **2026-12-16 创建并推送｜[yzl-research/OST-Fuse](https://github.com/yzl-research/OST-Fuse)**
  - 摘要：多变量时序异常检测实现，结合正交子空间、因果谱时序评分和 Student-t 校准；README 提供 TSB-AD-M runner、消融/敏感性脚本和 JSON 实验日志，并声称采用 80%/20% 时间顺序训练验证。
  - 相关性判断：**中高（Agent 检测工具候选）**。其显式时间切分和日志便于接入 harness；仓库刚创建、0 star，效果和数据协议均需独立复跑后再纳入生产路由。

- **2026-11-22 创建、2026-12-16 最近推送｜[mojtaba-arvin/demand-forecast-kit](https://github.com/mojtaba-arvin/demand-forecast-kit)**
  - 摘要：概率需求预测工具包，包含 rolling-origin 评估、模型选择、区间校准、补货模拟、运行注册与内容寻址工件。
  - 相关性判断：**中高（预测 Agent 工具链）**。可为 Agent 提供可复查的预测—库存决策闭环；README 标注早期开发，生产可靠性和精度目标尚未建立。

### 4.2 Agent / harness / AutoML

- **2026-12-06 创建、2026-12-16 最近推送｜[moti4k/RigorML](https://github.com/moti4k/RigorML)**
  - 摘要：面向 Codex/Claude Code 的 ML 实验 harness，固定基线、同切分比较、导出预测核验和可复现记录；README 列出 30 个时序数据集与波动率研究。
  - 相关性判断：**高（通用 ML/AutoML harness）**。其独立模型和最终数据开启前的证据检查值得用于时序研究；仍应审计其具体数据版本、泄漏检查与指标实现。

- **2026-03-04 创建、2026-11-06 最近推送（非本日新增，供持续关注）｜[fnauman/ts-agents](https://github.com/fnauman/ts-agents)**
  - 摘要：面向 Codex/Claude Code 等外部 Agent 的命令行时序工具集，覆盖诊断、异常、变点、频谱、分解与评测 workflow。
  - 相关性判断：**高（时序 Agent 可调用表面）**。命令行工件化有助于审计；但最近推送早于今日，且应先在隔离数据上验证各工具的输入契约。

### 4.3 光伏功率预测

- **本日未发现可确认的新开源项目。** GitHub API 检索未找到 2026-09-16 后创建、且专门面向 PV 功率预测并有明确近期活动的官方项目；不以未注明日期的聚合页补足。

## 5. 光伏功率预测最新研究

- **2026-12-10｜[Leveraging Quantum Game Readouts in Reservoir Computing for Robust Photovoltaic Output Forecasting](https://arxiv.org/abs/2612.16625)**
  - 摘要：提出混合量子—经典 reservoir 结构，用于应对天气驱动的 PV 输出变化。
  - 相关性判断：**中（新型 PV 预测器）**。可以作为模型池探索项，但应先与持久性、树模型及常规 reservoir 在相同天气可用性和滚动切分下比较。

- **2026-12-01｜[A Discrete-Continuous Mixture Formulation for Diffusion-Based Probabilistic Forecasting of Photovoltaic Power](https://arxiv.org/abs/2612.01749)**
  - 摘要：将光伏功率的零值/容量边界显式纳入扩散概率预测，在 GEFCom2014 三个站点的历史气象条件下评测。
  - 相关性判断：**高（受约束概率预测）**。其分布输出适合 Agent 做风险敏感调度；还需检查容量变化、限电、传感器缺失和气象预报修订。

## 6. DailyArXiv 补检与方法说明

- **2026-12-16 补检｜[zezhishao/DailyArXiv](https://github.com/zezhishao/DailyArXiv#time-series)**：公开 README 的 Time Series 栏仍停留在较早批次，不能替代 arXiv API 的逐日确认，故本轮只作为补充线索。
- 主检索使用 [arXiv API](https://info.arxiv.org/help/api/)、论文原页及 GitHub REST API/README。性能描述均为作者或项目维护者的陈述，不代表独立复现；GitHub 的“最近推送”不等于发布稳定版本。
- 下轮优先：检查新的 12 月中下旬 arXiv 投递；复查 RuleCast/RECAST 的文本时间戳；将滚动缓存误差、规则违例率、origin-time 信息集和回测成本纳入同一 Agent 回归 harness。
