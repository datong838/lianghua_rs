# learn_backtrader 使用说明（本机实测版）

> 面向：已有 backtrader 基础（见 01 篇），想用**真实全市场数据**做组合回测的人。
> 本文所有数字都是本机实跑出来的，**不是抄 README**。

---

## 1. 一分钟理解

| 维度 | 结论 |
| --- | --- |
| 它是什么 | 一个**教学仓库**：7 个 `Lesson*.py` 逐步升级的回测示例 + 一份 510 只股票 2 年的真实行情数据 |
| 核心价值 | **自带数据**。不用联网、不用 token，就能跑一个「多股票 + 月度调仓 + 权重配置」的完整组合回测 |
| 数据规模 | 25.6 万行日线 × 510 只 A 股（2019-01-02 ~ 2021-01-28）+ 25 期调仓清单 |
| 硬门槛 | **零**。但 Lesson2/Lesson3 要 tushare token（见 §5） |
| 版本 | 停更于 2021-10-21 |

**一句话**：它是「把 backtrader 从单标的演示推进到多标的组合回测」的过渡教材，数据是真的，代码是有点旧的（见 §7）。

---

## 2. 版本快照

| 项 | 值 |
| --- | --- |
| 仓库路径 | `/Users/ddt/work/projects/ai_agent/lianghua/clone/learn_backtrader` |
| Git commit | `de32a18`（2021-10-21） |
| 仓库体积 | 28 MB（其中 Data/ 约 20 MB） |
| 课程文件 | `Lesson1.py` ~ `Lesson7.py`，行数 148 / 259 / 293 / 571 / 277 / 525 / 699 |
| 许可 | 未明确声明（教学向仓库，自用无碍，分发前请自行确认） |

---

## 3. 环境准备

沿用 01 篇的量化 venv，无需额外安装：

```bash
VENV=/Users/ddt/work/projects/ai_agent/lianghua/.venv-quant
$VENV/bin/python -c "import backtrader, pandas; print(backtrader.__version__, pandas.__version__)"
# 实测输出：1.9.78.123 3.0.6
```

`Lesson1` 依赖：**只有 backtrader + pandas**（不含 matplotlib），但装了也不坏。

---

## 4. 操作指南：Lesson1 完整实测记录

### 4.1 数据体检（先确认数据还在）

```bash
cd /Users/ddt/work/projects/ai_agent/lianghua/clone/learn_backtrader
ls -la Data/
```

实测结果：

```
daily_price.csv   20,017,935 字节   255,971 行
trade_info.csv      104,672 字节     2,495 行
```

字段实测：

| 文件 | 列 | 规模 |
| --- | --- | --- |
| `daily_price.csv` | `datetime, sec_code, open, high, low, close, volume, openinterest` | 510 只股票，区间 2019-01-02 ~ 2021-01-28 |
| `trade_info.csv` | `trade_date, sec_code, weight` | 25 个调仓日，每行一只股票的目标权重 |

### 4.2 原样跑 → 崩

```bash
cd /Users/ddt/work/projects/ai_agent/lianghua/clone/learn_backtrader
$VENV/bin/python Lesson1.py
```

**实测报错**：

```
  File ".../learn_backtrader/Lesson1.py", line 28, in <module>
    data_.loc[:, ['open', 'high', 'low', 'close']] = data_.loc[:, ['open', ...]].fillna(method='pad')
TypeError: NDFrame.fillna() got an unexpected keyword argument 'method'
```

**根因**：pandas 3.x 已移除 `fillna(method=)` 参数（pandas 2.1 起弃用）。仓库代码写于 2021 年，当时 pandas 1.x 还在用这个写法。

### 4.3 只修 fillna → 跑通，但「空跑」

把 `.fillna(method='pad')` 改成 `.ffill()` 后重跑，退出码 0，看起来成功了：

```
All stock Done !
--------------- AnnualReturn -----------------
OrderedDict({2019: 0.0, 2020: 0.0, 2021: 0.0})
--------------- SharpeRatio -----------------
OrderedDict({'sharperatio': None})
```

**但这是假成功**——年化收益三个 0，夏普是 `None`。查日志发现 **`为调仓日` 打印 0 次、`BUY EXECUTED` 0 次**：策略从头到尾没下过一单。

**根因**（实测最小复现）：

