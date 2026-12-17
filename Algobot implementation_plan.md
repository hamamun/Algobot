# Algobot — Modular Implementation Plan & AI Builder Blueprint

A zero-overwrite, part-by-part engineering blueprint for **Algobot**, engineered strictly from **`Algobot_e22df64d.md`** so any AI coding assistant can build each part cleanly without guessing formulas, introducing MQL5 runtime bugs, or modifying already-completed parts.

---

### User Review & Critical Decisions

> [!IMPORTANT]
> **Mandatory Pre-Build Handshake (Required Before Every Part):**
> 1. **Read `Algobot_e22df64d.md` in full** before writing or editing code for any part.
> 2. **Verify Frozen Interfaces:** Inspect only the public contracts of previously completed parts; **never edit, refactor, or delete frozen parts**.
> 3. **Enforce Fixed Guardrails:** Keep application name strictly **`Algobot`**, expose **only** `input bool AutoTrading = false;` and `input bool RiskBypass = false;` (zero exposed indicator inputs), enforce hedging mode (`INIT_FAILED` on netting), trade strictly on **`M5` / `M15` / `M30`** (max 1 active trade per timeframe per symbol), and keep candle structure as the primary driver.

- **Confirmed Specification (`Algobot_e22df64d.md`):**
  - **Two Exposed User Inputs:**
    1. `AutoTrading` (`bool`, default `false`): Master execution switch. When `false`, Algobot operates in **Forecast-Only Mode**—computing forecasts, updating dynamic TP, retiring forecasts, and displaying them on the HUD/canvas, while placing **zero** market or limit orders. Orders are placed **only** when `AutoTrading = true`.
    2. `RiskBypass` (`bool`, default `false`): When `false`, full account-balance risk calculations (`1.0%` per trade, `3.0%` concurrent cap, `SYMBOL_VOLUME_MIN` clamp/block) apply. When `true`, Algobot ignores all risk calculations/blocks and places the order (`SYMBOL_VOLUME_MIN`, margin-checked) **only if `AutoTrading = true`** (if `AutoTrading = false`, Algobot remains Forecast-Only).
  - **Locked Logic:** Sections 1, 2, and 3.1–3.9 are completely locked and serve as ground truth for every mathematical formula, threshold, trailing stage, and 4-group HUD field.
- **Delivery Target:**
  - Modular native **MQL5 Expert Advisor** architecture (6 self-contained MQL5 layers) plus, for this web workspace, a **Spec-Synced Web Workbench** (interactive `M5`/`M15`/`M30` Candle & Forecast Simulator, 4-Group HUD Preview, and Modular MQL5 Code Exporter) whose UI reads strictly from engine snapshots without altering core trading math.

---

### 1. Overview & Core Concept

- **What It Does:** Delivers **Algobot**, a candle-first, self-configuring multi-timeframe (`M5`, `M15`, `M30`) forecasting and trading engine for MT5 hedging accounts that classifies symbol type and market regime automatically, projects duration-first forecasts with one dynamic Take-Profit, enforces `AutoTrading` and `RiskBypass` gates, manages market/limit lifecycles, and reports live trades, pending limits, forecast-only projections, and exact no-trade blockers in a 4-group HUD.
- **Why Structured This Way for AI ("Vibe Coding"):** AI builders commonly break working trading systems by changing bar indexing (`[0]` vs `[1]`), leaking indicator handles, forgetting broker `STOPS_LEVEL` / `FREEZE_LEVEL` checks, or rewriting earlier rules when adding UI. Locking **exact data schemas, function contracts, MQL5 invariants, and freeze boundaries** per part prevents every one of those failures.

---

### 2. User Experience & Visual Design

*(Governs both the Native MT5 On-Chart HUD and the companion Web Workbench)*

