# Sprint plan · Realtime Quiz

| Sprint / weeks                | Goal                                                                                      | Backlog / activity IDs                       | Story points | Capacity check                                                                                 |
| ----------------------------- | ----------------------------------------------------------------------------------------- | -------------------------------------------- | -----------: | ---------------------------------------------------------------------------------------------- |
| Sprint 0 · weeks 1–2          | Approve the charter and integrated plan; establish the project baseline.                  | A01, A02                                     |            — | Planning; build capacity check not applicable.                                                 |
| Sprint 1 · weeks 3–4          | Deliver the existing project skeleton, authentication, quiz-authoring, and timer backlog. | B-01–B-07; A03, A04, A05, A06, A08, A09, A10 |           30 | 160 h available × 75% = 120 focused h; 30 × 5 h = 150 h. **Over capacity by 30 h / 6 points.** |
| Sprint 2 · weeks 5–6          | Build the quiz editor and WebSocket/STOMP client.                                         | A07, A11                                     |           23 | 160 h available × 75% = 120 focused h; 23 × 5 h = 115 h. Within capacity by 5 h.               |
| Sprint 3 · weeks 7–8          | Deliver host and student live-session flows.                                              | A12, A13                                     |           23 | 160 h available × 75% = 120 focused h; 23 × 5 h = 115 h. Within capacity by 5 h.               |
| Sprint 4 · weeks 9–10         | Complete scoring and results/export features.                                             | A14, A15                                     |           22 | 160 h available × 75% = 120 focused h; 22 × 5 h = 110 h. Within capacity by 10 h.              |
| Sprint 5 · weeks 11–12        | Integrate, test, harden, and verify performance before release readiness.                 | A16, A17, A18                                |           22 | 160 h available × 75% = 120 focused h; 22 × 5 h = 110 h. Within capacity by 10 h.              |
| Pilot fortnight · weeks 13–14 | Deploy the release candidate, rehearse, prepare the facilitator, and run the live pilot.  | A19, A20, A21, A22                           |            — | Pilot and readiness work; not included in the 120 build/test points.                           |

**Capacity basis per two-week sprint:** 4 students × 10 days × 4 h = 160 h gross. At 75% focus, that is 120 focused h; at 5 h per point, capacity is **24 points per sprint**. Sprints 1–5 total **120 points** (30 + 23 + 23 + 22 + 22).

**Sprint 1 backlog alignment:** B-01–B-07 total 30 points, matching [sprint-1-backlog.csv](../lab03/sprint-1-backlog.csv). The 30-point backlog exceeds capacity, so Sprint 1 is not feasible as a committed sprint without reducing/rebalancing its scope or changing the capacity assumptions. A04, A08, and A09 are predecessor activities needed by the listed work; confirm their effort is represented in the backlog estimates.

**Release forecast (120 points):**

- At 25 points per sprint: 120 / 25 = 4.8, rounded up to **5 sprints**; completion in **week 12**.
- At 20 points per sprint: 120 / 20 = **6 sprints**; completion in **week 14**.

**MVP milestone M2 (week 10):** **Planned to hold.** Its required activities A10–A13 are scheduled by the end of Sprint 4 (week 10) in the hybrid sprint buckets. However, under the **uncompressed 82-working-day CPM baseline** (`cpm-table.csv`), several activities have an `ES` later than their target sprint window (see table below).

## ES alignment check (against Task 3 `cpm-table.csv`)

Every build activity (`A03`–`A18`) appears in exactly one sprint above. Under the uncompressed 82-working-day baseline (`day 0 = Mon 28 Sep 2026`, 5 working days per week), four build activities and three pilot activities cannot start inside their target hybrid sprint window without schedule compression:

| Activity | Assigned sprint | Sprint day window | Task 3 `ES` (day) | `ES` status |
| --- | --- | --- | ---: | --- |
| A03 | Sprint 1 (wks 3–4) | 10–19 | 9 | OK (ready before Sprint 1) |
| A04 | Sprint 1 (wks 3–4) | 10–19 | 12 | OK |
| A05 | Sprint 1 (wks 3–4) | 10–19 | 18 | OK |
| A06 | Sprint 1 (wks 3–4) | 10–19 | 18 | OK |
| A08 | Sprint 1 (wks 3–4) | 10–19 | 18 | OK |
| A09 | Sprint 1 (wks 3–4) | 10–19 | 21 | **Conflict (+1 d into Sprint 2)** |
| A10 | Sprint 1 (wks 3–4) | 10–19 | 26 | **Conflict (+6 d into Sprint 2)** |
| A07 | Sprint 2 (wks 5–6) | 20–29 | 21 | OK |
| A11 | Sprint 2 (wks 5–6) | 20–29 | 34 | **Conflict (+4 d into Sprint 3)** |
| A12 | Sprint 3 (wks 7–8) | 30–39 | 39 | OK (starts last day of Sprint 3) |
| A13 | Sprint 3 (wks 7–8) | 30–39 | 39 | OK (starts last day of Sprint 3) |
| A14 | Sprint 4 (wks 9–10) | 40–49 | 44 | OK |
| A15 | Sprint 4 (wks 9–10) | 40–49 | 47 | OK |
| A16 | Sprint 5 (wks 11–12) | 50–59 | 51 | OK |
| A17 | Sprint 5 (wks 11–12) | 50–59 | 57 | OK |
| A18 | Sprint 5 (wks 11–12) | 50–59 | 62 | **Conflict (+2 d into week 13)** |
| A19 | Pilot fortnight (wks 13–14) | 60–69 | 68 | OK |
| A20 | Pilot fortnight (wks 13–14) | 60–69 | 72 | **Conflict (+2 d into week 15)** |
| A21 | Pilot fortnight (wks 13–14) | 60–69 | 72 | **Conflict (+2 d into week 15)** |
| A22 | Pilot fortnight (wks 13–14) | 60–69 | 80 | **Conflict (+10 d into week 17)** |

Resolving these conflicts requires either sponsor-approved compression (`challenge/compression.csv`, 82 d → 60 d) or extending the sprint calendar beyond week 14 (`challenge/memo.md`).
