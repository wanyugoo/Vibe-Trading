# 主线资金龙头策略文档入口

本目录是 Cursor 的开发依据，业务代码不在本次交付范围内。

建议阅读顺序：

1. [UPSTREAM_BASELINE.md](UPSTREAM_BASELINE.md)：真实基线与已核验能力。
2. [功能说明_V1_1.md](功能说明_V1_1.md)：范围、业务规则、数据口径、验收标准。
3. [系统架构与详细设计.md](系统架构与详细设计.md)：模块、接口、存储、API、时序与测试设计。
4. [CURSOR_IMPLEMENTATION_GUIDE.md](CURSOR_IMPLEMENTATION_GUIDE.md)：按 PR 拆分的开发任务与完成定义。
5. [CODE_REVIEW_CHECKLIST.md](CODE_REVIEW_CHECKLIST.md)：Codex 审查门禁。

角色：Codex 负责架构/详细设计/Code Review；Cursor 负责编码和测试；人工负责人批准数据、参数与任何实盘动作。

实施前必须确认当前代码包含上游基线 commit `e88db0f5a22f647a9d840509878349b6837f14e3`。若真实代码与设计冲突，Cursor 必须停止并提交 Design Question，禁止自行改变业务口径。
