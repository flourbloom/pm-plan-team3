# Business case · build Realtime Quiz or subscribe to a SaaS quiz tool

## 1. Total cost of ownership, 3 years

| Option A: build and self-host | Year 1 | Year 2 | Year 3 | Total |
|---|---:|---:|---:|---:|
| Development (Task 2 estimate) | 3,600 | 0 | 0 | 3,600 |
| Hosting and domain | 200 | 315 | 315 | 830 |
| Maintenance (40 h, 80 h, 80 h @ $5) | 200 | 400 | 400 | 1,000 |
| **Total A** | **4,000** | **715** | **715** | **5,430** |

| Option B: SaaS, 10 seats | Year 1 | Year 2 | Year 3 | Total |
|---|---:|---:|---:|---:|
| Subscription (10 × $17 × 12) | 2,040 | 2,040 | 2,040 | 6,120 |
| Onboarding (20 h × $20) | 400 | 0 | 0 | 400 |
| **Total B** | **2,440** | **2,040** | **2,040** | **6,520** |

## 2. Cumulative cost and chart

| Cumulative TCO (USD) | Year 1 | Year 2 | Year 3 |
|---|---:|---:|---:|
| Option A (build & self-host) | 4,000 | 4,715 | 5,430 |
| Option B (SaaS, 10 seats) | 2,440 | 4,480 | 6,520 |
| Net Cash Flow (B − A) | −1,560 | +1,325 | +1,325 |

```mermaid
xychart-beta
  title "Cumulative 3-year TCO (USD)"
  x-axis ["Year 1", "Year 2", "Year 3"]
  y-axis "USD" 0 --> 7000
  bar [4000, 4715, 5430]
  line [2440, 4480, 6520]