```python
import pandas as pd, datetime
ts = pd.to_datetime(pd.Series(['2019-01-31'])).tolist()   # -> [Timestamp('2019-01-31 00:00:00')]
d  = datetime.date(2019,1,31)
d in ts              # -> False
ts[0] == d           # -> False   ← 根因
d.toordinal() in [t.toordinal() for t in ts]   # -> True
```

**根因**：`self.trade_dates` 是 **pandas Timestamp 列表**，而策略里 `dt = self.datas[0].datetime.date(0)` 是 **datetime.date**。`Timestamp == date` 恒为 `False`，所以 `if dt in self.trade_dates` 永远不成立。

这是最危险的一类 bug：**不报错、不崩、跑完给你一份全 0 的漂亮结果**。

### 4.4 只修 Timestamp → 命中调仓日，但仍然买不进

改成 `[t.date() for t in pd.to_datetime(...)]` 后，调仓日命中了 25 次，但 `long_list` 恒为 `[]`：

```
--------------2021-01-28 为调仓日----------
long_list []
sell_stock []
```

**根因**（实测最小复现）：

```python
t = pd.read_csv('.../trade_info.csv', parse_dates=['trade_date'])   # dtype: datetime64[us]
len(t.query("trade_date=='2019-01-31'"))    # -> 0   字符串比 datetime64 列，无效
len(t[t['trade_date'] == pd.Timestamp('2019-01-31')])   # -> 100  布尔掩码才对
```

**根因**：pandas 的 `query()` 在 datetime 列上用字符串字面量比较返回空；必须用 `pd.Timestamp` 对象或直接布尔掩码。

### 4.5 三处全修 → 真实回测出结果

最终最小修复（**只改 3 行**）：

| # | 原代码 | 修复 |
| --- | --- | --- |
| FIX1 | `.fillna(method='pad')` | `.ffill()` |
| FIX2 | `pd.to_datetime(...).tolist()` | `[t.date() for t in pd.to_datetime(...)]` |
| FIX3 | `self.buy_stock.query(f"trade_date=='{dt}'")` | `self.buy_stock[self.buy_stock['trade_date'] == pd.Timestamp(dt)]` |

**实测结果**（初始资金 1 亿、双边佣金 0.0003、滑点 0.005）：

```
调仓日命中:  25 次
BUY EXECUTED:  1450 笔
SELL EXECUTED: 1732 笔

AnnualReturn:  {2019: 0.20149883087079634,
                2020: 0.17617792937094046,
                2021: 0.015233522256291376}
SharpeRatio:  {'sharperatio': 1.4665104891001293}
DrawDown:     {'len': 136, 'drawdown': 8.48802078977608,
               'moneydown': 13307326.54,
               'max': {'len': 210, 'drawdown': 21.464557098846164, 'moneydown': 28918727.01}}
```

**怎么读这个结果**：

- 年化 2019 年 +20.15%、2020 年 +17.62%、2021 年（只有 1 个月）+1.52%
- 夏普 1.47 —— 风险调整后收益尚可
- 最大回撤 21.46%（持续 210 个交易日，约 1 年），最大回撤金额 2891 万
- **注意**：`set_slippage_perc(perc=0.005)` 是 0.5% 双边滑点，对 A 股偏保守（一般 0.1% 量级），这会让结果偏悲观。想看更接近真实的结果，把它调到 0.001 再跑。
- 跑一次约 **12~30 秒**（510 只股票全加载）。

### 4.6 可复制的最小修复脚本

```bash
cd /Users/ddt/work/projects/ai_agent/lianghua/clone/learn_backtrader
/usr/bin/python3 - <<'EOF'
s = open('Lesson1.py').read()
s = s.replace(".fillna(method='pad')", ".ffill()")
s = s.replace(
    "self.trade_dates = pd.to_datetime(self.buy_stock['trade_date'].unique()).tolist()",
    "self.trade_dates = [t.date() for t in pd.to_datetime(self.buy_stock['trade_date'].unique())]")
s = s.replace(
    'buy_stocks_data = self.buy_stock.query(f"trade_date==\'{dt}\'")',
    "buy_stocks_data = self.buy_stock[self.buy_stock['trade_date'] == pd.Timestamp(dt)]")
open('/tmp/lesson1_fixed.py', 'w').write(s)
EOF
$VENV/bin/python /tmp/lesson1_fixed.py
```

---

## 5. 各课程需要什么门槛

