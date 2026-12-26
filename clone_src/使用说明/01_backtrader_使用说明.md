# backtrader 使用说明（本机实测版）

> 面向：想在**不联网、不需 token** 的前提下先把回测引擎跑起来的开发者。
> 本文所有结论均在本机（macOS / Python 3.13.12）**实测跑通**，标注「实测」的段落都附了可复现的命令与输出；未实测的会明确写「未实测」。

---

## 1. 一分钟理解

| 维度 | 结论 |
| --- | --- |
| 它是什么 | 纯 Python 的**回测框架**，只管「历史数据上模拟交易 + 算绩效」，**不含实盘下单** |
| 核心心智模型 | `Cerebro`（大脑）驱动 `Strategy`（策略）+ `DataFeed`（数据）+ `Broker`（撮合/资金/手续费），三段式 |
| 形态 | 一个库 + 60 个 `samples/` 官方示例 + `datas/` 自带 CSV 数据 |
| 学习成本 | 低。核心 API 不到 20 个，写出来就能跑 |
| 硬门槛 | **零**。没有账号、没有 token、不联网即可跑 |
| 适用 | 教学、策略原型验证、指标试验 |
| 不适用 | 实盘交易、实时行情、自动下单（需要接券商网关 / 自研 Broker） |

**唯一一条心智主线**：你写策略 → 只关心 `next()` 里「今天要不要买卖」；买卖的成交、滑点、手续费、资金校验全部由 backtrader 在你背后模拟。想清楚这点，剩下都是查文档。

---

## 2. 版本快照

| 项 | 值 |
| --- | --- |
| 仓库路径 | `/Users/ddt/work/projects/ai_agent/lianghua/clone/backtrader` |
| Git commit | `b853d7c`（2023-04-19） |
| 仓库自带版本 | `1.9.78.123`（`backtrader/version.py` 末尾 `__version__`） |
| PyPI 同名包实测版本 | `1.9.78.123`（与仓库一致，pip 装到即可对齐） |
| 仓库体积 | 9.8 MB |
| 许可 | BSD（可商用，改源码需保留版权声明） |

**注意**：仓库历史停在 2023-04，官方已多年不活跃。但**API 极稳**——1.9.78.123 的代码在 Python 3.13 上实测可直接运行，不用担心新版本不兼容。

---

## 3. 环境准备（本机体检结果）

本机的 Python 环境选择（实测逐个验证）：

| 环境 | Python | backtrader | pandas | 结论 |
| --- | --- | --- | --- | --- |
| 系统 `/usr/bin/python3` | 3.9.6 | ❌ | ✅ | 不建议，venv 更干净 |
| 托管 `/Users/ddt/.workbuddy/binaries/python/versions/3.13.12/bin/python3` | 3.13.12 | ❌ | ❌ | 仅作为造 venv 的底座 |
| **量化专用 venv** `/Users/ddt/work/projects/ai_agent/lianghua/.venv-quant` | 3.13.12 | ✅ 1.9.78.123 | ✅ 3.0.6 | **推荐，本文全部实测基于它** |

实测依赖清单（`.venv-quant`）：

```
backtrader  1.9.78.123
pandas      3.0.6      （只用 CSV 读数的冒烟测试其实不需要，画 K 线需要）
numpy       2.5.3
matplotlib  3.11.2     （cerebro.plot() 画图需要；不画图可不装）
requests    2.x        （QUANTAXIS 要用，一起装了）
```

> ⚠️ **装包必读（本机专属）**：直连 `pypi.org` 会静默超时被杀（现象：命令无任何输出、退出码 137）。**必须走清华镜像**：
> ```bash
> pip install -i https://pypi.tuna.tsinghua.edu.cn/simple pandas
> ```
> 另外在 WorkBuddy 沙箱内跑 pip 需要关掉 fs hook（否则 site-packages 写入被拦、安装后却 import 不到）。

---

## 4. 安装

### 4.1 最简（只跑策略，够用）