- **Key User Flows:**
  1. **Initialization & Guardrails:** Attach to any symbol and any chart timeframe → verify `ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` (`INIT_FAILED` otherwise) → classify symbol (`Forex`, `Metals`, `Crypto`, `Indices/Other`) and session state (`OPEN`/`CLOSED`) → restore persisted slots or initialize `M5`, `M15`, `M30`.
  2. **Closed-Bar Pipeline (`M5`, `M15`, `M30` independently):** On each timeframe's newly closed bar (`bar[1]`), detect market state & pace → scan candle reversals/continuations → confirm via 5-role normalized indicators → compute Duration-First `ForecastBars` and single Dynamic `TP_0` → if `AutoTrading = false`, publish forecast on HUD/canvas without placing orders; if `AutoTrading = true`, apply `RiskBypass` / `1.0%` risk gate and place Market or Limit order (or publish exact `NO TRADE` reason).
  3. **Active Lifecycle & Protection:** On every closed bar, check Limit `45%` cutoff and `FDS >= 0.35` (max 1 replacement), run closed-candle Retirement checks (`Flip`, `Dilemma`, `~50% Weakening`, `Expiry`), update single Dynamic TP from `RemainingBars` (for both live/limit orders and forecast-only projections), and advance the `45% BE+Spread → 65% 2-Bar+ATR → 85% Tight 1-Bar Lock` trailing stop on live positions.
  4. **HUD Controls:** Switch `[Focus]` (`M5`/`M15`/`M30` click), cycle `[Lines]` (*Current TF / All 3 TFs / Off*), and collapse/expand (`[–]`).
- **Visual Identity & Typography:**
  - *Palette:* Institutional dark slate canvas (`#0F172A`), structural surface (`#1E293B`), 1px hairline dividers (`rgba(255,255,255,0.08)`), high-contrast text (`#F8FAFC` / `#94A3B8`). Semantic hues always paired with text labels: Emerald (`#16A34A`) for `LIVE`/`UP`/`OPEN`, Amber (`#D97706`) for `LIMIT`/`FORECAST ONLY`/`75%+ Timer`/`Clamped`, Crimson (`#DC2626`) for `SELL`/`Blocked`/`Retired`. Bounded chart rays: Cyan (`M5`), Amber (`M15`), Violet (`M30`).
  - *Typography & Discipline:* `Plus Jakarta Sans` + `JetBrains Mono` (`tabular-nums`) for price/ratio/timer alignment; zero static pill badges around metadata (use `·` or `|` separators); single-level elevation; zero thick left accent borders; zero fake debug telemetry; strict 3-zone top bar on any web workbench.

---

### 3. Key Product Decisions & Trade-Offs

- **Decision 1 — Write-Once Freeze Boundaries Across 7 Parts:**
  - *Chosen Approach:* Strict downward dependency graph where each part owns an isolated domain and freezes after verification.
  - *Why:* Eliminates accidental overwrites/deletions during iterative AI building.
- **Decision 2 — Non-Repainting Closed-Bar Indexing & Recursive Indicators:**
  - *Chosen Approach:* All bar arrays enforce `ArraySetAsSeries(..., true)` so `index 1` is always the latest closed candle and `index 0` (forming bar) is **never** used for signals, TP scaling, or retirement—only for current Bid/Ask spread, fill checks, and the `55%` intrabar BE spike guard. `McGinley Dynamic` updates recursively from `MD[2]` so regime period shifts never cause discontinuous jumps.
  - *Why:* Prevents repainting, indicator handle leaks, and live-vs-backtest divergence.
- **Decision 3 — Master `AutoTrading` Precedence & State Persistence:**
  - *Chosen Approach:* `AutoTrading = false` runs the complete forecast lifecycle (creation, closed-bar TP adaptation, and retirement) purely virtually while blocking all broker order sends regardless of `RiskBypass`. Active `TimeframeSlot` records (`M5`, `M15`, `M30`) persist across chart timeframe switches via symbol + Magic Number keys.
  - *Why:* Allows safe live forecast validation on any chart before enabling order execution, and prevents state loss when switching timeframes.

---

### 4. Technical Architecture & Data Strategy

#### Strict Downward Architecture & Freeze Boundaries

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│  PRE-BUILD GATE: Read Algobot_e22df64d.md + Target Part Before Coding       │
└───────────────────────────────────────┬─────────────────────────────────────┘
                                        │
