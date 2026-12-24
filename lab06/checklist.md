# ITPM Lab 6 - Task Breakdown

### Task 1–4

- [ ] **T1** · Lyda · `rates.csv`, `cost-management-plan.md` (§1–2) _(no blocker)_
- [ ] **T2** · Ratana · `estimate.csv`, `estimate.xlsx` (`estimate`, `rollup`), `estimate-summary.md` _(needs T1)_
- [ ] **T3** · Ratana · `cost-baseline.csv`, `estimate.xlsx` (`reserves`), `baseline.md`, `s-curve.png` _(needs T2)_
- [ ] **T4** · Vathanak · `estimate.xlsx` (`ev-detail`), `evm.csv`, `evm-status.md` _(needs T3)_

### Task 5

- [ ] **T5.1** · Lyda · `estimate.xlsx` (`tco`), `tco-business-case.md` _(needs T2)_
- [ ] **T5.2** · Lyda · `cost-management-plan.md` (§3–6) _(needs T1, T3, T4)_
- [ ] **T5.3** · Ratana · `README.md` _(needs all)_

### Challenge

- [ ] **CH** · Seavhong · `evm.csv` (row 9), `recovery-options.md`, `CR-09.md`, `sponsor-briefing.md` _(needs T4)_

### Task Dependency Flow

```mermaid
flowchart LR
  T1["T1<br/>Lyda"]
  T2["T2<br/>Ratana"]
  T3["T3<br/>Ratana"]
  T4["T4<br/>Vathanak"]
  T51["T5.1<br/>Lyda"]
  T52["T5.2<br/>Lyda"]
  T53["T5.3<br/>Ratana"]
  CH["CH<br/>Seavhong"]

  T1 --> T2
  T2 --> T3
  T3 --> T4
  T2 --> T51
  T1 --> T52
  T3 --> T52
  T4 --> T52
  T4 --> CH

  T51 --> T53
  T52 --> T53
  CH --> T53

  classDef lyda fill:#fdedec,stroke:#c0392b,stroke-width:2px,color:#641e16
  classDef ratana fill:#e8f8f0,stroke:#27ae60,stroke-width:2px,color:#145a32
  classDef vathanak fill:#fef9e7,stroke:#d4ac0d,stroke-width:2px,color:#7d6608
  classDef seavhong fill:#eaf2f8,stroke:#2e86c1,stroke-width:2px,color:#1b4f72

  class T1,T51,T52 lyda
  class T2,T3,T53 ratana
  class T4 vathanak
  class CH seavhong
```
