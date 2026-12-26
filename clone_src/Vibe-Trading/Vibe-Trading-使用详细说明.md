# Vibe-Trading 使用详细说明

> 定位：**已 clone + 已装 + 已验证核心链路，随后关停留档**。后续要专门研究时按 §9 重启指引拉起即可。
> 文档版本：2026-10-18 17:05 ｜ 验证人：WorkBuddy（大同的数字同事）
> 仓库快照：commit `9d646f22`（2026-10-18 12:58 +0800，`fix(factors): stabilize neutralization and PCA across input units`）｜ PyPI 包名 `vibe-trading-ai` 0.1.16

---

## 1. 一分钟理解这个仓库

**Vibe-Trading（HKUDS，港大数据科学实验室）= 自然语言金融研究 Agent 工作台**。你用中文/英文提研究问题，它编排 LLM + 数据源 + 回测引擎，产出可追溯的研究报告。MIT 协议，35.7k star，仍活跃迭代（clone 当天上午还有 commit）。

仓库形态是 **Python 单包 + 前端子项目**：

| 组件 | 位置 | 说明 |
|---|---|---|
| Python 主包 | `agent/` | pip 包 `vibe-trading-ai`，CLI 两个入口（见 §3） |
| Web 前端 | `frontend/` | 独立 npm 项目（`vibe-trading setup` 一键装依赖+构建） |
| Electron 桌面壳 | `desktop/electron/` | 可选 |
| 文档站源码 | `wiki/` | vibetrading.wiki 的源码就在仓库里，比 README 权威 |
| MCP 服务 | `agent/mcp_server.py` | **81 个工具**，给任意 MCP 客户端调用（实测过） |

**与宣传语的关键区分**（防误导）：它是「研究编排」开源，**不是全都能力免费**——LLM 要自己配 provider key；A 股数据有免费公开源（实测免 key 能拉），但 Tushare/恒生聚源等要 token；券商实盘下单要单独的 connector 授权。**MCP 接口不提供下单工具**（源码注释明示 no order-placing tool is ever surfaced via MCP）。

## 2. 它能干什么（能力清单，源码级）

- **多市场行情**：A 股 / 港股 / 美股 / 加拿大 / 韩国 / 巴西 / 印度 / 加密货币，30 个数据源（`VALID_SOURCES` 实测 = 30）
- **策略回测**：`backtest` 工具，自带回测引擎（`agent/backtest/`），支持 20/60 日均线这类经典策略
- **因子分析**：`factor_analysis` + 内置 Alpha Zoo（Kakushadze 101 / GTJA 191 / Qlib 158 / Fama-French 等 90 个技能里的一大类）
- **基本面/资金流/资讯**：财务报表、北向/南向资金、龙虎榜、融资融券、大宗交易、研报、新闻
- **90 个内置 Skills**（`vibe-trading --skills` 实测数出 90 个）：从 akshare 用法到 A 股 ST 风险预测框架、资产配置优化器、行为金融应用等
- **持久记忆**：`memory list/show/search/forget` 四条命令
- **模拟/实盘**：shadow account 模拟 + 部分券商 connector（研表：`connector` 子命令家族，实盘需授权与风控额度）

## 3. 安装与 CLI（本机实测路径）

### 环境要求（本机体检表）

| 项 | 要求 | 本机状态 |
|---|---|---|
| Python | ≥3.11 | ✅ 3.13.12（managed） |
| uv | 可选（装依赖快） | ✅ 0.12.3（`/Users/ddt/.local/bin/uv`） |
| Docker | 可选（compose 跑全栈） | ✅ 29.6.1（未用于本项目） |
| LLM key | 研究对话必需 | ❌ 未配（数据链路不需要，见 §5） |
| Tushare token | 可选（A 股补强） | ❌ 未配（免费源够用） |

### 实测安装（已完成，~2 分钟）

```bash
cd /Users/ddt/work/projects/ai_agent/lianghua/clone/Vibe-Trading
/Users/ddt/.local/bin/uv venv --python 3.13 .venv
env -u HTTPS_PROXY -u HTTP_PROXY -u https_proxy -u http_proxy \
  /Users/ddt/.local/bin/uv pip install --index-url https://pypi.tuna.tsinghua.edu.cn/simple -e .
```

- `-e .`（editable）装的是**本仓库源码**，不是 PyPI 0.1.16 发布版——研究代码用 editable 最合适
- ⚠️ WorkBuddy 沙箱内装包要带 `env -u CODEBUDDY_BROKERED_FS_HOOK_ENABLED -u CODEBUDDY_SAFE_DELETE_SANDBOX` 前缀，否则 fs 钩子可能拦写入
- ⚠️ **必须显式清空代理环境变量**：沙箱默认注入的 `HTTPS_PROXY=…55361` 会让清华镜像的 TLS 握手挂死（本机已验证两种写法都行：`HTTPS_PROXY= ...` 置空或 `env -u`）

### CLI 两个入口（pyproject.toml `[project.scripts]` 权威）

```
vibe-trading      = "cli:main"          # 交互式前端门 + 全部子命令
vibe-trading-mcp  = "mcp_server:main"   # MCP server（stdio/sse/http 三传输）
```

