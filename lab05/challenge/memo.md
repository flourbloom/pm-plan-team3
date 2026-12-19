# Sponsor Memo — Moving the Pilot to Week 12 (Challenge)

**To:** Head of the IT Department (Project Sponsor)  
**From:** Chea Seavhong (Team 3, Realtime Quiz)  
**Date:** Mon 12 Oct 2026 (start of week 3)  
**Decision needed by:** **Fri 16 Oct 2026**  
**Attachments:** [compression.csv](compression.csv), [monte-carlo.csv](monte-carlo.csv), [cpm-table.csv](../cpm-table.csv)

## Recommendation

**We recommend Option 2 — run a reduced 20-student live demo at the week-12 Open Day (Fri 18 Dec, day 60) and keep the full 50-student pilot in week 14 (28 Dec – 1 Jan).** Pulling the full-scope pilot from our Task 3 baseline of **82 working days** down to **day 60** requires 4 fast-track overlaps and **134 extra hours ($1,340 USD at $10/h)**, yet still yields only a **~10% simulated probability** (1 of 10 runs; 22.8% naive PERT) of finishing on time with the 5-day reserve intact.

---

## 1. Request & Baseline Gap

On Mon 12 Oct (week 3), you requested moving the pilot from **week 14** to the **department Open Day in week 12 (day 60, Fri 18 Dec)** with scope unchanged. Per our Task 3 CPM baseline ([cpm-table.csv](../cpm-table.csv)):

- **Current baseline duration:** **82 working days** (pre-pilot finishes day 75; `FS+5` reserve days 75–80; `A22` pilot days 80–82).
- **Gap to day 60:** **22 working days** (17 days without the 5-day reserve).
- **Already completed by 12 Oct:** `A01` (charter) and `A02` (plan) cannot be crashed.

---

## 2. Step-by-Step Schedule Compression

Fast-tracking (0 extra hours, rework risk) is applied first, followed by crashing the **cheapest slope** from [compression.csv](compression.csv). The forward pass is re-run after every step.

| Step | Technique | Activity / Link | Saved | Extra h | Cost ($) | New Dur | Critical Path / Notes |
|---|---|---|---|---|---|---|---|
| 0 | Baseline | Task 3 CPM (with `FS+5` reserve) | — | 0 | $0 | 82 d | `A01..A04-A08-A09-A10(SS+8)-A11-A13-A14(FS-2)-A15-A16..A22` |
| 1 | Fast-track | `A10 -> A11`: `SS+8` → `SS+4` | 4 d | 0 | $0 | 78 d | Unchanged (rework risk if STOMP contract shifts) |
| 2 | Fast-track | `A11 -> A13`: `FS` → `SS+3` | 2 d | 0 | $0 | 76 d | Unchanged (mocked STOMP events) |
| 3 | Fast-track | `A16 -> A17`: `FS` → `SS+3` | 3 d | 0 | $0 | 73 d | Unchanged (security/browser checks overlap E2E) |
| 4 | Fast-track | `A17 -> A18`: `FS` → `SS+2` | 3 d | 0 | $0 | 70 d | Unchanged (load test prep overlaps hardening) |
| 5 | Crash | `A13` `5 → 3 d` (`10 h/d`) | 2 d | 20 h | $200 | 68 d | `A12` becomes near-critical (`TF = 2`) |
| 6 | Crash | `A15` `4 → 2 d` (`12 h/d`) | 2 d | 24 h | $240 | 66 d | `A14 -> A16` ties with `A14 -> A15 -> A16` |
| 7 | Crash | `A14` `5 → 3 d` (`12 h/d`) | 1 d | 24 h | $240 | 65 d | **Path switch:** `A11 -> A12 -> A16` becomes critical; `A13-A14-A15` moves to `TF = 1` |
| 8 | Crash | `A09` `5 → 3 d` (`12 h/d`) | 2 d | 24 h | $240 | 63 d | Same critical path (`A12`) |
| 9 | Crash | `A09` `3 → 2 d` (`12 h/d`) | 1 d | 12 h | $120 | 62 d | Same critical path (`A12`) |
| 10 | Crash | `A04` `6 → 4 d` (`15 h/d`) | 2 d | 30 h | $300 | **60 d** | Pre-pilot **53 d**; `FS+5` reserve days 53–58; pilot days **58–60** |
| **Total** | | **4 fast-tracks + 6 crashes** | **22 d** | **134 h** | **$1,340** | **60 d** | **Reserve intact; 3 competing paths (60 d, 59 d, 59 d)** |

