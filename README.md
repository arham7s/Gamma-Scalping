# 🎯 Gamma Scalping Engine — NIFTY 50 / BANKNIFTY

> A complete, end-to-end implementation of a **gamma scalping strategy** for Indian equity options (NIFTY 50 / BANKNIFTY), built in Python. Goes from raw data fetching all the way to live paper trading and risk management — every module is self-contained and runs directly in Google Colab.

---

## 📋 Table of Contents

1. [What is Gamma Scalping? (Plain English)](#1-what-is-gamma-scalping-plain-english)
2. [The Core Idea in One Picture](#2-the-core-idea-in-one-picture)
3. [Project Structure](#3-project-structure)
4. [Module Breakdown](#4-module-breakdown)
   - [Step 1 — Data Fetching](#step-1--data-fetching)
   - [Step 2 — Portfolio Construction](#step-2--portfolio-construction)
   - [Step 3 — Hedge Engine](#step-3--hedge-engine)
   - [Step 4 — Backtest Engine](#step-4--backtest-engine)
   - [Step 5 — Risk Analytics](#step-5--risk-analytics)
   - [Step 6 — Live Trading](#step-6--live-trading)
5. [Key Results](#5-key-results)
6. [Charts Gallery](#6-charts-gallery)
7. [Indian Market Specifics](#7-indian-market-specifics)
8. [Quick Start](#8-quick-start)
9. [Dependencies](#9-dependencies)
10. [Glossary](#10-glossary)

---

## 1. What is Gamma Scalping? (Plain English)

Imagine you buy insurance that pays out whenever a big storm hits. You don't care *which direction* the storm comes from — you just need it to be **big enough** to justify the cost of the insurance premium.

That's gamma scalping.

- You **buy a straddle** — an ATM call option + ATM put option on NIFTY
- You don't care if NIFTY goes up or down
- You profit when NIFTY **moves a lot** (gamma P&L)
- You lose a fixed cost every day just from time passing (theta decay)
- You **continuously hedge** the delta to stay direction-neutral

The game is simple:

```
If  (how much NIFTY actually moves)  >  (how much the option implied it would move)
→   You profit

If  (how much NIFTY actually moves)  <  (how much the option implied it would move)
→   You lose
```

In options language: you win when **Realised Volatility (RV) > Implied Volatility (IV)**.

---

## 2. The Core Idea in One Picture

```
Day 0: Buy ATM Straddle on NIFTY
       NIFTY = 22,400
       Pay ₹384 per unit = ₹19,200 per lot (50 units)

       ┌─────────────────────────────────────────────┐
       │  Long CE @ ₹206  +  Long PE @ ₹178          │
       │  Total premium paid = ₹384                   │
       │                                              │
       │  Breakeven at expiry:                        │
       │    Upper = 22,400 + 384 = ₹22,784            │
       │    Lower = 22,400 - 384 = ₹22,016            │
       └─────────────────────────────────────────────┘

During the week: NIFTY oscillates
       ┌────────────────────────────────────────────────────┐
       │  NIFTY rises 200 pts  →  sell futures to hedge     │
       │  NIFTY falls 200 pts  →  buy futures to hedge      │
       │  Each hedge locks in the price swing as profit     │
       └────────────────────────────────────────────────────┘

At expiry:
       Option premium decayed → loss on options side
       Hedge trades profited  → gain on futures side
       Net result             → positive if RV > IV
```

---

## 3. Project Structure

```
gamma-scalping-nifty/
│
├── step_03_hedge_engine_standalone.py   ← Step 3 (self-contained)
├── step_04_backtest.py                  ← Step 4 (self-contained)
├── step_05_risk_analytics.py            ← Step 5 (self-contained)
├── step_06_live_trading.py              ← Step 6 (self-contained)
│
├── gamma_scalping_charts.py             ← All 12 visualizations
│
└── outputs/
    └── charts/
        ├── fig01_iv_smile.png
        ├── fig02_vol_term_structure.png
        ├── fig03_rv_estimators_cone.png
        ├── fig04_greeks_decay.png
        ├── fig05_straddle_payoff.png
        ├── fig06_trigger_comparison.png
        ├── fig07_delta_path.png
        ├── fig08_pnl_attribution.png
        ├── fig09_scenario_paths.png
        ├── fig10_monte_carlo.png
        ├── fig11_threshold_sensitivity.png
        └── fig12_scenario_heatmap.png
```

> **Note:** Steps 1 and 2 are embedded inside Steps 3–6. Every file after Step 3 is completely self-contained — just `exec()` it in Colab and all dependencies are already inside.

---

## 4. Module Breakdown

### Step 1 — Data Fetching

**What it does:** Gets the raw ingredients — live NIFTY prices, the option chain, and measures of how volatile the market actually has been.

| Component | What it fetches | Source |
|-----------|----------------|--------|
| Spot price | Current NIFTY level (e.g. ₹22,400) | NSE public API / yfinance |
| Option chain | All CE and PE prices for an expiry | NSE public API |
| Implied Volatility | What the market "expects" volatility to be | Calculated via Black-Scholes |
| Realised Volatility | What volatility actually has been | Close-to-close, Garman-Klass, Parkinson |
| Vol term structure | IV at different expiries (1d, 7d, 14d, 30d) | Computed from chain |

**Key concept — IV vs RV:**

| Term | What it means | Example |
|------|--------------|---------|
| **Implied Volatility (IV)** | What the option *price* implies about future moves | IV = 15.5% means market expects ~218 pts/day |
| **Realised Volatility (RV)** | What NIFTY *actually* moved historically | RV = 20% means it actually moved ~280 pts/day |
| **The edge** | When RV > IV, gamma scalping is profitable | Edge = 280 − 218 = 62 pts/day favourable |

The **IV smile** (Fig 01) shows that OTM puts carry higher IV than calls in the Indian market — this is the "put skew" that reflects hedging demand.

![IV Smile](outputs/charts/fig01_iv_smile.png)

---

### Step 2 — Portfolio Construction

**What it does:** Builds and tracks the position. Handles the option legs, records the delta-hedge trades using FIFO accounting, and computes live P&L.

**Strategies available:**

| Strategy | Description | When to use |
|----------|-------------|-------------|
| Long Straddle | Buy ATM CE + ATM PE | Expecting large move, don't know direction |
| Long Strangle | Buy OTM CE + OTM PE | Cheaper than straddle, needs bigger move |
| Ratio Backspread | Sell 1 ATM, buy 2 OTM | Asymmetric gamma, bullish or bearish lean |
| Iron Condor | Short strangle + long wings | Expecting low vol (opposite of scalping) |

**For gamma scalping, we always use the Long Straddle.**

**Entry at NIFTY = 22,400, IV = 15.5%, 7 days to expiry:**

| | CE (22400) | PE (22400) | Total |
|--|------------|------------|-------|
| Price | ₹205.97 | ₹178.07 | ₹384.04 |
| Delta | +0.55 | −0.45 | +0.09 ≈ 0 |
| Gamma | 0.083 | 0.083 | 0.166 |
| Theta | −₹783/day | −₹783/day | −₹1,566/day |
| Debit (1 lot = 50 units) | | | **₹19,202** |

> The straddle starts near **delta-zero** — it doesn't care which way NIFTY moves at entry. The positive gamma means the position *gains* delta when NIFTY moves (and we sell futures to lock that in as profit).

---

### Step 3 — Hedge Engine

**What it does:** Decides *when* to hedge and *how much* futures to trade to bring delta back to zero.

**The core loop (runs every 5 minutes during trading hours):**

```
1. Reprice options at current NIFTY level
2. Calculate portfolio delta (how directional are we?)
3. Check: does delta exceed the trigger threshold?
4. If YES → sell/buy futures to flatten delta back to zero
5. Record the trade, pay slippage + brokerage
6. Repeat
```

**Four trigger strategies:**

| Trigger | When it fires | Best for |
|---------|--------------|---------|
| **FixedBand** | When `|delta| ≥ threshold` (e.g. 4) | Most common, simple, works well |
| **TimeBased** | Every N minutes regardless of delta | Choppy/slow markets |
| **GammaDollar** | When `½ × Γ × ΔS² ≥ ₹300` | Only hedge when mathematically worthwhile |
| **AdaptiveBand** | Threshold shrinks near expiry and in high IV | Best average performance |

**The slippage model accounts for Indian market realities:**

| Cost component | Typical value |
|---------------|---------------|
| Base slippage | 1.0 bps (₹22.40 per lot) |
| Brokerage | ₹40 flat per order (Zerodha) |
| Market impact | Scales with order size |
| Higher in volatile markets | 1.5× slippage when IV > 20% |

**Adaptive threshold example** — the band gets much tighter near expiry:

| Days to Expiry | IV | Effective Threshold |
|---------------|-----|---------------------|
| 7d | 15.5% | 6.67 units |
| 2d | 15.5% | 4.44 units ← tightens |
| 1d | 25% | 1.33 units ← very tight |

![Delta Path Under Hedging](outputs/charts/fig07_delta_path.png)

*The top panel shows the NIFTY spot path. The bottom panel shows how delta jumps when NIFTY moves and gets flattened back to zero at each hedge event (orange marks).*

**The P&L decomposition** breaks the total return into its components:

![P&L Attribution](outputs/charts/fig08_pnl_attribution.png)

- **Gross Gamma P&L** = profit from the option's curvature — earned every time NIFTY moves
- **Theta Decay** = the daily cost of holding long options — always negative
- **Hedge Costs** = brokerage + slippage on each futures trade
- **Net P&L** = Gamma − Theta − Costs

---

### Step 4 — Backtest Engine

**What it does:** Simulates the full strategy over thousands of price paths to understand the strategy's statistical properties.

**Three levels of analysis:**

#### Level 1: Single Backtest
One price path, see exactly what happens bar-by-bar.

**Example result** (RV=20%, IV=15.5%, Δ_threshold=4, 7 days):

| Metric | Value |
|--------|-------|
| Final P&L | ₹+4,390 |
| Option MTM | ₹−3,274 |
| Hedge book P&L | ₹+15,229 |
| Total hedges executed | 136 |
| Total transaction cost | ₹7,565 |
| Max drawdown | ₹838 |

#### Level 2: 5-Scenario Backtest
Same starting point, five different volatility outcomes:

| Scenario | RV | P&L | Max Drawdown |
|----------|-----|-----|-------------|
| RV << IV (bear case) | 10.1% | **−₹11,349** | ₹11,466 |
| RV < IV (losing) | 13.2% | **−₹7,248** | ₹7,503 |
| RV ≈ IV (breakeven) | 15.5% | **−₹4,416** | ₹4,762 |
| RV > IV (winning) | 20.1% | **+₹4,910** | ₹815 |
| RV >> IV (vol spike) | 26.4% | **+₹17,992** | ₹667 |

> Notice how drawdown is *much smaller* when RV is high — the position actually stabilises when the market moves a lot.

![5-Scenario Paths](outputs/charts/fig09_scenario_paths.png)

#### Level 3: Monte Carlo (300 paths)
RV drawn randomly from U(7.8%, 31%) for each path:

| Statistic | Value |
|-----------|-------|
| Win rate | **57.5%** |
| Mean P&L | **+₹3,720** |
| Median P&L | +₹2,491 |
| Std deviation | ₹9,841 |
| Sharpe proxy | **0.378** |
| P5 (worst 5%) | −₹9,571 |
| P95 (best 5%) | +₹22,012 |
| **P&L per 1% RV-IV spread** | **+₹1,301** |
| Avg hedges per run | 85 |
| Avg transaction cost | ₹4,644 |

![Monte Carlo](outputs/charts/fig10_monte_carlo.png)

*Left: distribution of final P&L across 300 paths. Right: clear positive linear relationship between RV−IV spread and P&L.*

**Threshold sensitivity** — how does the hedge threshold affect results?

| Threshold | Mean P&L | Win Rate | Avg Hedges | Avg Cost |
|-----------|----------|----------|------------|----------|
| Δ = 2.0 | −₹120 | 40% | 172 | ₹8,473 |
| Δ = 3.0 | +₹2,684 | 100% | 121 | ₹6,243 |
| Δ = 4.0 | +₹4,501 | 93% | 85 | ₹4,602 |
| Δ = 5.0 | +₹5,349 | 100% | 60 | ₹3,423 |
| Δ = 6.0 | +₹5,645 | 100% | 48 | ₹2,816 |
| **Δ = 8.0** | **+₹7,076** | **100%** | **31** | **₹1,983** |
| Δ = 10.0 | +₹8,020 | 100% | 21 | ₹1,480 |

> **Key insight:** Tighter bands (Δ=2) cause over-hedging and transaction costs eat the edge. Wider bands (Δ=8–10) let more gross gamma accumulate before each hedge. In real trading, cap at Δ=6–8 to limit tail delta risk.

![Threshold Sensitivity](outputs/charts/fig11_threshold_sensitivity.png)

---

### Step 5 — Risk Analytics

**What it does:** Pre-trade risk assessment — tells you *before* entering whether the trade is worth it, what your maximum loss is, and when to exit.

#### Breakeven Analysis

For a 7-day straddle at NIFTY=22,400, IV=15.5%:

| Breakeven level | Value |
|----------------|-------|
| Upper BE at expiry | ₹22,784 (+1.71%) |
| Lower BE at expiry | ₹22,016 (−1.71%) |
| Upper mid-life BE | ₹22,705 |
| Lower mid-life BE | ₹22,063 |
| **Daily BE move needed** | **194.5 pts (0.87%)** |
| Implied 1σ daily move | 218.7 pts |
| **Edge (1σ − BE move)** | **+24.2 pts ✓** |

> The implied 1σ move (218.7 pts) exceeds the daily breakeven move (194.5 pts) by 24.2 points. This positive edge is what makes the trade worth entering.

#### Greeks Decay (how the position changes over time)

| DTE | Straddle Price | Gamma×lot | Theta/day | Daily BE move |
|-----|---------------|-----------|-----------|---------------|
| 7.0 | ₹384.04 | 0.0828 | −₹1,566 | 194.5 pts |
| 5.0 | ₹324.48 | 0.0980 | −₹1,818 | 192.6 pts |
| 3.0 | ₹251.26 | 0.1266 | −₹2,290 | 190.2 pts |
| 1.0 | ₹145.02 | 0.2195 | −₹3,823 | 186.7 pts |
| 0.5 | ₹102.54 | 0.3104 | −₹5,325 | 185.2 pts |

![Greeks Decay](outputs/charts/fig04_greeks_decay.png)

> Gamma rises sharply near expiry (which is good — bigger profit per price move) but Theta rises even faster (which is expensive). The daily BE move actually *decreases* slightly — counterintuitively, gamma scalping becomes more edge-per-day as expiry nears, but the absolute cost is much higher.

#### Volatility Cone — Entry Timing Signal

The vol cone tells you whether current IV is cheap or expensive compared to how NIFTY has historically moved:

| Signal | When | Action |
|--------|------|--------|
| 🟢 STRONG BUY GAMMA | IV < 25th percentile of historical RV | Enter full size |
| 🟡 BUY GAMMA | IV < Median of historical RV | Enter half size |
| ⚪ NEUTRAL | IV between median and 75th percentile | Wait for better entry |
| 🟠 AVOID LONG GAMMA | IV > 75th percentile | Don't enter |
| 🔴 SELL GAMMA | IV > 90th percentile | Reverse — sell straddle / iron condor |

![Vol Cone](outputs/charts/fig03_rv_estimators_cone.png)

#### Scenario Heatmap — What happens if both spot AND vol move?

![Scenario Heatmap](outputs/charts/fig12_scenario_heatmap.png)

*Reading the table: each cell shows P&L per lot if NIFTY moves X% and IV changes Y% — evaluated at T=3d (4 days after entry). Large spot moves (corners) are always profitable; the danger zone is the centre (no movement + vol crush).*

#### Position Risk Limits (for ₹5L capital, 1 lot)

| Greek | 1 Lot | Limit | Utilisation |
|-------|-------|-------|-------------|
| Delta | 2.74 units | 25 units | 11% ✅ |
| Gamma | 0.0828 | 0.15 | 55% ✅ |
| Theta | −₹1,566/day | −₹7,500/day | 21% ✅ |
| Vega | ₹1,235/1%IV | ₹25,000/1%IV | 5% ✅ |

> **1 lot is safe with ₹5L capital. 3 lots breaches gamma limits at this capital level.**

#### Stop-Loss System

Three independent stops that can trigger exit at any time:

| Stop type | Trigger condition | Default |
|-----------|------------------|---------|
| **Premium stop** | Lost > 50% of premium paid | Exit when ₹9,601 of ₹19,202 is gone |
| **Trailing stop** | After gaining 30%+ of debit, trail at 50% of peak | Locks in gains after good move |
| **Time stop** | 0.5 days before expiry | Exit by 12:00 on expiry Thursday |
| **IV Drop stop** | IV falls 30%+ from entry | Protects against post-event vol crush |

---

### Step 6 — Live Trading

**What it does:** Connects all the above to real market data and real (or simulated) order execution.

**Two modes:**

| Mode | What it does | Who it's for |
|------|-------------|-------------|
| **Paper mode** | Runs on simulated GBM prices, fake orders | Development, testing, learning |
| **Zerodha mode** | Real NSE data, real KiteConnect orders | Live trading (with caution) |

**Data sources:**

| Source | What it fetches | Requires |
|--------|----------------|---------|
| NSE Public API | Live option chain + spot price | Just internet |
| yfinance fallback | Spot price if NSE is blocked | `pip install yfinance` |
| KiteConnect | Live prices + order execution | Zerodha account + API key |

**Session rules built in:**

| Rule | Setting |
|------|---------|
| Entry window | 09:20 – 11:30 (don't enter too late) |
| Force exit | 15:20 (30 min before close) |
| Daily loss cap | −₹15,000 (stop trading for the day) |
| Daily profit target | +₹50,000 (take profits, stop) |
| Max concurrent straddles | 2 |

**To paper-trade a full simulated day:**

```python
exec(open("step_06_live_trading.py").read())

scalper = RealTimeScalper(mode="paper")
results = scalper.run_simulation(
    spot0   = 22400,
    T_days  = 7,
    iv_entry= 0.155,
    rv_sim  = 0.18,    # simulated realised vol
    seed    = 42,
)
print(f"Final P&L: ₹{results['final_pnl']:+,.0f}")
```

**To go live with Zerodha** (after thorough paper testing):

```python
import os
os.environ["ZERODHA_API_KEY"]      = "your_api_key"
os.environ["ZERODHA_ACCESS_TOKEN"] = "your_daily_token"

scalper = RealTimeScalper(mode="zerodha", delta_thr=4.0, num_lots=1)
scalper.run()    # blocks from 09:15 → 15:25 IST
```

---

## 5. Key Results

All numbers verified from backtests on NIFTY 50, 7-day expiry straddle, 1 lot (50 units), ₹5L capital.

### Single backtest (RV=20%, IV=15.5%, Δ_thr=4)

```
Entry: NIFTY = 22,400  |  Straddle = ₹384  |  Total debit = ₹19,202

                     WINNING PATH (RV=20%)
                     ─────────────────────
  Gross Gamma P&L  : +₹27,514   ← earned from price moves
  Theta Decay      : −₹13,670   ← paid just from time passing
  Hedge Costs      : −₹7,565    ← brokerage + slippage
  ─────────────────────────────
  Net P&L          : +₹4,390    ← net win

                     LOSING PATH (RV=10%)
                     ────────────────────
  Net P&L          : −₹11,349   ← vol was too low, theta ate everything
  Max drawdown     : ₹11,466
```

### Monte Carlo summary (300 paths)

```
  Win rate       : 57.5%
  Mean P&L       : ₹+3,720
  Sharpe proxy   : 0.378
  P&L per 1% RV  : ₹+1,301   ← for every 1% extra vol you get, earn ₹1,301

  P5  (bad day)  : −₹9,571
  P95 (good day) : +₹22,012
```

### Days to theta-out

```
  If NIFTY doesn't move at all for 7 days:
  Premium paid = ₹384
  Daily theta  = ₹31.32 per unit
  Days to lose everything = 12.3 days
  
  (At 7 days to expiry, you lose everything in ~12 days of zero movement
   — but you only *hold* for 7 days, so this gives you margin)
```

---

## 6. Charts Gallery

All 12 charts are in `outputs/charts/`. Here's what each one shows:

| Chart | Step | What it visualises |
|-------|------|-------------------|
| [Fig 01](outputs/charts/fig01_iv_smile.png) | Data | IV smile — put skew in Indian market |
| [Fig 02](outputs/charts/fig02_vol_term_structure.png) | Data | How IV and straddle price change across expiries |
| [Fig 03](outputs/charts/fig03_rv_estimators_cone.png) | Data | Historical RV distribution — entry signal |
| [Fig 04](outputs/charts/fig04_greeks_decay.png) | Portfolio | Gamma, theta, vega as days pass |
| [Fig 05](outputs/charts/fig05_straddle_payoff.png) | Portfolio | Profit/loss diagram at expiry |
| [Fig 06](outputs/charts/fig06_trigger_comparison.png) | Hedge Engine | Which trigger strategy earns most |
| [Fig 07](outputs/charts/fig07_delta_path.png) | Hedge Engine | Delta being flattened in real-time |
| [Fig 08](outputs/charts/fig08_pnl_attribution.png) | Hedge Engine | Gamma vs theta vs cost waterfall |
| [Fig 09](outputs/charts/fig09_scenario_paths.png) | Backtest | 5 volatility scenarios side-by-side |
| [Fig 10](outputs/charts/fig10_monte_carlo.png) | Backtest | 300-path P&L distribution |
| [Fig 11](outputs/charts/fig11_threshold_sensitivity.png) | Backtest | How delta threshold affects profit |
| [Fig 12](outputs/charts/fig12_scenario_heatmap.png) | Risk | P&L for every spot+vol combination |

---

## 7. Indian Market Specifics

All parameters are calibrated for the Indian equity derivatives market (NSE):

| Parameter | NIFTY | BANKNIFTY | FINNIFTY |
|-----------|-------|-----------|----------|
| Lot size | 50 | 15 | 40 |
| Strike gap | ₹50 | ₹100 | ₹50 |
| Weekly expiry | Thursday | Thursday | Tuesday |
| Session hours | 09:15 – 15:30 | 09:15 – 15:30 | 09:15 – 15:30 |
| Bars/day (5-min) | 78 | 78 | 78 |
| Risk-free rate | 6.5% (RBI repo) | 6.5% | 6.5% |

**Important NSE rules embedded in the code:**

- **STT warning:** Exercised ITM options attract STT at 0.125% of notional. Always exit options before expiry, never let them exercise.
- **Put skew:** OTM puts carry +2.5% extra IV per 1% move. This is hardcoded into the synthetic chain builder.
- **Symbol format:** Weekly options use `NIFTY26{M}{DD}{STRIKE}{CE/PE}` format (e.g. `NIFTY2640222400CE`).

---

## 8. Quick Start

### Google Colab (recommended)

```python
# Install dependencies
!pip install numpy pandas scipy matplotlib

# Run any step — each file is completely self-contained
exec(open("step_04_backtest.py").read())

# Run a full Monte Carlo backtest
mc_df = run_monte_carlo(
    spot0      = 22400,
    T_days     = 7,
    iv_entry   = 0.155,
    n_paths    = 200,
    delta_thr  = 4.0,
)
mc_summary(mc_df, iv_entry=0.155)
```

```python
# Run the complete pipeline (scenarios + MC + sensitivity) in one call
results = run_full_backtest(
    spot0          = 22400,
    T_days         = 7,
    iv_entry       = 0.155,
    n_mc_paths     = 200,
    run_sensitivity= True,
)
```

```python
# Generate all 12 charts
exec(open("gamma_scalping_charts.py").read())
# → saves to ./charts/
```

```python
# Pre-trade risk report
exec(open("step_05_risk_analytics.py").read())
report = risk_report(spot=22400, iv_atm=0.155, expiry_days=7, capital=500_000)
```

```python
# Paper trading simulation
exec(open("step_06_live_trading.py").read())
scalper = RealTimeScalper(mode="paper")
results = scalper.run_simulation(spot0=22400, T_days=7, rv_sim=0.18)
```

---

## 9. Dependencies

```bash
pip install numpy pandas scipy matplotlib
```

| Library | Version | Used for |
|---------|---------|---------|
| numpy | ≥1.24 | GBM paths, matrix math |
| pandas | ≥2.0 | DataFrames for chain, P&L history |
| scipy | ≥1.10 | `norm.cdf/pdf` for Black-Scholes, Brent's IV solver |
| matplotlib | ≥3.7 | All 12 charts |
| requests | ≥2.28 | NSE API calls (Step 6 only) |
| kiteconnect | ≥4.0 | Zerodha live trading (Step 6 live mode only) |
| yfinance | ≥0.2 | Historical data / fallback spot price |

> Steps 3–5 only need `numpy pandas scipy`. Matplotlib only for the charts file. `requests`, `kiteconnect`, and `yfinance` are only needed if you run Step 6.

---

## 10. Glossary

| Term | Plain English meaning |
|------|----------------------|
| **ATM (At The Money)** | Strike price equal to current NIFTY level |
| **Straddle** | Buying a call AND put at the same strike — profits from big moves either way |
| **CE (Call European)** | Option that pays when NIFTY goes *above* the strike |
| **PE (Put European)** | Option that pays when NIFTY goes *below* the strike |
| **Delta (Δ)** | How much the option price changes for every ₹1 move in NIFTY |
| **Gamma (Γ)** | How much delta *itself* changes — higher gamma = more "curvature" = better for scalping |
| **Theta (Θ)** | How much the option loses per day just from time passing — always negative for buyers |
| **Vega (V)** | How much the option changes if implied volatility moves by 1% |
| **IV (Implied Volatility)** | The market's "forecast" of future volatility, extracted from option prices |
| **RV (Realised Volatility)** | How much the index *actually* moved, measured from historical price data |
| **Delta hedge** | Selling/buying NIFTY futures to bring portfolio delta back to zero |
| **Gamma scalping** | Repeatedly delta-hedging a long-gamma position to capture the P&L from each move |
| **Breakeven move** | The minimum daily move NIFTY needs to make for the trade to profit that day |
| **FIFO** | First-In-First-Out accounting for futures lots — matches NSE/Zerodha's method |
| **GBM** | Geometric Brownian Motion — the mathematical model used to simulate stock prices |
| **DTE** | Days To Expiry |
| **OTM** | Out of The Money — strike price far from current NIFTY level |
| **Vol cone** | Chart showing the distribution of historical RV at different lookback windows |
| **Vol regime** | Whether the current IV is cheap or expensive relative to history |
| **Slippage** | The difference between the price you *intended* to trade at vs what you actually got |

---

## ⚠️ Disclaimer

This project is built for **educational and research purposes**. Options trading involves substantial risk of loss. The results shown are from simulations and historical analysis — past performance is not indicative of future results.

Before trading with real money:
1. Paper trade for at minimum 4–8 weeks
2. Understand that a single high-IV event (budget, Fed, earnings) can cause large drawdowns
3. Never risk more than you can afford to lose
4. Consult a SEBI-registered financial advisor

---

*Built with Python · Calibrated for NSE · Runs on Google Colab*
