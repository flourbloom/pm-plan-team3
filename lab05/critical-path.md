# Critical Path and PERT Probability Analysis (Task 3)

Manual forward-pass and backward-pass CPM analysis derived from [activity-list.csv](activity-list.csv) and [estimates.csv](estimates.csv). Full per-activity results are in [cpm-table.csv](cpm-table.csv) and the precedence diagram is in [network.md](network.md).

## 1. Key Results

| Metric | Value | Notes |
|---|---|---|
| **Project duration (with 5 d reserve)** | **82 working days** | Day 0 = start of Mon 28 Sep 2026; `EF(A22) = 82` |
| **Project duration (without 5 d reserve)** | **77 working days** | `75 d` pre-pilot + `2 d` pilot (`A22`) |
| **Pre-pilot completion (`A20`, `A21`)** | **75 working days** | Target to start pilot in week 14 is day 65 (`+10 d` over target) |
| **Pilot window (`A22`)** | **Days 80–82** | 12 working days past the 70-day end of week 14 |
| **Critical path length** | **82 working days** | 2 tied critical paths (via `A20→A21` and direct `A20→A22`) |
| **Near-critical paths (within 3 d)** | **80 working days** | 2 tied paths bypassing `A15` (`TF` of `A14->A16` = 2 d) |
| **Critical activities (`TF = 0`)** | 18 of 22 | `A01, A02, A03, A04, A08, A09, A10, A11, A13, A14, A15, A16, A17, A18, A19, A20, A21, A22` |
| **Non-critical activities (`TF > 0`)** | 4 of 22 | `A05` (TF=26, FF=26), `A06` (TF=24, FF=0), `A07` (TF=24, FF=24), `A12` (TF=7, FF=7) |

**Conventions:** Day `0` = start of project (Mon 28 Sep 2026). `EF = ES + duration`.
- `FS+lag`: `ES_succ >= EF_pred + lag`
- `SS+lag`: `ES_succ >= ES_pred + lag`
- `FF+lag`: `EF_succ >= EF_pred + lag` (`ES_succ >= EF_pred + lag - dur_succ`)
- Total Float: `TF = LS - ES` (`= LF - EF`)
- Free Float: `FF = min_succ(effective slack to ES_succ or EF_succ)`; verified **`FF <= TF` for every activity**.

---

## 2. All Start-to-End Paths

Every path from `Start` (`A01`) to `End` (`A22`) is enumerated below. Edge deltas reflect PDM relationships: `FS+lag` adds `dur_u + lag`, `SS+lag` adds `lag`, and `FF+0` adds `dur_u - dur_v`.

| # | Path (Start → End) | Length | Note |
|---|---|---|---|
| 1 | `A01-A02-A03-A04-A08-A09-A10 -(SS+8)-> A11-A13-A14 -(FS-2)-> A15-A16-A17-A18-A19-A20 -(FF)-> A21 -(FS+5)-> A22` | **82 d** | **Critical** |
| 2 | `A01-A02-A03-A04-A08-A09-A10 -(SS+8)-> A11-A13-A14 -(FS-2)-> A15-A16-A17-A18-A19-A20 -(FS+5)-> A22` | **82 d** | **Critical** |
| 3 | `A01-A02-A03-A04-A08-A09-A10 -(SS+8)-> A11-A13-A14-A16-A17-A18-A19-A20 -(FF)-> A21 -(FS+5)-> A22` | **80 d** | Near-critical (`-2 d`) |
| 4 | `A01-A02-A03-A04-A08-A09-A10 -(SS+8)-> A11-A13-A14-A16-A17-A18-A19-A20 -(FS+5)-> A22` | **80 d** | Near-critical (`-2 d`) |
| 5 | `A01-A02-A03-A04-A08-A09-A10 -(SS+8)-> A11-A12-A16-A17-A18-A19-A20 -(FF)-> A21 -(FS+5)-> A22` | 75 d | `-7 d` |
| 6 | `A01-A02-A03-A04-A08-A09-A10 -(SS+8)-> A11-A12-A16-A17-A18-A19-A20 -(FS+5)-> A22` | 75 d | `-7 d` |
| 7 | `A01-A02-A03-A04-A08-A09-A10 -(SS+8)-> A11-A13-A16-A17-A18-A19-A20 -(FF)-> A21 -(FS+5)-> A22` | 75 d | `-7 d` |
| 8 | `A01-A02-A03-A04-A08-A09-A10 -(SS+8)-> A11-A13-A16-A17-A18-A19-A20 -(FS+5)-> A22` | 75 d | `-7 d` |
| 9 | `A01-A02-A03-A04-A08-A09-A10-A14 -(FS-2)-> A15-A16-A17-A18-A19-A20 -(FF)-> A21 -(FS+5)-> A22` | 71 d | `-11 d` |
| 10 | `A01-A02-A03-A04-A08-A09-A10-A14 -(FS-2)-> A15-A16-A17-A18-A19-A20 -(FS+5)-> A22` | 71 d | `-11 d` |
| 11 | `A01-A02-A03-A04-A08-A09-A10-A14-A16-A17-A18-A19-A20 -(FF)-> A21 -(FS+5)-> A22` | 69 d | `-13 d` |
| 12 | `A01-A02-A03-A04-A08-A09-A10-A14-A16-A17-A18-A19-A20 -(FS+5)-> A22` | 69 d | `-13 d` |
| 13 | `A01-A02-A03-A04-A06 -(SS+3)-> A07-A16-A17-A18-A19-A20 -(FF)-> A21 -(FS+5)-> A22` | 58 d | `-24 d` |
| 14 | `A01-A02-A03-A04-A06 -(SS+3)-> A07-A16-A17-A18-A19-A20 -(FS+5)-> A22` | 58 d | `-24 d` |
| 15 | `A01-A02-A03-A04-A05-A16-A17-A18-A19-A20 -(FF)-> A21 -(FS+5)-> A22` | 56 d | `-26 d` |
| 16 | `A01-A02-A03-A04-A05-A16-A17-A18-A19-A20 -(FS+5)-> A22` | 56 d | `-26 d` |