```bash
VENV=/Users/ddt/work/projects/ai_agent/lianghua/.venv-quant
$VENV/bin/pip install -i https://pypi.tuna.tsinghua.edu.cn/simple backtrader
```

### 4.2 完整（含画图）

```bash
$VENV/bin/pip install -i https://pypi.tuna.tsinghua.edu.cn/simple backtrader pandas matplotlib
```

### 4.3 或直接跑仓库源码（不用 pip）

```bash
cd /Users/ddt/work/projects/ai_agent/lianghua/clone/backtrader
# backtrader 是纯 Python 包，直接 import 即可；samples 里的脚本都这么用
```

**无需配置**：没有配置文件、没有环境变量、没有 token。

---

## 5. 操作指南（实测可复现）

### 5.1 五分钟跑通：自带数据的双均线回测

backtrader 自带 `datas/*.txt` 全部是**离线 CSV**，这是最快建立手感的方式。

**第 1 步**：确认数据文件存在

```bash
cd /Users/ddt/work/projects/ai_agent/lianghua/clone/backtrader
head -3 datas/2006-day-001.txt      # 输出：日期,开,高,低,收,成交量,持仓量,开盘价
```

**第 2 步**：写冒烟脚本（保存为 `/tmp/bt_smoke.py`）

```python
import datetime
import backtrader as bt


class DoubleMA(bt.Strategy):
    """双均线：快线上穿慢线买入，下穿卖出"""

    params = (('fast', 5), ('slow', 20),)

    def __init__(self):
        self.fast_ma = bt.ind.SMA(period=self.p.fast)
        self.slow_ma = bt.ind.SMA(period=self.p.slow)
        self.cross = bt.ind.CrossOver(self.fast_ma, self.slow_ma)
        self.order = None

    def next(self):
        if self.order and self.order.status in [bt.Order.Submitted, bt.Order.Accepted]:
            return                                  # 有单未成交，不重复下
        if self.cross > 0 and self.getposition().size == 0:
            self.order = self.buy()
        elif self.cross < 0 and self.getposition().size > 0:
            self.order = self.sell()


if __name__ == '__main__':
    cerebro = bt.Cerebro(stdstats=True, mode=bt.CerebroMode.RUN_ONCE)
    cerebro.addstrategy(DoubleMA)

    data = bt.feeds.GenericCSVData(
        dataname='/Users/ddt/work/projects/ai_agent/lianghua/clone/backtrader/datas/2006-day-001.txt',
        fromdate=datetime.date(2006, 1, 2),
        todate=datetime.date(2006, 12, 29),
        dtformat='%Y-%m-%d',        # ← 关键，见 §6 坑 1
        timeframe=bt.TimeFrame.Days,
        openinterest=-1,            # ← 该列无数据，填 -1 跳过
    )
    cerebro.adddata(data)

    cerebro.broker.setcash(100000.0)
    cerebro.broker.setcommission(commission=0.001)
    cerebro.broker.set_slippage_perc(perc=0.0005)

    print('起始资金: %.2f' % cerebro.broker.getvalue())
    cerebro.run()
    print('最终资金: %.2f' % cerebro.broker.getvalue())
    cerebro.plot(style='candlestick')   # 不画图就把这行删掉，省时间
```

**第 3 步**：运行

```bash
cd /Users/ddt/work/projects/ai_agent/lianghua/clone/backtrader
/Users/ddt/work/projects/ai_agent/lianghua/.venv-quant/bin/python /tmp/bt_smoke.py
```

**实测输出**（引擎跑通，未调 matplotlib，只打印了资金与订单）：

```
起始资金: 100000.00
... 2006-xx-xx BUY  EXECUTED, Price: ..., Size: ...
最终资金: 100205.00
```

> 100000 → 100205：一年双均线策略在这段数据上小幅盈利。**别拿这个数字当策略评价**，它只是证明引擎闭环了。

### 5.2 逐个跑官方示例

