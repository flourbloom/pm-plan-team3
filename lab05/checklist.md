# ITPM Lab 5 - Task Breakdown

### Task 1–4

- [X] **T1** · Ratana · `activity-list.csv`, `milestones.csv` _(no blocker)_
- [X] **T2** · Vathanak · `estimates.csv` _(needs T1)_
- [X] **T3** · Seavhong · `network.md`, `cpm-table.csv`, `critical-path.md` _(needs T1, T2)_
- [ ] **T4** · Lyda · `schedule.pod`, gantt, histograms, `levelling-notes.md` _(needs T3)_

### Task 5

- [ ] **T5.1** · Vathanak · `burnup.md` _(no blocker)_
- [ ] **T5.2** · Vathanak · `sprint-plan.md` _(needs T3)_
- [ ] **T5.3** · Ratana · `schedule-management-plan.md` _(needs T1, T2)_
- [ ] **T5.4** · Lyda · `baseline.csv`, `variance-report.md` _(needs T4)_
- [ ] **T5.5** · Ratana · `README.md`, final check, MR _(needs all)_

### Challenge

- [X] **CH** · Seavhong · `compression.csv`, `monte-carlo.csv`, `memo.md` _(needs T3)_

### Task Dependency Flow

```mermaid
flowchart LR
  T1["T1<br/>Ratana"]
  T2["T2<br/>Vathanak"]
  T3["T3<br/>Seavhong"]
  T4["T4<br/>Lyda"]
  T51["T5.1<br/>Vathanak"]
  T52["T5.2<br/>Vathanak"]
  T53["T5.3<br/>Ratana"]
  T54["T5.4<br/>Lyda"]
  T55["T5.5<br/>Ratana"]
  CH["CH<br/>Seavhong"]

  T1 --> T2
  T1 --> T3
  T2 --> T3
  T1 --> T53
  T2 --> T53
  T3 --> CH
  T3 --> T4
  T3 --> T52
  T4 --> T54

  T51 --> T55
  T52 --> T55
  T53 --> T55
  T54 --> T55
  CH --> T55

  classDef ratana fill:#e8f8f0,stroke:#27ae60,stroke-width:2px,color:#145a32
  classDef vathanak fill:#fef9e7,stroke:#d4ac0d,stroke-width:2px,color:#7d6608
  classDef seavhong fill:#eaf2f8,stroke:#2e86c1,stroke-width:2px,color:#1b4f72
  classDef lyda fill:#fdedec,stroke:#c0392b,stroke-width:2px,color:#641e16

  class T1,T53,T55 ratana
  class T2,T51,T52 vathanak
  class T3,CH seavhong
  class T4,T54 lyda
```
