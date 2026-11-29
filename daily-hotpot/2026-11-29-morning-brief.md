# 2026-11-29 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-11-29 15:52 CST（Asia/Shanghai）。
- 时间窗口：2026-08-29 至 2026-11-29（含首尾）。论文日期以 arXiv v1 `published` 为准；项目日期以 GitHub API 的创建和最近推送时间为准。
- 增量参照：2026-11-28 晨报。本期只记录新发现、项目工程变化和复核结论；此前已报论文不因重复命中再次列入。

## 今日结论

1. **学术主线没有可核验的新首发。** 以 arXiv Atom API 的三个月检索为准，最新直接命中仍为 11 月 25 日，已在 11 月 27–28 日简报覆盖；周末尚未出现可确认的新批次。
2. **新增值得观察的工程候选是 Ontral Boundary。** 它把 Agent/RL 评测环境的奖励一致性、隔离与证据包审计封装为 MCP/CLI；对时序 Agent harness 很相关，但尚非时序专用、0 star，需独立验证其适配器与隔离保证。
3. **光伏功率预测无新增首发。** 保持对近期 XAI/AutoML、NWP 与分布式 PV 预训练工作的复现优先级，重点仍是滚动起点、天气预报可得性与区间校准。

## 1. 时间序列基础模型最新研究

### 本日新增首发为空（已核验）

