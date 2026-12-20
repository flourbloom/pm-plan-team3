# Resource Levelling Notes — Realtime Quiz (Lab 05)

## Summary
- **Project Start:** 2026-09-28
- **Target Pilot Window (Week 14):** 2026-12-28 to 2027-01-01
- **Current Baseline Finish (`M4 Pilot done`):** 2027-01-19 (18 calendar days / 12 working days past the Week 14 target)
- **Scheduling Mode:** Effort-driven scheduling **disabled** on all multi-resource tasks (`A02`, `A16`, `A17`, `A18`, `A20`, `A22`) so durations stay locked to `estimates.csv`.

## Over-Allocations Identified & Actions Taken

1. **S1 Over-Allocation (200%) — Thu Oct 22 to Fri Oct 30, 2026**
   - **Cause:** `S1` was simultaneously assigned to **`A05`** (Implement user registration, login, and role-based authentication; 7d, Oct 22–30) and **`A08`/`A09`** (Live-session state machine & SessionRegistry; Oct 22–Nov 2).
   - **Evidence:** See `histogram-before.png` (200% spike above the 100% availability line).
   - **Resolution:** Because `A05` is non-critical (has float), **`A05` was reassigned from `S1` to `S3`**, who was completely free during Oct 22–30.
   - **Impact:** `S1` utilization dropped back to **100%** (see `histogram-after.png`). Critical path and project finish date remained **unchanged**.

2. **S2 Overlap (200%) — Wed Dec 2 to Thu Dec 3, 2026**
   - **Cause:** `A14` (Automatic scoring & live leaderboard) and `A15` (Session results analytics & export) are both assigned to `S2` with a `FS-2d` lead (`18FS-2 days`), creating a 2-day overlap.
   - **Status:** Noted as an intentional fast-tracking overlap from `activity-list.csv` (`FS-2` because the results data contract is agreed early). Left as-is to preserve the baseline schedule logic.

## Schedule & External Dependency Notes
- **External Dependency (`A19`):** `activity-list.csv` lists `VPS` (IT Operations provisioning and credentials) as a predecessor to `A19`. It is tracked externally and not represented as a separate ProjectLibre task row.
- **Schedule Variance vs. Week 14 Target:** Under the current `estimates.csv` durations and `activity-list.csv` dependencies (including the explicit 5-day PM reserve via `FS+5d` on `A22`), `M4 Pilot done` lands on **2027-01-19**.