\# PROJECT SPECIFICATION: ALGOBOT



\## 1. FIXED REQUIREMENTS (NEVER CHANGE WITHOUT ASKING)

\- Application Name: Algobot

\- Platform: MetaTrader 5 (MT5) Terminal — Native MQL5

\- Account Mode: Hedging allowed (`ACCOUNT\_MARGIN\_MODE\_RETAIL\_HEDGING`); netting not allowed (blocks initialization via `INIT\_FAILED` on non-hedging accounts)

\- Symbol Attachment: Can be applied to any symbol

\- Timeframe Attachment: Can be applied to any chart timeframe

\- Self-Configuring Parameters: Indicator parameters are automatically set by Algobot based on detected symbol type, trend, and movement speed—not exposed as user inputs.

\- AutoTrading Input: User input `AutoTrading` (`bool`, default `false`). When `false`, Algobot operates in \*\*Forecast-Only Mode\*\* (computes and displays forecasts, dynamic TP updates, and retirements, and \*\*never\*\* places market or limit orders). Orders are placed \*\*only\*\* when `AutoTrading = true`.

\- Risk Bypass Input: User input `Risk Bypass` (`bool`, default `false`). When `false`, all account-balance maximum risk rules and risk gates apply; when `true`, Algobot ignores all risk calculations/blocks and places the order \*\*if `AutoTrading = true`\*\* (if `AutoTrading = false`, Algobot still only forecasts).



\## 2. FIXED FUNCTIONS (LOCKED LOGIC)

\- Allowed Trading Timeframes: Trades only on \*\*M5, M15, and M30\*\*

\- Trade Limit (Option B): Maximum 1 active trade per timeframe per symbol (across M5, M15, and M30)

\- Candle-Driven Detection Pipeline (Fixed Sequence on Candle Read):

&#x20; 1. \*\*Symbol Detection:\*\* Identify the current chart/target symbol (`\_Symbol` / target symbol).

&#x20; 2. \*\*Market Session Check:\*\* Detect whether the market is open or closed.

&#x20; 3. \*\*Symbol Type Detection:\*\* Classify what type of symbol it is (e.g., Forex, Metals/Mining, Crypto, etc.).

&#x20; 4. \*\*Market State \& Pace Detection:\*\* Detect trend direction (`Up` / `Down` / `Sideways`), structure quality (`Calm` / `Choppy`), and speed (`Slow` / `Fast` pace) from candle data.

\- Candle-Led Reversal \& Forecast Engine (Core Priority):

&#x20; 1. \*\*Candle Base + Indicator Confirmation:\*\* Candle structure and location drive the read first; indicators confirm validity rather than replacing candle reading.

&#x20; 2. \*\*Combined Entry \& Stop-Loss:\*\* Entry price and Stop-Loss are determined together from candle structure and confirming indicators.

&#x20; 3. \*\*Single Dynamic Take-Profit:\*\* Uses \*\*only one Take-Profit\*\* (no TP2). The target is realistic and achievable, and dynamically adjusts as market movement/pace changes on each closed bar.

&#x20; 4. \*\*Indicator-Measured Lot Size \& Risk Gate:\*\* Calculates lot size from account balance, maximum risk, and indicator/volatility outcomes; clamps to and explicitly declares the symbol's minimum supported lot (`SYMBOL\_VOLUME\_MIN`) when below minimum. When `Risk Bypass = true`, ignores all risk calculations/blocks and allows trade execution if `AutoTrading = true`.

&#x20; 5. \*\*Forecast Duration:\*\* Every forecast provides an expected duration/time window for the projected move.

\- Order Type \& Execution Rules:

&#x20; 1. \*\*Market vs. Limit Placement (`AutoTrading = true` only):\*\* Based on the forecast, if `AutoTrading = true`, Algobot places either a market order or a limit order; if `AutoTrading = false`, Algobot outputs the forecast on the HUD/chart without placing orders.

&#x20; 2. \*\*Limit Order Lifecycle:\*\* When a limit order is active, on each closed bar Algobot re-checks the forecast: if the forecast changes enough, the limit order is closed/canceled and replaced with a fresh one; if roughly 40%–50% of the forecast duration passes without filling, the limit order is closed/canceled; and as the forecast updates, the limit order's TP is dynamically adjusted alongside it.

