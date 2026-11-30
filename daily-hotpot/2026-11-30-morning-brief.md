# 2026-11-30 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-11-30 15:33 CST（Asia/Shanghai；下午补检）。
- 时间窗口：2026-08-30 至 2026-11-30（含首尾）。论文日期以 arXiv v1 `published` 为准；项目日期以 GitHub 创建、推送时间与仓库提交记录为准。
- 增量参照：2026-11-29 晨报。只收录新发现、可核验的工程变化或复核结论，不重复此前已报论文。

## 今日结论

1. **下午补检新增两项 11 月 27 日的直接研究。** 卫星图像时序基础模型的空间泛化基准指出冻结表征在未见地区显著退化；四小时光伏预测则以残差多尺度与晴空指数持久性建模近期偏差。两者均以 arXiv v1 日期为准，早于本期但未在上午可用快照中出现。
2. **新增值得跟踪的工程候选：`audit.papers`。** 该项目将时序预测研究做成“人审门禁 + 可追溯谱系 + 时间泄漏检测”的多 Agent 流程，和评测 harness 的需求高度吻合；但 Agent 尚只对脚本化假 provider 运行、真实数据 pilot 尚未执行，应按早期工程而非已验证系统使用。
3. **光伏功率预测有一项补到的直接首发。** 新工作报告四个残差尺度和晴空指数候选在澳大利亚站点与比利时省级聚合上的回溯结果；其增益仍须以严格的预测原点和天气信息可得性复现。

## 1. 时间序列基础模型最新研究

### [2026-11-27] [Spatial Generalization of Satellite Image Time Series Foundation Models](https://arxiv.org/abs/2611.37724)

