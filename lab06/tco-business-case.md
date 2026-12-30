# Business case · build Realtime Quiz or subscribe to a SaaS quiz tool

## 1. Total cost of ownership, 3 years

| Option A: build and self-host | Year 1 | Year 2 | Year 3 | Total |
|---|---:|---:|---:|---:|
| Development (Task 2 estimate) | 3,600 | 0 | 0 | 3,600 |
| Hosting and domain (8 mo Y1; 12 mo + $15 Y2–Y3) | 200 | 315 | 315 | 830 |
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
```

**Crossing year:** Option A (build and self-host) becomes cheaper than Option B (SaaS, 10 seats) early in **Year 3** (at roughly **26 months**).

## 3. ROI, payback, NPV (show every step)

Discount rate: **10 % per year**. Horizon: **3 years**.

- **ROI of building:**
  $$\text{ROI} = \frac{\text{TCO}_B - \text{TCO}_A}{\text{TCO}_A} = \frac{6,520 - 5,430}{5,430} = \frac{1,090}{5,430} = \mathbf{20.1\%}$$

- **Payback period (in months):**
  - At the end of Year 2, Cumulative A ($4,715) is **$235 behind** Cumulative B ($4,480).
  - In Year 3, Option A saves `$2,040 − $715 = $1,325` per year = **$110.42 per month**.
  - Months into Year 3 to break even: `$235 / $110.42 = 2.13 months`.
  - Total payback: `24 + 2.13` ≈ **26.1 months (~26 months)**.

- **NPV at 10 % (yearly net cash flows `B − A`):**
  $$\text{NPV} = \frac{-1,560}{1.10^1} + \frac{1,325}{1.10^2} + \frac{1,325}{1.10^3}$$
  - Year 1: `−1,560 / 1.10` = `−$1,418`
  - Year 2: `1,325 / 1.21` = `+$1,095`
  - Year 3: `1,325 / 1.331` = `+$996`
  - **Total NPV (10 %):** `−1,418 + 1,095 + 996` = **+$673**

## 4. Sensitivity (seat price $12 / $25, seats 5)

| Case | Option B 3-yr TCO | Option A 3-yr TCO | Net Savings (B − A) | ROI | Payback |
|---|---:|---:|---:|---:|---|
| **Base (10 seats × $17)** | $6,520 | $5,430 | +$1,090 | **+20.1%** | **~26 months** |
| Lower price (10 seats × $12) | $4,720 | $5,430 | −$710 | −13.1% | Never (> 36 mo) |
| Higher price (10 seats × $25) | $9,400 | $5,430 | +$3,970 | +73.1% | ~17 months |
| Fewer seats (5 seats × $17) | $3,460 | $5,430 | −$1,970 | −36.3% | Never (> 36 mo) |

**Decisive input:** **Annual SaaS seat cost (`seats × price per seat`)** decides the business case. At **10 seats and $17/month** building wins, but dropping to **5 seats** or **$12/seat** flips the decision to SaaS over a 3-year horizon.

## 5. Non-financial benefits and drawbacks

| Factor | Option A: Build & Self-Host | Option B: SaaS Quiz Tool |
|---|---|---|
| **Data ownership & privacy** | Full ownership of quiz items and student response data on department infrastructure | Data stored on third-party vendor servers; subject to vendor privacy terms |
| **Export formats** | Custom CSV/PDF exports tailored to university grading workflows | Fixed vendor formats; potential export lock-in on cancellation |
| **Seat & scale limits** | No per-instructor seat fee; scales across cohorts without licensing tiers | Per-seat pricing scales linearly with faculty growth |
| **Maintainer after graduation** | **Drawback:** requires incoming student assistants each year to maintain code and VPS | **Benefit:** vendor handles updates, uptime, backups, and security patches |
| **Learning outcome** | **Strong benefit:** students gain real Spring Boot, WebSocket, CI/CD, and DevOps experience | Minimal engineering learning value beyond tool administration |

## 6. Recommendation to the sponsor

Based on a 3-year horizon with **10 instructor seats at $17/month**, **Option A (build and self-host)** is recommended: it delivers a **+20.1% ROI**, **+$673 NPV at 10%**, and pays back in roughly **26 months**, while giving the department full data ownership and providing strong practical learning value for students. Because the business case hinges entirely on **seat count and subscription price**, revisit this decision before Year 2 if fewer than 8 instructors actively use the platform or if a negotiated academic discount lowers SaaS pricing below ~$14/seat/month, and assign a student assistant handover plan before graduation to mitigate maintenance risk.
