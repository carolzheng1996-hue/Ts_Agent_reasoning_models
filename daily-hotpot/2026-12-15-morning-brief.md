# 2026-12-15 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-15 20:30 CST（Asia/Shanghai）。
- 时间窗口：**2026-09-15 至 2026-12-15**（含首尾）；论文按 arXiv v1 日期，项目按官方仓库/模型页可见更新时间或公告日期。无法由一手页面确定日期的线索不列为“最新”。
- 本日结论：没有检出 12 月 11 日之后、可由论文原页确认且直接聚焦 TSFM、时序 Agent 或时序 reasoning 的新首发。可验证的近期增量集中在 PV 的物理约束/可信部署、Agent 的部署后策略学习，以及 TSFM 工具链与活跃维护。

## 今日要点

1. **Agent 的学习信号应来自已揭晓的未来。** TimEvolve 把每次预测后的真实值用于更新专家信任、路径选择和干预强度；这比只做反思/检索更接近可审计的在线策略更新。
2. **PV 预测的近期共识是“物理可行 + 时间安全评估”。** PowerMamba 将 PV 转换过程作为基线、以状态空间模型学习残差；另一项工作将 AutoML、可解释性、conformal 区间和 rolling-origin 验证合为部署流程。
3. **GitHub 关注点应从“项目是否叫 Agent”转向“是否可复现且持续维护”。** TimesFM 有面向 Agent 的 forecasting skill；Chronos 仓库近期仍有针对 accelerator、缺失上下文和数值归一化的维护；Moirai Agent 提供可并行的评测脚本。

## 1. 时间序列基础模型