- 来源与日期：arXiv v1 `published` 为 2026-11-27 16:40 UTC；在本期下午对 [三个月窗口的 `time series` 查询](https://export.arxiv.org/api/query?search_query=all:%22time%20series%22%20AND%20submittedDate:%5B202608300000%20TO%20202611302359%5D&start=0&max_results=100&sortBy=submittedDate&sortOrder=descending)中确认。
- 简短摘要：论文在欧洲 18 组空间迁移上比较四个冻结的卫星图像时序基础模型，并以 SEMIS 考察辅助变量作为输入或预训练目标。未见地区均有明显性能下降；辅助变量做输入偏向域内分数，做预训练目标则更有利于跨域，但结论依赖变量与源—目标区域组合。
- 相关性判断：**中高（TSFM / 空间外推）**。它不是通用数值预测基础模型，却直接提醒时序 Agent：不能只在随机切分上选模型；应把站点/区域留出和协变量在预测原点的可得性写进 harness。

### [2026-11-27] [TokAudit: Auditing What Extra Capacity Buys in Time-Series Tokenizers](https://arxiv.org/abs/2611.37477)

- 来源与日期：arXiv v1 `published` 为 2026-11-27 13:54 UTC。
- 简短摘要：TokAudit 用噪声重放，将时序 tokenizer 增容带来的重建收益分为条件均值状态成分与噪声成分，并同时报告 token 占用、Gaussian 参考和下游效用。作者指出：点式 codec 的方差增大可能反而恶化单次状态误差，而窗口压缩瓶颈在更高信噪比下更偏向保留状态。
- 相关性判断：**中高（TSFM 表征审计）**。适合成为 token/压缩型 TSFM 的评测附加项：Agent 不应仅根据 reconstruction loss 或容量规模推荐模型，而要检查增益是否转化为稳定的下游预测效用。

## 2. 时间序列建模 Agent 最新研究

### 本日新增首发为空（已核验）

- 来源与日期：2026-11-30 复核 [arXiv：`time series` + `agent`](https://export.arxiv.org/api/query?search_query=all:%22time%20series%22%20AND%20all:agent%20AND%20submittedDate:%5B202608300000%20TO%20202611302359%5D&start=0&max_results=100&sortBy=submittedDate&sortOrder=descending)。最新直接相关工作仍为 2026-11-20 的 [SMAD](https://arxiv.org/abs/2611.28348)，此前已详报。
- 简短摘要：当天无新增论文；继续把 SMAD 的语义契约、候选管线与干预筛选作为近期可迁移设计，而不是仅以 LLM 编排替代数据/评测约束。
- 相关性判断：**高（时序 Agent / harness）**。预测 Agent 应先显式化目标、数据截止时点和验收标准，再进入模型或工具搜索。

## 3. 时间序列 reasoning 模型最新研究

### 本日新增首发为空（已核验）

- 来源与日期：2026-11-30 复核 [arXiv：`time series` + `reasoning`](https://export.arxiv.org/api/query?search_query=all:%22time%20series%22%20AND%20all:reasoning%20AND%20submittedDate:%5B202608300000%20TO%20202611302359%5D&start=0&max_results=100&sortBy=submittedDate&sortOrder=descending)。最新直接命中仍为 2026-11-25 的 [Put the World Back: Timestamps Matter in Time Series Reasoning](https://arxiv.org/abs/2611.34848)，此前已收录。
- 简短摘要：本日没有替代性新首发；近期主结论保持不变：推理评测需要验证事件—观测时间戳的对齐与反事实稳健性，而非仅汇报最终误差和解释文本。
- 相关性判断：**高（grounded reasoning）**。harness 应包含日期扰动、事件错配、顺序打乱和未来信息遮蔽测试。

## 4. GitHub：timeseries Agent、harness、machine learning、AutoML 项目

### [2026-11-29 创建｜2026-11-30 复核] [LHFalcao/audit-papers](https://github.com/LHFalcao/audit-papers)

- 来源与日期：[GitHub 仓库元数据](https://api.github.com/repos/LHFalcao/audit-papers) 显示其创建于 2026-11-29 14:05 UTC、最近推送于 2026-11-30 00:35 UTC；默认分支最新提交为 2026-11-29 21:34 -03:00。项目 [README](https://github.com/LHFalcao/audit-papers#readme) 标注 Apache-2.0，并明确说明真实数据 pilot 与真实模型 provider 尚未运行。
- 简短摘要：系统把时序预测研究拆成规划、编码、审查、执行、度量与结论六步；每个实验使用人工审批门，审批绑定代码/数据/配置哈希。它保存 claim → metric → formula → predictions → run → dataset → protocol 的可查询谱系，重算指标，并对每条流水线运行时间泄漏检测；当前 pilot 是 DLinear 对 Repeat baseline 的 ETTh1（horizon 96）复现协议。
- 相关性判断：**高（时序 Agent / harness）**。其“先冻结协议、后运行；指标从保存预测重算；改变依赖即失效”的机制可直接借鉴到 TSFM/Agent 基准。**风险限制：高。** README 自述 Agent 仅以 fake provider 测试，真实数据 pilot 未跑，不应据此宣称可用的自治研究能力。

### 其他 GitHub / AutoML 检索结论

- 来源与日期：2026-11-30 复核 [GitHub repository search：`"time series" agent`，近三个月](https://api.github.com/search/repositories?q=%22time%20series%22%20agent%20created:%3E=2026-08-30&sort=updated&order=desc&per_page=30) 及 [`harness` / `AutoML` / ML 候选](https://api.github.com/search/repositories?q=%28harness%20OR%20automl%29%20machine%20learning%20created:%3E=2026-08-30&sort=updated&order=desc&per_page=30)。
- 简短摘要：结果仍被课程作业、竞赛和零星实验仓库主导；例如当日更新的 `prophet` 仅声称“预测未来”，没有评测约束或可复现证据。未发现同时满足时序直接性、明确许可、测试/CI、数据或评测协议和近期维护的新 AutoML/harness 项目。
- 相关性判断：**中（筛选纪律）**。创建/推送时间不能代替可复现性；把许可、测试、切分/泄漏规则和可审计工件作为纳入门槛。

## 5. 光伏功率预测最新研究

### [2026-11-27] [A Retrospective Study of Multiscale Power Residuals and Clear-sky-index Persistence for Four-hour Photovoltaic Forecasting](https://arxiv.org/abs/2611.37438)

- 来源与日期：arXiv v1 `published` 为 2026-11-27 13:26 UTC；下午补检在 [`photovoltaic` / `solar power` 三个月窗口查询](https://export.arxiv.org/api/query?search_query=all:%28photovoltaic%20OR%20%22solar%20power%22%29%20AND%20submittedDate:%5B202608300000%20TO%20202611302359%5D&start=0&max_results=100&sortBy=submittedDate&sortOrder=descending)中确认。
- 简短摘要：CIFT 以天气条件下功率响应的有符号残差，结合四个残差尺度及映射到目标时刻太阳包络的最新 daylight power-to-envelope ratio，完成四小时、16 个十五分钟步长预测。作者在 8 个澳大利亚站点和 10 个比利时省级聚合的回溯期报告，多尺度较单尺度降低 0.21–0.31 个容量归一化 MAE 百分点，加入晴空指数候选再降低 0.45–0.58 点；结果为作者报告，尚未独立复现。
- 相关性判断：**高（PV 功率预测）**。方法把短期功率偏差显式向前传递，适合作为 NWP/TSFM 基线旁的诊断型候选；必须检查每个预测原点的气象预报版本、日出日落处理、跨站泛化及多时段稳定性。

## 6. DailyArXiv 补检结论

- 来源与日期：2026-11-30 直接读取 [DailyArXiv `master` README 的 Time Series 栏](https://github.com/zezhishao/DailyArXiv/blob/master/README.md#time-series)及仓库元数据。README 明示 `Last update: 2026-11-06`，而仓库最近推送为 2026-11-05 22:11 UTC。
- 简短摘要：栏内确有三个月窗口相关论文，如 [Thermally Conditioned Time-Series Forecasting of Grain Growth](https://arxiv.org/abs/2611.06843) 和 [Gfm4Mtsad](https://arxiv.org/abs/2611.06441)（均为 2026-11-04 v1，已在前报补检）；也包含 AdaMamba，但其 README 收录日期为 11 月而 arXiv v1 是 2026-04，故超窗、降优先级。它没有覆盖本期 11 月 27 日的新命中，不能作为空结果或“最新”判断。
- 相关性判断：**中（研究雷达可靠性）**。自动聚合源应记录其自身刷新时间，过期索引不能成为“空结果”的证据。

## 7. 检索范围与限制

- 主证据为 arXiv Atom API、arXiv 论文页、GitHub REST 元数据、提交记录和 README；并复核 GitHub 搜索与 DailyArXiv。
- 论文/项目功能和成熟度均以作者或维护者公开陈述为准，未在本轮复现或运行。下一步应从 `audit.papers` 的协议签名、谱系验证与泄漏测试中抽取最小接口，并对现有 forecasting harness 做一次滚动切分审计。
