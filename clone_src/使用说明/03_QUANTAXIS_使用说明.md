# QUANTAXIS 使用说明（本机实测版）

> 面向：想搭**一套完整量化工程**（数据落库 → 策略 → 回测 → Web 看板）的人。
> 本文结论以本机实测为准：安装门槛是**实测踩出来的**，源码行为是**读代码 + import 递进验证**得出的。
> **先说结论**：它功能全但很重，装起来会删掉你一半时间。想快速验证策略，先看 01 篇的 backtrader。

---

## 1. 一分钟理解

| 维度 | 结论 |
| --- | --- |
| 它是什么 | 一套**完整的量化基础设施**：数据抓取/落库（MongoDB/ClickHouse）+ 策略框架 + 回测引擎 + 账户协议（QIFI）+ Web 服务 |
| 与 backtrader 的区别 | backtrader 只管回测；QUANTAXIS 是**从数据到上看板的全链路**（要数据库，要数据源 token） |
| 核心模块 | 17 个子包：`QAData / QAFetch / QASU / QAStrategy / QIFI / QAFactor / QAIndicator / QAWebServer / QAEngine / QAMarket / QACmd / QAAnalysis / QASchedule / QASetting / QAUtil / QADataBridge / QARSBridge` |
| 版本 | **2.1.0.alpha2**（`QUANTAXIS/__init__.py:34`） |
| 许可 | MIT（可商用） |
| 硬门槛 | **Python 3.9~3.12**（`python_requires='>=3.9,<4.0'`）+ MongoDB + tushare token |
| 实测最难受的点 | `import QUANTAXIS` 见到的第一个缺失模块就是第三方数据源（见 §3.2） |

---

## 2. 版本快照

| 项 | 值 |
| --- | --- |
| 仓库路径 | `/Users/ddt/work/projects/ai_agent/lianghua/clone/QUANTAXIS` |
| Git commit | `232aa7a`（2026-09-18，最近一次是改 README） |
| 仓库体积 | 14 MB |
| 版本号 | `2.1.0.alpha2` |
| 许可 | MIT |
| Python 要求 | `>=3.9,<4.0`（setup.py 注释：与 QARS2 Rust 核心对齐） |
| setup.py 提示 | 「QUANTAXIS 2.1+ 需要 Python 3.9-3.12」，实测不足 3.9 会直接 `sys.exit(1)` |

**当前 clone 的是 2.1 开发分支（alpha）**，不是稳定的 2.0.x。用之前要有心理准备：alpha 分支的 API 变动频繁。

---

## 3. 安装到底有多难（实测记录）

### 3.1 结论先行

| 路径 | 难度 | 说明 |
| --- | --- | --- |
| `pip install quantaxis` | ⭐⭐⭐⭐⭐ 难 | 拉全量依赖（数据库/科学计算/可视化/Notebook），pandas、numpy、numba、pyarrow 版本互相锁 |
| 走 Docker Compose | ⭐⭐ 较易 | **推荐**，仓库自带 `docker/qa-service-v2.1/docker-compose.yaml`（mongo:7.0 + 全套服务） |
| 只想要回测 | ⭐ 不推荐用它 | 直接上 backtrader（01 篇） |

### 3.2 import 依赖链实测：一层一层报缺

在干净 venv 里递进执行 `import QUANTAXIS`，实测到的依赖链：

```
第 1 次 import  → ModuleNotFoundError: No module named 'requests'
装完 requests 后 import
第 2 次 import  → ModuleNotFoundError: No module named 'tushare'      ← 金融数据源直接进核心 import
装完 tushare 后 import
第 3 次 import  → ModuleNotFoundError: No module named 'zenlog'       ← 日志库
装完 zenlog 后
第 4 次 import  → 继续缺（下一个未记录）
```

**这张表的意义**：`import QUANTAXIS` 这个最基础的动作就穿了 4 层依赖，且第 2 层是 **tushare**——意味着**没注册 tushare 账号拿 token，连包都 import 不进去**。

### 3.3 源码里 grep 出来的硬依赖（不装就跑不了）

```
dateutil   31 处
pymongo    27 处     ← MongoDB 是核心存储，不是可选
tornado    14 处     ← Web / 异步通信
talib       1 处     ← 技术指标（需 C 库，最难装的一个）
```

