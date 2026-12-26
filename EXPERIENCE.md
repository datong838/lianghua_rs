# 资料库操作经验手册（跨会话复用）

> 本文档记录本仓库建立过程中的踩坑与可复用流程。
> **下次会话请优先读它**，可省掉重复解压、重复试错的成本。
> 建立日期：2026-09-27

---

## 一、最重要的一句话

**资料已经全部在 GitHub 上，永远不要再解压那两个 zip。**

```bash
git clone https://github.com/datong838/lianghua_rs.git
```

- 仓库：public，默认分支 `main`，2600 文件 / 439 目录
- clone 耗时：秒级到几十秒
- 解压两个 zip 的代价：光 `.venv` 就 2438 个文件，反复卡死、耗时十几分钟
- 仓库已排除：`.venv` / `node_modules` / `.git`(嵌套) / `__MACOSX` / `__pycache__`

---

## 二、原始资料来源

| 原始文件 | 内容 | 备注 |
|---|---|---|
| `panwatch.zip` | 27M，5517 条目 | 含 `.venv` 2438 + `.git` 2111，**业务代码仅约 772 个 py** |
| `clone_src.zip` | 15M，4724 条目 | 7 个量化项目源码 |
| 第二批 11 份 md | 体系文档 | 已放 `docs/` |

原始 zip 若还在沙箱：一般位于 `/data/inputs/` 或 `/data/workspace/`。

---

## 三、沙箱环境的关键限制（血泪总结）

### 1. 沙箱出口会剥离 `Authorization` 头
- `git push`、`git ls-remote` 走 HTTPS 时，认证头被中间层剥掉 → **必然 403**
- `curl` 带 `-H "Authorization: token xxx"` 也会被剥 → 同样 403
- 但 **`git+ssh` 协议可用**（SSH 到 github.com:22 通，且认证头不被改写）

> 结论：想推送用 `git+ssh`；想用 token 走 API 会被剥头，不可行。

### 2. 大目录 `git add` 会卡死
- `git add clone_src/backtrader`（345 个 py）→ 超时无响应
- 卡死后残留 `.git/index.lock`，**后续所有 git 命令全部失效**
- 抢救：`rm -f .git/index.lock`

> 结论：必须**分批小步**，每批 300~500 文件，一批一提交。

### 3. 后台 `cp -r` / `tar` 复制大目录常被中断
- 表现：源目录 1034 个 py，复制完只剩 147 个，**不报错**
- 必须复制后核对数量：
  ```bash
  echo "源: $(find SRC -name '*.py'|wc -l)  目标: $(find DST -name '*.py'|wc -l)"
  ```

### 4. Token 类型差异
- `github_pat_*`（细粒度）：默认只读，需手动把 **Contents 权限** 改为 Read and write
- `ghp_*`（经典）：勾 `repo` 即有完整读写，省事
- 两类 token 在沙箱里走 API 都会被剥头，所以**真正推送还得靠 SSH**

### 5. 解压大 zip 的正确姿势
- 前台 `unzip` 大包会超时中断，且留下半成品目录
- 后台跑 + 轮询进度：
  ```bash
  nohup unzip -o -q big.zip -d out > u.log 2>&1 &
  # 每 10s 轮询 find out -name '*.py' | wc -l
  ```
- 只想看代码：精准解压子目录，跳过 `.venv`
  ```bash
  unzip -o -q panwatch.zip "panwatch/src/*" "panwatch/packages/*" -d out
  ```

---

## 四、推送流程（已验证可用）

### 方案 A：SSH（推荐，沙箱内唯一验证成功的推送方式）

```bash
# 1. 生成专用 key（沙箱内，不入库）
ssh-keygen -t ed25519 -C "lianghua-sandbox" -f ~/.ssh/id_ed25519 -N ""
cat ~/.ssh/id_ed25519.pub        # 内容贴到 GitHub → Settings → SSH Keys（勾 Allow write）

# 2. 切 remote 到 SSH（注意：ssh:// 形式，不是 git@ 形式）
git remote set-url origin ssh://git@github.com/datong838/lianghua_rs.git

# 3. 签名提交（沙箱 git 无 user 配置）
git -c user.name='datong838' -c user.email='d538306071@gmail.com' commit -m "xxx"

# 4. 小步推送
git push -u origin main
```