- 来源与日期：2026-11-29 复核 [arXiv Atom API：`time series` / `timeseries`，窗口内按提交日倒序](https://export.arxiv.org/api/query?search_query=all:%22time%20series%22%20AND%20submittedDate:%5B202608290000%20TO%20202611292359%5D&start=0&max_results=100&sortBy=submittedDate&sortOrder=descending)。最近直接相关的 v1 仍为 2026-11-25，已报的工作包括 C2LoRA-TS、CovNovBench 和 Analemma。
- 简短摘要：本轮不将“周末未见新 API 命中”误写成领域没有进展；会议摄取和 arXiv 随后批次仍可能产生滞后。
- 相关性判断：**高（TSFM 证据追踪）**。应将查询式、检索时刻和 v1 日期随实验结果一起版本化，防止把论文修订或网页索引更新误当作新方法。

## 2. 时间序列建模 Agent 最新研究

### 本日新增首发为空（已核验）

- 来源与日期：2026-11-29 复核 [arXiv 检索：`time series` + `agent`](https://export.arxiv.org/api/query?search_query=all:%22time%20series%22%20AND%20all:agent%20AND%20submittedDate:%5B202608290000%20TO%20202611292359%5D&start=0&max_results=100&sortBy=submittedDate&sortOrder=descending)。最新直接相关条目仍是 2026-11-20 的 [SMAD](https://arxiv.org/abs/2611.28348)，昨日已展开。
- 简短摘要：SMAD 的“语义契约—候选管线—合成干预筛选”仍是近期最可迁移的新增思路；本日无足以取代或补充它的新时序 Agent 首发。
- 相关性判断：**高（时序 Agent / harness）**。预测 Agent 应先把目标、数据可得时点和验收条件写为可执行契约，再开始模型/工具搜索。

## 3. 时间序列 reasoning 模型最新研究

### 本日新增首发为空（已核验）

- 来源与日期：2026-11-29 复核 [arXiv 检索：`time series` + `reasoning`](https://export.arxiv.org/api/query?search_query=all:%22time%20series%22%20AND%20all:reasoning%20AND%20submittedDate:%5B202608290000%20TO%20202611292359%5D&start=0&max_results=100&sortBy=submittedDate&sortOrder=descending)。最新直接命中仍为 2026-11-25 的 [Put the World Back](https://arxiv.org/abs/2611.34848)，此前已报。
- 简短摘要：该线的近期结论未变：需要检验事件—观测的时间戳对齐，而非仅报告最终准确率或自然语言解释。
- 相关性判断：**高（grounded reasoning）**。在时序 Agent 评测中应加入日期扰动、事件错配、顺序打乱和未来信息遮蔽的反事实测试。

## 4. GitHub：timeseries Agent、harness、machine learning、AutoML 项目

### [2026-11-28 创建｜2026-11-29 有推送] [Ontral-AI/ontral-boundary-mcp](https://github.com/Ontral-AI/ontral-boundary-mcp)

- 来源与日期：[GitHub 仓库元数据](https://api.github.com/repos/Ontral-AI/ontral-boundary-mcp) 显示创建于 2026-11-28 19:06 UTC、最近推送于 2026-11-29 07:33 UTC；[README](https://github.com/Ontral-AI/ontral-boundary-mcp/blob/integration/README.md) 标明 Apache-2.0、MCP server 与 CLI（检索快照为 0 stars）。
- 简短摘要：Boundary 在训练前审计 RL / Agent 评测环境，检查 reward 是否对应任务、独立 oracle、跨运行状态、隐藏文件、重置和确定性；将结果记录成带版本/配置范围的可核验证据包，并保留人工批准闸门。README 的示例明确报告未知与不确定结果，而非把它们包装为通过。
- 相关性判断：**高（Agent harness / 中等时序直接性）**。可用作时序预测 Agent 的实验前门禁：验证滚动切分、标签可得时点与评分器是否泄漏。它只支持特定 Harbor 目录格式，容器并非强隔离，且尚未显示时序基准覆盖，不能直接当作已验证的时序评测方案。

### 其他 GitHub / AutoML 检索结论

- 来源与日期：2026-11-29 复核 [GitHub repository search：`"time series" agent`，近三个月](https://api.github.com/search/repositories?q=%22time%20series%22%20agent%20created:%3E=2026-08-29&sort=updated&order=desc&per_page=30)、[`harness` / `AutoML` / ML 候选](https://api.github.com/search/repositories?q=%28harness%20OR%20automl%29%20machine%20learning%20created:%3E=2026-08-29&sort=updated&order=desc&per_page=30) 与 [PV/solar forecasting 候选](https://api.github.com/search/repositories?q=%28photovoltaic%20OR%20solar%29%20forecasting%20created:%3E=2026-08-29&sort=updated&order=desc&per_page=30)。
- 简短摘要：检索列表被课堂作业、作品集和“AI 生成”竞赛仓库大量占据；虽有当日创建的振动趋势分类项目，但其说明为竞赛产物、0 star，未提供可复现的时序 Agent/AutoML 评测，因此未列为重点。
- 相关性判断：**中（项目筛选纪律）**。仅将明确的代码、许可、测试/CI、评测约束和近期维护作为纳入门槛；仓库创建或更新时间本身不代表方法或基准的成熟度。

## 5. 光伏功率预测最新研究

### 本日新增首发为空（已核验）

- 来源与日期：2026-11-29 复核 [arXiv Atom API：`photovoltaic` / `solar power`，窗口内按提交日倒序](https://export.arxiv.org/api/query?search_query=all:%28photovoltaic%20OR%20%22solar%20power%22%29%20AND%20submittedDate:%5B202608290000%20TO%20202611292359%5D&start=0&max_results=100&sortBy=submittedDate&sortOrder=descending)。未发现晚于已报 2026-11-19 的直接 PV 功率预测首发；高位命中仍多为材料、成本或微电网而非功率预测。
- 简短摘要：近期应继续优先复核 [Explainable AI for Solar PV Power Forecasting](https://arxiv.org/abs/2611.25894) 的时间有序验证与校准、[Foundation-Style Pretraining for Distributed PV Forecasting](https://arxiv.org/abs/2610.27763) 的空间留出迁移；两篇均已在此前晨报详细记录。
- 相关性判断：**高（PV 预测复现）**。所有比较须冻结在预测起点可得的 NWP/观测版本；随机切分、实测未来天气或未校准区间不能证明线上收益。

## 6. DailyArXiv 补检结论

- 来源与日期：2026-11-29 直接检查 [DailyArXiv `master` README 的 Time Series 栏](https://github.com/zezhishao/DailyArXiv/blob/master/README.md#time-series)。该栏仍标注 `Last update: 2026-11-06`，仓库最新提交亦早于本期窗口末端，因此不能用于断言 11 月 7 日后没有新稿。
- 三个月窗口内的相关条目包括 [Thermally Conditioned Time-Series Forecasting of Grain Growth](https://arxiv.org/abs/2611.06843)（v1 2026-11-04）及 [Gfm4Mtsad](https://arxiv.org/abs/2611.06441)（v1 2026-11-04）；它们此前已补检。前者是带外生热条件的 RNN 预测，相关性**中等**；后者是图基础模型迁移到多变量时序异常检测，相关性**中高**。
- 日期不一致、降优先级：`AdaMamba` 虽在该栏显示 2026-11-04，但 [arXiv 历史](https://arxiv.org/abs/2604.23239) 的 v1 为 2026-04，超出三个月窗口；其 README 收录/修订日期不得作为新研究日期。

## 7. 检索范围与限制

- 主证据为 arXiv Atom API、arXiv 论文页、GitHub REST API/README 与 DailyArXiv README；并复核 GitHub 搜索。AI HOT 近 7 日精选接口本次未返回可用的一手时序主线条目，未以二级资讯替代论文或项目原始来源。
- 性能、兼容性和仓库功能均为作者/维护者声明，未在本轮运行或复现。今天最实际的下一步是把 Boundary 的“独立 oracle + 新鲜状态复现 + 证据包”原则映射到现有 forecasting harness 的时间切分和泄漏审计。