┌───────────────────────────────────────▼─────────────────────────────────────┐
│  PART 1: Core Schemas, Inputs, MQL5 Guards & Classifier            [FROZEN] │
│  • AutoTrading & RiskBypass Inputs • Hedging Gate • Magic IDs per TF        │
│  • Symbol Class Detector • Broker Session Open/Close • Fill Mode Resolver   │
└───────────────┬───────────────────────────────────────────────┬─────────────┘
                │                                               │
┌───────────────▼───────────────────────────────┐               │
│  PART 2: Self-Config Indicator Engine[FROZEN] │               │
│  • Symbol Baselines • Series Indexing [1..N]  │               │
│  • VWAP+Z • KER+DualATR • McGinley • RSI+Vol  │               │
│  • Regime Hysteresis & Scaled Lookbacks       │               │
└───────────────┬───────────────────────────────┘               │
                │                                               │
┌───────────────▼───────────────────────────────┐               │
│  PART 3: Candle, Duration & TP Engine[FROZEN] │               │
│  • Candle Patterns • Swing Leg Duration First │               │
│  • Entry+SL • Sqrt(MoveBars) TP0 • Mkt/Limit  │               │
│  • Closed-Bar RemainingBars Dynamic TP Update │               │
└───────────────┬───────────────────────────────┘               │
                │                                               │
┌───────────────▼───────────────────────────────┐               │
│  PART 4: Gate, Execution & Lifecycle [FROZEN] │               │
│  • AutoTrading Master Gate (Forecast-Only)    │               │
│  • 1%/3% Risk & Min-Lot vs RiskBypass (MinLot)│               │
│  • Option B Slots • FDS>=0.35 & 45% Cutoff    │               │
│  • Same-Candle Lock • Retirement • 3-Stage SL │               │
└───────────────┬───────────────────────────────┘               │
                │ (Read-Only HudSnapshot DTO)                   │
┌───────────────▼───────────────────────────────┐               │
│  PART 5: 4-Group HUD & Bounded Rays  [FROZEN] │◄──────────────┘
│  • DPI Scaling • Diff-Only Redraws            │
│  • 4 Headers + Auto/Bypass + Doing/Why + Insp │
│  • Finite M5/M15/M30 OBJ_TREND + Active VLINE │
└───────────────┬───────────────────────────────┘
                │
┌───────────────▼─────────────────────────────────────────────────────────────┐
│  PART 6: Thin Orchestrator & Web Workbench / MQL5 Module Exporter           │
│  • Wires OnInit / OnTick / OnTimer(1s) / OnTradeTransaction / OnChartEvent  │
│  • Interactive M5/M15/M30 Simulator + HUD Preview + Spec-Synced Exporter    │
└───────────────────────────────────────┬─────────────────────────────────────┘
                                        │
┌───────────────────────────────────────▼─────────────────────────────────────┐
│  PART 7: Spec-Parity Audit & Edge-Case Verification                         │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### Critical AI-Builder Specification Contracts (Per Part)

Every detail below removes ambiguity for an AI coding assistant building **Algobot** part-by-part:

##### Part 1 — Core Schemas, Inputs, MQL5 Runtime Guards & Classifier
- **Exact Exposed Inputs (Strictly Two Only):**
  - `input bool AutoTrading = false;` *(Master order execution switch: `false` = Forecast-Only, `true` = Place orders)*
  - `input bool RiskBypass = false;` *(Risk bypass switch: `false` = Enforce all risk rules, `true` = Ignore risk calculations and execute at `SYMBOL_VOLUME_MIN` if `AutoTrading == true`)*
  - Zero indicator period inputs.
