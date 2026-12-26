# ai_quant_trade 使用说明（本机实测版）

> 面向：想**用免费数据直接跑真实回测**、并且想顺手补齐量化知识体系的人。
> 它是四个仓库里**文档最全、数据门槛最低**的一个（AKShare 免费取数，不需 token）。
> 结论先行：**上手最容易，代码质量一般，当"范文 + 知识库"用最划算。**

---

## 1. 一分钟理解

| 维度 | 结论 |
| --- | --- |
| 它是什么 | 一个「知识库 + 示例集 + 自研算法库」的大杂烩仓库，不是单一框架 |
| 结构 | 9 个 `egs_*` 独立示例子系统 + `quant_brain` 自研算法库 + `ai_notes` 知识笔记 + `docs` mkdocs 站点 |
| 取数门槛 | **AKShare 免费，无需 token**（`egs_data/股票/akshare`） |
| 回测示例 | `egs_trade/vanilla/double_ma`（双均线，配置驱动，一条命令跑） |
| 仓库体积 | **189 MB**（四个里最大，主要是知识库资源） |
| 更新 | 2026-09-23（四个里最新） |

---

## 2. 版本快照

| 项 | 值 |
| --- | --- |
| 仓库路径 | `/Users/ddt/work/projects/ai_agent/lianghua/clone/ai_quant_trade` |
| Git commit | `b1ff20d`（2026-09-23，提交信息「更新优秀资源」） |
| 仓库体积 | 189 MB |
| 根目录文件 | `README.md` / `README_EN.md` / `mkdocs.yml` / `requirements.txt` / `update_log.md` / `LICENSE` |
| 许可 | Apache License 2.0 |

---

## 3. 九个 egs_* 子系统速览

| 目录 | 定位（读各自 README 得出） | 取数门槛 |
| --- | --- | --- |
| `egs_trade` | **交易回测**，内含 `vanilla/double_ma` 双均线示例 | tushare（需 token）或改 AKShare |
| `egs_data` | 数据采集，**`股票/akshare` 是重点** | ❌ 免费无需 token |
| `egs_alpha` | 因子/选股相关 | 未实测 |
| `egs_llm` | LLM + 金融，`a01_unsloth_stock_forcaster`（下载模型 → 数据 → 训练 → 测试） | 需 GPU / 显存，未实测 |
| `egs_fin_nlp` | 金融 NLP | 未实测 |
| `egs_skill` | Agent 化能力，如 `broker-research-analyst` 券商研报分析 | 需 LLM API key |
| `egs_online_platform` | 在线平台 | 未实测 |
| `egs_aide` / `egs_courses` | 辅助 / 课程 | 未实测 |
| `quant_brain` | **自研算法库**：`back_test` / `data_io` / `portfolio` / `rl` / `rules` | 随调用方 |

> 「未实测」= 我只读了代码与 README，没有实际执行。别指望照着 README 一次跑通——先跑通 §4 的双均线示例，再往上加。

---

## 4. 操作指南：跑通双均线回测（最推荐上手路径）

### 4.1 它长什么样

```
egs_trade/vanilla/double_ma/
├── back_tester.py          # 主程序：取数 → 回测 → 算风险指标 → 画图
├── run.sh                  # 一行命令启动
├── conf/double_ma.yaml     # 全部参数配置（数据源/标的/时间/资金/均线/费率）
└── 文档教程/README.md       # 中文教程 + 结果图
```

### 4.2 启动命令

```bash
cd /Users/ddt/work/projects/ai_agent/lianghua/clone/ai_quant_trade/egs_trade/vanilla/double_ma

# run.sh 的内容（就一行）：
python back_tester.py --debug_off --config conf/double_ma.yaml
```

### 4.3 配置文件（`conf/double_ma.yaml`，关键字段）

| 分组 | 字段 | 值 | 说明 |
| --- | --- | --- | --- |
| data | `data_source` | `tushare` | 注释写着「todo: add more options」，**换数据源得改代码** |
| data | `stock_lst` | `['000001.SZ', '600000.SH']` | 平安银行 + 浦发银行 |
| data | `start_time` / `end_time` | `2018-01-01` / `2019-12-30` | 2 年日线 |
| data | `benchmark` | `'None'` | **tushare 免费额度拿不到基准指数** |
| test | `capital` | `100000` | 初始资金 10 万 |
| test | `ma_short` / `ma_long` | `10` / `20` | 短线/长线均线 |
| test | `base_rate` | `0.04` | 无风险利率 |
| order_cost | `close_tax` | `0.001` | 卖出印花税 |
| order_cost | `open/close_commission` | `0.0003` | 买卖佣金 |
| order_cost | `trade_lim` | `100` | A 股 100 股整手 |

### 4.4 依赖是什么

