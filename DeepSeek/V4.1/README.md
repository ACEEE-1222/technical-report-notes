# DeepSeek-V4.1-Flash 技术报告解析

本目录收录 DeepSeek-AI《DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression》的原始报告及中文深度解析，结合官方配置与推理参考代码解释架构、训练方法及其技术演进。

## 阅读入口

- [HTML 分析](https://aceee-1222.github.io/technical-report-notes/DeepSeek/V4.1/analysis/deepseek-v4.1-analysis.html)
- [PDF 分析](analysis/deepseek-v4.1-analysis.pdf)
- [页面总览](analysis/deepseek-v4.1-overview.png)
- [原始技术报告](original/DeepSeek_V41_Tech_Report.pdf)
- [官方模型、配置与代码](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/tree/main)
- [分析使用的官方代码版本](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash/tree/df42c109f1defefcbfcedbe7d905718a12266e40)

## 分析范围

62 页分析沿原报告脉络展开，包含 10 张原报告插图、36 项上游参考资料和固定版本的官方代码链接：

- 40 层模型结构、MoE 与多模态路径，从输入到 query、KV 和输出投影的张量维度变化；
- CED 编码器-解码器执行路径，以及 CSA2 的 Full / Reindex / Reuse 模式、跨层缓存共享和分层索引；
- Single-Pass mHC 的四路残差读写，Engram 的 N-gram 寻址、查表与门控融合；
- DSpark 草稿生成、Markov 结构、置信度调度，以及 FP4 数值格式和 KV 缓存账本；
- Head-wise Muon 与 Sinkhorn 优化器的更新过程，45T 预训练的数据配比、长度课程和训练日程；
- 任务合成、可控推理 effort、异步强化学习与 On-Policy Distillation；
- 训练和部署系统、评测结果、技术溯源，以及报告生产方案与公开参考实现的对应关系。

文中通过张量形状、数值例子、伪代码和逐层配置表解释关键机制。代码核查采用静态阅读与配置对照，版本固定为 `df42c109f1defefcbfcedbe7d905718a12266e40`，核查日期为 2026-09-10。

原报告与插图版权归原作者及发布机构所有。HTML 引用的插图位于仓库根目录的 `assets/deepseek-v4.1/`；PDF 中的原文与原图链接指向本仓库的在线资源。