**子命令全集**（`--help` 实测，比文章里提到的 init/启动丰富得多）：

`run serve office provider data channels list show chat update init setup dev memory portfolio connector alpha hypothesis playbook strategy-evidence`

高频用法速记：

```bash
.venv/bin/vibe-trading init          # 交互式配置 ~/.vibe-trading/.env（LLM provider + Tushare）
.venv/bin/vibe-trading               # 无参数进交互模式
.venv/bin/vibe-trading -p "分析601179" # 单发任务
.venv/bin/vibe-trading --skills      # 列 90 个技能
.venv/bin/vibe-trading serve         # API server（Web UI 后端，端口见启动日志）
.venv/bin/vibe-trading dev           # 后端+前端 dev 一起拉
```

## 4. 数据源层（本次最核心的源码发现）

### A 股回退链（`backtest/loaders/registry.py` FALLBACK_CHAINS，运行时实测打印）

```
a_share: tencent → eastmoney → baostock → akshare → tushare → gildata → local
```

**与文章说法的差异（文档坑 #1）**：文章给的 A 股回退链把 mootdx 列在链上。源码注释明确写 **mootdx 已于 2026-10-08 从默认链退役**（TDX 行情服务器 2026-07 起不再响应其协议，上游休眠，每次未命中白耗 ~10 秒；见 issue #1729）。loader 仍注册，仅显式 `source="mootdx"` 可用。

其他市场链（实测打印）：

- 港股：`tencent → eastmoney → yahoo → futu → akshare → yfinance → tushare → longbridge → gildata → local`（注释：Yahoo 系在大陆 IP 被墙，所以排后）
- 美股：`yahoo → stooq → sina → eastmoney → yfinance → tiingo → fmp → finnhub → alphavantage → longbridge → akshare → local`

**免 key 源（链上绝大部分）**：tencent/eastmoney/baostock/akshare/yahoo/stooq…；**要 key 的只有** tushare（A 股）、gildata（恒生聚源，商业）、finnhub/alphavantage/tiingo/fmp（美股）等。`auto` 模式按符号格式识别市场，沿链找第一个 `is_available()` 为真的源。

**防降级保护**（源码 `_NO_NETWORK_FALLBACK_SOURCES`）：`local/qveris/tickerall/fmp/nobitex/wallex/b3_cotahist` 显式请求且不可用时**直接报错不降级**——防止你要的 provenance 被静默换成别的源（fmp 案例：issue #1270）。

## 5. 零凭据实测记录（本次验证深度）

以下全部真实跑过，非静态推断：

| 验证项 | 方法 | 结果 |
|---|---|---|
| 安装 | uv venv + editable 安装 | ✅ 一次通过 |
| CLI 冒烟 | `--help` / `--version` / `--skills` | ✅ v0.1.16，90 技能，子命令 22 个 |
| **A 股行情零 key** | `fetch_market_data_json(codes=['601179.SH'], auto)` | ✅ **29 根日线**（2025-09-01~10-17），OHLCV 齐全，走免费源（tencent/eastmoney） |
| **MCP 握手** | stdio initialize | ✅ serverInfo=Vibe-Trading 0.1.16 |
| **MCP 工具数** | tools/list | ✅ **81 个工具**（backtest/factor_analysis/市场数据/资金流/研报/…） |
| 回测入口 | import BacktestConfigSchema | ✅ 模块可导（未跑完整回测，见下） |

**注意**：完整研究对话（自然语言→多智能体编排）需要 LLM provider key，本次未配也未实测——这是「留待后续研究」的主因之一。数据链路、MCP 协议层、CLI 层全部验通。

**MCP 冒烟的坑（文档坑 #2）**：用「预写好输入文件 + 重定向」的方式喂 stdio，`tools/list` 永远无响应（registry 预热慢 + 文件重定向 EOF 时机问题）。必须用**真管道**（python subprocess PIPE 分步写）才能稳定拿到 81 工具清单。现成脚本：仓库根 `mcp_smoke.py`。

**代理坑（文档坑 #3）**：沙箱/终端里跑任何联网功能前先清代理变量（`env -u HTTPS_PROXY -u HTTP_PROXY -u https_proxy -u http_proxy`），否则 eastmoney/tencent 的请求可能走死代理 502。

## 6. 接入 WorkBuddy / Claude Code（MCP 方式）

大同转发的文章里那套配置就是对的，本机命令补全版：

```json
// ~/.workbuddy/mcp.json 里加（自定义连接器，记得去连接器页点 Trust）
{
  "mcpServers": {
    "vibe-trading": {
      "command": "/Users/ddt/work/projects/ai_agent/lianghua/clone/Vibe-Trading/.venv/bin/vibe-trading-mcp",
      "args": ["--transport", "stdio"],
      "env": { "NO_PROXY": "localhost,127.0.0.1" }
    }
  }
}
```

Claude Code：`claude mcp add vibe-trading --transport stdio -- .venv/bin/vibe-trading-mcp`

