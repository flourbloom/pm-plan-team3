# Lab-05: Activity list, network diagram, critical path and Gantt chart

Turns the Lab-04 work packages of the Realtime Quiz project into a schedule, with the pilot planned for week 14.

## Files

| File                            | Description                                                  |
| ------------------------------- | ------------------------------------------------------------ |
| `activity-list.csv`           | Activities with owners and dependencies                      |
| `milestones.csv`              | Milestones M1 to M4 with criteria and target weeks           |
| `estimates.csv`               | Three-point estimates, PERT mean, sigma, duration and effort |
| `network.md`                  | Network diagram                                              |
| `cpm-table.csv`               | ES, EF, LS, LF, total float and free float                   |
| `critical-path.md`            | Paths, critical path and finish probability                  |
| `schedule.pod`                | ProjectLibre schedule with baseline                          |
| `gantt.png`                   | Gantt chart                                                  |
| `histogram-before.png`        | Resource load before levelling                               |
| `histogram-after.png`         | Resource load after levelling                                |
| `levelling-notes.md`          | Levelling decisions and CPM cross-check                      |
| `sprint-plan.md`              | Activities and story points per sprint, release forecast     |
| `burnup.md`                   | Release burnup chart and descoping decision                  |
| `baseline.csv`                | Baseline dates and durations                                 |
| `variance-report.md`          | Variances after the simulated slip and proposal              |
| `schedule-management-plan.md` | Method, reserve, thresholds, reporting and baseline changes  |
| `checklist.md`                | Task checklist and dependency flow                           |
| `check.py`                    | Self-check validation script for `activity-list.csv`       |
| `README.md`                   | This file                                                    |
| `challenge/compression.csv`   | Crash and fast-track analysis                                |
| `challenge/monte-carlo.csv`   | 10 simulation runs                                           |
| `challenge/memo.md`           | Options and recommendation to the sponsor                    |

## Key results

| Item                      | Result                                                   |
| ------------------------- | -------------------------------------------------------- |
| Activities                | 22 (A01 to A22), 1,208 h total effort                    |
| Project duration          | 82 working days, including the 5-day reserve             |
| Largest variances         | A18 (1.78), A05 and A10 (1.36 each)                      |
| Critical path sigma       | 3.41 days                                                |
| Pilot forecast            | Finishes 19 January 2027 (week 14 target ends 1 January) |
| Chance of meeting week 14 | Below 1%                                                 |

The current baseline does **not** meet the week 14 pilot target. A re-baseline or schedule compression needs the sponsor's approval.

## Inputs reused

| Input                                      | Version / tag                                  |
| ------------------------------------------ | ---------------------------------------------- |
| `lab03/tailoring-decision-record.md`     | 0.1, no tag                                    |
| `lab03/sprint-1-backlog.csv`             | 0.1, no tag                                    |
| Lab-04 work packages and 120-point backlog | From the recap in the Lab-05 instruction sheet |

## Change log

| Date       | Version | Change                                                                                           | Author |
| ---------- | ------- | ------------------------------------------------------------------------------------------------ | ------ |
| 2026-12-20 | v1.0    | Schedule baseline v1.0 added; MVP milestone moved to week 10; reserve of 5 days before the pilot | Team 3 |

## Task breakdown

| #  | Task              | Files                                                               | Owner            |
| -- | ----------------- | ------------------------------------------------------------------- | ---------------- |
| 1  | Task 1            | `activity-list.csv`, `milestones.csv`                           | Pav Ratana       |
| 2  | Task 2            | `estimates.csv`                                                   | Pi Sereyvathanak |
| 3  | Task 3            | `network.md`, `cpm-table.csv`, `critical-path.md`             | Chea Seavhong    |
| 4  | Task 4            | `schedule.pod`, `gantt.png`, histograms, `levelling-notes.md` | Kiv Sovannlyda   |
| 5  | Task 5            | `burnup.md`                                                       | Pi Sereyvathanak |
| 6  | Task 5            | `sprint-plan.md`                                                  | Pi Sereyvathanak |
| 7  | Task 5            | `schedule-management-plan.md`                                     | Pav Ratana       |
| 8  | Task 5            | `baseline.csv`, `variance-report.md`                            | Kiv Sovannlyda   |
| 9  | Challenge         | `compression.csv`, `monte-carlo.csv`, `memo.md`               | Chea Seavhong    |
| 10 | Task 5 and submit | `README.md`                                                       | Pav Ratana       |
