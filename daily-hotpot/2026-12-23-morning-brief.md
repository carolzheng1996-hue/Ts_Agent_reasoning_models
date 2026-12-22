# 2026-12-23 时间序列 Agent / Reasoning 晨报

检索时间：2026-12-23 07:37（北京时间）；窗口：2026-09-23 至 2026-12-23。日期为论文首次提交日期；研究结论为作者报告，尚需独立复现。以下按日期倒序，部分是窗口内补充而非今日新发表。

- **2026-12-08｜TimeH2O：零样本概率预测基础模型**｜[arXiv](https://arxiv.org/abs/2612.13597)。混合真实序列与时序因果模型合成数据预训练，以分位数生成概率预测，并用适配器接入未来已知协变量。作者报告 fev-bench 和 GIFT-Eval 的较强结果。**相关性：高**，可作为 Agent 可调用的预测骨干，并检验天气协变量在光伏预测中的作用。
- **2026-12-01｜光伏功率离散—连续混合扩散预测**｜[arXiv](https://arxiv.org/abs/2612.01749)。分类器预测零发电概率，扩散模型预测正值部分，处理零值质量与容量边界；三个电站的 CRPS 优于比较方法，但独立数据集上的方法排名未保持。**相关性：高**，适合评估概率预测与物理可行性。
- **2026-11-19｜可解释光伏预测与可复现部署**｜[arXiv](https://arxiv.org/abs/2611.25894)。综述模型选择并在葡萄牙电站进行日前预测，结合自动模型搜索、解释与保形校准。**相关性：高**，为光伏 AutoML 和区间预测提供工作流参考。
- **2026-11-03｜CoCo：将语言推理转成时间序列协变量**｜[arXiv](https://arxiv.org/abs/2611.05515v1)。LLM 将文本推理蒸馏成数值预测及置信度协变量，引导 TSFM；作者报告跨多个领域的实验结果。**相关性：高**，直接连接 reasoning 与基础模型，也是 DailyArXiv 补检所得。
- **2026-11-03｜Continual AutoResearch：跨任务 Agent 记忆**｜[arXiv](https://arxiv.org/abs/2611.05108v1)。比较持久状态与重置 Agent，任务包括时间序列预测和表格 AutoML；记忆提高研究效率，但未稳定提高最终解质量。**相关性：高**，可指导预测 Agent 的记忆与评估 harness 设计；来自 DailyArXiv 补检。
- **2026-10-14｜TimeRSI：自改进预测部署 Agent**｜[arXiv](https://arxiv.org/abs/2610.19725)。编码 Agent 修改冻结预测模型周边的管线，以历史窗口反馈迭代，再按相似条件选择管线。**相关性：高**，适合研究自动实验与回测驱动的部署；前日简报已收录，此处补充准确提交日期。

## GitHub 候选：日期待核验，低优先级

- **日期不确定｜[timeseries_forecasting_agent](https://github.com/bmfmancini/timeseries_forecasting_agent)**：多 Agent 编排统计预测、基线、误差指标和报告。**相关性：高**；无法核实仓库创建或近期提交日期，不能确认位于窗口内。
- **日期不确定｜[data-science-mcp](https://github.com/LiChenStuttgart/data-science-mcp)**：提供时间序列工具，包括统计模型、基础模型与 AutoGluon AutoML。**相关性：高**，可作为 Agent 工具接口参考；仓库日期未核实，不能判断是否为新项目。

## DailyArXiv 补检

已核查 [DailyArXiv README 的 Time Series 栏](https://github.com/zezhishao/DailyArXiv)：页面显示最后更新 2026-11-06，非近期完整清单。栏内 CoCo 和 Continual AutoResearch 均为 2026-11-03，已在上文补充并核对 arXiv 原始日期。TempoPFN 在列表标为 2026-11-02，但链接为 [2025 年首发论文的 v5](https://arxiv.org/abs/2510.25502v5)，版本更新与首发日期不同，降为背景材料，不计作窗口内新论文。

检索来源：arXiv、GitHub README 与搜索结果；GitHub API 日期核验不可用，候选项目不视为已确认的近期新增。未发现可确认的今日新论文，以上为窗口内值得关注的补充。
