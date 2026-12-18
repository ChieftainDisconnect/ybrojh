> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# TDX Screener & Indicator System (TongDaXin Stock-Selection Strategies, Indicator Framework, and an 11-Year Full-Market Empirical Reference Library)

[New for 2026-12-11 · Research edition: 50 weekend names, falling shareholder counts and oversold conditions, financial filters, buy points, and a recent review](research/weekly/README.md). The formulas and statistics from earlier versions are retained below.

**Current weekly pool entry point**　[XG3 main-board re-screen, daily/weekly Chan-theory wave chart set, and three-day simulation](research/weekly/screen/mainboard/README.md). Non-ST Shanghai/Shenzhen main board only; free-float market cap up to RMB 30 billion, at most 100,000 shareholders, non-margin-trading names preferred. The older formulas below and the [original weekly pool](research/weekly/screen/README.md) are kept for historical reproduction.

> Integration: **4 stock & ETF indicators + 2 index indicators + 4 stock-selection strategies** (10 TongDaXin formulas in total, all strictly zero-future-function, 0 syntax errors).
> Every dataset was empirically calibrated with dual models (Hydrogen + `gpt-6.2-sol`) against **`D:\stockdata\a_share_prices.db` (2015-12-04 ～ 2026-12-04, 11 years, including delisted names and historical ST, no survivorship bias)** and **`D:\jiuyan-industry-library` (Jiuyan Gongshe's 32 Shenwan Level-1 industry libraries, 1,017 concepts)**.

## 1. Repository and Local Sync Structure (Three Independent Directories)

```text
tdx-screener-indicator-system/
├── 01_个股与ETF指标/                        # 个股与场内 ETF 通用主副图（主图自动放行 51/56/58/15/16 ETF）
│   ├── 01_个股穿越牛熊主图.txt              # 主图：MA13/MA60 + [入池] + ▲启动买点 + 20日防守线 + 4级卖点 + 远航版涨跌停
│   ├── 02_个股深坑超跌副图.txt              # 副图1：平均乖离(-15/-20) + 21日慢KDJ + 底部脉冲 + 止盈/风控卖点
│   ├── 03_个股量价共振副图.txt              # 副图2：资金动能 + 地量点 + 双轨共振 + 全级别MACD+RSI顶底背离警示(5F~月线)
│   └── 04_个股观察池评分_BYPF.txt           # 副图评分 BYPF：110分制评分供选股3调用（导入时公式名保持 BYPF）
├── 02_指数指标/                             # 宽基指数专用主副图
│   ├── 01_指数波浪缠论主图.txt              # 主图：波浪深坑 + 缠论一二三买(▲三买)
│   └── 02_指数自适应深坑副图.txt            # 副图：波动率 Z-Score + 21日慢KDJ + 全级别MACD+RSI顶底背离警示
├── 03_选股策略/                             # A 股条件选股策略（4 个）
│   ├── 01_深坑重拳.txt                      # XG1：神眼深坑重拳 + C<MA60 + 防崩盘（双模型验证最强 Alpha）
│   ├── 02_深坑波段底.txt                    # XG2(优化版)：BAVG<=-18 + RSI14<32 + 放量 + C>=3（11年5槽组合+197%~+274%）
│   ├── 03_观察池选股.txt                    # XG3_POOL：统一 BYPF 周池50只，层内非两融、小流通优先（流通≤300亿，户数≤12万）
│   └── 04_急跌反包与极端深坑.txt            # XG4(优化版)：补齐NO_CRS+BAVG<=-15+放量收阳确认（5槽组合由-99.8%逆转为+47.8%）
├── scripts/                                 # 2D NumPy 通达信 AST 回测引擎与五维监测工具
└── reports/                                 # 01~31 全套研究报告（含 29~31 号双模型独立交互映证报告）
```

## 2. True 11-Year Full-Market Backtest Results (2015-12-04 ～ 2026-12-04)

> Shared conventions: **signal at the T-day close → buy at the T+1 open** (one-word limit-up days are skipped); two-way costs plus slippage **0.20%**; no survivorship bias (includes 344 delisted/suspended stocks and all historical ST names). Full details in [29_v24_jiuyan_11year_retest_20261206.md](reports/29_v24_jiuyan_11year_retest_20261206.md).

### 1. Standalone signal-layer performance (buy at the T+1 open)

| Strategy / main-chart signal | 20-day completed samples | 5-day mean | 20-day mean | 20-day win rate | Daily equal-weight excess | Last-1-year 20-day mean | Jiuyan concept coverage, 20-day (win rate) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | :---: |
| **`XG1` Deep-Pit Heavy Fist (Divine Eye)** | 4,991 | **+6.70%** | **+16.75%** | **86.5%** | **+1.49%** | **+10.61%** | **+17.49% (88.0%)** |
| **`XG2` Deep-Pit Swing Bottom** | 7,462 | +3.91% | **+10.58%** | **71.9%** | +0.76% | +4.70% | **+11.18% (73.2%)** |
| **Main chart `▲ Start Buy`** | 14,689 | +3.47% | +8.40% | 70.9% | +0.20% | +8.33% | — |
| **`XG4` Sharp-Drop Reversal & Extreme Deep Pit** | 57,605 | +2.19% | +5.52% | 54.7% | +0.14% | +5.62% | **+6.48% (56.2%)** |
| **Main chart `Flag [Watch]`** | 1,979 | +0.44% | +1.46% | 46.4% | +0.61% | +3.83% | — |
| **`XG3` Historical watch pool (old BYPF top 30)** | 73,631 | -0.11% | -0.31% | 44.9% | -0.61% | -1.70% | Watch pool only — never bought blind |

- **Jiuyan Shenwan Level-1 industry attribution (`XG1+XG2`)**: the strongest sectors were **Automobiles (+16.18%, 81.9% win rate)**, **Machinery & Equipment (+15.46%)**, **National Defense & Military (+15.43%)**, **Electronics (+14.78%, 82.5% win rate)**, and **Computer (+14.41%)**.

### 2. Fixed-Capital Portfolio Net-Value Reality (RMB 1,000,000 initial · 5 slots · T+1 open · exit on the main chart's 4-level sell signal)

Benchmark over the same period — **CSI 300**: 11-year cumulative **`+8.92%`** (max drawdown `-45.60%`); last 1 year **`-11.89%`**.

| Portfolio mode (v2.4.0, no dual-positive-profit restriction) | 11-year cumulative | Annualized CAGR | Max drawdown | Sharpe | Trade win rate | Last-1-year return |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **`XG1` resonance days (whole market ≥10 names) + defense break** | **+153.7%** | **+8.79%** | **-22.6%** | **0.54** | **63.4%** | **+17.9%** |
| `XG1` all-weather mechanical rotation, no day selection | -8.2% | -0.77% | -41.5% | 0.10 | 42.0% | -13.3% |
| `XG2` all-weather mechanical rotation, no day selection | -58.8% | -7.72% | -76.8% | -0.07 | 30.2% | -11.5% |
| `XG1+XG2` 全天候无挑日机械轮动 | -78.5% | -12.98% | -85.2% | -0.28 | 30.3% | -19.1% |
| `XG4` 全天候机械轮动 | -99.9% | -49.13% | -100.0% | -1.19 | 27.3% | -20.8% |

> **实战结论**：`XG1` 在系统性共振日（全市场 >= 10 只）最稳；优化后的 **`XG2_opt`**（`BAVG<=-18 + RSI14<32 + VOL>0.8*MA5 + C>=3`）在 11 年全天候 5 槽组合中实现 **+197.23%（20日到期）~ +273.53%（20日或四级卖点先到，回撤仅 29.76%）**，且三个历史阶段年化全正；优化后的 **`XG4_opt`** 也彻底消除原版归零风险（详情见 [31_screener_opt_dual_model_verification_20261206.md](reports/31_screener_opt_dual_model_verification_20261206.md)）。

## 三、快速上手

1. **导入个股与 ETF / 指数指标**：通达信 `Ctrl + F` → 技术指标公式 → 新建，分别导入 `01_个股与ETF指标/`（4 个 `.txt`，先建 `BYPF` 副图）与 `02_指数指标/`（2 个 `.txt`）。
2. **导入选股策略**：通达信 `Ctrl + F` → 条件选股公式 → 新建，导入 `03_选股策略/` 内 4 个 `.txt`。
3. **日常执行**：盯 **选股 1 (`XG1`) + 选股 2 (`XG2`)**（共振日出手最稳），周末用 **选股 3 (`XG3_POOL`)** 建观察池，急杀反包看 **选股 4 (`XG4`)**；看盘时在 `03_个股量价共振副图`（个股/ETF）或 `02_指数自适应深坑副图`（指数）上直接观察 **`▲底背` / `▼顶背`** 警示与分级卖点。

---

## English

A Tongdaxin (TDX) formula library and research repository: 4 stock/ETF indicators, 2 index indicators and 4 stock screeners (10 formulas total, all free of future functions).

The backtest covers 2015-12-04 to 2026-12-04 (11 years) on a local adjusted daily database including delisted stocks and historical ST names, so there is no survivorship bias. Signals fire at the close and fill at the next open, with 0.20% round-trip cost and slippage.

Highlights (20-day holding, next-open entry):

- `XG1` deep-pit heavy punch: 4,991 samples, +16.75% 20-day mean, 86.5% win rate.
- `XG2` deep-pit swing bottom: 7,462 samples, +10.58% 20-day mean, 71.9% win rate.
- `XG4` sharp-drop reversal: 57,605 samples, +5.52% 20-day mean, 54.7% win rate.

Import the `.txt` formulas through TDX `Ctrl+F` -> Technical Indicators / Conditional Stock Screening. Reports under `reports/` document the methodology and the 11-year results.

For research only; not investment advice.


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