`back_tester.py` 的 import 暴露了它的真实依赖（不是单纯调 backtrader）：

```python
from quant_brain.back_test.account_info import Account          # 自研账户
from quant_brain.rules.timing_ctrl.moving_average import double_ma_timing
from quant_brain.portfolio.capital_allocation import equal_allocation
from quant_brain.data_io.api_tushare_data import TuShareData    # ← tushare 取数
from quant_brain.back_test.risk_indicator import cal_risk_indicator
from tools.plots.trades_on_k_line import ...                    # 画图
from tools.file_io.config import override_config
```

**结论**：它用的是**自研的 `quant_brain` 回测引擎**，不是 backtrader、不是 QUANTAXIS。好处是中文可读、结构清晰；坏处是生态小、出问题只能自己读源码。

### 4.5 README 宣称的结果（**未实测复现**）

| 指标 | README 值 |
| --- | --- |
| total_returns | 0.097863 |
| annal_returns | 0.051365 |
| sharp_ratio | 0.026636 |
| max_withdraw | -0.152564 |
| sortino_ratio | 0.088889 |
| win_rate | 0.051365 |
| profit_loss_ratio | 0.776881 |
| max_con_losses | 9813.072 |

> ⚠️ **这三个数字自相矛盾，别信**：`win_rate`(胜率) 和 `annal_returns`(年化收益) 是**同一个数 0.051365**，而夏普 0.0266 对上 5.1% 的年化也明显偏低。八成是粘贴表格时串列了。
> 想拿到真实结果，只能自己跑。**跑之前先解决 §5 的 token 问题。**

### 4.6 免费数据路线（**无 token 首选**）

`egs_data/股票/akshare` 是这份仓库里最实用的一块：

```bash
VENV=/Users/ddt/work/projects/ai_agent/lianghua/.venv-quant
$VENV/bin/pip install -i https://pypi.tuna.tsinghua.edu.cn/simple \
    "akshare==1.18.64" "pandas==2.3.3"
```

需求文件原文：`akshare==1.18.64` / `pandas==2.3.3`（版本锁死。注意本机量化 venv 是 pandas 3.0.6，**要装 2.3.3 需另建环境**）。

`akshare_demo.py` 覆盖的取数场景（读代码得出）：

| 场景 | 接口 |
| --- | --- |
| A 股实时行情 | `ak.stock_zh_a_spot_em()`（东方财富） |
| 历史日线 | 见 demo 内其它函数 |
| 指数 / 期货 / 期权 / 基金 / 外汇 / 债券 / 宏观 / 北向资金 / 财报 / ETF / 港股 / 美股 | 全部覆盖 |

README 里也点明了 AKShare 的优缺点（原文要点）：

- ✅ **完全免费、无需注册**；数据覆盖面是免费库里最全的；接口丰富、持续维护
- ⚠️ 基于**爬虫**获取，调用频率不宜高，否则可能封 IP；数据质量依赖源站，可能有缺失或延迟；源站改版可能导致接口失效

**实践建议**：把 AKShare 抓到的真实日线写成 CSV，喂给 `egs_trade` 的回测——这样既免费、又避开了 tushare token 的墙。

---

## 5. 数据源选择矩阵

| 路线 | 需要 token | 操作 |
| --- | --- | --- |
| 直接跑 `double_ma` | ✅ tushare | `python back_tester.py --debug_off --config conf/double_ma.yaml` |
| AKShare 取数 + 落 CSV + 回测 | ❌ 不要 | 改 `quant_brain/data_io` 的读数实现，或写适配层 |
| backtrader 直接读 CSV | ❌ 不要 | 见 01 篇：`bt.feeds.GenericCSVData` |

**最省事的真实数据路线**：AKShare 抓 A 股日线 → 存 `Data/*.csv` → 01 篇的 backtrader 直接读。全程零门槛，数据是真的。

---

## 6. 知识库地图（`ai_notes` / `a_全网优秀资源`）

| 目录 | 内容 | 建议 |
| --- | --- | --- |
| `ai_notes/01_资源` | 资源索引 | 找工具/数据源时先看 |
| `ai_notes/02_理论` | 量化理论笔记 | 打基础 |
| `ai_notes/03_论文` | 论文 | 进阶 |
| `ai_notes/10_坑点汇总` | **踩坑清单** | ⭐ 最值得先读，能省你几十小时 |
| `docs/` | mkdocs 站点（含 `01_环境配置`、`02_常见问题`） | 环境问题时先看 |
| `a_全网优秀资源` | 全网资源汇编 | 当索引用 |

`10_坑点汇总` 是这类仓库里最值钱的部分——**别人的踩坑记录直接对应你未来的 bug**。建议用它配合本文 §7 的清单一起看。

---

