# FC_MRS v3.2 — Fourier Cycle Mean Reversion Research

**`FC_MRS v3.2`** is a non-repainting Pine Script v5 execution architecture developed by **[Harmonic Quant](https://harmonicquant.gumroad.com)**. It isolates dominant cyclical price oscillations using discrete spectral decomposition and filters mean-reversion entries through an ADX trend-regime gate.

> **Interactive Math Lab:** Explore the underlying wave superposition and cycle-isolation behavior in real time via our **[Desmos Interactive Phase Lab](https://www.desmos.com/calculator/mtkerw4et8)**.

---

## Core Architecture

* **Causal Spectral Decomposition:** Extracts composite cyclical harmonics strictly on closed bar data—zero lookahead bias and zero historical repainting.
* **Regime-Filtered Execution (ADX Gate):** Suppresses counter-trend mean-reversion triggers during high-momentum directional expansions to mitigate tail-risk drawdown.
* **Modular Pine Script v5 Engine:** Engineered for clean execution, deterministic alerts, and transparent parameter calibration across liquid crypto and index markets.

---

## Out-of-Sample Walk-Forward Benchmark (`BTCUSD 1h`)

| Metric | Result |
| :--- | :--- |
| **Instrument / Timeframe** | `BTCUSD` — `1h` |
| **Max Drawdown** | `0.85%` |
| **Profit Factor** | `1.11` |
| **Repainting Behavior** | None (Strict Bar-Close Execution) |

*Note: Historical walk-forward metrics are provided for research transparency and do not guarantee future performance.*

---

## Access & Releases

* **Free Starter Lab (`$0`):** Download the **[Fourier Cycle Decomposition & Desmos Interactive Lab](https://harmonicquant.gumroad.com/l/bfpgok)** to test harmonic parameter sensitivity before deploying live scripts.
* **Full Pine Script v5 Engine (`FC_MRS v3.2`):** Get the complete, non-repainting TradingView strategy source and documentation on **[Gumroad](https://harmonicquant.gumroad.com/l/wlyekad)**.
  * **Launch Offer (`$20` Off):** Use code **`LAUNCH40`** at checkout via **[this direct discount link](https://harmonicquant.gumroad.com/l/wlyekad/LAUNCH40)** (`$29` launch price, reg. `$49`).

---

## Repository Scope

This repository hosts mathematical documentation, interactive Desmos links, and benchmark research notes for `FC_MRS v3.2`. Proprietary `.pine` source code is distributed exclusively through [harmonicquant.gumroad.com](https://harmonicquant.gumroad.com).
