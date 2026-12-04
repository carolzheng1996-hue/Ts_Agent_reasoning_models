# 2026 年第 49 周时间序列研究周报（11 月 30 日—12 月 4 日）

- 汇总时间：2026-12-04 09:20 CST。
- 覆盖：本周工作日晨间简报；每日文件为 [11/30](2026-11-30-morning-brief.md)、[12/01](2026-12-01-morning-brief.md)、[12/02](2026-12-02-morning-brief.md)、[12/03](2026-12-03-morning-brief.md)、[12/04](2026-12-04-morning-brief.md)。

## 本周重点

1. **TSFM 的评测从“点误差”走向可用性审计。** Latent-space pretraining、跨通道依赖、预训练污染、TimeCanary 与决策对齐 RL 共同指向：模型选择应同时报告协变量可得性、数据谱系、量化校准和下游成本。
2. **时序 Agent 的可复用闭环更清晰。** TimeEvo 的失败驱动工具准入、AdaCast 的证据选择、SmartGridBench 的 MCP 编排，以及 TimEvolve 的 `predict → reveal → update`，组成诊断—行动—回测—更新的最小研究路线。
3. **reasoning 的关键不只是生成解释。** 时间戳诊断提示模型可能利用预对齐捷径；过程可验证数据合成提供了训练侧补充。后续评测应加入乱序、错配、未来事件遮蔽和轨迹成本。

## 建议优先复现的三个实验

- 对一个固定数据集建立严格 rolling-origin harness：冻结每个原点可见的数值、文本和协变量，比较 TSFM、AdaCast/TimEvolve 式 Agent 与无 Agent 基线。
- 为每轮运行记录工具调用、候选路径、停止条件、成本和目标揭示后的更新；将 TimeEvo 式成对准入作为添加新工具/技能的门禁。
- 用时间戳扰动、协变量遮蔽、跨站点留出和数据谱系检查作鲁棒性套件，避免将泄漏或错误对齐误判为 reasoning。

## 本周新增/重点 GitHub 项目

| 项目 | 本周可核验状态 | 用途与注意事项 |
| --- | --- | --- |
| [AMAP-ML/LongHorizon-Harness](https://github.com/AMAP-ML/LongHorizon-Harness) | 12-01 推送 | 长程实验编排；需外接时序切分与泄漏门禁。 |
| [tigerless-labs/autoharness](https://github.com/tigerless-labs/autoharness) | 12-03 推送 | 经验/技能沉淀；需隔离时序数据与凭据。 |
| [fnauman/ts-agents](https://github.com/fnauman/ts-agents) | 11-06 推送（本周复核） | TSFM 工具层与 smoke loop；非今日活跃项目。 |
| [D2I-Group/metacaster](https://github.com/D2I-Group/metacaster) | 11-03 推送（本周复核） | few-shot 小模型 AutoML 候选；复查任务重叠。 |
| [HankLiu10/TimeClaw](https://github.com/HankLiu10/TimeClaw) | 11-17 推送（本周复核） | 工具探索与经验复用；先核验轨迹和基准。 |

## 下周关注

- 追踪 12 月 arXiv 的 TSFM/agent 原始提交，并优先补充有可运行代码、明确日期和可复现切分的条目。
- 把本周项目按“时序工具层 / AutoML 选择层 / 长程 harness”做最小可运行对比，先测数据可得性和回测协议，再测模型能力。
