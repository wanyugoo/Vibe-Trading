# 主线资金龙头策略 Code Review 清单

任一 P0/P1 未通过即不批准合并。

## P0：资金与安全

- [ ] 无真实下单默认开启；测试不访问券商。
- [ ] 没有绕过 mandate/order gate/audit/kill switch。
- [ ] halt 恢复只能人工显式执行。
- [ ] regime/数据关键失败时 fail closed，计划为空。
- [ ] 日志、异常、fixture 不含 token、密钥、账号。

## P0：时点与研究有效性

- [ ] 每个字段有 as_of/available_at 语义。
- [ ] T 日结果对 T+1 以后数据截断稳定。
- [ ] 历史主题成分为 PIT，不使用当前成分回填。
- [ ] T 日信号不按不可获得的 T 收盘价成交。
- [ ] 涨跌停、停牌、未成交样本未被静默删除。
- [ ] 参数调优与最终测试严格按时间分离。

## P1：业务规则

- [ ] 分位集合、最小样本、并列、NaN 定义一致。
- [ ] 硬排除先于评分；不可交易不等于低分。
- [ ] 生命周期优先级确定且有边界测试。
- [ ] 风险扣分不重复，总扣分封顶。
- [ ] 总/主题/个股仓位及持股数均受约束。
- [ ] reasons 能逐项解释结果且与代码实际命中一致。

## P1：架构契约

- [ ] I/O 与纯评分分离。
- [ ] Theme/Plan 未错误塞入 Alpha 宽面板契约。
- [ ] Alpha 使用真实 `__alpha_meta__ + compute` 形式并通过 AST/purity/lookahead 门禁。
- [ ] 复用现有 ChinaAEngine/API/auth/scheduler，不建重复框架。
- [ ] 配置版本、schema version、config hash、upstream commit 写入运行记录。
- [ ] 写入原子、运行幂等、并发有锁、错误可恢复。

## P1：API/UI

- [ ] API 有认证、输入上限、分页、速率/并发限制。
- [ ] 异常不暴露栈、绝对路径或内部凭据。
- [ ] UI 明示 trade_date/as_of/mode/version/quality/regime。
- [ ] red 不显示可买入状态，amber 明确降级。
- [ ] 前端不复制评分或风控规则。

## P2：工程质量

- [ ] 新增代码类型明确、命名稳定、无无关重构。
- [ ] 单元、golden、属性、集成、前端测试与改动匹配。
- [ ] 测试不依赖实时网络；数据 fixture 可复现。
- [ ] 文档、配置示例、迁移/回滚说明同步更新。
- [ ] 性能测试覆盖全市场规模和内存峰值。

## Review 输出模板

```text
结论：Approve / Request changes
P0：
P1：
P2：
业务口径偏差：
未来函数/幸存者偏差证据：
必须修改：
建议修改：
验证命令：
```
