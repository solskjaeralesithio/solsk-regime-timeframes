# Solsk - Regime Timeframes

A standalone **TradingView Pine Script v6** multi-timeframe market regime dashboard designed for clean intraday and swing confluence. It evaluates **EMA alignment + RSI momentum strength** across a full 9-timeframe suite, with customizable HTF weighting, universal or per-timeframe parameter modes, and zero-repainting historical background shading.

---

## Features

* **Full 9-Timeframe Matrix:** Monitors `M`, `W`, `D`, `H4`, `H1`, `M30`, `M15`, `M5`, and `M1` simultaneously with dynamic labels that auto-update if you change any timeframe slot.
* **Universal vs. Per-Timeframe Controls:**
  * Separate dropdowns for **EMA** (default `20` / `50`) and **RSI** (default `14`).
  * Switch to `Universal` to apply one global setting across all 9 timeframes, or `Per-Timeframe` to tune each timeframe individually.
* **Per-Timeframe Inclusion Checkboxes:** Check or uncheck any timeframe to include or exclude it from the `ALIGN %`, `AVG %`, `OVERALL` verdict, `BU / SI / BE` counts, and MTF background shading. Excluded rows stay visible in the matrix (dimmed and marked `(OFF)`).
* **HTF Weighting Mode:** Choose between `HTF Weighted` (default: `M: 5, W: 4, D: 4, H4: 3, H1: 2, M30: 2, M15: 1, M5: 1, M1`) or `Equal Weight`, with all weights editable.
* **Background Regime Shading (Default: Off):** Shade the chart background with customizable transparent colors for **Bullish** (green), **Bearish** (red), and **Consolidation/Sideways** (yellow). Choose from three sources:
  1. **Current Chart TF** (default)
  2. **Overall MTF** (reflects only checked timeframes)
  3. **Selected Timeframe** (pick any of the 9 matrix timeframes, e.g., view M15 regime while on an M5 chart)
* **Zero-Repainting Backtest Lookback:** All past closed candles use each higher timeframe's previous confirmed close (`[1]` with `barmerge.lookahead_on`). Only the single current forming bar updates live.
* **Optimized Performance:** Uses tuple-batched `request.security()` calls (**18 total**, well under TradingView's 40-call limit) and `display=display.none` on all inputs for a clean chart legend.
* **Flexible Dashboard UI:** Supports all **9 screen positions** (`Top/Middle/Bottom` × `Left/Center/Right`) and 4 sizes (`Tiny` default, `Small`, `Normal`, `Large`).

---

## How Regime & Strength Are Calculated

1. **Trend Structure:**
   * **Bullish:** `Close > EMA Fast` **and** `EMA Fast > EMA Slow`
   * **Bearish:** `Close < EMA Fast` **and** `EMA Fast < EMA Slow`
2. **Strength Score (0% – 100%):**
   * Bullish: `50 + ((RSI - 50) * 1.5)`
   * Bearish: `50 + ((50 - RSI) * 1.5)`
   * Neutral/Tangled: `50%`
3. **Final Status:**
   * **`BULL`:** Bullish structure + Strength ≥ `Bull/Bear Minimum Strength` (default `60%`)
   * **`BEAR`:** Bearish structure + Strength ≥ `Bull/Bear Minimum Strength` (default `60%`)
   * **`SIDE`:** Anything else
4. **Summary Row Counts:**
   * **`BU:`** Number of checked timeframes in `BULL`
   * **`SI:`** Number of checked timeframes in `SIDE`
   * **`BE:`** Number of checked timeframes in `BEAR`

---

## Installation

1. Open **TradingView** and go to the **Pine Editor** tab at the bottom of your chart.
2. Copy the contents of `solsk_regime_timeframes.pine` from this repository.
3. Paste the code into the Pine Editor and click **Save** → **Add to chart**.

---

## Disclaimer

This indicator is provided for educational and informational purposes only and does not constitute financial or trading advice. Always backtest and manage risk appropriately.

---

## License & Attribution

Licensed under the **MIT License**. If you share, modify, or build upon this script, please retain the original copyright notice and credit **Solsk (@solskjaeralesithio)**.