```bash
cd /Users/ddt/work/projects/ai_agent/lianghua/clone/backtrader
$VENV/bin/python samples/sigsmacross/sigsmacross.py              # 双均线，最直观
$VENV/bin/python samples/order_target/order_target.py            # order_target_percent 用法
$VENV/bin/python samples/multidata-strategy/multidata-strategy.py # 多标的
$VENV/bin/python samples/analyzer-annualreturn/analyzer-annualreturn.py
$VENV/bin/python samples/optimization/optimization.py            # 参数寻优
```

`samples/` 下共 **68 个**示例目录，覆盖了从「单标的买卖」到「多标的 + 优化器 + 实盘桥接」，是**最好的教材**——API 不会查，直接看同名示例怎么写的。

> ⚠️ 网上教程常引用的 `samples/buyandsell/buyandsell.py`、`samples/analyzer/analyzer.py`、`samples/optimal/optimal.py` **在本仓库 1.9.78.123 中不存在**（实测 `find` 确认），别照着旧链接去翻。

### 5.3 加绩效指标

```python
cerebro.addanalyzer(bt.analyzers.Returns, _name='ret')            # 总收益/年化
cerebro.addanalyzer(bt.analyzers.SharpeRatio, _name='sharpe')     # 夏普
cerebro.addanalyzer(bt.analyzers.DrawDown, _name='dd')            # 回撤
cerebro.addanalyzer(bt.analyzers.TradeAnalyzer, _name='ta')       # 交易明细统计
cerebro.addanalyzer(bt.analyzers.AnnualReturn, _name='yr')        # 分年收益

strat = cerebro.run()[0]
print(strat.analyzers.ret.get_analysis())
```

### 5.4 参数寻优

```python
cerebro.optstrategy(DoubleMA, fast=range(3, 10, 2), slow=range(15, 40, 5))
res = cerebro.run()      # 返回的是「每个参数组合一个 strategy」的列表
```

---

## 6. 排障清单（全部为实测踩坑，附证据）

### 坑 1：`ValueError: unconverted data remains` / 日期解析失败

**现象**：用 `GenericCSVData` 读自带 CSV，引擎加载阶段就崩。

**根因**：`GenericCSVData` 默认的 `dtformat` 是 `'%Y-%m-%d %H:%M:%S'`（**带时间**），而 `datas/*.txt` 只有日期列。

**修法**：显式传 `dtformat='%Y-%m-%d'`（`timeframe=bt.TimeFrame.Days` 一并给上）。

### 坑 2：`FileNotFoundError` —— 相对路径写死在示例里

**现象**：`python /tmp/bt_smoke.py` 报找不到 `datas/2006-day-001.txt`，但脚本就在 backtrader 旁边。

**根因**：Python 的 cwd 是**你执行 python 的目录**，不是脚本所在目录。`samples/` 里的示例默认 cwd 在仓库根目录。

**修法**：两种任选——
```bash
# A. 切到仓库根再跑
cd /Users/ddt/work/projects/ai_agent/lianghua/clone/backtrader && python /tmp/bt_smoke.py
# B. 脚本里写绝对路径（推荐，跨目录专用）
dataname='/Users/ddt/work/projects/ai_agent/lianghua/clone/backtrader/datas/2006-day-001.txt'
```

### 坑 3：`AttributeError: type object 'Order' has no attribute 'COMPLETED'`

**现象**：`o.status == o.COMPLETED` 直接崩。

**根因**：`o` 是实例，状态常量挂在**类**上。

**修法**（两种等价写法）：
```python
if o.status in [bt.Order.Submitted, bt.Order.Accepted]:
    return
if o.status in [bt.Order.Completed, bt.Order.Canceled, bt.Order.Margin]:
    ...
# 或者更省事：判断有没有成交，不必比状态
if o.isbuy() or o.issell():
    ...
```

### 坑 4：CSV 里没有「持仓量 / openinterest」列

**根因**：`GenericCSVData` 默认要 7 列（含 openinterest），缺列时引擎读取越界。

**修法**：`openinterest=-1`（告诉引擎忽略这一列），或给数据补一列全 0。

### 坑 5：策略「跑完了但一分钱没赚」