- **2026-10-05｜[FreSia: Frequency-Semantic Instantiation and Alignment for Multivariate Time Series Analysis](https://arxiv.org/abs/2610.05726)**
  - 摘要：以频率引导 prompt 将趋势/季节等频域结构投射到 LLM 语义空间，再以全局上下文模块融合；作者在八个预测基准上报告 MSE、MAE 改善。
  - 相关性判断：**中高（LLM–时序表示对齐）**。适合成为含文本上下文的 TSFM/Agent 候选表征；论文报告仍需在目标频率、协变量可用性及滚动切分下复验。

- **2026-09-09｜[Granite Time Series PatchTST-FM-r2 发布说明](https://huggingface.co/blog/ibm-research/ibm-releases-sota-granite-time-series)**
  - 摘要：IBM 发布约 3.85 亿参数、支持长上下文、灵活预测长度和分位数预测的开源 TSFM；公告报告其在 GIFT-Eval 的可复现零样本模型中排名靠前。
  - 相关性判断：**高（可商用 TSFM 候选）**。其概率输出对下游 Agent 的风险敏感路由有用；排行榜名次不是业务数据上的性能保证。

## 2. 时间序列建模 Agent

- **2026-09-21｜[When Tomorrow Becomes Today: Self-Evolving Policies for Agentic Time-Series Forecasting](https://arxiv.org/abs/2609.24862)**
  - 摘要：TimEvolve 采用 predict–reveal–update，先保留数值专家预测和候选 Agent 路径，待目标揭晓后再持久更新专家权重、路径选择和干预力度；作者在八个 Time-MMD 域中报告优于多种比较方法的平均误差排名。
  - 相关性判断：**高（时序 Agent 在线学习）**。直接对应“事后反馈如何更新编排策略”；部署时须严格冻结每个 origin 的信息集，防止揭晓后的信息反流。

## 3. 时间序列 reasoning

- **2026-10-05｜[FreSia](https://arxiv.org/abs/2610.05726)**
  - 摘要：该工作同时针对预测和异常检测，把频率结构作为 LLM 可读取的显式证据，而不是将数值直接 token 化。
  - 相关性判断：**中（可解释中间表征）**。它是“结构提示辅助推理”而非完整的多步 reasoning Agent；适合测量频域提示是否真的改善异常解释与反事实稳健性。

- **2026-09-21｜[TimEvolve](https://arxiv.org/abs/2609.24862)**
  - 摘要：将不同数值专家、推理路径与干预决策的收益延迟到真实标签揭晓后统一评估。
  - 相关性判断：**中高（决策层 reasoning）**。其贡献在于可从结果更新“采用何种推理/工具路径”的策略，但不能替代对单条理由正确性、校准性和成本的独立评估。

## 4. GitHub / Hugging Face 值得跟踪的新项目

### 4.1 时间序列

- **2026-12-15（模型页约 8 小时前更新）｜[google-research/timesfm](https://github.com/google-research/timesfm) / [TimesFM 3.0 模型页](https://huggingface.co/google/timesfm-3.0-pytorch)**
  - 摘要：官方仓库说明 TimesFM 是预训练时序基础模型，2026-07 已补充文档、示例和 `timesfm-forecasting/` Agent skill；Hugging Face 趋势页显示 3.0 PyTorch checkpoint 仍在更新。
  - 相关性判断：**高（TSFM 工具入口）**。可作为 Agent 通过统一技能调用基础预测器的参考，但应在本地固定 checkpoint revision，避免在线更新影响可复现性。

- **2026-12-13（最新公开 PR）｜[amazon-science/chronos-forecasting](https://github.com/amazon-science/chronos-forecasting/pulls)**
  - 摘要：Chronos 官方仓库近期 PR 涉及 accelerator 上 `pin_memory`、缺失上下文步骤的 instance normalization，以及 Chronos-3 文本编码器的空 batch 配置处理。
  - 相关性判断：**高（生产 TSFM harness）**。这些改动提示评测 harness 应覆盖空/掩码上下文、加速器输入和数值缩放；PR 未合并前不可视为已发布能力。

- **2026-12（更新记录）｜[TimeCopilot/foundationforecast](https://github.com/TimeCopilot/foundationforecast)**
  - 摘要：为 Chronos、TimesFM、Timestral 等提供统一的预测、交叉验证、异常检测和外生变量 API；更新记录称已加入 Chronos-3、ChakraTS-OS 及 fev-bench CI 支持。
  - 相关性判断：**中高（TSFM/AutoML 接口层）**。利于让 Agent 在相同切分和指标下比较多个模型；需要逐项核验许可证、模型版本与 CI 的数据协议。

- **2026-08-13（最近 workflow 可见记录）｜[SalesforceAIResearch/uni2ts 的 Moirai Agent](https://github.com/SalesforceAIResearch/uni2ts/tree/main/project/moirai-agent)**
  - 摘要：项目提供 `text+image` 上下文预测的分片并行运行脚本，以及结果汇总指标流程；Moirai Agent 的仓库记录还包括 Chronos-2 路径更新。
  - 相关性判断：**中高（多模态 TSFM Agent harness）**。可借鉴其分片推理和集中评分结构；近期主干维护活跃度低于 TimesFM/Chronos，接入前应先锁定依赖和复跑完整流程。

### 4.2 光伏功率预测

- **本日无可确认的新项目。** 本轮 GitHub / Hugging Face 检索未发现 2026-09-15 之后创建或有明确近期更新、且专门面向光伏功率预测的官方开源项目；不以未标注日期的聚合页面补足条目。下一轮继续以 `photovoltaic power forecasting`、`solar power forecasting`、`PV forecasting` 检索并核对仓库创建/推送时间。

## 5. 光功率 / 光伏功率预测

- **2026-11-19｜[Explainable AI for Solar PV Power Forecasting: From Model Selection to Trustworthy, Reproducible Deployment](https://arxiv.org/abs/2611.25894)**
  - 摘要：综述并实测“AutoML + XAI + 时间安全验证 + conformal 校准”的 PV 日前预测流程；在葡萄牙 16.32 kWp 站点，作者报告最佳模型 nRMSE 为装机容量的 11.6%，80% 区间校准后覆盖率为 81.7%。
  - 相关性判断：**高（PV Agent 评测规范）**。最值得吸收的是用 smart persistence、rolling-origin 和特征可用性来约束 Agent，而非直接把 SHAP 当因果解释。

- **2026-09-29｜[Physics-Informed State Space Models for Day-Ahead Photovoltaic Power Forecasting](https://arxiv.org/abs/2610.14014)**
  - 摘要：PowerMamba 以可微 PV 转换模型提供太阳几何、辐照、温度和逆变器限制的物理基线，再以选择性状态空间模型学习 NWP 残差；作者在一个公用事业级站点一年数据上报告相对物理基线的误差下降。
  - 相关性判断：**高（受约束预测）**。适合作为 Agent 输出前的物理一致性层；需复验不同气候、遮挡、限电和数据质量条件，不能将单站结果泛化为普适优势。

## 6. DailyArXiv 补检与方法说明

- **2026-12-15 补检｜[zezhishao/DailyArXiv 的 Time Series 栏](https://github.com/zezhishao/DailyArXiv#time-series)**：README 可见最后更新为 **2026-11-06**，Time Series 栏中最新相关批次日期为 **2026-11-04**。其中 [Graph Foundation Models Can Become Effective Multivariate Time Series Anomaly Detectors](https://arxiv.org/abs/2611.06441) 与 [From Reconstruction to Imputation: Test-Time Optimization for Missing Time-Series Channels](https://arxiv.org/abs/2611.06612) 均在三个月窗口内，分别涉及基础模型迁移与时序补全，相关性为**中高**；但它们并非本日新增，且 DailyArXiv 与当前日期存在更新滞后，故降优先级，不作为新近覆盖的唯一来源。
- 主检索使用 arXiv 论文页、Hugging Face 官方模型/论文页、GitHub 仓库和工作流/PR 页面。仅保留窗口内、能核验日期的主项；性能数值均为作者报告，尚非独立复现结论。
- 下轮优先：检查 12 月中下旬 arXiv 新投递；对 TimEvolve 类系统建立严格的 origin-time 信息集快照；把 PV 的物理约束、预测区间与泄漏检测做成 Agent 的回归测试。
