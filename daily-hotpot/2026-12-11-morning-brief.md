# 2026-12-11 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-11 09:05 CST（Asia/Shanghai）。
- 时间窗口：**2026-09-11 至 2026-12-11**（含首尾）。论文日期采用 arXiv v1 提交日；代码项目日期采用 GitHub REST API 的创建/最近推送字段。无法在一手来源确认日期的候选降级，不作为“最新”结论。
- 今日判断：本轮没有发现 12 月 11 日当天首发且高度匹配四个主题的论文或可靠开源项目；但补收了 **RECAST**（12 月 6 日）——它给“语言模型负责上下文、TSFM 保持数值锚点”提供了直接实证。工程上应优先将它与 **TimeH2O / Chronos-2** 放在同一严格时间边界下比较，并以过程和成本指标约束 Agent。

## 1. 时间序列基础模型最新研究

- **2026-12-08｜[TimeH2O: A Foundation Model for Time Series Forecasting](https://arxiv.org/abs/2612.13597)**
  - 摘要：以真实序列和由时序因果模型先验采样的序列混合预训练，输出零样本分位数预测，并提供接收预测期已知协变量的适配器。
  - 相关性判断：**高（TSFM / Agent 数值执行器）**。适合纳入多变量概率预测工具池；Agent 必须逐列声明“历史可见、未来已知、未来未知”，并在滚动回测中复核校准。

- **2026-12-03｜[Multivariate Time Series Causal Foundation Model with In-Context Learning](https://arxiv.org/abs/2612.05159)**
  - 摘要：用结构因果模型生成轨迹预训练，结合历史、相似上下文和计划干预预测多变量未来。
  - 相关性判断：**高（干预感知基础模型）**。可将行动/策略作为 Agent 的显式输入，但合成数据预训练并不自动保证真实业务上的因果识别。

- **2026-11-23｜[Time Series Foundation Models on the Edge](https://arxiv.org/abs/2611.30404)**
  - 摘要：比较多种 TSFM 的流式更新延迟、内存和长上下文精度，强调状态复用与 KV cache 的资源权衡。
  - 相关性判断：**高（部署约束）**。建议把逐点刷新成本、峰值内存和上下文截断纳入 Agent 的模型选择奖励，而非只看离线误差。

## 2. 时间序列建模 Agent 最新研究

- **2026-12-06｜[RECAST: Context-Aware Forecast Revision via Large Language Models](https://arxiv.org/abs/2612.09949)**
  - 摘要：系统比较 TSFM 选择、代码生成和直接修正三种 LLM 增强方式；提出让 LLM 基于文本上下文直接修订 TSFM 预测，在 Context is Key、WhatIfTSF、MMTS 上报告较强结果。
  - 相关性判断：**高（上下文感知 Agent）**。清晰支持“TSFM 给数值锚点、LLM 处理事件语义”的分工；接入时需冻结上下文截点、记录修订前后预测，并单独消融文本信息量。

- **2026-12-03｜[LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors](https://arxiv.org/abs/2612.05082)**
  - 摘要：以参考前缀驱动 LLM 生成并验证系列专属 Python 异常检测程序，线上持续运行数值程序而不是逐点调用 LLM。
  - 相关性判断：**高（编译式时序 Agent）**。适合构建可回放、低延迟的“设计期推理—运行期执行”链路；须保存提示、代码、依赖和时间顺序验证日志。

- **2026-09-21｜[When Tomorrow Becomes Today: Self-Evolving Policies for Agentic Time-Series Forecasting](https://arxiv.org/abs/2609.24862)**
  - 摘要：在预测时提交数值专家和 Agent 路径，在真实值到达后按时间顺序更新专家信任和路径选择。
  - 相关性判断：**高（在线 Agent 策略）**。直接对应延迟反馈；harness 应冻结每个预测原点的候选和决策，防止未来标签参与路径选择。

## 3. 时间序列 reasoning 模型与评测最新研究

- **2026-11-25｜[Put the World Back: Timestamps Matter in Time Series Reasoning](https://arxiv.org/abs/2611.34848)｜[代码与轨迹](https://github.com/tingrui-huang/timestamps-matter)**
  - 摘要：以 310 个受控问题诊断模型是否真正用时间戳将事件与观测对齐；结果显示预对齐输入上的高分可在移除/替换时间戳后维持，而破坏事件—序列对齐会系统性失败。
  - 相关性判断：**高（reasoning 真实性评测）**。非常适合给时序 Agent 增加时间戳扰动、错配和无序输入测试；不能把普通 accuracy 当作“理解了时间”的证据。

- **2026-12-01｜[L-TSF: A Time Series Forecasting Model Designed via Logical Reasoning](https://arxiv.org/abs/2612.01977)**
  - 摘要：以表达性、经验有效性和原子不可约性组织预测逻辑，并用微调、参数敏感性估计和受限重训练构造预测框架。
  - 相关性判断：**中高（reasoning 启发建模）**。是逻辑化建模/适配方案而非工具调用 Agent；所有参数筛选必须嵌入训练折，避免验证泄漏。

- **2026-09-23｜[Forecast Workflow Bench (FWBench)](https://arxiv.org/abs/2609.27385)**
  - 摘要：固定预测工具并施加模拟预算，联合评价 Agent 的模型、历史窗口和预测期选择，以及误差和成本。
  - 相关性判断：**高（reasoning harness）**。可作为预算化工具选择的起点；领域覆盖有限，仍须以业务数据滚动回测补齐。

## 4. 光伏功率预测最新研究

- **2026-12-01｜[A Discrete-Continuous Mixture Formulation for Diffusion-Based Probabilistic Forecasting of Photovoltaic Power](https://arxiv.org/abs/2612.01749)**
  - 摘要：针对夜间大量精确零值与功率上界，将零发电分类器和 logit 变换后的正值扩散模型结合；以存档 NWP 在 GEFCom2014 三座电站上比较，论文报告相对无界扩散模型更低 CRPS 和更少物理不可能样本。
  - 相关性判断：**高（光伏概率预测 / 约束）**。为 Agent 的输出校验提供“零质量、上下界、CRPS”三项硬约束；NWP 必须按当时可获得版本回放，避免修订资料泄漏。

- **2026-11-19｜[Explainable AI for Solar PV Power Forecasting](https://arxiv.org/abs/2611.25894)**
  - 摘要：把自动模型搜索、解释性、保序时间切分和共形校准纳入日前光伏预测的可复现工作流。
  - 相关性判断：**高（光伏 Agent 评测协议）**。可作为“提议—回测—接受”闭环的协议模板；单站结论须经跨站/跨区域检验。

## 5. GitHub 和 HuggingFace 上值得跟踪的新项目

> 日期来自 GitHub REST API；仓库 README/元数据只是作者声明，尚未作为性能事实。HuggingFace 与 GitHub 指向同一项目时仅保留一个。

### 时间序列

- **2026-11-22 创建、2026-12-10 推送｜[DobricLilujun/tsfm-trl](https://github.com/DobricLilujun/tsfm-trl)**
  - 摘要：提供 46 个开放 TSFM 的统一 API、兼容性矩阵、效果扫描和 reward/RL 后训练 benchmark harness。
  - 相关性判断：**高（TSFM harness / 后训练）**。可用于检查统一适配层和奖励计算是否掩盖模型差异；应先验证许可证、可运行性及严格时间切分。

- **2026-11-13 创建、2026-12-10 推送｜[CastWorld-Bench/CastWorld](https://github.com/CastWorld-Bench/CastWorld)**
  - 摘要：面向上下文感知 Agentic 时序预测的开源基准，说明覆盖 25 个数据集、八个领域，并同时评价预测质量、过程、可信行为与资源效率。
  - 相关性判断：**高（Agent harness）**。契合多维评测需求；应核对上下文资源的时间边界、工具权限和隐藏测试集隔离。

- **2026-11-25 创建、2026-12-10 推送｜[tingrui-huang/timestamps-matter](https://github.com/tingrui-huang/timestamps-matter)**
  - 摘要：配套时间戳 grounding 研究，公开代码、模型输出和轨迹标签。
  - 相关性判断：**高（reasoning 审计工具）**。可直接借鉴其扰动测试以检验 Agent 是否依赖正确的事件—时间轴对齐；仓库 star 较少，需先复现后使用。

### 光伏功率预测

- 本轮以 `photovoltaic/solar + forecasting/prediction` 检索 GitHub 与论文官方链接；截至检索时刻，**未发现可确认在窗口内新建、同时具备光伏功率预测实现和可复现实验说明的高优先级 GitHub/HuggingFace 新项目**。已剔除泛“solar system”、无实验说明及仅关键词命中的仓库。

## 覆盖、筛选与下一步

- 已检索 arXiv、OpenReview/会议入口、GitHub Search/REST API、机构/项目页，并补检 DailyArXiv 的公开 `Time Series` 板块。DailyArXiv README 自报的更新时间早于本周，故只作线索源，不作近期性证据。
- 过滤了首发早于 2026-09-11 的内容；本轮对 RECAST、时间戳 reasoning、光伏扩散模型均以 arXiv 原始页确认 v1 日期。未确认日期的候选未列入主清单。
- 建议下一步：以同一滚动切分运行 **TimeH2O / Chronos-2 / RECAST**，报告 CRPS、点误差、文本可得性消融、修订幅度、延迟和成本；并加入时间戳错配干预作为 Agent 准入测试。
