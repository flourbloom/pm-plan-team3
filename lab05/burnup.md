# Release burnup (status: end of Sprint 5)

```mermaid
xychart-beta
  title "Realtime Quiz MVP: scope vs done (story points)"
  x-axis [S0, S1, S2, S3, S4, S5, S6]
  y-axis "Story points" 0 --> 150
  %% Scope: 120 at S0, 125 from S2, 135 from S4
  line [120, 120, 125, 125, 135, 135, 135]
  %% Done: cumulative actuals through S5, then one-sprint forecast
  line [0, 21, 44, 63, 88, 110, 132]
```

Chart lines: first = scope; second = cumulative done (S6 is forecast).

Average velocity = (21 + 23 + 19 + 25 + 22) / 5 = **22 points per sprint**

Remaining after S5 = 135 - 110 = **25 points**

Sprints needed = 25 / 22 = 1.14, rounded up to **2 sprints**

Fits before the pilot? **No.** Only S6 remains, with forecast capacity for 22 points.
Move at least **3 points** to "Could" and drop them from this release to fit the pilot.

# Schedule variance report

Status date: Fri 20 Nov 2026 (end of week 8)
Baseline: v1.0 (M1, 9 Oct 2026)

| id  | Activity  | Base finish | Actual / forecast | Var | Status | Cause  |
| --- | --------- | ----------- | ----------------- | --- | ------ | ------ |
| A10 | Timer     | 2026-11-11  | 2026-11-17 actual | -4  | done   | races  |
| A05 | Auth API  | TODO        | TODO              | +2  | done   |        |
| A11 | WS client | TODO        | TODO              | -3  | active | S3 ill |
| ... |           |             |                   |     |        |        |

Critical path forecast: TODO d (baseline 6x d) Reserve: 5 d, TODO used
Pilot: TODO (holds / slips by n d) P(pilot by 1 Jan) = TODO
Proposal (decision needed by Mon 23 Nov): TODO
