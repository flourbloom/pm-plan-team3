# Schedule variance report

Status date: Fri 20 Nov 2026 (end of week 8)
Baseline: v1.0 (M1, 2026-10-08)

| id | Activity | Base finish | Actual / forecast | Var | Status | Cause |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A10 | Timer | 2026-11-11 | 2026-11-17 actual | -4 d | done | races |
| A05 | Auth API | 2026-10-30 | 2026-10-28 actual | +2 d | done | finished early (reassigned to S3) |
| A11 | WS client | 2026-11-19 | 2026-11-24 forecast | -3 d | active | S3 ill |
| M2 | MVP session runs end to end | 2026-11-26 | 2026-12-01 forecast | -3 d | planned | driven by A11 slip (merge point) |
| M4 | Pilot done | 2027-01-19 | 2027-01-22 forecast | -3 d | planned | net -3 d slip from A11 |

## Merge Point & Net Effect (A10 + A11)
- **`A10` (Timer)** slipped **-4 working days** (`2026-11-11` → `2026-11-17`), and **`A11` (WS client)** slipped **-3 working days** (`2026-11-19` → `2026-11-24`).
- Because `A11` is linked to `A10` via **`SS+8d`** (running partly in parallel) and `A12`/`A13` start finish-to-start after `A11`, the two slips **do not add linearly to -7 d**.
- **Net effect at merge point `M2`:** **-3 working days** (pushed from `2026-11-26` to `2026-12-01`), because `A13` waits on `A11`'s finish (`2026-11-24`) rather than `A10`'s finish (`2026-11-17`). `A05`'s **+2 d** gain occurred off the critical path and does not offset the slip.

## Critical Path, Reserve & Probability
- **Critical path forecast:** **85 working days** (baseline **82 working days**, from `2026-09-28` to `2027-01-19`; target Week 14 end `2027-01-01` is **70 working days** from start).
- **Reserve:** **5 d**, **3 d used** (2 d remaining) if absorbed against the `A22` `FS+5d` PM reserve to keep `M4` at the baseline `2027-01-19`.
- **Pilot:** **Slips by 3 working days** past baseline (from `2027-01-19` to `2027-01-22`), or **holds at `2027-01-19`** if 3 d of reserve is consumed.
- **P(pilot by 1 Jan 2027):** With target $T = 70\text{ d}$, forecast mean $E_f = 85\text{ d}$, and critical path $\sigma = \sqrt{\sum \text{var}} = \sqrt{11.39} \approx 3.37\text{ d}$:
  $$Z = \frac{70 - 85}{3.37} \approx -4.45 \implies P(\text{pilot by 1 Jan}) \approx 0.0004\% \text{ (effectively } 0\% \text{)}$$

## Proposal (decision needed by Mon 23 Nov)
**Use the reserve** (consume **3 d** of the 5 d PM-owned `FS+5d` reserve on `A22`) to hold the `M4` baseline date of `2027-01-19` without dropping test scope, **and request sponsor approval to re-baseline** the Week 14 target (`2027-01-01`) since the full critical path already exceeds 70 working days.