&#x20; 3. \*\*Market Order Same-Candle \& Old-Forecast Lock:\*\* For market orders, once a trade closes, Algobot \*\*never\*\* places a new trade on the \*\*same candle\*\* or on an \*\*old forecast\*\*.

\- Forecast Retirement / Expiration Conditions:

&#x20; 1. Market did not meet the forecast.

&#x20; 2. Before TP is reached or duration expires, the market flips.

&#x20; 3. The user manually closes an open trade, retiring/expiring the related forecast.

&#x20; 4. Market enters a dilemma against the forecast, moves counter to the forecast, or weakens by roughly 50% relative to the expected move.

\- Trade Closure Conditions:

&#x20; 1. Whenever a forecast expires/retires for any of the reasons above, related active trades (both market and limit orders) close/cancel.

&#x20; 2. TP or SL is hit.

&#x20; 3. Forecast duration expires.



\## 3. LOCKED DESIGN DECISIONS (FROM AI ADVICE)



\### 3.1 Supporting Indicators \& Candle-First Role

\- \*\*Primary Signal Rule (Candle-First):\*\* Candle structure and location drive every read first (rejection wicks/pin bars, structural engulfing, sweep \& reclaim, pullback structure). Indicators \*\*never\*\* generate standalone entries—they act strictly as validators and measurement rulers across five roles:

&#x20; 1. \*\*Location \& Stretch — Session / Rolling VWAP + ATR Z-Score (`(Close - FairValue) / ATR\_slow`):\*\* Confirms whether a candle reversal occurs at a statistically stretched extreme (mean-reversion) or at a dynamic fair-value pullback zone (continuation), normalized across any symbol.

&#x20; 2. \*\*Structure Quality \& Movement Pace — Kaufman Efficiency Ratio (`KER`) + Dual-ATR Pace Ratio (`ATR\_fast / ATR\_slow`):\*\* Measures directional efficiency (`0.0–1.0`) vs. overlap chop to classify `Calm` vs. `Choppy` structure and `Slow` vs. `Fast` pace.

&#x20; 3. \*\*Trend Direction \& Flip Anchor — McGinley Dynamic (`MD`) + ATR-Normalized Slope:\*\* Adaptive velocity-adjusted trendline used to classify `Up` / `Down` / `Sideways` and anchor structural market-flip detection without slow-MA lag.

&#x20; 4. \*\*Momentum Exhaustion \& Absorption — Smoothed Fast RSI (`RSI\_smooth`) + Tick-Volume Effort (`VolRatio`):\*\* Confirms momentum deceleration/divergence and volume absorption backing the reversal candle.

&#x20; 5. \*\*Volatility, Risk \& Target Ruler — Wilder's ATR (`ATR\_fast` \& `ATR\_slow`):\*\* Supplies volatility buffers for combined Entry/SL, scaling for the single dynamic TP and forecast duration, and the volatility denominator for lot sizing.



\### 3.2 Limit Order Lifecycle \& Replacement Threshold

\- \*\*Unfilled Duration Cutoff:\*\* Locked at \*\*45% of forecast duration\*\* (`ElapsedSeconds >= 0.45 \* ForecastDurationSeconds` or `ElapsedBars >= MathCeil(0.45 \* ForecastBars)`). Unfilled pending limit orders exceeding 45% are canceled and the forecast retires.

\- \*\*Forecast Drift Score (`FDS`) for Closed-Bar Replacement:\*\*

&#x20; `FDS = Sqrt( 0.50 \* ((E\_new - E\_old) / ATR\_fast)^2 + 0.35 \* ((SL\_new - SL\_old) / ATR\_fast)^2 + 0.15 \* ((TP\_new - TP\_old) / ATR\_fast)^2 )`

&#x20; - \*\*If `FDS < 0.35`:\*\* Keep the existing pending limit order (update TP via `OrderModify` only if `|TP\_new - TP\_old| >= 0.10 \* ATR\_fast`).

&#x20; - \*\*If `FDS >= 0.35`:\*\* Forecast changed enough (direction still valid) → Cancel and replace with recalculated Entry, SL, TP, and Lot Size.