*Rate assumption:* `$10 / h` (default Lab-05 rate; Lab-06 not yet completed). `A11` was not crashed because `A11 -> A13` is governed by `SS+3` and `A12` only became critical at Step 7. `A08`, `A16`–`A18` crashes remain unused contingency.

---

## 3. Probability Check: Monte Carlo vs. PERT

Using the compressed schedule (`60 d` target, `FS+5` reserve intact), three competing paths converge at `A16`:
- `path1_A12` (**60 d**, critical): `... -> A11 -> A12 -> A16 -> ... -> A22`
- `path2_A15` (**59 d**, near-critical): `... -> A11 (SS+3) -> A13 -> A14 (FS-2) -> A15 -> A16 -> ... -> A22`
- `path3_A14` (**59 d**, near-critical): `... -> A11 (SS+3) -> A13 -> A14 -> A16 -> ... -> A22`

In [monte-carlo.csv](monte-carlo.csv), 10 reproducible runs (`seed = 1`) sample the 12 uncertain activities with triangular distributions (`O, M, P` shifted by days crashed, floored at `O >= 1 d`):

| Metric | Value | Source |
|---|---|---|
| **Monte Carlo (10 runs, `max` of 3 paths)** | **1 of 10 → ~10 %** (mean max **64.33 d**) | [monte-carlo.csv](monte-carlo.csv) (only Run 3 = 57.04 d ≤ 60) |
| **PERT single critical path (`path1_A12`)** | `E = 62.00 d`, `Σvar = 7.17`, `σ = 2.68 d`, `Z = (60 − 62.00) / 2.68 = −0.75` → **22.8 %** | Compressed `O, M, P` of `path1_A12` |
| **Check (10,000-run simulation)** | **5.3 %** probability of `≤ 60 d` | Confirms low hit rate |

**Why Monte Carlo is lower than PERT:** Right-skewed triangular distributions (`P − M > M − O`) combined with **merge bias** — all three nearly tied paths (60 d, 59 d, 59 d) must finish early at once to beat day 60.

---

## 4. Options for Sponsor Decision

| Option | Schedule Target | Extra Cost | P(hit target) | Key Risks |
|---|---|---|---|---|
| **1. Accept week 12 (full scope, compressed)** | Full 50-student pilot by day 60 (18 Dec) | **$1,340** (`134 h`) | **~10 %** MC (22.8 % PERT) | Very likely to miss Fri 18 Dec even after paying $1,340; heavy rework risk from 4 overlapping fast-track links; student burnout. |
| **2. Reduced Open-Day demo + full pilot in week 14 *(Recommended)*** | **20-student MVP demo** on Fri 18 Dec (skip `A15` PDF export & `A18` 100-student load test for demo); **full 50-student pilot** week 14 | **~$0–$440** (minimal pairing only) | **High** for demo | Two stakeholder events to coordinate; clear framing needed so Open Day attendees know it is a beta demo, not final release. |
| **3. Keep week 14 baseline** | Full pilot in week 14 (requires compressing baseline 82 d → 70 d) | **$0** (fast-track only) | Low without fast-tracking (Task 3: `< 1 %` at 82 d) | Misses the department Open Day showcase entirely; still needs Task 4 fast-tracking (`FT1`–`FT4`) to hit week 14. |

**Next step:** Please confirm Option 1, 2, or 3 by **Fri 16 Oct 2026** so we can lock the sprint commitments for Sprints 2–5 and update the schedule baseline before Sprint 2 begins.
