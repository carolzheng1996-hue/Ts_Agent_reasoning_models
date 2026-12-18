# 2026 年第 51 周时间序列 Agent / Reasoning 周报

- 覆盖工作日：2026-12-14 至 2026-12-18（CST）。
- 依据：本周五份晨间简报及其链接的一手论文页、项目页与 GitHub 元数据；性能均为作者/维护者陈述，尚非独立复现。

## 本周主线

1. **TSFM 的评价对象从点预测扩大到物理状态、事件与完整路径。** Saturn/MTSFM/PhysFD 面向物理和工业信号表征，Ask Twice 面向路径生成，PhaseJEPA 面向连续时间动力学；模型路由应联合点误差、概率校准、事件/漂移识别与运行成本，而不是只看 MSE。
2. **时序 Agent 的可取之处是受评测约束的迭代，而不是自由文本反思。** Nuwa、TimEvolve、CastWorld 和 `timeseries-harness` 分别强调验证驱动构造、标签揭晓后更新、过程级评测和确定性数值核验。共同底线是冻结 forecast origin、封存终测集、保存每次工具输入输出。
3. **reasoning 必须可证伪。** Context as Action、RECAST、LLMDP-U、Timestamps Matter 和 TimeOmni-o1 显示语言/外部事件确可参与时序任务；但应通过乱序日期、错误时间戳、未来文本注入与可复算数值工件，验证它不是相关性捷径。
4. **PV 工作流优先物理边界与时间安全验证。** 离散—连续混合扩散明确处理零功率和容量边界；部署端需叠加 rolling-origin、天气预报版本、限电/容量变更标记与 ramp 风险指标。

## 本周重点研究

| 日期 | 条目 | 重点与相关性 |
| --- | --- | --- |
| 12-16 | [Context as Action](https://arxiv.org/abs/2612.26681) | 把语言干预作为按起效时间作用于世界模型的动作；**高**，适合受约束时序 reasoning。 |
| 12-15 | [Saturn](https://arxiv.org/abs/2612.23735) | 物理系统 TSFM 与 CAFE 状态/漂移/事件评测；**高**，适合工业/能源表征层。 |
| 12-15 | [PhysFD](https://arxiv.org/abs/2612.24409) | 用物理合成故障信号预训练诊断 TSFM；**高**，但须验证 sim-to-real。 |
| 12-14 | [Ask Twice](https://arxiv.org/abs/2612.23306) | 两次查询冻结分位数预测器，构造未来路径相关性；**高**，适合路径风险决策。 |
| 12-10 | [WindSage](https://arxiv.org/abs/2612.16954) | LLM 选择/融合风电专家；**高**，动作可回放是 PV 迁移重点。 |
| 12-05 | [Nuwa](https://openreview.net/forum?id=M7a9vo8Nj6) | 验证误差驱动的 Agentic forecasting-system 构造；**高**，终测集必须隔离。 |
| 11-25 | [Timestamps Matter](https://arxiv.org/abs/2611.34848) | 诊断模型是否真正把事件与数值按时间对齐；**高**，是文本增强系统的必要压力测试。 |

## 本周新增/活跃 GitHub 项目

- [arav7781/timeseries-harness](https://github.com/arav7781/timeseries-harness)（12-14 创建，12-15 推送）：供应链预测/规划 Agent harness；优先评审确定性计算和 numeric verifier。
- [JASHD12/forecast-arena](https://github.com/JASHD12/forecast-arena)（12-17 推送）：主打 time-locked prediction 的实时比较；优先验证提交锁定与揭晓评分。
- [DobricLilujun/tsfm-trl](https://github.com/DobricLilujun/tsfm-trl)（12-10 推送）：覆盖多个 TSFM 的评测/后训练接口；需统一 checkpoint、切分和预算后才可横比。
- [moti4k/RigorML](https://github.com/moti4k/RigorML)（12-17 推送）：通用实验 harness；可借鉴证据链和预测导出，但需补时序泄漏护栏。
- [davidlafuentem/solar-generation-forecast](https://github.com/davidlafuentem/solar-generation-forecast)（12-17 创建）：PV 数据接入与原型展示；作为工程样例，不作效果证据。

## 下周优先验证清单

1. 为每个 Agent run 记录 `origin_time`、数据/天气版本、工具调用、候选预测与标签揭晓后的评分。
2. 将点预测、区间校准、整段路径 CRPS、超阈值/ramp 指标及延迟置于同一 rolling-origin 报表。
3. 对带文本/事件上下文的方法运行四类消融：去日期、乱序、错误日期、未来文本注入。
4. 在 PV 试验中显式处理夜间零值、容量边界、限电与设备变更；按站点和时间双重留出。
