# Earned Value Status Reports · Weeks 4 and 8

> **Thresholds:** **Green** ≥ 0.95 · **Amber** 0.85–0.95 · **Red** < 0.85 (for SPI, CPI, and TCPI vs `CPI + 0.10`).  
> **Budget basis:** `BAC = $3,600` (Task 2 bottom-up estimate); Cost baseline = `$3,850` (includes `$250` contingency); Project budget = `$4,235` (includes `$385` management reserve).  
> **Delta note (week 8 EV):** `ev-detail` yields **EV = $1,980** at week 8 (using WBS 1 LOE = 8 weeks × $50 = **$400**), compared with the handout reference total of $2,000 (which implied $420 for WBS 1). All calculations below use our team's actual baseline PV (`cost-baseline.csv`) and `ev-detail` totals.

---

## Status Report 1 · Week 4

| Measure | Week 4 | Threshold | Status |
|---|---:|---|---|
| **BAC** | $3,600 | — | — |
| **PV · EV · AC** | $1,125 · $885 · $985 | — | — |
| **SV · CV** | −$240 · −$100 | ≥ 0 | **Red · Red** |
| **SPI · CPI** | **0.79 · 0.90** | Green ≥ 0.95 · Amber 0.85–0.95 · Red < 0.85 | **Red · Amber** |
| **EAC 1** (`AC + (BAC − EV)`) | $3,700 | ≤ $3,850 baseline | Green |
| **EAC 2** (`BAC / CPI`) | **$4,007** | ≤ $3,850 baseline | **Red** |
| **EAC 3** (`AC + (BAC − EV) / (CPI × SPI)`) | $4,821 | ≤ $3,850 baseline | **Red** |
| **ETC (EAC 2) · VAC (EAC 2)** | $3,022 · −$407 | VAC ≥ 0 | **Red** |
| **TCPI to BAC · to EAC 2** | **1.04 · 0.90** | ≤ CPI + 0.10 (1.00) | **Red · Green** |

At week 4 the project is **21 % behind schedule** (`SPI = 0.79`, `SV = −$240`) and **spending 10 % above earned value** (`CPI = 0.90`, `CV = −$100`). Both variances trace to early setup and learning-curve overruns in **WBS 2 Setup and CI** (28 h actual vs 24 h budget, `+$20`), **WBS 3 Accounts and security** (52 h vs 48 h, `+$20`), and **WBS 4 Quiz authoring** (60 h spent = `$300` AC while only 50/50 = `$240` EV is earned).

The forecast ranges from **$3,700** (optimistic `EAC 1`) to **$4,821** (combined `EAC 3`). We adopt **`EAC 2 = $4,007`** because CPI has drifted down steadily across weeks 1–4 (`1.00 → 0.96 → 0.92 → 0.90`), suggesting the learning-curve drag from Spring Boot 4 / Security 7 (Risk **R1**) is persisting rather than a single one-off event. **Action:** Hold a mid-authoring review by **end of week 5** to check whether WBS 4 completes on budget and prepare a change-log request to draw Risk R1 contingency (`$100`) if CPI stays below `0.90`.

---

## Status Report 2 · Week 8

| Measure | Week 8 | Threshold | Status |
|---|---:|---|---|
| **BAC** | $3,600 | — | — |
| **PV · EV · AC** | $2,470 · $1,980 · $2,300 | — | — |
| **SV · CV** | −$490 · −$320 | ≥ 0 | **Red · Red** |
| **SPI · CPI** | **0.80 · 0.86** | Green ≥ 0.95 · Amber 0.85–0.95 · Red < 0.85 | **Red · Amber** |
| **EAC 1** (`AC + (BAC − EV)`) | $3,920 | ≤ $3,850 baseline | **Red** |
| **EAC 2** (`BAC / CPI`) | **$4,182** | ≤ $3,850 baseline | **Red** |
| **EAC 3** (`AC + (BAC − EV) / (CPI × SPI)`) | $4,648 | ≤ $3,850 baseline | **Red** |
| **ETC (EAC 2) · VAC (EAC 2)** | $1,882 · −$582 | VAC ≥ 0 | **Red** |
| **TCPI to BAC · to EAC 2** | **1.25 · 0.86** | ≤ CPI + 0.10 (0.96) | **Red · Green** |

By week 8 the project has slipped further behind plan (**`SPI = 0.80`**, `SV = −$490`) and cost efficiency has weakened to **`CPI = 0.86`** (`CV = −$320`). The main driver is **WBS 5 Live session core**, which has consumed **96 hours (`$480`)** against a 120-hour budget while only earning the 50/50 start milestone (`$300`), alongside smaller overruns in **WBS 4 Quiz authoring** (110 h vs 96 h, `+$70`) and **WBS 6 Scoring and leaderboard** (50 h actual `$250` vs 75 % earned `$210`).

The completion forecast now ranges from **$3,920** (`EAC 1`) to **$4,648** (`EAC 3`), all exceeding the `$3,850` cost baseline. We select **`EAC 2 = $4,182`** because CPI has fallen continuously across eight consecutive weeks (`1.00 → 0.86`), making an automatic recovery to `1.25` efficiency (`TCPI` to BAC) unrealistic. **Action:** Convene the Change Control Board by **week 9** to evaluate descoping non-essential "Could" features (chat, media, guest join) and releasing contingency reserves before entering testing weeks 11–12.

---

## SPI and CPI Trend (Weeks 1–8)

```mermaid
xychart-beta
    title "SPI and CPI Trend (Weeks 1 to 8)"
    x-axis ["W1", "W2", "W3", "W4", "W5", "W6", "W7", "W8"]
    y-axis "Index" 0.65 --> 1.10
    line [0.71, 0.76, 0.76, 0.79, 0.77, 0.77, 0.78, 0.80]
    line [1.00, 0.96, 0.92, 0.90, 0.88, 0.87, 0.87, 0.86]
```

*Lower line: **SPI** (`0.71 → 0.80`, red). Upper line: **CPI** (`1.00 → 0.86`, amber).*

| Week | PV | EV | AC | SPI | CPI |
|---:|---:|---:|---:|---:|---:|
| 1 | 210 | 150 | 150 | 0.71 | 1.00 |
| 2 | 500 | 380 | 395 | 0.76 | 0.96 |
| 3 | 835 | 633 | 690 | 0.76 | 0.92 |
| 4 | 1,125 | 885 | 985 | 0.79 | 0.90 |
| 5 | 1,500 | 1,159 | 1,314 | 0.77 | 0.88 |
| 6 | 1,850 | 1,433 | 1,643 | 0.77 | 0.87 |
| 7 | 2,180 | 1,706 | 1,971 | 0.78 | 0.87 |
| 8 | 2,470 | 1,980 | 2,300 | 0.80 | 0.86 |