\- \*\*Anti-Churn Safeguards:\*\* Maximum \*\*1 replacement\*\* per active forecast leg; preserve the original forecast expiry clock across incremental replacements; verify `SYMBOL\_TRADE\_FREEZE\_LEVEL` and `SYMBOL\_TRADE\_STOPS\_LEVEL` before modifying or replacing.



\### 3.3 Forecast Retirement Mathematical Triggers (Closed-Candle Driven)

All retirement evaluations run strictly on \*\*closed candle OHLC (`bar\[1]`)\*\*—never intrabar tick noise—and never allow an indicator-only read to override a favorable rejection candle:

1\. \*\*Market Flips:\*\* Retires if \*\*either\*\* Candle Structure \*\*or\*\* Candle-Confirmed Flow flips against the forecast:

&#x20;  - \*\*Path A — Structural Displacement Flip (Candle-Led):\*\* Closed bar prints a strong opposing body (`Body/Range >= 0.55`, `VolRatio >= 1.15`) closing decisively past the forecast's invalidation swing (`Close\[1] < InvalidationSwing - 0.10 \* ATR\_fast` for Buy; `Close\[1] > InvalidationSwing + 0.10 \* ATR\_fast` for Sell).

&#x20;  - \*\*Path B — Candle-Confirmed Flow Flip:\*\* Closed bar closes \*\*in the opposing candle direction\*\* (`Close\[1] < Open\[1]` without bullish rejection pin-bar for Buy; `Close\[1] > Open\[1]` without bearish rejection pin-bar for Sell) \*\*AND\*\* crosses `MD` (`Close\[1] < MD\[1] - 0.15 \* ATR\_fast` for Buy; `> MD\[1] + 0.15 \* ATR\_fast` for Sell) with `Slope\_ATR` (`(MD\[1] - MD\[4]) / (3 \* ATR\_fast)`) reversed beyond `±0.15` and `RSI\_smooth\[1]` (`< 45` for Buy / `> 55` for Sell).

2\. \*\*Dilemma Against Forecast:\*\* After `>= max(3 closed bars, 25% of ForecastBars)` without reaching `0.35 \* TP\_Dist`, retires when \*\*all 3\*\* hold on closed bars:

&#x20;  - `KER < 0.22` (or drops `>= 50%` from `KER\_0` into `Choppy < 0.30`),

&#x20;  - Last 3 closed bars show `>= 2` opposing rejection wicks (`>= 45%` of bar range against forecast) or overlapping alternating bodies with net progress `|Close\[1] - Close\[4]| < 0.25 \* ATR\_slow`,

&#x20;  - Favorable progress `< 0.35 \* TP\_Dist`.

3\. \*\*\~50% Weakening Relative to Expected Move:\*\* Track `Strength(t) = 0.45 \* KER(t) + 0.35 \* min(1.0, |Slope\_ATR(t)| / 0.50) + 0.20 \* min(1.0, AlignedMomentum(t) / 25.0)` from closed candles. Retires if \*\*either\*\*:

&#x20;  - \*\*Case A — Pre-Target Velocity/Strength Decay:\*\* `ElapsedTime >= 35%` of `ForecastDuration` (`>= 3 closed bars`), favorable move `< 45%` of `TP\_Dist`, \*\*AND\*\* (`Strength\_t <= 0.50 \* Strength\_0` OR `RealizedPace / ExpectedPace <= 0.50` for 2 consecutive closed bars).

&#x20;  - \*\*Case B — \~50% Giveback of Expected Move:\*\* After reaching closed-bar peak `MFE >= 0.50 \* TP\_Dist`, closed-bar gain retraces `>= 50%` (`CurrentGain <= 0.50 \* MFE`) on a counter-direction closed candle (`Close\[1] < Open\[1]` for Buy / `Close\[1] > Open\[1]` for Sell with `VolRatio >= 1.10`).



\### 3.4 Self-Configuring Parameter Rules (Zero Exposed Indicator Inputs)

\- \*\*Layer 1 — Symbol-Type Baselines (`OnInit` via `SYMBOL\_PATH`, `SYMBOL\_CURRENCY\_BASE/PROFIT`, and Symbol Classification):\*\*

&#x20; - \*\*Forex:\*\* `ATR\_fast = 7`, `ATR\_slow = 21`, `KER\_N = 14`, `MD\_N = 14`, `RSI\_N = 9`, `VolSMA\_N = 20`, `VWAP = Daily Session` (fallback Rolling 48).

