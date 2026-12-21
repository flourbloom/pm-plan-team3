
# Schedule Management Plan: Realtime Quiz

Version v1.0

## 1. Scheduling method

- Hybrid approach: Critical Path Method (CPM) for milestones, with 2-week sprints inside.
- Sprint 0 is weeks 1 to 2.
- Milestones: M1 Plan approved (week 2), M2 MVP session runs end to end (week 10), M3 Ready for pilot (week 13), M4 Pilot done (week 14).

## 2. Tool and file

- Tool: ProjectLibre.
- Schedule file: `lab05/schedule.pod`.
- Baseline record: `lab05/baseline.csv`.

## 3. Units and calendar

- Durations are in working days; effort is in hours (8 h per day).
- Working days: Monday to Friday.
- Week 1 starts Monday 28 September 2026.
- Length: 14 weeks, 70 working days.
- Pilot target: week 14 (28 December to 1 January).
- Current forecast: pilot finishes 19 January 2027, outside the target. This is escalated to the sponsor under section 6.
- Holidays and exam week: none are applied in baseline v1.0. Any added later go in the ProjectLibre calendar and need a new forecast.

## 4. Estimating approach

- Three-point estimates: optimistic (O), most likely (M), pessimistic (P).
- The whole team estimates: each student proposes M alone, then the team agrees on O, M and P.
- Expected duration: E = (O + 4M + P) / 6.
- Standard deviation: sigma = (P - O) / 6.
- Durations are rounded to whole working days. No hidden padding.

## 5. Reserve policy

- Reserve: 5 working days (one working week), shown as a visible item before the pilot.
- Sizing: critical path sigma is 3.41 days (`critical-path.md`), so 5 days is about 1.5 sigma.
- Owner: the project manager (lecturer).
- Use: only for delays on the critical path, and recorded in the weekly status.

## 6. Control thresholds

| Variance on the critical path  | Action                                   |
| ------------------------------ | ---------------------------------------- |
| 0 to 2 days                    | Team handles it and records it           |
| More than 2 days               | Escalated to the sponsor within one week |
| Pilot forecast outside week 14 | Change request and re-planning           |

## 7. Reporting cadence

- Weekly status report, with the status date on Friday.
- Content: progress, variance against baseline, reserve used and left, pilot forecast.
- Sent by the project manager to the sponsor (Head of the IT department).

## 8. Baseline change rule

- The baseline changes only through a change request in the Lab-04 integrated change control process.
- The sponsor approves the new baseline.
- The old baseline is kept, and the change is logged in `README.md`.
- Progress and delays never overwrite `baseline.csv`.