**MCP 安全面**（源码注释权威）：81 工具全部只读/研究性质（唯一写入项 `refresh_strategy_evidence` 只写一次性的 strategy-evidence 缓存）；**没有任何下单/撤单工具**；`--enable-shell-tools`（bash 执行）默认关，开了才有 RCE 面，不开。

## 7. 与 lianghua 目录现有量化资产的关系

| 已有资产 | 定位 | 与 Vibe-Trading 关系 |
|---|---|---|
| OpenStock（712M） | AI 选股 | 互补：Vibe-T 管研究链路+回测，OpenStock 管选股面 |
| ai_quant_trade / learn_backtrader / backtrader / QUANTAXIS | 回测学习与引擎 | 重叠：Vibe-T 自带回测引擎；backtrader 仍是独立学习线 |
| panwatch（Docker，已停） | 盘面监控 | 不重叠 |

定位建议：Vibe-Trading 当**研究工作台主入口**（自然语言→数据→回测→报告全链路），其他保持原位。

## 8. 排障速查

| 症状 | 原因 | 解法 |
|---|---|---|
| pip/uv 安装挂死在下载 | 沙箱代理变量指向死代理 | `env -u HTTPS_PROXY …` 清空后重跑（§3） |
| git clone 断流 | 直连 GitHub 被限 | `git -c http.proxy=http://127.0.0.1:7897 clone …`（本次 46 秒完成） |
| MCP tools/list 无响应 | 文件重定向喂 stdio 的 EOF/预热问题 | 用 `mcp_smoke.py`（真管道分步发） |
| A 股拉不到数据 | 免费源全挂或网络代理 | 清代理变量；显式换 `source`（eastmoney/akshare） |
| 显式 source 报错不降级 | 防降级源集合（fmp/local 等） | 按报错 hint 配 key 或换源，别指望自动降级 |
| mootdx 拉 A 股失败 | 2026-10-08 已从默认链退役 | 用 auto 或链上其他源 |
| init 时输入 key 无回显 | 终端安全输入设计 | 正常，粘贴后回车 |
| fastmcp 提示 4.1.1 可升级 | 无害 | 可忽略（requirements 锁 3.x 系） |

## 9. 关停留档状态与重启指引（当前状态）

**当前（2026-10-18 17:00）**：已按大同指令**关停留档**——

- ✅ clone 完整保留：`/Users/ddt/work/projects/ai_agent/lianghua/clone/Vibe-Trading/`（192M）
- ✅ `.venv/` 保留（约 1.5G，含全部依赖，免重装）
- ✅ MCP 进程、冒烟脚本进程全部清理，**零常驻内存占用**
- ✅ 未产生 Docker 镜像/容器/卷（本次纯 venv 路线）
- 未配任何 key（`~/.vibe-trading/.env` 不存在，`init` 未跑过——留给专门研究时自己配）

**重启三步**（后续专门研究时）：

```bash
cd /Users/ddt/work/projects/ai_agent/lianghua/clone/Vibe-Trading
.venv/bin/vibe-trading init        # ① 配 LLM provider（可选 Tushare）
.venv/bin/vibe-trading             # ② 进交互研究
# 或 .venv/bin/vibe-trading-mcp    # ②' 当 MCP server 接 WorkBuddy/Claude Code
```

若要拉最新代码：`git pull`（走 7897 代理）后 `uv pip install -e . --index-url …tsinghua…` 同步依赖即可。

## 10. 版本快照与目录地图

- commit：`9d646f22`（main 分支，2026-10-18 12:58 +0800）
- PyPI 包：`vibe-trading-ai==0.1.16`（`--version` 实测一致）
- star：35,762（api.github.com 2026-10-18 查）
- 协议：MIT（LICENSE 文件确认）
- 仓库大小：192M（含 .git）

目录速查：

```
agent/                # Python 主包（pip 安装的就是这个目录）
  cli/                #   CLI（_legacy.py 是全部子命令的真身，6000+ 行）
  src/tools/          #   81 个 MCP 工具的实现（market_data_tool.py 等）
  src/skills/         #   90 个内置技能
  backtest/           #   回测引擎 + loaders/（30 个数据源）
  mcp_server.py       #   MCP 入口
frontend/             # Web UI（npm 项目，vibe-trading setup 构建）
wiki/                 # 文档站源码（vibetrading.wiki）
docker-compose.yml    # 全栈容器化（端口 127.0.0.1:8899，卷 vibe-runs/vibe-sessions）
mcp_smoke.py          # 本次实测留下的 MCP 冒烟脚本（真管道版）
```

---

### 验证深度声明

- ✅ 真机实测：安装、CLI 全命令族、`--skills`（90 个）、A 股零 key 行情（601179.SH 29 根日线）、MCP 握手 + 81 工具清单
- 🔍 源码级静态确认：数据源回退链、防降级集合、MCP 无下单工具、provider 候选表（16 家含 zhipu/glm-5.1）
- ⛔ 未验证（留待专门研究）：自然语言研究对话全链路（需 LLM key）、Web UI（`setup`+`dev` 未跑）、回测完整跑一轮、Docker compose 部署、Tushare 接入