| 课程 | 行数 | 数据来源 | 门槛 | 结论 |
| --- | --- | --- | --- | --- |
| **Lesson1** | 148 | 本地 `Data/` | 无 | ✅ **唯一离线可跑的课**，见 §4 |
| **Lesson2** | 259 | `import tushare as ts` + 本地 df | **要 tushare token** | ❌ 需注册 tushare 拿积分 |
| **Lesson3** | 293 | `import tushare as ts` | **要 tushare token** | ❌ 同上 |
| Lesson4 | 571 | 以讲解为主 | 无 | 代码占比低，当教材读 |
| Lesson5 | 277 | 未验证 | 未验证 | 未实测 |
| Lesson6 | 525 | 含 `addstrategy(MyStrategy)` | 未验证 | 未实测 |
| Lesson7 | 699 | 讲 `plotinfo/plotlines/plot()` 可视化 | 需 matplotlib | 未实测 |

> 「未验证」= 我只读了代码没实跑。跑之前建议先按 §4 的修法处理同类问题（pandas 3.x 兼容性）。

**结论**：这个仓库的数据资产（510 只股票真实日线）比代码本身值钱。代码当作「组合回测怎么写」的范文读，别指望直接跑。

---

## 6. 排障清单

| 现象 | 根因 | 修法 |
| --- | --- | --- |
| `TypeError: NDFrame.fillna() got an unexpected keyword argument 'method'` | pandas 3.0 移除 `method=` | 改 `.ffill()` |
| `AttributeError: 'DatetimeArray' object has no attribute 'dt'` | `.unique()` 返回的已是 DatetimeArray，没有 `.dt` | 用 `[t.date() for t in ...]` 列表推导 |
| 跑完了但年化全 0、夏普 None | `Timestamp` vs `date` 比较恒 False，调仓日从未命中 | 见 FIX2 |
| 调仓日命中但 `long_list` 恒空 | `query()` 字符串比 datetime64 列无效 | 见 FIX3 |
| 想画图缺模块 | `cerebro.plot()` 需要 matplotlib | `pip install matplotlib` |
| 相对路径找不到 `Data/daily_price.csv` | cwd 必须在 `learn_backtrader/` 下 | `cd` 到仓库根再跑 |

---

## 7. 文档坑清单（README 与实际不一致）

| 出处 | 实际 | 证据 |
| --- | --- | --- |
| README 未提 pandas 版本要求 | 代码按 pandas 1.x 写，pandas 3.x 下 Lesson1 **直接崩** | 见 §4.2 实测报错 |
| README 未提数据字段/规模 | 25.6 万行 × 510 只 × 25 期调仓 | 见 §4.1 实测 |
| 未说明 Lesson2/3 需 tushare token | `import tushare as ts` 硬依赖，无 token 一跑就 ImportError | Lesson2.py:11、Lesson3.py:19 |
| Lesson1 结果未标注 | 原样代码跑出的是**全 0 空跑**，不是真实策略 | 见 §4.3 实测 |

---

## 8. 关键 API（Lesson1 里值得抄的写法）

| 用途 | 写法 |
| --- | --- |
| 多标的加载 | `cerebro.adddata(datafeed, name=stock)` + `self.getdatabyname(stock)` 反查 |
| 按权重调仓 | `self.order_target_percent(data, target=w * 0.95)`（0.95 留 5% 现金防保证金不足） |
| 取消未成交单 | `self.cancel(od)` + 维护 `self.order_list` |
| 日期对齐（关键） | 先造全交易日索引 `pd.DataFrame(daily_price['datetime'].unique(), columns=['datetime'])`，再 `merge(how='left')`，缺失价用 `ffill()` 填、量填 0 |
| 绩效三件套 | `bt.analyzers.TimeReturn / AnnualReturn / SharpeRatio / DrawDown` |

**「日期对齐 + 缺失填充」是这课最有价值的部分**——它解决了多标的回测最常见的「不同股票上市时间/停牌导致 bar 数不一致」问题。这段代码值得直接抄进你自己的策略里。

---

## 9. 上手路径建议

1. 先跑 §4.6 的修复脚本，拿到 §4.5 那组真实数字，建立「组合回测输出长什么样」的直觉。
2. 读 Lesson1 的 `__init__`/`next`，重点看月度调仓的「多退少补」逻辑。
3. 想换自己的数据：把 `Data/daily_price.csv` 换成 akshare 拉取的真实日线即可，其余代码不用动。
4. 进阶：Lesson2/3 若想跑，注册 tushare（需积分）拿 token，或直接改用 `04_ai_quant_trade` 篇里的 akshare 免费数据源（无需 token）。