### Critical-path arithmetic check

Summing the 16 sequential activities on the critical path (excluding `A10`, whose edge to `A11` is driven by `SS+8`, and `A21`, which finishes in parallel with `A20` via `FF+0`):

`4 + 5 + 3 + 6 + 3 + 5 + 8 (SS+8) + 5 + 5 + 5 - 2 (FS-2) + 4 + 6 + 5 + 6 + 4 + 3 + 5 (FS+5) + 2 = 82 d`

**Why `A10` has `TF = 0` despite `dur = 7 < SS+8`:**  
`ES(A10) = 26`, `EF(A10) = 33`. The `SS+8` link sets `ES(A11) = 26 + 8 = 34`. Delaying `A10`'s start by 1 day pushes `A11`'s start to day 35 and delays the entire project, so `LS(A10) = 34 - 8 = 26` and `TF(A10) = 0`. *(There is a 1-day gap between `A10` finishing at day 33 and `A11` starting at day 34; see shortening candidates below.)*

---

## 3. PERT Completion Probabilities (Day 70 and Day 65)

Using `E` and `var` from [estimates.csv](estimates.csv) for the critical activities (`TF = 0`):

| ID | Activity | `dur` (d) | `E` (d) | `var` (d²) | Included in driving `E_path`? |
|---|---|---|---|---|---|
| A01 | Write & approve charter | 4 | 4.00 | 0.11 | Yes |
| A02 | Integrated plan & baseline | 5 | 5.33 | 0.44 | Yes |
| A03 | Repo & CI pipeline | 3 | 3.17 | 0.25 | Yes |
| A04 | DB schema & migrations | 6 | 6.33 | 1.00 | Yes |
| A08 | Session state machine | 3 | 3.17 | 0.25 | Yes |
| A09 | SessionRegistry & join | 5 | 5.33 | 0.44 | Yes |
| A10 | Open/close & timer | 7 | 6.50 | 1.36 | Replaced by fixed `SS+8` lag |
| A11 | WebSocket / STOMP client | 5 | 5.33 | 1.00 | Yes |
| A13 | Student play page | 5 | 5.33 | 0.44 | Yes |
| A14 | Scoring & leaderboard | 5 | 5.17 | 0.69 | Yes |
| A15 | Results & CSV/PDF export | 4 | 4.33 | 0.44 | Yes (after `FS-2`) |
| A16 | Integration & E2E tests | 6 | 6.33 | 1.00 | Yes |
| A17 | Security & browser hardening | 5 | 5.33 | 1.00 | Yes |
| A18 | 100-student load test | 6 | 5.67 | 1.78 | Yes |
| A19 | Deploy RC to VPS | 4 | 4.17 | 0.69 | Yes |
| A20 | Pilot rehearsal | 3 | 3.17 | 0.25 | Yes |
| A21 | Facilitator guide | 3 | 3.17 | 0.25 | Parallel (`FF+0` with `A20`) |
| A22 | Live pilot (50 students) | 2 | 2.17 | 0.25 | Yes (after `FS+5`) |
| **Total** | **All 18 `TF = 0` activities** | — | — | **11.64** | **Driving `E_path` = 85.33 d** |

### Variance and standard deviation