&#x20; - \*\*Metals (`XAU\*`, `XAG\*`, `XPT\*`, `XPD\*`):\*\* `ATR\_fast = 5`, `ATR\_slow = 24`, `KER\_N = 12`, `MD\_N = 16`, `RSI\_N = 7`, `VolSMA\_N = 20`, `VWAP = Daily Session`.

&#x20; - \*\*Crypto (`BTC\*`, `ETH\*`, etc. / 24-7):\*\* `ATR\_fast = 5`, `ATR\_slow = 28`, `KER\_N = 10`, `MD\_N = 12`, `RSI\_N = 7`, `VolSMA\_N = 24`, `VWAP = Rolling 24h` (`M5=288`, `M15=96`, `M30=48`).

&#x20; - \*\*Indices / Energies / Other:\*\* `ATR\_fast = 6`, `ATR\_slow = 21`, `KER\_N = 12`, `MD\_N = 14`, `RSI\_N = 8`, `VolSMA\_N = 20`, `VWAP = Daily Session`.

\- \*\*Layer 2 — Regime Hysteresis \& Closed-Bar Adaptation (`bar\[1]`):\*\*

&#x20; - \*\*Hysteresis:\*\* Quality enters `Calm` at `KER >= 0.37` and drops to `Choppy` at `KER < 0.33`; Pace enters `Fast` at `ATR\_fast / ATR\_slow >= 1.22` (or `TR\[1] >= 1.35 \* ATR\_slow`) and returns to `Slow` at `< 1.15`. `MD` updates recursively from `MD\[2]` so period shifts never jump or repaint.

&#x20; - \*\*`Calm + Fast`:\*\* `MD\_N × 0.80`, `RSI\_N × 0.80` (min 5), `KER\_N × 1.00`; pullbacks `|Z| <= 0.85` or extremes `|Z| >= 1.50`; `VolRatio >= 1.05`; SL buffer `0.35 \* ATR\_fast`; TP factor `1.15x`.

&#x20; - \*\*`Calm + Slow`:\*\* `MD\_N × 1.00`, `RSI\_N × 1.00`, `KER\_N × 1.00`; pullbacks `|Z| <= 0.75` or extremes `|Z| >= 1.40`; `VolRatio >= 1.10`; SL buffer `0.35 \* ATR\_fast`; TP factor `0.85x`.

&#x20; - \*\*`Choppy + Fast`:\*\* `MD\_N × 1.25`, `RSI\_N × 1.25`, `KER\_N × 1.20`; extremes only `|Z| >= 1.80`; `VolRatio >= 1.25`; SL buffer `0.55 \* ATR\_fast`; TP factor `0.85x`.

&#x20; - \*\*`Choppy + Slow`:\*\* `MD\_N × 1.15`, `RSI\_N × 1.00`, `KER\_N × 1.00`; stand aside if `KER < 0.22`, else extremes only `|Z| >= 2.00`, `VolRatio >= 1.20`, `Spread <= 0.15 \* ATR\_fast`; SL buffer `0.50 \* ATR\_fast`; TP factor `0.75x`.



\### 3.5 Forecast Duration Calculation \& Display (Duration-First Model)

\- \*\*Step 1 — Calculate Forecast Duration First (`ForecastBars` on Creation):\*\*

&#x20; - Measure `AvgSwingBars` (median/mean bar duration of the last `3–5` completed swing legs on that timeframe) and blend `50/50` with the regime's expected wave length (`BaseBars`):

&#x20;   - \*\*`M5`:\*\* `BaseBars` = `14` (`Calm+Fast`), `12` (`Calm+Slow`), `8` (`Choppy`) → clamped \*\*`\[6, 24]` bars\*\* (`30m – 2h 00m`).

&#x20;   - \*\*`M15`:\*\* `BaseBars` = `10` (`Calm+Fast`), `9` (`Calm+Slow`), `6` (`Choppy`) → clamped \*\*`\[4, 16]` bars\*\* (`1h 00m – 4h 00m`).

