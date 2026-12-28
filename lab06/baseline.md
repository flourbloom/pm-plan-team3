# Task 3 — Cost baseline, reserves and S-curve

> **Basis note:** The actual Lab-05 Gantt file was not supplied. This baseline uses the Lab-06 handout's fallback 14-week schedule and the reconstructed Task 2 activity breakdown. Replace the activity week assignments if the actual Gantt differs.

## Risk-based contingency

EMV = probability × cost impact.

| ID | Risk | Probability | Cost impact | EMV (USD) | Owner |
|---|---|---:|---:|---:|---|
| R1 | Spring Boot 4 / Security 7 learning curve | 50% | $200 | $100 | PM |
| R2 | WebSocket blocked by campus proxy; SockJS fallback | 30% | $100 | $30 | Technical lead |
| R3 | 100-student load test fails; session registry rework | 40% | $150 | $60 | QA lead |
| R4 | VPS resized to 8 GB | 40% | $50 | $20 | Infrastructure lead |
| R5 | Student leaves; lecturer covers | 20% | $200 | $40 | Project manager |
| | **Contingency total** | | | **$250** | PM controls release |

## Budget summary

| Item | Calculation | Amount (USD) |
|---|---|---:|
| Task 2 cost estimate | Bottom-up estimate | $3,600 |
| Contingency reserve | Sum of five EMVs | $250 |
| **Cost baseline** | Estimate + contingency | **$3,850** |
| Management reserve | 10% × cost baseline, rounded | $385 |
| **Project budget** | Cost baseline + management reserve | **$4,235** |

Contingency is owned by the PM and released only for an identified risk through the change log. Management reserve is owned by the sponsor and released only on request; it is outside the cost baseline.

## Funding tranches

The three releases total the project budget of $4,235. The first release is available at kick-off, the second at week 5 before the live-session work accelerates, and the third at week 9 before the later testing and pilot costs.

| Release milestone | Week | Tranche (USD) | Cumulative released (USD) |
|---|---:|---:|---:|
| Kick-off | 0 | $1,500 | $1,500 |
| MVP preparation funding | 5 | $1,500 | $3,000 |
| Load-test funding (includes sponsor-held management reserve) | 9 | $1,235 | $4,235 |

The final $385 of the week-9 release is management reserve held by the sponsor. It is not available for routine baseline work without sponsor approval.

### Cumulative PV against released funding

| Week | Weekly PV | Cumulative PV | Cumulative released funding* | Headroom |
|---:|---:|---:|---:|---:|
| 1 | $210 | $210 | $1,500 | $1,290 |
| 2 | $290 | $500 | $1,500 | $1,000 |
| 3 | $335 | $835 | $1,500 | $665 |
| 4 | $290 | $1,125 | $1,500 | $375 |
| 5 | $375 | $1,500 | $3,000 | $1,500 |
| 6 | $350 | $1,850 | $3,000 | $1,150 |
| 7 | $330 | $2,180 | $3,000 | $820 |
| 8 | $290 | $2,470 | $3,000 | $530 |
| 9 | $155 | $2,625 | $4,235 | $1,610 |
| 10 | $230 | $2,855 | $4,235 | $1,380 |
| 11 | $210 | $3,065 | $4,235 | $1,170 |
| 12 | $210 | $3,275 | $4,235 | $960 |
| 13 | $135 | $3,410 | $4,235 | $825 |
| 14 | $190 | $3,600 | $4,235 | $635 |

*The sponsor-held $385 management-reserve portion is included from week 9; it is not available for routine baseline work without sponsor approval. The cumulative PV does not exceed cumulative funding released in any week.

## Planned-value S-curve

The bars show cumulative planned value (PV) from `cost-baseline.csv`. The horizontal line is the $3,850 cost baseline (estimate plus contingency); the $385 management reserve is excluded from the cost baseline.

```mermaid
xychart-beta
    x-axis [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14]
    y-axis "USD" 0 --> 4000
    bar [210, 500, 835, 1125, 1500, 1850, 2180, 2470, 2625, 2855, 3065, 3275, 3410, 3600]
    line [3850, 3850, 3850, 3850, 3850, 3850, 3850, 3850, 3850, 3850, 3850, 3850, 3850, 3850]
```
