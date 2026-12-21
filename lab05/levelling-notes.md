# Levelling notes

| # | Over-allocation                 | Option chosen                                                                    | Float                                   | End date         |
| :- | :------------------------------ | :------------------------------------------------------------------------------- | :-------------------------------------- | :--------------- |
| 1 | S1 22–30 Oct (A05 + A08/A09)   | Reassign A05 from S1 to S3 (duration stays 7 d)                                  | A05 has float (non-critical), unchanged | 2027-01-19, same |
| 2 | S2 2–3 Dec (A14 + A15 overlap) | Keep as-is; intentional fast-track from `FS-2d` lead (results contract stable) | On critical path (0 d)                  | 2027-01-19, same |

CPM check: ProjectLibre finish = 2027-01-19, Week 14 target = 2026-12-28 to 2027-01-01
  -> difference explained by: cumulative durations and serial dependencies across Build/Verify (plus the explicit 5-day PM reserve via `FS+5d` on A22); Effort-driven scheduling was disabled on multi-resource tasks (`A02`, `A16`, `A17`, `A18`, `A20`, `A22`) so durations match `estimates.csv`. External dependency `VPS` on `A19` is tracked outside ProjectLibre.

```mermaid
gantt
  title Realtime Quiz · baseline v1.0
  dateFormat YYYY-MM-DD
  axisFormat %d %b
  excludes weekends
  section 1 Plan
  A01 Charter              :crit, a01, 2026-09-28, 4d
  A02 WBS and plan         :crit, a02, 2026-10-02, 5d
  M1 Plan approved         :milestone, m1, 2026-10-08, 0d
  section 2 Build
  A03 Repo and CI          :crit, a03, 2026-10-09, 3d
  A04 Schema & migrations  :crit, a04, 2026-10-14, 6d
  A05 Auth & JWT           :a05, 2026-10-22, 7d
  A06 Quiz REST API        :a06, 2026-10-22, 5d
  A07 Quiz editor pages    :a07, 2026-10-27, 6d
  A08 Session state mach.  :crit, a08, 2026-10-22, 3d
  A09 SessionRegistry      :crit, a09, 2026-10-27, 5d
  A10 Open/close & timer   :crit, a10, 2026-11-03, 7d
  A11 WebSocket client     :crit, a11, 2026-11-13, 5d
  A12 Host console         :a12, 2026-11-20, 5d
  A13 Student play page    :crit, a13, 2026-11-20, 5d
  M2 MVP runs end to end   :milestone, m2, 2026-11-26, 0d
  A14 Scoring & board      :crit, a14, 2026-11-27, 5d
  A15 Results & export     :crit, a15, 2026-12-02, 4d
  section 3 Verify and pilot
  A16 Func & E2E tests     :crit, a16, 2026-12-08, 6d
  A17 Security hardening   :crit, a17, 2026-12-16, 5d
  A18 Load & latency test  :crit, a18, 2026-12-23, 6d
  A19 Deploy to VPS        :crit, a19, 2026-12-31, 4d
  A20 Pilot rehearsal      :crit, a20, 2027-01-06, 3d
  A21 Facilitator guide    :a21, 2027-01-06, 3d
  M3 Ready for pilot       :milestone, m3, 2027-01-08, 0d
  Reserve 5 d              :res, 2027-01-11, 5d
  A22 Live pilot           :crit, a22, 2027-01-18, 2d
  M4 Pilot done            :milestone, m4, 2027-01-19, 0d
```
