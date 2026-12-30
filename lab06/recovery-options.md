# Recovery options · week 9 · CPI 0.80

> **Baseline note:** Cumulative PV at week 9 is **$2,625** from `cost-baseline.csv` (`CUMULATIVE_PV`, W9). The Lab-06 handout reference uses $2,700 (SPI 0.83); using our team's actual baseline yields SPI **0.85**. All other week-9 inputs follow the scenario: EV = **$2,240**, AC = **$2,800** (CPI = **0.80**), BAC = **$3,600**, cost baseline = **$3,850**, project budget = **$4,235**.

## Status at week 9

| Measure | Value | Formula / Basis | Status |
|---|---:|---|---|
| **BAC** | $3,600 | Task 2 bottom-up estimate | — |
| **PV** | $2,625 | `cost-baseline.csv` cumulative PV (W9) | — |
| **EV** | $2,240 | Given week-9 earned value | — |
| **AC** | $2,800 | Given week-9 actual cost | — |
| **SV** | −$385 | `EV − PV` (`2,240 − 2,625`) | Red (< 0) |
| **CV** | −$560 | `EV − AC` (`2,240 − 2,800`) | Red (< 0) |
| **SPI** | **0.85** | `EV / PV` (`2,240 / 2,625` = 0.853) | Amber (0.85–0.95) |
| **CPI** | **0.80** | `EV / AC` (`2,240 / 2,800`) | Red (< 0.85) |
| **EAC 1** | $4,160 | `AC + (BAC − EV)` = `2,800 + 1,360` | Red (> $3,850) |
| **EAC 2** | **$4,500** | `BAC / CPI` = `3,600 / 0.80` *(chosen baseline forecast)* | Red (> $3,850) |
| **EAC 3** | $4,792 | `AC + (BAC − EV) / (CPI × SPI)` = `2,800 + 1,360 / 0.6827` *(or $4,800 with SPI 0.85)* | Red (> $3,850) |
| **ETC (EAC 2)** | $1,700 | `EAC 2 − AC` (`4,500 − 2,800`) | — |
| **VAC (EAC 2)** | −$900 | `BAC − EAC 2` (`3,600 − 4,500`) | Red (< 0) |
| **TCPI (to BAC $3,600)** | **1.70** | `(3,600 − 2,240) / (3,600 − 2,800)` = `1,360 / 800` | Red (not credible) |
| **TCPI (to Baseline $3,850)** | **1.30** | `(3,600 − 2,240) / (3,850 − 2,800)` = `1,360 / 1,050` | Red (not credible) |

**Reserves remaining at week 9:** Contingency started at **$250**. Risk **R1** (Spring Boot 4 learning curve) consumed **$100** and **CR-07** (Khmer font) consumed **$60**, leaving **$90** of contingency. Management reserve remains **$385** (sponsor-held, untouched). Total approved budget ceiling is **$4,235** (`$1,435` left to spend after `$2,800` AC).

**Forecast assumption:** `EAC 2` (**$4,500**) is selected as the realistic unmitigated forecast because CPI has stayed below 1.0 and declined to 0.80 by week 9, indicating a persistent cost-efficiency gap rather than a one-off spike.

---

## Option A: Descope the "Could" features

- **Scope change:** Remove non-essential week-10 "Could" features from `estimate.csv`:
  - `A22` Media support and question presentation (`−18 h` = `−$90`)
  - `A23` Chat and stretch-feature integration (`−18 h` = `−$90`)
  - Trim optional guest-join polish from `A21` (`−4 h` = `−$20`)
  - **Total removed:** **−40 student hours (−$200)**
- **Resources & schedule:** Same 4-student team; frees week 10 capacity to absorb live-session carryover and harden weeks 11–12 testing.
- **New BAC:** `3,600 − 200` = **`$3,400`** (remaining work = `3,400 − 2,240` = `$1,160`).
- **Recalculated EAC:** **`$4,250`** using Formula 2 (`AC + (New BAC − EV) / CPI` = `2,800 + 1,160 / 0.80`, equal to `New BAC / CPI` = `3,400 / 0.80`). *Assumption: remaining core work runs at current CPI 0.80.*
- **ETC:** `4,250 − 2,800` = **`$1,450`**
- **TCPI to new target:**
  - To new BAC (`$3,400`): `1,160 / (3,400 − 2,800)` = **`1.93`** (not achievable)
  - To approved project budget (`$4,235`): `1,160 / (4,235 − 2,800)` = **`0.81`** (realistic — within 0.01 of current CPI 0.80)