- **Using all 18 `TF = 0` critical activities (conservative):**  
  `Σvar = 0.11 + 0.44 + 0.25 + 1.00 + 0.25 + 0.44 + 1.36 + 1.00 + 0.44 + 0.69 + 0.44 + 1.00 + 1.00 + 1.78 + 0.69 + 0.25 + 0.25 + 0.25 = 11.64 d²`  
  `σ_path = √11.64 = 3.41 d`
- **Sensitivity check (excluding `A10` replaced by `SS+8` and parallel `A21`):**  
  `Σvar = 10.03 d²` → `σ_path = √10.03 = 3.17 d`
- **Why unrounded `E_path` (85.33 d) is 3.33 d higher than the 82 d CPM duration:**  
  `ROUND(E, 0)` in `estimates.csv` rounded 12 of the 16 driving activities down (`.17` or `.33`), removing 3.33 days of fractional expected time from the integer CPM table (`74.33 + 8 - 2 + 5 = 85.33 d` vs `71 + 8 - 2 + 5 = 82 d`).

### Z-score and probability calculations

Using the primary `σ_path = 3.41 d` (and showing sensitivity with `3.17 d` in parentheses):

1. **All work including pilot and 5-day reserve by day 70:**
   - `E_path = 85.33 d` (with `FS+5` reserve)
   - `Z = (70 − 85.33) / 3.41 = −4.49` *(sensitivity: `−4.84`)*
   - **`P(finish ≤ 70 d) ≈ 0.0004 %` (< 0.1 %)**

2. **All work including pilot, *excluding* the 5-day reserve, by day 70:**
   - `E_path = 85.33 − 5.00 = 80.33 d`
   - `Z = (70 − 80.33) / 3.41 = −3.03` *(sensitivity: `−3.26`)*
   - **`P(finish ≤ 70 d, no reserve) ≈ 0.12 %` (< 1 %)**

3. **Pre-pilot work (`A01..A21`) by day 65 (latest day the pilot can start in week 14):**
   - `E_prepilot = 85.33 − 5.00 (reserve) − 2.17 (A22) = 78.16 d`
   - `Z = (65 − 78.16) / 3.41 = −3.86` *(sensitivity: `−4.15`)*
   - **`P(pre-pilot ≤ 65 d) ≈ 0.006 %` (< 0.1 %)**

> **Conclusion:** With the current Task 1 logic and Task 2 estimates, **the week-14 pilot target (day 65 start / day 70 finish) is not achievable without schedule compression**. The estimates and logic are **not** altered silently here; shortening candidates are listed below for Task 4 and the Challenge.

---

## 4. Shortening Candidates (Pre-pilot = 75 d > 65 d; Total = 82 d > 70 d)

To pull pre-pilot completion from **75 d → 65 d** (**10 working days saved**, or **12 d** to bring `EF(A22)` from 82 d down to 70 d with the 5-day reserve intact), prioritize options in order of lowest rework risk and cost:

| Priority | Candidate | Technique | Potential Saving | Why / Risk |
|---|---|---|---|---|
| 1 | **`A10 -> A11` (`SS+8`)** | Fast-track | **2–4 d** | `A10` only takes 7 d, so `SS+8` currently introduces a **1-day idle gap** (`EF(A10)=33`, `ES(A11)=34`). Tightening to `SS+4` or `SS+5` overlaps STOMP client work with server timer development once event contracts stabilize. Moderate rework risk if message payloads change. |
| 2 | **`A11 -> A13` / `A13 -> A14`** | Fast-track | **2–3 d** | Start student play page (`A13`) or scoring (`A14`) with a short lead (`FS-2` or `SS+3`) against mocked STOMP events, since the event schema is defined in `A08`. |
| 3 | **`A16 -> A17 -> A18`** | Fast-track / Crash | **2–4 d** | These three verification stages (`6 + 5 + 6 = 17 d`) are strictly sequential on the critical path. Overlapping non-destructive security/browser checks (`A17`) with late E2E tests (`A16`), or pairing two students/tutor support on `A18` (largest variance: `1.78 d²`), yields high schedule impact. |
| 4 | **`A04`, `A09`, `A11`, `A13`** | Crash | **2 d each** | Add a second developer (pairing) on critical build tasks to shorten duration before touching scope. Respect the `A12` float (`TF = 7 d`) and `A14 -> A16` near-critical path (`-2 d`) — once `A15` is shortened by 2 d, both `A14->A15->A16` and `A14->A16` become critical together. |
| 5 | **Scope trim (`A15`)** | De-scope | **2 d** | PDF export in `A15` is not required for the M4 pilot criterion ("results exported to CSV"). Deferring PDF export removes `A15`'s 2-day extension past `A14` (`EF=49` instead of `51`). |
| 6 | **Reserve policy (`FS+5`)** | Trade-off | **up to 5 d** | Last resort only; consuming the PM-owned reserve before the pilot leaves zero buffer for late defects or VPS delays. Requires sponsor awareness. |