## 7. 排障清单

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `ModuleNotFoundError: No module named 'quant_brain'` | 在仓库根目录跑了 `double_ma`，但 `quant_brain` 在仓库根 | `cd` 到 `ai_quant_trade/` 再跑，或 `export PYTHONPATH=.` |
| tushare 取数报 token 无效 | `conf/double_ma.yaml` 的 `data_source: tushare` | 改 AKShare 路线（§4.6） |
| `benchmark` 拿不到 | tushare 免费额度不含基准指数 | yaml 里 `benchmark: 'None'` 已是默认配置，别改成 `000001.XSHG` |
| `ModuleNotFoundError: ak` | 没装 akshare | §4.6 装 `akshare==1.18.64`，注意要 pandas 2.3.3 |
| 结果与 README 对不上 | README 表格数字自相矛盾（§4.5） | 以自己跑出的为准 |
| 想跑 `egs_llm` 的程序 | 需要 GPU/显存，且依赖 unsloth 全家桶 | 硬件不够就先跳过 |
| AKShare 接口失效 | 源站改版 | 换接口或降频率，见 README 缺点说明 |

---

## 8. 文档坑

| 出处 | 实际 | 证据 |
| --- | --- | --- |
| README 结果表把 `win_rate` 和 `annal_returns` 写成同一个数 0.051365 | 数据串列，不可用 | `egs_trade/vanilla/double_ma/README.md` 表格 |
| README 未说明 `data_source` 目前只支持 tushare | yaml 里明写 `# todo: add more options` | `conf/double_ma.yaml` |
| 未说明 `run.sh` 的依赖路径 | 实际依赖 `quant_brain/` 和 `tools/`，须在仓库根执行 | `back_tester.py` 的 import |
| 未说明 AKShare 需要 pandas 2.3.3（而本机 venv 是 3.0.6） | requirements 锁死版本 | `egs_data/股票/akshare/requirements.txt` |
| 9 个 `egs_*` 未逐个说明如何跑 | 只有 `egs_trade` 有完整 run 示例，其余未实测 | 目录内 README 参差 |

---

## 9. 上手路径建议

**第 1 天 — 零门槛建立手感**
1. 跑 01 篇的 backtrader 冒烟脚本（自带 CSV，10 分钟）。
2. 用 AKShare 抓 1 只 A 股 2023~2025 真实日线存 CSV，喂给 backtrader 跑双均线。**这一步同时解决了「数据从哪来」和「回测怎么跑」两个问题。**

**第 2 天 — 读工程实现**
3. 读 `egs_trade/vanilla/double_ma/back_tester.py`，看它怎么组织「取数→回测→风险指标→画图」，把这套结构抄进你自己的项目。
4. 把 AKShare 数据接进去，替换掉 tushare，跑出你自己的真实结果。

**第 3 天 — 补理论**
5. 读 `ai_notes/10_坑点汇总`，对照自己的代码找隐患。
6. 读 `egs_trade/vanilla/double_ma/文档教程/README.md` + 结果图，理解「一个完整回测报告应该长什么样」。

**第 4 天+ — 按需展开**
7. 想做多标的组合 → 抄 02 篇 learn_backtrader 的 Date/daily_price 日期对齐写法。
8. 想做实盘 → 看 QUANTAXIS 的 QIFI 协议（03 篇），它和这里的 `quant_brain.back_test.account_info.Account` 思路相通。
9. 想上 LLM 投研 → 看 `egs_llm/a01_unsloth_stock_forcaster` 的流程，但没有 GPU 建议先跳过。

---

## 10. 四仓库横向对比（附本文位置）

| 仓库 | 定位 | 上手难度 | 真实数据 | 本文 |
| --- | --- | --- | --- | --- |
| **backtrader** | 回测引擎（纯） | ⭐ 易 | 自带 CSV，可换真实数据 | [01 篇](./01_backtrader_使用说明.md) |
| **learn_backtrader** | 教学 + 510 只股票真实数据 | ⭐⭐ 中 | ✅ 自带 2019-2021 全市场日线 | [02 篇](./02_learn_backtrader_使用说明.md) |
| **QUANTAXIS** | 全链路量化平台 | ⭐⭐⭐⭐⭐ 难 | tushare + MongoDB | [03 篇](./03_QUANTAXIS_使用说明.md) |
| **ai_quant_trade** | 示例集 + 知识库 + 自研引擎 | ⭐⭐ 较易 | AKShare 免费 | [04 篇](./04_ai_quant_trade_使用说明.md) |

**推荐组合**：用 **ai_quant_trade 的 AKShare 取真实数据** → 喂给 **backtrader 跑回测**（或 learn_backtrader 的多标的组合策略）；等确实需要落库/Web/实盘了，再上 QUANTAXIS。