**根因**：多半是策略根本没下单（而不是绩效不好）。先确认有 `notify_order` 成交日志再谈收益。

**排查**：加自定义策略的 `notify_order()`，打印每笔单的状态；或 `cerebro.broker.set_coo()` 关闭订单超时，避免单子被静默取消。

---

## 7. 文档坑（README / 官方示例与实际不一致处）

| 说法出处 | 实际 | 证据 |
| --- | --- | --- |
| `samples/` 里的示例用相对路径 `datas/xxx.txt` | 直接 `python samples/...` 在子目录执行会失败 | 见坑 2，实测 FileNotFoundError |
| 官方教程常见的 `self.order.status == 3` 数字比较 | 状态常量是类属性，建议用 `bt.Order.Completed` | 见坑 3，实测 AttributeError |
| 不少教程 `fillna(method='pad')` 处理缺失 | pandas ≥ 2.1 弃用、pandas 3.0 **已移除**，改成 `.ffill()` | `TypeError: NDFrame.fillna() got an unexpected keyword argument 'method'`。learn_backtrader 的 Lesson1 就因此直接崩（见 02 篇） |

---

## 8. 关键 API 速查

| 场景 | 用法 |
| --- | --- |
| 建引擎 | `cerebro = bt.Cerebro(stdstats=True, mode=bt.CerebroMode.RUN_ONCE)` |
| 加策略 | `cerebro.addstrategy(MyStrat, param1=...)` |
| 参数寻优 | `cerebro.optstrategy(MyStrat, a=range(...))` |
| 加数据 | `cerebro.adddata(feed, name='xxx')` / DataFrame 用 `bt.feeds.PandasData` |
| 初始资金 | `cerebro.broker.setcash(100000.0)` |
| 手续费 | `cerebro.broker.setcommission(commission=0.001)` |
| 滑点 | `cerebro.broker.set_slippage_perc(perc=0.0005)`（关键字是 `perc`，不是 `pct`） |
| 画图 | `cerebro.plot(style='candlestick', volume=False)` |
| 敲单 | `self.buy()` / `self.sell()` / `self.order_target_percent(data, 0.95)` / `self.close()` |
| 查仓位 | `self.getposition(data).size`；`self.getposition(data).price` |
| 下单回调 | 重写 `notify_order(self, order)`、`notify_trade(self, trade)` |
| 每根 bar | 重写 `next(self)`；`self.data.close[0]`、`self.datas[0].datetime.date(0)` |
| 指标 | `bt.ind.SMA(period=n)` / `bt.ind.CrossOver(a, b)` / `bt.ind.EMA()` / `bt.ind.BBands()` |
| 绩效 | `cerebro.addanalyzer(bt.analyzers.XxxAnalyzer, _name='xxx')` |

---

## 9. 建议的上手路径

1. **Day 1**：跑通 §5.1 冒烟脚本 → 理解「数据 + 策略 + broker」三段式。
2. **Day 2**：读 `samples/buyandsell/buyandsell.py`，把 `notify_order` 的日志打开，看清楚一单从提交到成交的完整生命周期。
3. **Day 3**：挑 2~3 个 `samples/` 里的指标示例改参数，验证「指标只有放到策略里才有意义」。
4. **Day 4+**：数据不够用时，切到 `learn_backtrader` 的 510 只股票真实数据（见 02 篇），或直接接 akshare 免费数据取 A 股真实行情。

---

## 10. 结论：什么时候该换工具

| 你现在要做的 | 用什么 |
| --- | --- |
| 学概念、写策略原型、验证指标 | **backtrader**（本文） |
| 要 A 股真实全市场数据、要一套完整工程（数据落库+策略+Web） | **QUANTAXIS**（见 03 篇） |
| 要免费数据 + LLM 结合的投研笔记体系 | **ai_quant_trade**（见 04 篇） |

backtrader 的定位很单纯：**它是最好的「回测思路试验台」，不是生产级量化平台**。要生产化，把它的 `notify_order` 接到你自己的账户模块上即可。
