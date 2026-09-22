# MiMo-V2.6 技术报告解读

本目录收录 Xiaomi MiMo《MiMo-V2.6: Scaling Reinforcement Learning Towards Self-Improvement》的原始技术报告与中文深度解读，结合官方代码和配置解释模型架构、训练方法、系统工程及技术演进。

## 阅读入口

- [HTML 在线阅读](https://aceee-1222.github.io/technical-report-notes/Xiaomi/MiMo-V2.6/analysis/mimo-v2.6-analysis.html)
- [PDF 解读](analysis/mimo-v2.6-analysis.pdf)
- [全页总览](analysis/mimo-v2.6-overview.png)
- [原始技术报告](original/MiMo_V2_6_technical_report.pdf)
- [Pro 官方模型与代码](https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Pro-RL/tree/73875d00b30a89ef8cc353a0b60b0e9f9561952d)
- [Flash 官方模型与代码](https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Flash-RL/tree/5711b268169967567844e1e560e8a3966da959b1)
- [证据索引与代码文件校验值](analysis/evidence-ledger.json)

## 分析内容

59 页解读、58 个阅读小节，沿原报告结构展开，包含 15 张原报告图：

- Hybrid-SWA 逐层配置、QKV 形状、learnable sink、部分 RoPE、MoE 路由，以及 1M 上下文的 KV 缓存估算；
- 视觉行列序混合注意力与 2×2 merge，音频 RVQ、patch encoder 与 token 数换算；
- DFlash 多层特征融合、并行块草拟、验证循环与 block-6 / block-8 的吞吐权衡；
- 预训练数据配比、长上下文课程、Muown 与 MXFP4 QAT；
- 大批量异步 RL、prompt-mean 目标、GRS、GAR、长度与 token 级行为塑形；
- 多 harness 迁移、router freeze 消融、故障时间线与 MOPD2 前缀条件蒸馏；
- Harness Pool、Payload Porter、Sample Mixer、两级 KV、QDQ / R3 / top-p 一致性，以及训练并行和 loss fusion；
- 开放 9B 基线、代码入口、技术溯源与证据范围。

文中提供公式、张量维度、教学伪代码与数值例子。静态代码核查日期：2026-09-23。明确引用关系与结构相似性分别标注，图中实线与虚线对应不同证据类型。

## 文件说明

HTML 的插图和官方 logo 位于仓库根目录 `assets/mimo-v2.6/`。PDF 中的原报告链接指向本仓库公开页面，不依赖作者本机路径。

本文为独立技术分析。Xiaomi 标志、原始报告及其图表版权归原作者和发布机构所有。
