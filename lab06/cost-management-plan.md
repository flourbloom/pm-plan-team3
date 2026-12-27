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