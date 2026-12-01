# 2026-12-01 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-12-01 09:20 CST（Asia/Shanghai）。
- 时间窗口：2026-09-01 至 2026-12-01（含首尾）；论文日期采用 arXiv v1 `published`，项目日期采用 GitHub 仓库创建/推送时间或可定位提交记录。
- 增量参照：2026-11-30 晨报。仅收录本轮可独立核验的增量；前报已详述的 11 月论文不重复展开。

## 今日结论

1. **本轮没有可确认的新论文首发。** 以 arXiv Atom API 对 `"time series"`、`"time series agent"`、`"time series reasoning"`、`"time series foundation model"` 及光伏关键词按 submitted date 倒序复核；最新直接相关命中仍为 2026-11-27，均早于前报。
2. **截至今日应继续优先跟踪“可信评测”而非仅刷新模型榜单。** 近期 TSFM 工作集中在空间外推、协变量新颖性、预训练污染和边缘增量刷新；reasoning 工作则暴露事件—序列时间戳对齐的捷径风险。它们共同要求 Agent/harness 固化预测原点、可得信息和反事实扰动。
3. **GitHub 本轮无可核验新增。** GitHub 未认证 Repository Search 返回 403（限流），因此不以缓存或标题猜测补充项目；延续前报的 `audit-papers`、`TimeEvo` 与近期论文附带代码作为观察名单，待下一轮恢复元数据核验。

## 1. 时间序列基础模型最新研究

### 本日新增首发为空（已核验）

- 来源与日期：2026-12-01 复核 [arXiv：`time series foundation model`](https://export.arxiv.org/api/query?search_query=all:%22time%20series%20foundation%20model%22&start=0&max_results=30&sortBy=submittedDate&sortOrder=descending)。最新相关 v1 仍为 2026-11-27 的 [Spatial Generalization of Satellite Image Time Series Foundation Models](https://arxiv.org/abs/2611.37724)，已在前报收录。
- 简短摘要：无新增首发。前报的重点仍是：冻结时序表征在未见地理区域明显退化，辅助变量“作为输入”和“作为预训练目标”分别偏向域内与跨域收益。
- 相关性判断：**中高（TSFM / 泛化评测）**。Agent 应将空间/站点留出和协变量可得性纳入选择策略，不能只依赖随机切分分数。

## 2. 时间序列建模 Agent 最新研究

### 本日新增首发为空（已核验）

- 来源与日期：2026-12-01 复核 [arXiv：`time series agent`](https://export.arxiv.org/api/query?search_query=all:%22time%20series%20agent%22&start=0&max_results=30&sortBy=submittedDate&sortOrder=descending)。三个月窗口内最新直接命中仍为 [TimeEvo](https://arxiv.org/abs/2609.27277)（2026-09-23）与 [TimEvolve](https://arxiv.org/abs/2609.24862)（2026-09-21），均已在此前晨报覆盖。
- 简短摘要：没有新条目；两项工作的共同方向是按任务/预测原点选择工具或持久更新专家信任与编排策略，而不是将固定工具箱或一次反思当成普适改进。
- 相关性判断：**高（时序 Agent）**。持续建议把“预先冻结候选路径、目标揭晓后记录结果、再更新策略”的延迟反馈协议写入实验 harness。

## 3. 时间序列 reasoning 模型最新研究

### 本日新增首发为空（已核验）

- 来源与日期：2026-12-01 复核 [arXiv：`time series reasoning`](https://export.arxiv.org/api/query?search_query=all:%22time%20series%20reasoning%22&start=0&max_results=30&sortBy=submittedDate&sortOrder=descending)。最新直接命中仍为 [Put the World Back: Timestamps Matter in Time Series Reasoning](https://arxiv.org/abs/2611.34848)（2026-11-25）。
- 简短摘要：无新增首发；该文的受控干预显示，预对齐上下文时高准确率并不能证明模型真正使用时间戳，打断事件—序列对齐才会稳定暴露失败。
- 相关性判断：**高（grounded reasoning）**。应保留日期扰动、事件错配、顺序打乱和未来信息遮蔽四类测试，避免把语言解释误判为时间定位能力。

## 4. GitHub：timeseries Agent、harness、machine learning、AutoML 项目

### 本日无新增、已记录检索限制

- 来源与日期：2026-12-01 尝试 [GitHub Repository Search：timeseries / agent / harness / AutoML，近三个月](https://api.github.com/search/repositories?q=%28timeseries%20OR%20time-series%29%20%28agent%20OR%20harness%20OR%20automl%29%20created:%3E2026-08-31&sort=updated&order=desc&per_page=50)；未认证请求返回 HTTP 403，无法获取可审计的创建、推送和许可信息。
- 简短摘要：因日期与活跃度无法确认，本轮不列入新项目。继续关注前报已核验的 [LHFalcao/audit-papers](https://github.com/LHFalcao/audit-papers)（谱系、指标重算、时间泄漏检查；真实 provider/data pilot 尚未运行）及 [Muyiiiii/TimeEvo](https://github.com/Muyiiiii/TimeEvo)（随论文公开的工具自演化代码）。
- 相关性判断：**高（harness）/ 中高（Agent）**。`audit-papers` 的“协议签名—工件谱系—预测重算—泄漏检测”仍是可迁移的最小工程模式；TimeEvo 则应在独立时序任务和成本/失败率下验证。

## 5. 光伏功率预测最新研究

### 本日新增首发为空（已核验）

- 来源与日期：2026-12-01 复核 [arXiv：`photovoltaic power forecasting`](https://export.arxiv.org/api/query?search_query=all:%22photovoltaic%20power%20forecasting%22&start=0&max_results=30&sortBy=submittedDate&sortOrder=descending)。查询未发现晚于前报、且落在三个月窗口内的直接新 v1。
- 简短摘要：无新增首发；维持前报对 2026-11-27 CIFT 四小时预测工作的处理：其多尺度残差与晴空指数候选值得作为诊断基线，但须在严格预测原点、可得天气版本、日出日落处理和跨站切分下复现。
- 相关性判断：**高（PV 时间序列建模）**。对 PV Agent，天气数据的发布时间与站点/区域外推应成为强制审计字段。

## 6. DailyArXiv 补检结论

- 来源与日期：2026-12-01 复核 [DailyArXiv Time Series 栏](https://github.com/zezhishao/DailyArXiv/blob/master/README.md#time-series)；索引仍显示 `Last update: 2026-11-06`，不足以覆盖 11 月下旬的新 arXiv 投稿。
- 简短摘要：该聚合页可做补充发现，但本轮不能据此推导“没有新论文”；空结果仅基于 arXiv API 的按日期查询。
- 相关性判断：**中（研究雷达质量）**。自动聚合源本身需要刷新时间和覆盖范围审计。

## 7. 检索范围与限制

- 主证据：arXiv Atom API、arXiv 论文页、前日报中已验证的 GitHub 仓库与 README；按项目规则复核 DailyArXiv。
- 已尝试 AI HOT 公开论文接口，但其端点本轮返回 HTTP 410，故未将其作为证据来源。
- 本轮未运行论文代码或第三方仓库；结论仅说明公开摘要/维护者陈述与元数据所能支持的范围。
