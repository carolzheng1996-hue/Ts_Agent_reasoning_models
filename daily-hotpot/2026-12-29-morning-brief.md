# 时间序列研究晨间简报｜2026-12-29

检索时间：2026-12-29 08:12（北京时间）；覆盖窗口：2026-09-29 至 2026-12-29。论文日期为首次提交日期；GitHub 创建和推送日期为 UTC。窗口内补充不代表今天首发；论文结论为作者报告，尚未经独立复现。

## 基础模型：设计选择存在任务权衡

- **Deconstructing Time-Series Foundation Model: From Architecture to Attribution**｜2026-12-21｜[arXiv](https://arxiv.org/abs/2612.35789)。在固定计算预算与统一预训练方案下，逐项比较 tokenizer、位置编码、跨通道注意力、训练目标与合成数据。作者发现，部分卷积 tokenizer 和潜空间预测目标改善分类及异常检测，却增加零样本预测误差。**相关性：高**；提醒 Agent 挑选基础模型时按任务评估，不能只看预测榜单。

## 时间序列 Agent 与推理

本轮未核实到此前晨报未覆盖、且日期在窗口内的新 Agent 或 reasoning 论文。最近值得继续跟踪的两项工作可在 [12 月 28 日晨报](2026-12-28-morning-brief.md) 的 AdaCast 和 [12 月 18 日晨报](2026-12-18-morning-brief.md) 的 Timestamps Matter 查阅；这两项不是本轮新增。前者研究自适应检索与停止，后者检验模型是否真正利用时间戳对齐事件；均需关注可复现性。

## GitHub：Agent、AutoML 与 harness

日期来自 GitHub API；推送只表示仓库有更新，不证明下列功能在该日新增。描述主要依据仓库自述，未运行代码或验证性能。

- **Autonomous-AI-Data-Scientist**｜创建 2026-12-27，推送 2026-12-27｜[GitHub](https://github.com/chaudharyabhay516-png/Autonomous-AI-Data-Scientist)。项目介绍涵盖 AutoML、超参优化、时间序列交叉验证、数据漂移监控与自动报告。**相关性：中**；可作通用数据科学 Agent 和时序验证流程参考，具体实现和成熟度待核验。
- **aws-sagemaker-automlv2-forecasting**｜创建 2026-12-16，推送 2026-12-20｜[GitHub](https://github.com/tamzid2001/aws-sagemaker-automlv2-forecasting)。项目介绍称通过 SageMaker AutoML V2 完成时间序列预测，并面向 Agent 编排与成本清理。**相关性：中高**；适合考察 AutoML 作为 Agent 工具的接入方式，云服务成本与实际功能需自行核实。
- **oceangpt-dsh**｜创建 2026-12-16，推送 2026-12-27｜[GitHub](https://github.com/Ylr9933/oceangpt-dsh)。仓库介绍为 DeepSeek Harness 的海洋数据插件，支持探索数据、绘制 NetCDF 场和评估预测。**相关性：中**；属于时空科学数据的 harness 工具参考，并非通用时序 Agent 基准。
- **skforecast-ai**｜创建 2026-04-29，推送 2026-12-28｜[GitHub](https://github.com/skforecast/skforecast-ai)。较早创建的项目在窗口内仍有代码推送：仓库介绍支持确定性预测流程、生成运行脚本、可选 LLM 解释及 MCP 服务。**相关性：高**；有助于研究 Agent 工具接口和可复现回测；不能仅凭推送时间断言具体功能最近上线。

## 检索与局限

检索了 [arXiv](https://arxiv.org/)、[OpenReview](https://openreview.net/) 搜索索引及 [GitHub 仓库搜索](https://github.com/search?q=time+series+agent&type=repositories)，关键词包括 time series、foundation model、agent、reasoning、forecasting、AutoML 和 harness；GitHub 同时查询创建日期及近期更新。未取得 GitHub Trending 的时间序列专门榜单，上述项目不代表趋势排名。搜索索引有覆盖和时效限制，未发现不等于不存在。
