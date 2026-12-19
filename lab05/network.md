# Precedence Network Diagram (Task 3)

Activity-on-Node (AON) precedence diagram for the **Realtime Quiz** project, built from [activity-list.csv](activity-list.csv) and [estimates.csv](estimates.csv).

- **Start / End:** Single `Start` node and single `End` node.
- **External dependency:** `VPS` (IT Operations provisioning) feeds `A19` via `FS` and is shown as a dashed external node.
- **Non-FS links and lags/leads** are labeled directly on the arrows (`SS+3`, `SS+8`, `FS-2`, `FF`, `FS+5`). Unlabeled arrows are standard `FS` (`lag = 0`).
- **Critical path (`TF = 0`)** is highlighted in red.

```mermaid
flowchart LR
  S((Start)) --> A01["A01 Write & approve charter<br/>4 d"]

  subgraph Plan["1 Plan"]
    A01 --> A02["A02 Integrated plan & baseline<br/>5 d"]
  end

  subgraph Build["2 Build"]
    A02 --> A03["A03 Repo & CI pipeline<br/>3 d"]
    A03 --> A04["A04 DB schema & migrations<br/>6 d"]

    %% Auth branch
    A04 --> A05["A05 Auth & RBAC<br/>7 d"]

    %% Quiz management branch
    A04 --> A06["A06 Quiz REST endpoints<br/>5 d"]
    A06 -- "SS+3" --> A07["A07 Quiz editor pages<br/>6 d"]

    %% Live session branch
    A04 --> A08["A08 Session state machine<br/>3 d"]
    A08 --> A09["A09 SessionRegistry & join<br/>5 d"]
    A09 --> A10["A10 Open/close & timer<br/>7 d"]
    A10 -- "SS+8" --> A11["A11 WebSocket / STOMP client<br/>5 d"]
    A11 --> A12["A12 Host console<br/>5 d"]
    A11 --> A13["A13 Student play page<br/>5 d"]

    %% Scoring & results branch
    A10 --> A14["A14 Scoring & leaderboard<br/>5 d"]
    A13 --> A14
    A14 -- "FS-2" --> A15["A15 Results & CSV/PDF export<br/>4 d"]
  end

  subgraph Verify["3 Verify and pilot"]
    A05 --> A16["A16 Integration & E2E tests<br/>6 d"]
    A07 --> A16
    A12 --> A16
    A13 --> A16
    A14 --> A16
    A15 --> A16

    A16 --> A17["A17 Security & browser hardening<br/>5 d"]
    A17 --> A18["A18 100-student load test<br/>6 d"]
    VPS(["VPS (External)<br/>IT Operations"]) -. "FS" .-> A19
    A18 --> A19["A19 Deploy RC to VPS<br/>4 d"]
    A19 --> A20["A20 Pilot rehearsal<br/>3 d"]
    A20 -- "FF" --> A21["A21 Facilitator guide<br/>3 d"]
    A20 -- "FS+5 (reserve)" --> A22["A22 Live pilot (50 students)<br/>2 d"]
    A21 -- "FS+5 (reserve)" --> A22
  end

  A22 --> Z((End))

  %% Styling
  classDef crit fill:#ffe5e5,stroke:#c0392b,stroke-width:2px,color:#641e16
  classDef noncrit fill:#eef4fb,stroke:#2c3e50,stroke-width:1px,color:#1a252f
  classDef ext fill:#fff8e1,stroke:#b7950b,stroke-width:1.5px,stroke-dasharray: 5 5,color:#7d6608
  classDef term fill:#e8f8f5,stroke:#117a65,stroke-width:2px,color:#0e6251

  class S,Z term
  class VPS ext
  class A01,A02,A03,A04,A08,A09,A10,A11,A13,A14,A15,A16,A17,A18,A19,A20,A21,A22 crit
  class A05,A06,A07,A12 noncrit
```

## Legend & Relationship Summary

| Symbol / Style        | Meaning                                                           |
| --------------------- | ----------------------------------------------------------------- |
| Red-bordered node     | Critical activity (`TF = 0`, see [cpm-table.csv](cpm-table.csv)) |
| Blue-bordered node    | Non-critical activity (`TF > 0`)                                |
| Dashed amber node     | External dependency (`VPS` provisioned by IT Operations)        |
| Plain arrow (`-->`) | Finish-to-Start (`FS`, `lag = 0`)                             |
| Labeled arrow         | Non-FS dependency or non-zero lag/lead (listed below)             |

| Link                | Relationship | Lag / Lead | Reason (from `activity-list.csv`)                                                                                                                                                                                                          |
| ------------------- | ------------ | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `A06 -> A07`      | `SS`       | `+3 d`   | Frontend work starts 3 days after API implementation begins once the request/response contract is agreed                                                                                                                                     |
| `A10 -> A11`      | `SS`       | `+8 d`   | Client integration starts after the STOMP event contract is stable while server timer work continues *(note: `duration_days` for A10 is 7 d, so `SS+8` leaves a 1-day gap between A10 finishing at day 33 and A11 starting at day 34)* |
| `A14 -> A15`      | `FS`       | `-2 d`   | Export development starts 2 days before scoring finishes because the results data contract is agreed and stable                                                                                                                              |
| `A20 -> A21`      | `FF`       | `0 d`    | Facilitator guide is finalized to finish with the rehearsal so it includes verified operating and recovery steps                                                                                                                             |
| `A20, A21 -> A22` | `FS`       | `+5 d`   | Explicit 5-working-day PM-owned schedule reserve held after readiness sign-off before the live pilot                                                                                                                                         |