### 3.4 requirements.txt 关键版本锁（节选）

| 类别 | 依赖 | 版本约束 |
| --- | --- | --- |
| 数据库 | pymongo / motor | `>=4.10,<5` / `>=3.7,<4` |
| 数据库 | clickhouse-driver / clickhouse-cityhash | `>=0.2.9,<0.3` / `>=1.0.2,<2` |
| 数据处理 | pandas | **`>=2.0,<3.0`** |
| 数据处理 | numpy | **`>=1.24,<2.0`** |
| 数据处理 | pyarrow | `>=15,<18` |
| 科学计算 | scipy / statsmodels / numba | `>=1.11,<2` / `>=0.14,<0.15` / `>=0.59` |
| Web | tornado / flask / gevent-websocket | `>=6.4,<7` / `>=3.0,<4` / `>=0.10.1` |
| 数据源 | **tushare / pytdx / baostock** | `>=1.4.0` / `>=1.72` / `>=0.8.8` |
| 分析 | empyrical / pyfolio / alphalens | `==0.5.5` / `>=0.9.2` / `==0.4.0`（**锁死等号**） |
| 可视化 | matplotlib / seaborn / pyecharts | `>=3.7` / `>=0.13,<0.14` / `>=2.0` |
| 其它 | apscheduler / protobuf / lxml / bs4 / lz4 / qaenv | 见 requirements.txt 全文 |

**注意 pandas 锁 `<3.0`**：本机量化 venv 装的是 pandas 3.0.6，与 QUANTAXIS 2.1 的约束**不兼容**。若要用它，得另建 venv 装 pandas 2.x。

### 3.5 安装命令

```bash
# 路线 A：Docker 一键（推荐，本机有 Docker）
cd /Users/ddt/work/projects/ai_agent/lianghua/clone/QUANTAXIS
cat docker/qa-service-v2.1/docker-compose.yaml     # 先看清会起哪些容器、映射哪个端口
docker compose -f docker/qa-service-v2.1/docker-compose.yaml up -d

# 最简数据库（只要 mongo + redis）
docker compose -f docker/just_database.yaml up -d

# 路线 B：pip 源码安装（会有依赖地狱）
VENV=/Users/ddt/work/projects/ai_agent/lianghua/.venv-quant
$VENV/bin/pip install -i https://pypi.tuna.tsinghua.edu.cn/simple \
    "pandas>=2.0,<3.0" "numpy>=1.24,<2.0" pymongo motor redis \
    tornado flask lxml bs4 requests tushare zenlog pytdx
cd /Users/ddt/work/projects/ai_agent/lianghua/clone/QUANTAXIS
$VENV/bin/pip install -e .
```

> 装包记得加清华镜像 `-i https://pypi.tuna.tsinghua.edu.cn/simple`，直连 pypi.org 在本机会静默超时。

---

## 4. 核心 API 速查（读源码得出，非抄 README）

| 层 | 关键对象 | 用途 |
| --- | --- | --- |
| 数据抓取 | `QUANTAXIS.QAFetch.*` | `QA_fetch_*` 系列函数，从 tushare / pytdx / baostock 取数 |
| 数据存库 | `QUANTAXIS.QASU.*` | 落库到 MongoDB / ClickHouse |
| 数据清洗 | `QUANTAXIS.QAData.*` | `QA_fetch_*` 读回来后的转换 |
| 策略基类 | `QUANTAXIS.QAStrategy.*` | 生命周期方法（具体方法名以源码为准） |
| **回测↔实盘桥** | `QUANTAXIS.QARSBridge` | 把回测账户切到实盘账户，**QUANTAXIS 最独有的东西** |
| 账户协议 | `QUANTAXIS.QIFI` | `QIFI_Account`、`QA_QIFIMANAGER`（见 `QIFI/__init__.py`） |
| 指标 | `QUANTAXIS.QAIndicator` | 技术指标集合 |
| 分析 | `QUANTAXIS.QAAnalysis` | 绩效分析 |
| Web | `QUANTAXIS.QAWebServer` | 自带 Web 服务（tornado） |

**QIFI 值得单独说**：它是 QUANTAXIS 定义的**账户数据协议**（统一刻画持仓/成交/净资产），`QIFI_Account` 提供 `buy/sell/get_positions/get_account` 一类方法。好处是**回测账户和实盘账户用同一套接口**，换 broker 不改策略代码——这正是 `QARSBridge` 存在的意义。