- **Immutable Enums & Contracts:**
  - `SymbolClass`: `SYM_FOREX`, `SYM_METALS`, `SYM_CRYPTO`, `SYM_INDICES_OTHER`.
  - `TrendDir`: `TREND_UP`, `TREND_DOWN`, `TREND_SIDEWAYS`; `StructQuality`: `QUAL_CALM`, `QUAL_CHOPPY`; `MarketPace`: `PACE_SLOW`, `PACE_FAST`.
  - `ExecPhase`: `PHASE_LIVE_BUY`, `PHASE_LIVE_SELL`, `PHASE_LIMIT_BUY`, `PHASE_LIMIT_SELL`, `PHASE_FORECAST`, `PHASE_LOCKED`, `PHASE_NO_TRADE`.
  - `RetireReason`: `RET_NONE`, `RET_NOT_MET`, `RET_FLIP`, `RET_DILEMMA`, `RET_WEAK_50`, `RET_LIMIT_45`, `RET_DURATION_EXP`, `RET_MANUAL_CLOSE`, `RET_TP_HIT`, `RET_SL_HIT`.
  - `TrailStage`: `TRAIL_STAGE_0`, `TRAIL_BE_SPREAD`, `TRAIL_2BAR_ATR`, `TRAIL_85_LOCK`.
- **Mandatory MQL5 Runtime Invariants:**
  - Reject non-hedging accounts immediately in initialization: `AccountInfoInteger(ACCOUNT_MARGIN_MODE) != ACCOUNT_MARGIN_MODE_RETAIL_HEDGING` → return `INIT_FAILED` and declare reason.
  - Derive deterministic **Magic Numbers per timeframe** from a symbol hash + `{5, 15, 30}` so `M5`, `M15`, and `M30` never collide on the same symbol or across multi-chart deployments.
  - Auto-resolve broker order filling mode (`SYMBOL_FILLING_FOK` → `IOC` → `RETURN`) and normalize prices/lots to `SYMBOL_TRADE_TICK_SIZE` / `_Digits` and `SYMBOL_VOLUME_STEP`.
  - Session check combines `SymbolInfoInteger(_Symbol, SYMBOL_TRADE_MODE) != SYMBOL_TRADE_MODE_DISABLED`, `TerminalInfoInteger(TERMINAL_TRADE_ALLOWED)`, and active `SymbolInfoSessionTrade(...)` against `TimeTradeServer()`.
- **Freeze Rule:** Part 1 schemas, inputs, Magic mapping, and session/symbol classifiers freeze permanently after Part 1 compiles cleanly.

##### Part 2 — Self-Configuring Indicator & Regime Engine
- **Bar Indexing Invariant:** Every OHLCV buffer enforces series indexing (`index 1` = last closed bar; `index 0` = forming bar, excluded from indicator math). Minimum warm-up check: require `>= 300` bars on `Crypto` (for 24h M5 VWAP) or `>= 100` bars otherwise; gracefully declare `"Warming Up History"` if insufficient.
- **Exact Math & Hysteresis State (Per TF):**
  - Symbol baselines from Section 3.4 (`Forex`, `Metals`, `Crypto`, `Indices/Other`).
  - Rolling/Session VWAP: Use `(High + Low + Close) / 3.0` weighted by `TickVolume` (fallback to equal weight `1.0` if `TickVolume == 0`).
  - `KER`, `ATR_fast`, `ATR_slow`, `Z_score`, `MD` (recursive from `MD[2]` with `0.6 * MD_N_eff`, guarded against division by zero), `Slope_ATR`, `RSI_smooth`, `VolRatio` (`TickVol[1] / SMA(TickVol, VolSMA_N)`).
  - Store persistent per-TF hysteresis booleans (`isCalm`, `isFast`) using exact bands (`Calm >= 0.37 / Choppy < 0.33`; `Fast >= 1.22` or `TR[1] >= 1.35 * ATR_slow` / `Slow < 1.15`).
- **Output Contract:** Pure `MarketContext` struct containing trend, quality, pace, scaled parameters, and all 5 validator readings. Frozen after Part 2.

