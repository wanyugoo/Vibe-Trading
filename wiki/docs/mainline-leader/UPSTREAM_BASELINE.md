# 上游基线核验记录

## 固定基线

- 上游：`HKUDS/Vibe-Trading`
- 分支：`main`
- commit：`e88db0f5a22f647a9d840509878349b6837f14e3`
- commit 时间：2026-07-14 05:46:31 UTC
- 核验时间：2026-07-15（Australia/Melbourne）
- 目标仓库：`wanyugoo/Vibe-Trading`，核验时无 commit

Cursor 开始开发时应先确认：

```bash
git rev-parse HEAD
git merge-base --is-ancestor e88db0f5a22f647a9d840509878349b6837f14e3 HEAD
```

若第二条失败，先输出差异影响报告，禁止直接照抄本文档路径。

## 已确认事实

| 领域 | 真实实现 | 设计结论 |
|---|---|---|
| Alpha 注册 | `agent/src/factors/registry.py` 静态读取 `__alpha_meta__`；因子入口为 `compute(panel) -> DataFrame` | 不使用原稿中的 class / `@register` 伪接口 |
| Alpha 输入 | 允许 OHLCV/VWAP/amount 与 `fund:` 前缀；`extras_required`、`requires_sector` 可声明额外依赖 | 主题、资金流等扩展数据不能伪装成普通 OHLCV 列 |
| A 股引擎 | `agent/backtest/engines/china_a.py` 已有 T+1、禁止做空、板块涨跌幅、100 股手数、佣金/印花税/过户费 | 不新建 China 引擎；只补精度缺口及测试 |
| A 股引擎缺口 | ST 仅留注释，无法由代码识别；涨跌停只按收盘涨幅近似；未基于盘口判断能否成交 | Phase 0 必须使用保守成交模型并单独报告不可成交样本 |
| 板块工具 | `agent/src/tools/sector_tool.py` 通过东财提供当前 membership 与当日行业 ranking | 不是 PIT 历史成分，严禁用于历史回测回填 |
| Alpha bench | `agent/src/factors/bench_runner_strict.py` 有严格 OOS/随机对照 | 可用于个股截面因子，但主题生命周期需独立事件研究 |
| 多因子 | `agent/src/skills/multi-factor/zoo_signal_engine.py` 提供 `ZooSignalEngine` | 仅组合已注册、同形状的个股面板因子 |
| API 模式 | `agent/src/api/*_routes.py` 由注册函数挂载；Pydantic 请求模型、认证依赖、并发上限 | 新增 `mainline_routes.py` 并遵循相同模式 |
| 前端 | 页面是 `frontend/src/pages/*.tsx`，路由在 `frontend/src/router.tsx`，API 在 `frontend/src/lib/api.ts` | 使用 `Mainline.tsx` 单入口页面，不建立虚构目录层级 |
| mandate | `agent/src/live/mandate/model.py` 是冻结 dataclass，只有静态 hard caps/universe/consent | 动态风控不得自动改写已承诺 mandate |
| kill switch | `agent/src/live/halt.py` 为文件哨兵，清除是特权操作 | 动态风控可触发 halt；恢复只能人工显式执行 |

## 必须在实现前再核验的事项

1. 上游基线之后 `registry.py` 是否扩展了 `Theme`、`Universe` 或自定义列规则。
2. 官方是否已有 PIT 概念板块成分数据源；没有则使用项目提供的本地 Parquet 契约。
3. 上游 API 注册入口和前端路由是否改名。
4. 数据许可是否允许存储/回放逐分钟资金流和板块成分。
5. 中国交易日历、ST/退市风险标记、复权口径是否由数据供应方稳定提供。