**坑**：`git@github.com:...` 这种 SCP 形式在本沙箱解析不了，必须用 `ssh://git@github.com/...`。

### 方案 B：API 上传（推送不通时的兜底）
用 `PUT /repos/{owner}/{repo}/contents/{path}` 逐文件上传（base64 编码）。
慢，但能穿透。适合补传少量文件，不适合全量。

---

## 五、本地仓库位置与结构

路径：`/data/workspace/lianghua_rs`（沙箱清空则需重新 clone）

```
lianghua_rs/
├── EXPERIENCE.md        # 本文件
├── README.md            # 仓库索引：docs 阅读顺序、决策链关键路径、核心结论速查
├── .gitignore           # 已挡掉 .venv/node_modules/.git/__MACOSX
├── docs/                # 11 份体系文档（00 总纲 ~ 09 能力补强）
├── panwatch/            # 主线资产：src/modules、src/platform、packages、前端、tests
└── clone_src/           # backtrader / QUANTAXIS / OpenStock / Vibe-Trading 等
```

---

## 六、PanWatch 代码定位速查

决策链核心文件（已确认入库）：

| 用途 | 路径 |
|---|---|
| 策略引擎 | `panwatch/src/modules/strategy/strategy_engine.py` |
| 回测引擎 | `panwatch/src/modules/strategy/backtest/engine.py` |
| 成本模型 | `panwatch/src/modules/strategy/backtest/cost_model.py` |
| 绩效指标 | `panwatch/src/modules/strategy/backtest/metrics.py` |
| 入场候选 | `panwatch/src/modules/strategy/entry_candidates.py` |
| 因子校准/权重 | `panwatch/src/modules/strategy/factor_calibration.py`、`factor_weights.py` |
| 盘中事件闸门 | `panwatch/src/modules/strategy/intraday_event_gate.py` |
| 模拟盘引擎 | `panwatch/src/modules/paper_trading/paper_trading_engine.py` |
| 信号包/可解释 | `panwatch/src/modules/research/signals/signal_pack.py`、`signal_explain.py` |
| 架构说明 | `panwatch/src/ARCHITECTURE.md`（171 行，模块化单体） |

模块规模：strategy 16 · research 17 · automation 24 · market 15 · assistant 16 · portfolio 9 · paper_trading 6
packages：marketdata 26 · pan-agent-runtime 9 · pan-agent-tool-research 7 · pan-agent-token-meter 3

**文档点名的改造点**：`paper_trading_engine.py`（按跳空定仓位）、成本模型（美股口径）、
固定止盈（维持现状）、dead man's switch。

---

## 七、体系文档核心结论速查（详见 README / docs/00）

- 主战场：**美股中概股短线**（约 20 只 + 流动性下限），A 股只做十五五龙头
- 主线资产：**PanWatch（踢球）+ backtrader（裁判）**
- 冻结/清退：QUANTAXIS 冻结储备；OpenStock、learn_backtrader 建议清退
- 三条铁律：不靠预测、极高盈亏比、极小仓位一致性
- 门禁：Gate 0/1/2；变更三闸门（版本化 + 30 笔 + 影子对照）
- 待办优先级：dead man's switch > 美股成本模型 > 按跳空定仓位 > 预注册冻结

---

## 八、下次开工建议

1. `git clone` 或 `git pull` → 秒级拿全资料
2. 先读 `README.md`（索引）+ `docs/00`（总纲）+ `docs/01`（三条铁律，标尺）
3. 再看 `panwatch/src/ARCHITECTURE.md` 摸清结构
4. 任务方向明确后，按本文件第六节的速查表直接定位代码

---

## 更新记录

- 2026-09-27 初版：记录解压/推送踩坑、仓库结构、代码定位速查