##### Part 3 — Candle-Led Reversal, Duration-First Forecast & Dynamic TP Engine
- **Candle-First Detection (Deterministic Definitions on `bar[1]`..`bar[3]`):**
  - *Pin Bar / Rejection Wick:* Wick against setup direction `>= 60%` of `(High[1] - Low[1])`, body `<= 35%`, close inside reversal third, and `High[1]`/`Low[1]` sweeps or tests a 10-bar local extreme.
  - *Structural Engulfing:* `bar[1]` body fully engulfs `bar[2]` body (`Body[1] >= 1.15 * Body[2]`) and closes beyond `bar[2]`'s close/mid with `CloseRatio >= 0.60`.
  - *2-Bar Sweep & Reclaim:* `bar[2]` pierces recent swing high/low (`10–20 bars`) and `bar[1]` closes strongly back inside structure in the reversal direction.
  - *Micro-Pullback Continuation:* Existing `TrendDir` (`Up`/`Down`), `Calm` quality, `bar[2]` pulls back to `MD`/`VWAP` zone (`|Z| <= 0.85` / `0.75`), `bar[1]` prints a strong aligned continuation close (`Body/Range >= 0.55`).
  - Validate with Part 2 gates (`|Z|`, `VolRatio`, `RSI_smooth` turn/divergence, `KER >= 0.22` floor). If rejected, emit exact `NoTradeReason` string (never silent!).
- **Duration-First & Dynamic TP Math:**
  - Compute `AvgSwingBars` from last `3–5` completed 3-bar pivot swing legs on that timeframe (`iHighest`/`iLowest` closed pivots); blend `50/50` with regime `BaseBars` (`M5`: `14/12/8` clamped `[6..24]`; `M15`: `10/9/6` clamped `[4..16]`; `M30`: `8/7/5` clamped `[3..12]`).
  - Determine Market (`|Close[1] - IdealEntry| <= 0.25 * ATR_fast` and `Spread <= 0.20 * ATR_fast`) vs Limit (`38.2%–50.0%` signal retracement or `MD` edge; add `FillBufferBars <= 3` inside clamp).
  - Compute combined SL (`SignalSwing ± BufferMult * ATR_fast`, `+Spread` on Sell, respecting `STOPS_LEVEL`), `MoveBars = max(2, ForecastBars - FillBufferBars)`, `ProjectedMove` via `Sqrt(MoveBars)` trimmed by opposing 20–40 bar swing/VWAP wall, clamped `[1.20R, 3.00R]` (skip with `"Wall < 1.15R"` if blocked).
  - Closed-bar Dynamic TP updater computes `RemainingBars = max(1, ForecastBars - ElapsedBars)` and `RemainingMove`, enforcing `+20%` expansion cap, `max(0.85 * SL_Dist, 0.50 * TP_Dist_0)` floor, `0.10 * ATR_fast` deadband, and `0.30 * ATR_fast` near-TP freeze.
- **Freeze Rule:** Part 3 emits pure `ForecastProposal` and `DynamicTPUpdate` outputs without placing orders; frozen after Part 3.

##### Part 4 — Execution Gate, Risk Bypass, Lifecycle & 3-Stage Trailing Engine
- **Master `AutoTrading` & `RiskBypass` Gate:**
  - If **`AutoTrading == false`**: Skip all broker order placements (`PHASE_FORECAST` virtual tracking only; still updates Dynamic TP and runs Retirement rules cleanly; declares `"Forecast Only (Auto OFF)"` regardless of `RiskBypass`).
  - If **`AutoTrading == true` and `RiskBypass == false`**: Apply full risk math (`1.0%` per trade, `3.0%` concurrent open-risk sum across `M5+M15+M30`); clamp to `SYMBOL_VOLUME_MIN` and flag `"Clamped to Min Lot"` if `MinLotRisk <= 1.50 * RiskAmount`; block trade with `"Blocked: Exceeds Max Risk"` if `> 1.50 * RiskAmount` or portfolio cap breached.
  - If **`AutoTrading == true` and `RiskBypass == true`**: Bypass all risk calculations, `1.0%` / `3.0%` limits, and min-lot blocks; place the order at `SYMBOL_VOLUME_MIN` (checked only against broker free margin via `OrderCalcMargin` vs `ACCOUNT_MARGIN_FREE`) and declare `"Risk Bypassed: Min Lot"`.
