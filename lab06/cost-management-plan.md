# Cost management plan · Realtime Quiz

## 1. Cost categories and rates

| Resource | Kind | Rate | Unit | Basis | Source |
|---|---|---:|---|---|---|
| Student developer | Labour | 5 | USD per hour | notional internal rate | course convention 2026-09 |
| Lecturer (PM) | Labour | 20 | USD per hour | notional internal rate | course convention 2026-09 |
| Linode Shared 4 GB VPS | Cash | 25 | USD per month | billed monthly | linode.com pricing 2026-09-26 |
| Domain gicitc.com | Cash | 15 | USD per year | renewal each October | registrar invoice 2025-10 |
| Paid tools (icon set + load test credit) | Cash | 45 | USD one-off | sponsor approved | quote 2026-09-20 |
| TLS certificate | Cash | 0 | USD per year | Let's Encrypt auto-renew | letsencrypt.org 2026-09 |
| Automated backups | Cash | 0 | USD per month | declined by sponsor | course convention 2026-09 |

### Cost type matrix

| | Fixed | Variable |
|---|---|---|
| **Direct** | Domain gicitc.com (15 USD/yr); Paid tools (45 USD one-off) | Student developer hours (5 USD/h); Lecturer PM hours (20 USD/h); Linode 4 GB VPS (25 USD × months) |
| **Indirect** | Lab room; GitHub organisation; Lecturer's base salary | Campus Wi-Fi and electricity; Shared CI minutes |

- **Sunk cost at the MVP checkpoint (week 7):** About 1,900 USD of labour hours and 2 VPS bills (50 USD) will already be spent regardless of the MVP go/no-go decision; these costs cannot be recovered and must not drive the decision to continue or stop.
- **Opportunity cost of 576 student hours:** At 5 USD/h notional rate (2,880 USD), those hours could instead be used to deliver the mobile client (a "Could" feature) or another university project.

## 2. Units and accuracy

- **Currency and rounding:** All monetary amounts are in whole USD; effort hours are reported to at most one decimal place. Weeks are numbered 1 to 14.
- **Accuracy classes:**
  - **ROM (Rough Order of Magnitude):** −50 % / +100 % (used in early chartering, e.g., Lab-01 charter's "about 3,000 USD")
  - **Budgetary:** −15 % / +30 % (used during high-level planning)
  - **Definitive:** −5 % / +10 % (used when WBS, activities, and vendor quotes are known)
- **Deliverable accuracy:** The bottom-up estimate in Task 2 (`estimate.csv` / `estimate.xlsx`) is **definitive (−5 % / +10 %)** because activity-level PERT hours from Lab-05 and dated vendor quotes are available.
- **Assumptions and exclusions:**
  - **Laptops** are excluded because students and the lecturer already own and maintain them for coursework.
  - **Indirect costs** (lab room, campus Wi-Fi, electricity, GitHub organisation, shared CI minutes, and the lecturer's base salary) are excluded from the project budget because they are institutional overhead covered by the university regardless of whether this project runs.

## 3. Estimating approach

- **Bottom-up estimating (Task 2):** Each Lab-05 activity is priced using PERT expected hours ($E = (O + 4M + P)/6$) multiplied by the resource rates in `rates.csv` (student developer 5 USD/h, lecturer PM 20 USD/h), plus direct cash items (VPS, domain, paid tools) assigned to WBS 11 Non-labour. Totals and WBS roll-ups are computed via spreadsheet formulas (`SUMIF`).
- **Parametric cross-check:** The bottom-up labour estimate (3,440 USD) is cross-checked against the backlog size (120 story points × 6 h/pt × 5 USD/h = 3,600 USD; comparison range 3,240–4,080 USD at 5.4–6.8 h/pt).
- **Accuracy classes used:**
  - *Charter ROM (Lab-01):* −50 % / +100 % ("about 3,000 USD").
  - *Budgetary:* −15 % / +30 %.
  - *Bottom-up estimate (Task 2):* **Definitive (−5 % / +10 %)**, ranging from 3,420 to 3,960 USD.

## 4. Baseline and reserves

| Item | Calculation | Amount (USD) | Owner | Release mechanism |
|---|---|---:|---|---|
| Task 2 cost estimate (BAC) | Bottom-up estimate | 3,600 | Team / PM | Spent per approved WBS |
| Contingency reserve | Sum of 5 risk EMVs (R1–R5) | 250 | Project Manager | Released via change log for identified risks only |
| **Cost baseline** | Estimate + contingency | **3,850** | PM / Sponsor | Measured against weekly EVM |
| Management reserve | 10 % × cost baseline (rounded) | 385 | Sponsor | Released on formal request; outside the cost baseline |
| **Project budget** | Cost baseline + management reserve | **4,235** | Sponsor | Funded in three tranches |

### Funding tranches

| Release milestone | Week | Tranche (USD) | Cumulative released (USD) |
|---|---:|---:|---:|
| Kick-off | 0 | 1,500 | 1,500 |
| MVP preparation funding | 5 | 1,500 | 3,000 |
| Load-test funding (incl. $385 sponsor-held reserve) | 9 | 1,235 | 4,235 |

Cumulative planned value (PV) stays below cumulative released funding in every week (peaking at 3,600 USD in week 14 vs. 4,235 USD released).

## 5. Measurement and reporting

### Earned Value (EV) rules by WBS element

| WBS | Element | EV rule |
|---:|---|---|
| 1 | Project management | Level of effort (LOE): EV = PV of the element |
| 2 | Setup and CI | 0/100 (earned only when complete) |
| 3 | Accounts and security | 0/100 |
| 4 | Quiz authoring | 50/50 (half when started, half when done) |
| 5 | Live session core | 50/50 |
| 6 | Scoring and leaderboard | Percent complete (share of test suites green) |
| 7 | Analytics and export | Weighted milestones (4 × 25 %: results API, page, CSV, PDF) |
| 8–10 | Polish, testing, documentation & pilot | 0/100 |
| 11 | Non-labour | Earned when paid |

### Reporting cadence, thresholds, and audience

- **Reporting frequency:** Weekly status update in `evm.csv` and milestone status reports in `evm-status.md` (week 4 and week 8).
- **Performance thresholds (SPI and CPI):**
  - **Green:** ≥ 0.95 (on track)
  - **Amber:** 0.85 to 0.95 (watch closely; assess corrective action)
  - **Red:** < 0.85 (out of tolerance; escalate and propose recovery)
- **Recipients:** Project team, Lecturer (PM), and Sponsor (Head of the IT Department).

## 6. Change control

- **PM authority (≤ 100 USD):** The Project Manager may approve draws of up to **100 USD** from the **contingency reserve** for identified risks (R1–R5), documenting each draw in the change log.
- **CCB authority (> 100 USD or baseline changes):** Any contingency draw exceeding 100 USD, any request to use the **management reserve**, or any change affecting the cost baseline, scope, or schedule must go to the **Change Control Board (CCB)** consisting of the Sponsor and the Project Manager.
- **Documentation requirement:** Every change request must include a cost, schedule, and scope estimate and be recorded in the project change log.