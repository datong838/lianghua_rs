# lianghua_rs · 量化交易资料与代码总库

> 目的：把量化交易相关的**代码仓库 + 体系文档**集中存放，避免本地沙箱 `/tmp` 被清理后反复解压。
> 下次使用：`git pull` 即可拿全，无需再解压 zip。

**定位结论**（来自体系文档）：主战场 = 美股中概股短线；主线资产 = **PanWatch（踢球）+ backtrader（裁判）**；QUANTAXIS 冻结储备；OpenStock / learn_backtrader 建议清退；Vibe-Trading 为额外发现项目。

## 目录结构

```
lianghua_rs/
├── docs/               # 11 份体系文档（决策/纪律核心，先看这里）
├── panwatch/           # 主线资产：盯盘侠（FastAPI 模块化单体）
├── clone_src/          # 量化库源码集
│   ├── backtrader/     #   裁判：回测/绩效核对（主线保留）
│   ├── QUANTAXIS/      #   冻结储备（v2.1 Rust 核心）
│   ├── ai_quant_trade/ #   知识库 + AI 量化示例(rl/llm/alpha)
│   ├── learn_backtrader/#  中文 7 课入门教材
│   ├── OpenStock/      #   建议清退（前端 TS）
│   └── Vibe-Trading/   #   额外发现：AI 智能体交易项目（含 90+ skills）
└── .gitignore
```

## docs/ 体系文档（阅读顺序）

| 编号 | 文档 | 角色 |
|---|---|---|
| 00 | 量化体系总纲与文档索引 | **总入口**，9 条最终结论 + 执行清单 |
| 01 | 交易操作系统_三条铁律 | **标尺**：不靠预测、极高盈亏比、极小仓位一致性 |
| 02 | 现有系统体检_对照三条铁律 | 用标尺量 PanWatch，定位三处偏差 |
| 03 | 短线交易自学与上线通行证 | 论证+自学+考试+通行证（D1~D12 大纲） |
| 04 | 量化资产商业链路分析与去留决策 | 六资产商业链路、去留、协议红线 |
| 05 | 资产盘点与投入决策_商业视角 | 价值/成本四象限 |
| 06 | 决策层可迁移思想_来自reason-decide | 8 条决策组织方式素材库 |
| 07 | 纪律册与上线门禁 | **活文档**：DA-00~25、三道门禁、预注册声明 |
| 08 | 外部素材评审_三篇实战体系 | 原则金子/参数沙子；固定止盈代码级实证 |
| 09 | 外部能力补强评估_Easel与全链路 | 中文信息广度/事件日历/复盘呈现 |

## panwatch/ 关键路径（决策链）

- `src/modules/strategy/strategy_engine.py` — 策略引擎
- `src/modules/strategy/backtest/engine.py`、`cost_model.py`、`metrics.py` — 回测/成本/绩效
- `src/modules/strategy/entry_candidates.py`、`factor_calibration.py`、`factor_weights.py`、`intraday_event_gate.py` — 入场/因子/盘中事件闸门
- `src/modules/paper_trading/paper_trading_engine.py` — 模拟盘（"按跳空定仓位"改造点）
- `src/modules/research/signals/signal_pack.py`、`signal_explain.py` — 可解释信号
- `src/ARCHITECTURE.md` — 模块化单体架构与依赖方向规则
- `packages/`: marketdata / pan-agent-runtime / pan-agent-tool-research / pan-agent-token-meter

## 入库说明

- 已排除：`.venv` / `.git` / `node_modules` / `__pycache__` / `__MACOSX`（体积大头与垃圾，见 `.gitignore`）
- Vibe-Trading 的 `agent/tests`（约 920 文件）暂未入库，需要时再 `git add clone_src/Vibe-Trading/agent/tests`
- 大目录 `git add` 易超时卡死并留 `.git/index.lock`，务必**按子目录分块 add**；卡死先 `rm -f .git/index.lock`
