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

**MVP milestone M2 (week 10):** **Planned to hold.** Its required activities A10–A13 are scheduled by the end of Sprint 4 (week 10). This is a sprint-plan target and depends on completing their predecessor work on time.
