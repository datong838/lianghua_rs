# lianghua_rs · 量化交易资料总库

> 本仓库是量化交易研究与开发的**资料总库**，目的是把两批大体积资料（约45M、2600个文件）固化在 GitHub 上，避免每次在新会话里反复解压 zip。
> 下次使用：`git clone https://github.com/datong838/lianghua_rs.git` 或 `git pull`，秒级就位。

## 目录索引

```
lianghua_rs/
├── docs/              # 11份体系文档（决策纪律、三条铁律、门禁、商业决策）—— 研究的"标尺"
├── panwatch/          # 主线资产：PanWatch 盯盘侠（FastAPI 模块化单体）
├── clone_src/         # 量化库源码集（裁判 + 储备 + 参考）
│   ├── backtrader/    #   ✅ 裁判：回测/绩效核对（主线保留）
│   ├── QUANTAXIS/     #   ❄️ 冻结储备（v2.1 Rust核心）
│   ├── OpenStock/     #   🗑️ 建议清退（存档备查）
│   ├── Vibe-Trading/  #   ⚠️ 额外发现：含90+ skills、qlib191/gtja191因子库
│   ├── ai_quant_trade/#   AI量化示例（rl/llm/alpha知识库）
│   └── learn_backtrader/ # 中文7课入门
└── README.md
```

## docs 体系文档（阅读顺序）

| 编号 | 文档 | 角色 |
|---|---|---|
| 00 | 量化体系总纲与文档索引 | **总入口**：9条结论 + 执行清单 |
| 01 | 交易操作系统_三条铁律 | **标尺**：不靠预测、极高盈亏比、极小仓位一致性 |
| 02 | 现有系统体检_对照三条铁律 | 用标尺量PanWatch，定位三处偏差 |
| 03 | 短线交易自学与上线通行证 | D1~D12大纲 + 通行证 |
| 04/05 | 商业链路分析 / 资产盘点决策 | 六资产去留、价值成本四象限 |
| 06 | 决策层可迁移思想 | 8条决策组织方式素材 |
| 07 | 纪律册与上线门禁 | **活文档**：DA-00~25、三道门禁 |
| 08 | 外部素材评审 | 原则金子/参数沙子、固定止盈实证 |
| 09 | 外部能力补强评估 | 中文信息广度/事件日历/复盘呈现 |

## PanWatch 决策链关键路径（研究重点）

```
panwatch/src/modules/
├── strategy/
│   ├── strategy_engine.py        # 策略引擎（核心）
│   ├── backtest/engine.py        # 回测
│   ├── backtest/cost_model.py    # 成本模型（待改：美股口径）
│   ├── entry_candidates.py       # 入场候选
│   ├── factor_calibration.py     # 因子校准
│   ├── factor_weights.py         # 因子权重
│   └── intraday_event_gate.py    # 盘中事件闸门
├── paper_trading/paper_trading_engine.py  # 模拟盘（待改：按跳空定仓位）
├── research/signals/signal_pack.py        # 信号包
├── market/ portfolio/ automation/ ...
├── platform/   # marketdata/ai/events/scheduling/... 技术平台
└── ../ARCHITECTURE.md   # 架构：模块化单体 + 依赖方向规则
packages/  # marketdata / pan-agent-runtime / pan-agent-tool-research / pan-agent-token-meter
```

## 核心结论速查

- **主战场**：美股中概股短线（~20只 + 流动性下限）；A股只做十五五龙头
- **主线资产**：PanWatch（踢球）+ backtrader（裁判）
- **待办优先**：dead man's switch、美股口径成本模型、按跳空定仓位、预注册冻结
- **机制**：三条铁律、DA纪律册、三道门禁(Gate 0/1/2)、变更三闸门、固定止盈维持现状

## 说明

- 已排除：`.venv/`(2438)、`.git/`(嵌套)、`node_modules/`、`__pycache__/`、`__MACOSX/` —— 这些是依赖和缓存，克隆后按需重建即可，不入库。
- 入库：2600个文件（纯业务代码 + 文档 + 配置），全部为源码与文档，无密钥。
- 提交方式为 GitHub Git Data API 分批导入（沙箱出口会剥离 git 协议的 Authorization 头，故 `git push` 不可用，改用 API 通道）。
