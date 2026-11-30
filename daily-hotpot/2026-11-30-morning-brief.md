# 2026-11-30 时间序列 Agent / Reasoning 晨间简报

- 检索时间：2026-11-30 10:05 CST（Asia/Shanghai）。
- 时间窗口：2026-08-30 至 2026-11-30（含首尾）。论文日期以 arXiv v1 `published` 为准；项目日期以 GitHub 创建、推送时间与仓库提交记录为准。
- 增量参照：2026-11-29 晨报。只收录新发现、可核验的工程变化或复核结论，不重复此前已报论文。

## 今日结论

1. **没有可核验的新增时序论文首发。** 四类 arXiv 查询的最新直接命中仍集中于 2026-11-25（基础模型/推理）与 2026-11-20（Agent），均已在前序晨报覆盖；周末不将索引尚未更新误写为研究停滞。
2. **新增值得跟踪的工程候选：`audit.papers`。** 该项目将时序预测研究做成“人审门禁 + 可追溯谱系 + 时间泄漏检测”的多 Agent 流程，和评测 harness 的需求高度吻合；但 Agent 尚只对脚本化假 provider 运行、真实数据 pilot 尚未执行，应按早期工程而非已验证系统使用。
3. **光伏功率预测没有新增直接首发。** 查询高位新稿多为材料、成本、微电网或组件缺陷，未混入功率预测；近期仍应优先复现此前收录的 XAI/可复现部署研究。

## 1. 时间序列基础模型最新研究

### 本日新增首发为空（已核验）

- 来源与日期：2026-11-30 复核 [arXiv Atom API：`time series` / `timeseries`，三个月窗口按提交日倒序](https://export.arxiv.org/api/query?search_query=all:%22time%20series%22%20AND%20submittedDate:%5B202608300000%20TO%20202611302359%5D&start=0&max_results=100&sortBy=submittedDate&sortOrder=descending)。最新直接相关 v1 仍为 2026-11-25 的 [C2LoRA-TS](https://arxiv.org/abs/2611.34206)、[CovNovBench](https://arxiv.org/abs/2611.33732) 与 Analemma，均已收录。
- 简短摘要：本轮未发现晚于前报的 TSFM 首发；查询时间、v1 日期和快照应一同记录，避免把论文修订或搜索排序变化误当作方法更新。
- 相关性判断：**高（TSFM 证据追踪）**。基础模型比较应固定滚动切分、协变量可得时间与版本，才能让 Agent 的选择可审计。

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

### 本日新增首发为空（已核验）

- 来源与日期：2026-11-30 复核 [arXiv Atom API：`photovoltaic` / `solar power`，三个月窗口按提交日倒序](https://export.arxiv.org/api/query?search_query=all:%28photovoltaic%20OR%20%22solar%20power%22%29%20AND%20submittedDate:%5B202608300000%20TO%20202611302359%5D&start=0&max_results=100&sortBy=submittedDate&sortOrder=descending)。未发现晚于已报 2026-11-19 的直接 PV 功率预测首发；高位新稿不属于预测任务。
- 简短摘要：继续优先复核此前收录的 [Explainable AI for Solar PV Power Forecasting](https://arxiv.org/abs/2611.25894) 的时间有序验证、校准和可复现部署主张，而非将材料或微电网论文错误归入预测研究。
- 相关性判断：**高（PV 预测复现）**。对比必须冻结预测起点可得的 NWP/观测版本；随机切分或使用未来实测天气不能证明线上收益。

## 6. DailyArXiv 补检结论

- 来源与日期：2026-11-30 检查 [DailyArXiv 仓库](https://github.com/zezhishao/DailyArXiv)。GitHub 元数据的最近推送时间仍为 2026-11-05，README 的 `Time Series` 栏此前亦停在 11 月初，因此不能将其沉默解释为后续无新稿。
- 简短摘要：本期以 arXiv 原始 Atom 查询作为新稿判断依据；DailyArXiv 只保留作历史交叉检索，降级为非时效性信号。
- 相关性判断：**中（研究雷达可靠性）**。自动聚合源应记录其自身刷新时间，过期索引不能成为“空结果”的证据。

## 7. 检索范围与限制

- 主证据为 arXiv Atom API、arXiv 论文页、GitHub REST 元数据、提交记录和 README；并复核 GitHub 搜索与 DailyArXiv。
- 论文/项目功能和成熟度均以作者或维护者公开陈述为准，未在本轮复现或运行。下一步应从 `audit.papers` 的协议签名、谱系验证与泄漏测试中抽取最小接口，并对现有 forecasting harness 做一次滚动切分审计。