- **Lifecycle, Locks & Retirement:**
  - Maintain `TimeframeSlot[3]` persisted across restarts/TF switches.
  - Limit orders: cancel at `ElapsedBars >= MathCeil(0.45 * ForecastBars)` (or `45%` open-bar elapsed); on each closed bar evaluate `FDS` (`>= 0.35` replaces up to **max 1 replacement** preserving original expiry clock; `< 0.35` calls `OrderModify` on TP if delta `>= 0.10 * ATR_fast`).
  - Market orders: set `SameCandleLockBarTime = CurrentClosedBarTime` and `RetiredForecastId` on close so no re-entry occurs on the same candle or old forecast.
  - Closed-candle Retirement checks (`Market Flips` Path A/B with candle-direction guard, `Dilemma`, `~50% Weakening` Case A/B, `Duration Expiry`, and `OnTradeTransaction` `Manual Close` detection).
  - 3-Stage Trailing Stop (`45% BE+Spread` / `55%` intrabar spike guard → `65% 2-Bar+ATR` → `85% Tight 1-Bar Lock`, ratchet-only, `0.08 * ATR_fast` deadband, `STOPS_LEVEL`/`FREEZE_LEVEL` guards).
- **Freeze Rule:** Part 4 owns all broker mutations and state transitions; frozen after Part 4.

##### Part 5 — 4-Group HUD & Bounded Chart Canvas
- **Presentation Only:** Consumes a read-only `HudSnapshot` from Parts 1–4; zero business math inside UI code.
- **MQL5 UI Invariants:** Prefix all objects with `"ALGOBOT_" + _Symbol + "_" + ChartID()`, scale sizes by `DPI / 96.0`, use a diff cache so unchanged labels never redraw, delete all owned objects in `OnDeinit` (`REASON_REMOVE` / `REASON_CHARTCHANGE` cleanly), render the 4 explicit groups (`SYMBOL & SESSION` with `AUTO: OFF/ON` + `RISK/BYPASS` badges, `ACCOUNT & RISK GATE`, `3-TIMEFRAME FORECASTS & TRADES`, `FORECAST INSPECTOR`), and draw bounded `OBJ_TREND` (`OBJPROP_RAY_RIGHT = false`) + active-TF `OBJ_VLINE`.

##### Part 6 — Thin Orchestrator & Web Workbench / MQL5 Exporter
- Wires Parts 1–5 into `OnInit`, `OnDeinit`, `OnTick` (detects new closed bar per `M5`, `M15`, `M30` independently via `iTime(_Symbol, tf, 0)`), `OnTimer(1s)` (live P&L, timers, session status), `OnTradeTransaction`, and `OnChartEvent`.
- In this web workspace, renders the interactive Strategy Simulator, 4-Group HUD Preview (including `AutoTrading` & `RiskBypass` controls), and Modular Spec-Synced MQL5 Exporter matching Parts 1–5 without diverging from `Algobot_e22df64d.md`.

##### Part 7 — Spec-Parity Audit & Edge-Case Verification
- Execute structured parity checks against every Section 1, 2, and 3.1–3.9 requirement:
  1. Netting account returns `INIT_FAILED` with clear reason.
  2. `AutoTrading = false` forecasts cleanly on HUD/canvas and places zero orders even when `RiskBypass = true`.
  3. `AutoTrading = true` + `RiskBypass = false` blocks min-lot excess `> 1.50x` and `> 3.0%` portfolio cap; `AutoTrading = true` + `RiskBypass = true` skips risk math and executes at `SYMBOL_VOLUME_MIN` (margin-checked).
  4. Closed market session pauses new entries and freezes open-bar forecast counters.
  5. Unfilled limit cancels at `45%`; `FDS >= 0.35` replaces at most once without extending expiry clock.
  6. Market close locks same candle & old forecast; manual close retires forecast immediately.
  7. `Market Flips`, `Dilemma`, and `~50% Weakening` obey candle-confirmation guards.
  8. Trailing stop advances monotonically `45% BE+Spread → 65% 2-Bar+ATR → 85% Tight Lock`.
  9. Application compiles and lints cleanly with zero errors.