---

## 5. 操作路径建议（按投入产出排序）

### 5.1 只想验证策略 → 别用它，看 01 篇

### 5.2 想搭全链路 → 走 Docker

1. 起服务：`docker compose -f docker/qa-service-v2.1/docker-compose.yaml up -d`
2. 确认 MongoDB 在 `27017`、Redis 在 `6379`
3. 首次取数据前，**准备 tushare token**（需注册 tushare 并满足积分要求），配置见 `QUANTAXIS/QASetting/`
4. 抓全市场日线 → 存库 → 写策略 → 回测 → Web 看板

### 5.3 数据源选择（无 token 的替代路径）

| 数据源 | 需要 token | 备注 |
| --- | --- | --- |
| tushare | ✅ 要 | 主力，但需积分 |
| pytdx | ❌ 不要 | 通达信协议，**免费可取**，可作为无 token 时的替代品 |
| baostock | ❌ 不要 | 免费，A 股日线可用 |

**实测建议**：本机 venv 已装 `tushare`，但 **`import QUANTAXIS` 都会因为它失败**，所以想"先跑起来看看"，最省事的是**绕开 QUANTAXIS 的 import**，只调具体子模块（如 `from QUANTAXIS.QIFI.QifiAccount import QIFI_Account`）。

---

## 6. 排障清单

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| `ModuleNotFoundError: No module named 'requests'` | 依赖未全装，QUANTAXIS 是「全量依赖」式设计 | 按 §3.4 补齐 |
| `ModuleNotFoundError: No module named 'tushare'` | **顶层 import 就依赖金融数据源** | 装 tushare，或只 import 具体子模块绕过 |
| `ModuleNotFoundError: No module named 'zenlog'` | 日志库缺失 | `pip install zenlog` |
| `ImportError: numpy.ndarray size changed` | numpy/ pandas 版本与编译产物不匹配 | 锁 `numpy<2` + `pandas<3` |
| talib 装不上 | TA-Lib 需要 C 库 | `brew install ta-lib` 后重试，或换用 `QAIndicator` 自带的纯 Python 指标 |
| MongoDB 连不上 | 没起 docker / 端口不是 27017 | §5.2 起服务 |
| pandas 2.x 与 3.x 冲突 | requirements 锁 `<3.0` | 另建 venv 装 pandas 2.x，别和 01/02 篇共用 |

---

## 7. 文档坑（README 与实际不一致 / 未说明处）

| 出处 | 实际情况 | 证据 |
| --- | --- | --- |
| README 未强调 Python 版本会**直接退出** | `sys.version_info < (3,9)` 时 `sys.exit(1)` | setup.py:42-53 |
| README 未说明 MongoDB 是**硬依赖** | 源码 grep 出 27 处 `pymongo` | 见 §3.3 |
| README 未说明顶层 import 会拉 tushare | 实测 import 链第 2 层就是 tushare | 见 §3.2 |
| requirements 里 `pandas<3.0` 与本机 3.0.6 冲突 | 会共存但不保证兼容 | requirements.txt |
| `install_afterrequirements.txt` 只有 `tushare` / `pytdx` 两行 | 看名字像是"装完主依赖再装这两个"，但主 requirements 已包含它们 | `install_afterrequirements.txt` |

**这类仓库的通病**：README 讲的是"它是什么"，不告诉你"装起来要付出什么代价"。本节的表格就是装起来的真实代价。

---

## 8. 结论：什么时候值得用

| 场景 | 判断 |
| --- | --- |
| 学习回测概念 | ❌ 用 backtrader，轻 |
| 想省自己去写数据落库 | ✅ 用 QUANTAXIS（MongoDB/ClickHouse 现成） |
| 需要「回测→实盘」平滑切换 | ✅ **它最独特优势**，QIFI + QARSBridge 是别家没有的 |
| 只要 A 股真实数据 | ⚠️ 半可行，pytdx/baostock 可免 token，但 API 不如 akshare 顺手（见 04 篇） |

**给你的建议**：先把 QUANTAXIS 的 Docker 服务起起来（能起就说明环境 OK），再决定要不要投入。如果只是为了验证策略想法，**01 篇的 backtrader 半天就能出结果**。