&#x20;   - \*\*`M30`:\*\* `BaseBars` = `8` (`Calm+Fast`), `7` (`Calm+Slow`), `5` (`Choppy`) → clamped \*\*`\[3, 12]` bars\*\* (`1h 30m – 6h 00m`).

&#x20; - \*\*Limit Order Allowance:\*\* Add `FillBufferBars = min(3, MathCeil(|Close\[1] - LimitEntry| / (0.50 \* ATR\_fast)))` inside the timeframe clamp; `MoveBars = max(2, ForecastBars - FillBufferBars)` represents expected post-fill move bars.

&#x20; - \*\*Session-Gap Protection \& Fixed Expiry:\*\* Count \*\*open trading bars elapsed\*\* (`Bars(...)`) rather than wall-clock seconds across closed sessions/weekends, and keep `ForecastBars` fixed once created.

\- \*\*Display Across M5, M15, and M30:\*\*

&#x20; - \*\*HUD 3-Row Matrix:\*\* Displays bar progress + time remaining (e.g., `Bar 4/12 • 40m`, amber at `>= 75%` elapsed), or `Lim 2/6b • 20m` for unfilled limits approaching the `45%` cutoff.

&#x20; - \*\*Chart Canvas:\*\* Vertical expiry marker (`OBJ\_VLINE`) for the chart's currently viewed timeframe plus color-coded `\[M5 TP]`, `\[M15 TP]`, `\[M30 TP]` horizontal labels.



\### 3.6 Single Dynamic Take-Profit (No TP2) \& Closed-Bar Update Rules

\- \*\*Initial `TP\_0` Calculation (Derived From `MoveBars` + Structure):\*\*

&#x20; - \*\*Volatility-Diffusion Projection:\*\* `ProjectedMove = ATR\_slow \* Sqrt(MoveBars) \* (0.55 + 0.65 \* KER) \* RegimeTPFactor` (`1.15` `Calm+Fast`, `0.85` `Calm+Slow`/`Choppy+Fast`, `0.75` `Choppy+Slow`).

&#x20; - \*\*Candle-Structure Cap:\*\* Trim `ProjectedMove` just inside the nearest clean opposing swing extreme / VWAP wall (`StructureDist - 0.15 \* ATR\_fast`) over the last 20–40 bars.

&#x20; - \*\*R:R Clamp:\*\* Clamp `TP\_Dist\_0` to `\[1.20 \* SL\_Dist, 3.00 \* SL\_Dist]` (skip trade if opposing structure forces `< 1.15 \* SL\_Dist`).

\- \*\*Closed-Bar Dynamic Adjustment (`bar\[1]`, run only if Forecast Retirement checks pass):\*\*

&#x20; - Compute `RemainingBars = max(1, ForecastBars - ElapsedBars)` and `RemainingMove = ATR\_slow\_t \* Sqrt(RemainingBars) \* (0.55 + 0.65 \* KER\_t) \* RegimeTPFactor\_t`.

&#x20; - \*\*Clean Acceleration (`Calm + Fast` in favor):\*\* If `Close\[1] ± RemainingMove` expands beyond `OldTP`, blend outward smoothly (`NewTP = OldTP + 0.50 \* (CandidateTP - OldTP)`), capped by opposing structure and `+20%` max expansion (`<= 1.20 \* TP\_Dist\_0`).

&#x20; - \*\*Deceleration / Quality Degradation (`Fast -> Slow` or `Calm -> Choppy`):\*\* Contract inward toward realistic remaining range (`Buy: min(OldTP, Close\[1] + RemainingMove)`, `Sell: max(OldTP, Close\[1] - RemainingMove)`), never contracting closer to Entry than `max(0.85 \* SL\_Dist, 0.50 \* TP\_Dist\_0)` and never behind Entry.

&#x20; - \*\*Pending Limit Orders (`FDS < 0.35`):\*\* Apply the same update measured from the limit order's `EntryPrice`.

\- \*\*Execution Deadband \& Safety Guards:\*\* Only `Modify` if `|NewTP - CurrentTP| >= 0.10 \* ATR\_fast` (normalized to `SYMBOL\_TRADE\_TICK\_SIZE`); freeze TP once Bid/Ask is within `0.30 \* ATR\_fast` of `CurrentTP`; respect `SYMBOL\_TRADE\_STOPS\_LEVEL` + Spread and `SYMBOL\_TRADE\_FREEZE\_LEVEL`.



