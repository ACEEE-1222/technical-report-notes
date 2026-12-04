# MiniMax-M4 技术报告解读

《MiniMax-M4: Scaling Model Intelligence Under Compute Constraints》中文解读，沿原报告梳理架构、训练、推理系统与实验条件。

- [HTML 在线阅读](https://aceee-1222.github.io/technical-report-notes/MiniMax/M4/analysis/minimax-m4-analysis.html)
- [PDF 解读](analysis/minimax-m4-analysis.pdf)
- [全页总览](analysis/minimax-m4-overview.png)
- [MiniMax 官方原报告](https://raw.githubusercontent.com/MiniMax-AI/MiniMax-M4/8ec83a291b93a335f62850d78fb46895af75c4b7/docs/MiniMax_M4_Technical_Report.pdf)
- [固定版本的官方仓库](https://github.com/MiniMax-AI/MiniMax-M4/tree/8ec83a291b93a335f62850d78fb46895af75c4b7)
- [来源与核查索引](analysis/sources.json)

正文将 MSA2 的选块与可见性、共享 KV 的字节账和 MFlashKV 读页放在同一条数据路径上，也展开多模态输入、Muon、量化与 DSpark。后训练部分包含 CISPO 与 MOPD 的数值例子，以及 Forge 的角色切换、Tree-MSA、草稿 anchor replay 和专家模型热切换。

2026-12-04 核查了固定版本官方 M4 仓库与上代 MSA 公开内核。原报告 PDF 链接直达 MiniMax 官方仓库的固定版本。引文、图表与品牌图形归各自权利人所有。
