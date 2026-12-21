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
| A10 | Timer     | 2026-11-11  | 2026-11-17 actual | -4 workdays | done | Races |
| A05 | Auth API  | 2026-10-30  | Actual date not recorded | Not verifiable | done | Reassigned from S1 to S3 during leveling |
| A11 | WS client | 2026-11-19  | 2026-11-24 forecast* | -3 workdays | active | S3 illness |

*The A11 forecast date is inferred from the reported 3-workday variance; confirm it against the team's latest status.

Critical path forecast: **82 working days** (baseline: **82 working days**). The levelled schedule finishes **2027-01-19**. Reserve: **5 working days; provisionally 3 used** to absorb A11's forecast slip, leaving 2 days. This assumes the A10 and A11 delays are not additive; refresh the CPM forecast to confirm.

Pilot: **2027-01-19**, which misses the **2027-01-01** target by **18 calendar days**. **P(pilot by 1 Jan) is not estimated** by `baseline.csv` or `levelling-notes.md`; the levelled forecast is after the target, but a probability needs an updated schedule risk analysis.

Proposal (decision needed by Mon 23 Nov): **Escalate to the sponsor. Approve a rebaseline to 19 Jan, or authorize schedule compression / scope changes and an updated probability analysis; do not promise the 1 Jan pilot on the current forecast.**