\### 3.7 Default Max-Risk, Portfolio Cap \& Lot Sizing (`AutoTrading` \& `Risk Bypass`)

\- \*\*Master Execution Gate (`AutoTrading`):\*\* When `AutoTrading = false`, Algobot remains strictly in \*\*Forecast-Only Mode\*\* (projects forecasts, shows theoretical lot/entry/SL/TP on the HUD, and places zero broker orders regardless of `Risk Bypass`).

\- \*\*Baseline Max Risk (`Risk Bypass = false`):\*\* \*\*`1.0%` of `ACCOUNT\_BALANCE`\*\* per trade, with a \*\*`3.0%` total concurrent risk cap\*\* across the 3 allowed timeframes (`M5`, `M15`, `M30`, max 1 active trade per timeframe).

\- \*\*Indicator-Measured Lot Formula (`Risk Bypass = false`):\*\*

&#x20; - `RiskAmount = AccountBalance \* 0.01`

&#x20; - `RawLots = RiskAmount / ((SL\_Dist / SYMBOL\_TRADE\_TICK\_SIZE) \* SYMBOL\_TRADE\_TICK\_VALUE)`

&#x20; - Rounded down to `SYMBOL\_VOLUME\_STEP`.

\- \*\*Minimum Lot Clamp \& Risk Gate (`Risk Bypass = false` when `RawLots < SYMBOL\_VOLUME\_MIN`):\*\*

&#x20; - Compute `MinLotRisk = (SL\_Dist / SYMBOL\_TRADE\_TICK\_SIZE) \* SYMBOL\_TRADE\_TICK\_VALUE \* SYMBOL\_VOLUME\_MIN`.

&#x20; - Clamp to `SYMBOL\_VOLUME\_MIN` and explicitly declare `"Clamped to Min Lot"` if `MinLotRisk <= 1.50 \* RiskAmount`; block trade and declare `"Blocked: Exceeds Max Risk"` if `MinLotRisk > 1.50 \* RiskAmount` (or if adding the trade breaches the `3.0%` concurrent cap).

\- \*\*Bypass Mode (`Risk Bypass = true`):\*\* Do \*\*not\*\* apply risk calculations, `1.0%` / `3.0%` limits, or min-lot risk blocks; execute at `SYMBOL\_VOLUME\_MIN` (bounded only by broker free margin via `OrderCalcMargin` vs `ACCOUNT\_MARGIN\_FREE`) \*\*if `AutoTrading = true`\*\*.



\### 3.8 Live Profit Management \& Trailing Stop Rules

\- \*\*Stage 0 — Breathing Room (`< 45%` of `TP\_Dist` and `< 0.90 \* SL\_Dist`):\*\* Keep initial structural SL untouched; Section 3.3 handles early flips/dilemmas.

\- \*\*Stage 1 — Breakeven + Spread Lock (`>= min(0.45 \* TP\_Dist, 0.90 \* SL\_Dist)` closed bar, or `>= 0.55 \* TP\_Dist` intrabar spike):\*\* Move SL to `EntryPrice + CurrentSpread` (Buy) / `EntryPrice - CurrentSpread` (Sell).

\- \*\*Stage 2 — 2-Bar Candle Structure + ATR Trail (`>= 0.65 \* TP\_Dist` closed bar):\*\* Trail behind last 2 closed candles (`min(Low\[1], Low\[2]) - 0.10 \* ATR\_fast` for Buy; `max(High\[1], High\[2]) + 0.10 \* ATR\_fast` for Sell), bounded from `Close\[1]` within `\[0.65 \* ATR\_fast, 1.20 \* ATR\_fast]` (`Calm+Fast`) or `\[0.45 \* ATR\_fast, 0.90 \* ATR\_fast]` (`Calm+Slow` / `Choppy`).

\- \*\*Stage 3 — Near-TP Tight Lock (`>= 0.85 \* TP\_Dist`):\*\* Tighten behind latest closed bar (`Low\[1] - 0.05 \* ATR\_fast` for Buy; `High\[1] + 0.05 \* ATR\_fast` for Sell), bounded within `0.35 \* ATR\_fast` of price.

