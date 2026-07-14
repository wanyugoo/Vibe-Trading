# Cursor 开发任务书

## 开发前口令

Cursor 必须先读完本目录全部文档和仓库 `AGENT_CONTRIBUTOR_GUIDE.md`。实现前输出：基线 commit、拟改文件、现有可复用接口、风险与测试计划；未经确认不得编码下一阶段。

## 强制边界

- 不重建 Vibe-Trading，不覆盖现有框架。
- 不臆造 `@register`、因子 class、API 或 CLI。
- 不使用当前板块 membership 回填历史。
- 不让 LLM 参与确定性评分。
- 不绕过认证、mandate、audit 或 kill switch。
- 不自动实盘，不自动 clear halt。
- 每个 PR 只完成一个阶段，代码与测试同 PR。

## Phase A：基线与契约（PR 1）

1. 校验 commit 与设计差异。
2. 增加 `agent/src/mainline/models.py`、`config.py`、版本化 YAML。
3. 写配置 schema、hash、边界测试。
4. 增加最小 README，不接 API/UI。

DoD：所有模型 `extra=forbid`；权重/阈值非法时 fail fast；无网络单测通过。

## Phase B：PIT 数据与面板（PR 2）

1. 实现 `clock.py`、`membership.py`、`panel.py`、`quality.py`。
2. 支持本地 Parquet fixture，不先绑定收费供应商。
3. 强制 `available_at <= as_of`，生成质量报告。

DoD：未来数据注入测试、当前成分污染历史测试、缺失率 red 测试通过。

## Phase C：确定性领域评分（PR 3）

实现 `scoring.py/lifecycle.py/eligibility.py/regime.py/portfolio.py/exit_plan.py`。先用 golden fixtures 手算，再实现代码。

DoD：总仓位/主题/个股约束永不超限；regime 异常时零计划；所有 reasons 稳定且可序列化。

## Phase D：编排与持久化（PR 4）

实现 `service.py/store.py`，支持锁、幂等、临时目录原子发布、latest 指针和失败快照。

DoD：并发同键运行不会重复；模拟中断不暴露半成品；相同输入与配置产生相同结果 hash。

## Phase E：研究验证（PR 5）

实现事件标签、对照组、分层、OOS、成本和可成交率报告。仅把同形状、纯函数的子因子加入 Alpha Zoo。

DoD：时间切分无泄漏；报告包含完整样本流失表；达到功能说明门槛前不得进入 live。

## Phase F：API 与 UI（PR 6）

新增 routes、注册入口、typed client、Mainline 页面与测试。API 只读物化结果；触发运行接口管理员限定。

DoD：认证、422/404/409、分页、并发上限测试；UI 对 loading/empty/red/amber 完整展示。

## Phase G：A 股成交精度（独立 PR）

只修复 `china_a.py` 已确认缺口。先增加失败测试，再改实现；不得顺便重构 BaseEngine。

## Phase H：模拟盘（人工批准后）

20 个交易日 shadow/paper run。输出信号→计划→模拟成交→偏差归因。此阶段仍不授权真实下单。

## 每个 PR 的交付格式

```text
目标：
设计依据：
改动文件：
数据/接口变更：
时点安全证明：
测试命令与结果：
已知限制：
回滚方式：
```

## 开发时遇到设计冲突

停止编码并创建 `Design Question`：写明真实代码证据、冲突、至少两个选项、推荐项和影响范围。不得默默改变业务口径。