- **Pilot in week 14:** **Kept.** Core quiz authoring, live session, scoring, leaderboard, and analytics remain intact for the 50-student pilot.
- **Main risk:** Minor stakeholder disappointment if instructors expected chat, media questions, or guest join in the first pilot release.

## Option B: Crash critical path with lecturer hours

- **Scope change:** Keep full scope (`BAC` = `$3,600` planned work; no features cut).
- **Resources & schedule:** Add **+10 lecturer hours** at `$20/h` (**+$200**) across weeks 10–12 to unblock live-session registry rework and load-test bottlenecks.
- **Recalculated EAC:** **`$4,700`** = base `EAC 2` (`$4,500`) + `$200` crashing cost. *Assumption: student work continues at CPI 0.80; lecturer hours are delivered at planned rate without extra rework.*
- **ETC:** `4,700 − 2,800` = **`$1,900`**
- **TCPI to project budget (`$4,235`):** `(3,800 − 2,240) / (4,235 − 2,800)` = **`1.09`** (requires a +0.29 jump in CPI — high risk of missing budget).
- **Pilot in week 14:** **Kept**, assuming lecturer availability in weeks 10–12.
- **Main risk:** Finishes **$465 over the $4,235 total project budget** and depends on limited lecturer capacity late in the semester.

## Option C: Accept overrun, use reserves, and re-baseline

- **Scope change:** None (`BAC` remains `$3,600`).
- **Resources & schedule:** Same 4-student team, no crashing or descoping; absorb the overrun through reserves and request extra sponsor funding.
- **Recalculated EAC:** **`$4,500`** using Formula 2 (`3,600 / 0.80`). *Assumption: CPI stays at 0.80 through week 14; if SPI pressure continues (`EAC 3`), total cost could reach **$4,792**.*
- **ETC:** `4,500 − 2,800` = **`$1,700`**
- **TCPI to project budget (`$4,235`):** `(3,600 − 2,240) / (4,235 − 2,800)` = **`0.95`** (better than 1.70, but still requires a +0.15 efficiency improvement from 0.80).
- **Pilot in week 14:** **At risk.** Keeping `A22` and `A23` consumes week 10 with stretch features, squeezing testing and hardening in weeks 11–12 before the fixed semester-end pilot.
- **Main risk:** Exceeds the $4,235 budget by **$265** (consumes all $90 remaining contingency + all $385 management reserve + requires additional unbudgeted funds) while still threatening pilot quality.

---

## Comparison and recommendation

| Option | New BAC | EAC | vs Budget ($4,235) | ETC | TCPI (to $4,235) | Scope | Week-14 Pilot | Main Risk | Verdict |
|---|---:|---:|---:|---:|---:|---|---|---|---|
| **A: Descope "Could" features** | $3,400 | $4,250 | +$15 | $1,450 | **0.81** | Core MVP only | **Kept** | Lost nice-to-have features | **Recommended (with partial C)** |
| **B: Crash with lecturer hours** | $3,600 (+200) | $4,700 | +$465 | $1,900 | 1.09 | Full scope | Kept (if available) | Over budget; lecturer bottleneck | Rejected |
| **C: Accept & re-baseline** | $3,600 | $4,500 | +$265 | $1,700 | 0.95 | Full scope | **At risk** | Over budget; testing squeezed | Rejected |

**Recommendation: Option A + partial Option C (see `CR-09.md`).**
Descope the 40 hours (`$200`) of "Could" features (`A22`, `A23`, and 4 h of optional guest-join polish in `A21`), release the remaining **$90** contingency, and request **$200** from the sponsor-held management reserve (leaving **$185** of management reserve untouched). This lowers the forecast to **$4,250** (target **$4,235** approved budget ceiling at `CPI = 0.81`), frees week 10 for testing and hardening, and protects the fixed week-14 pilot with 50 students.

- **Why Option B is rejected:** Adding 10 lecturer hours pushes EAC to **$4,700** ($465 over the total budget) and relies on scarce lecturer availability to save low-priority features.
- **Why full Option C is rejected:** Accepting the $4,500 forecast exhausts all reserves, still requires **$265** beyond the approved budget, and leaves week 10 overloaded with stretch features that endanger the fixed week-14 pilot.