\- \*\*Monotonic \& Broker Safety:\*\* Strictly ratchet-only (never widens SL); issue `PositionModify` only when `|NewSL - CurrentSL| >= 0.08 \* ATR\_fast`; respect `SYMBOL\_TRADE\_STOPS\_LEVEL` + Spread and `SYMBOL\_TRADE\_FREEZE\_LEVEL`.



\### 3.9 On-Chart Dashboard \& Visual Layout

\- \*\*Native MT5 Rendering \& Performance:\*\* Top-left collapsible HUD built with DPI-scaled `OBJ\_RECTANGLE\_LABEL` + `OBJ\_LABEL` + `OBJ\_BUTTON` using \*\*diff-only updates\*\* (no flicker, zero debug/telemetry clutter). Header includes \*\*`\[Focus]`\*\*, \*\*`\[Lines]`\*\* (\*Current TF / All 3 TFs / Off\*), and \*\*`\[–]`\*\* collapse toggle.

\- \*\*4 Grouped HUD Sections (Explicit Headers):\*\*

&#x20; 1. \*\*`SYMBOL \& SESSION`:\*\* `ALGOBOT` title, symbol + detected class (`FOREX`, `METALS`, `CRYPTO`, `INDICES`), `SESSION: OPEN/CLOSED`, `AUTO: OFF (FORECAST ONLY)` vs `AUTO: ON`, `RISK: 1.0%` vs `BYPASS: ON` badge, and global symbol status (`ACTIVE`, `Forecast Only`, `Market Closed`, `Netting Blocked`, `Risk Cap Full`).

&#x20; 2. \*\*`ACCOUNT \& RISK GATE`:\*\* Balance, live floating P\&L (`$` \& `%`), active exposure (`X Live, Y Limit / 3 max • Z% / 3.0%`), and explicit `SYMBOL\_VOLUME\_MIN` / `Risk Bypass` declaration (`Clamped to Min Lot`, `Blocked: Exceeds Max Risk`, or `Risk Bypassed: Min Lot`).

&#x20; 3. \*\*`3-TIMEFRAME FORECASTS \& TRADES` (`M5`, `M15`, `M30` — 1 independent forecast + max 1 trade per TF):\*\*

&#x20;    - Columns: `TF` (marks active chart TF), `Market Read` (`UP/DN/SW • Calm/Chop • Fast/Slow`), `Phase` (`LIVE BUY/SELL`, `LIMIT BUY/SELL`, `FORECAST`, `LOCKED`, `NO TRADE`), `Lots | Entry | SL \[Stage] | TP` (showing `\[BE]`, `\[2B]`, `\[85%]`), `Timer` (`Bar X/Yb` or `Lim X/Yb` or `Next Bar`), and `Doing / Why` (live P\&L + trail stage, limit `FDS` status, `Forecast Only (Auto OFF)`, exact no-trade blocker such as `No Candle Pattern`, `KER < 0.22`, `Bad Location`, `Low Vol`, `Wall < 1.15R`, `Spread > 0.20 ATR`, `Min Lot > Max Risk`, `Same-Candle Lock`, or recent retirement reason `Ret: Flip / Dilemma / 50% Weak / Canceled 45% / Manual Close`).

&#x20; 4. \*\*`FORECAST INSPECTOR` (Collapsible Click-Selected TF Footer):\*\* Clicking `M5`, `M15`, or `M30` shows that timeframe's exact candle pattern, indicator validation readings (`Z`, `KER`, `Slope`, `VolRatio`, `FDS`), and projected duration/plan.

\- \*\*Bounded On-Chart Canvas Lines:\*\* Color-coded finite `OBJ\_TREND` rays (`RAY\_RIGHT = false` from Entry Bar to Expiry Bar; \*\*`M5` Cyan\*\*, \*\*`M15` Amber\*\*, \*\*`M30` Violet\*\*) with compact right-side labels (`\[M15 TP]`, `\[M15 SL • BE+]`) and a subtle dashed vertical `ForecastExpiry` line (`OBJ\_VLINE`) for the chart's active timeframe.



\## 4. SPECIFICATION STATUS

\- All Section 3/4 design topics are now \*\*resolved and locked\*\* into Sections 3.1–3.9. `Algobot\_e22df64d.md` is complete and ready as the single source of truth for planning and implementation.

