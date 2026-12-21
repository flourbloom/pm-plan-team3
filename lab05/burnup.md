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
