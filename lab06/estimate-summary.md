# Task 2 — Bottom-up estimate summary

> **Basis note:** Lab-04 was not conducted in this course, and while `lab05/` files (`activity-list.csv`, `estimates.csv`, `schedule.pod`) exist in the repository, they express durations in **days** (107.01 days across 23 activities) rather than hours. This estimate therefore uses the Lab-06 handout reference values (604 h = 576 student h + 28 lecturer h, $3,600 total) and 14-week schedule. A08–A30 are a transparent reconstructed activity breakdown to distribute those reference hours across the WBS and schedule.

## WBS roll-up

| WBS | Element | Hours | Cost (USD) | Share |
|---:|---|---:|---:|---:|
| 1 | Project management | 56 | 700 | 19.4% |
| 2 | Setup and CI | 24 | 120 | 3.3% |
| 3 | Accounts and security | 48 | 240 | 6.7% |
| 4 | Quiz authoring | 96 | 480 | 13.3% |
| 5 | Live session core | 120 | 600 | 16.7% |
| 6 | Scoring and leaderboard | 56 | 280 | 7.8% |
| 7 | Analytics and export | 48 | 240 | 6.7% |
| 8 | Notifications, media and polish | 52 | 260 | 7.2% |
| 9 | Testing and hardening | 64 | 320 | 8.9% |
| 10 | Documentation and pilot | 40 | 200 | 5.6% |
| 11 | Non-labour | 0 | 160 | 4.4% |
| | **Total** | **604** | **3,600** | **100.0%** |

The 604 hours comprise 548 hours of student activity work, 28 hours of student stand-ups, and 28 hours of lecturer supervision. Student effort is therefore 576 hours in total, matching the Lab-06 fallback. The $3,600 estimate comprises $2,880 student labour, $560 lecturer labour, and $160 cash costs.

## Parametric cross-check

Using the fallback backlog size of 120 story points:

- 120 points × 6 hours/point × $5/hour = **$3,600**.
- At 5.4–6.8 hours/point, the comparison range is **$3,240–$4,080**.
- Bottom-up labour is $3,440 (student labour $2,880 plus lecturer labour $560), before $160 cash costs. It is close to the parametric $3,600 labour check and the total estimate remains within the comparison range.

## Basis of estimate

The rates come from the supplied Task 1 `rates.csv`: student developer $5/hour, lecturer (PM) $20/hour, Linode VPS $25/month, domain $15/year, and paid tools $45 one-off. The estimate includes four VPS bills ($100), one domain renewal ($15), and paid tools ($45). Lecturer supervision is 2 hours/week for 14 weeks (28 hours); student stand-ups are 0.5 hour × 4 students × 14 weeks (28 hours). Cash items are assigned to WBS 11 Non-labour. Indirect institutional overhead and laptops are excluded as stated in the Task 1 cost-management plan. Lab-04 was not conducted in this course; `lab05/` files (`activity-list.csv`, `estimates.csv`, `schedule.pod`) exist in the repository but use **days** (107.01 days across 23 activities) rather than hours, so Lab-06 uses the handout reference values (604 h, $3,600). The accuracy class is **definitive (−5%/+10%)**, as specified by Task 1. The fallback schedule used is: setup W1, accounts W2, authoring W3–4, live core W5–6, scoring W7, analytics W8, polish/stretch W9–10, testing W11–12, documentation W13, pilot W14; project management runs W1–14. Rate values are entered directly from `rates.csv`; Labour and Total remain formulas in `estimate.xlsx`, while `estimate.csv` contains their calculated values.
