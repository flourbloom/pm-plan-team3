# Lab 06 · Cost and Budget Management — Realtime Quiz

## Budget Summary

- **Project budget:** **$4,235** (**definitive −5 % / +10 %** accuracy on the $3,600 bottom-up estimate, i.e., $3,420–$3,960 before reserves) — compared against the Lab-01 charter ROM summary figure of **"about $3,000"** (−50 % / +100 %).
  - Bottom-up estimate (BAC): **$3,600** (604 h = 576 student h + 28 lecturer h; $3,440 labour + $160 cash)
  - Contingency reserve (EMV of R1–R5): **$250** (PM-controlled via change log)
  - Cost baseline: **$3,850**
  - Management reserve (10 % of baseline, rounded): **$385** (sponsor-held)
  - Project budget: **$4,235** (released in 3 tranches: $1,500 W0, $1,500 W5, $1,235 W9)

## Deliverables

| File | Description |
|---|---|
| `cost-management-plan.md` | Full cost management plan (§1 categories & rates, §2 units & accuracy, §3 estimating approach, §4 baseline & reserves, §5 measurement & reporting, §6 change control) |
| `rates.csv` | Resource rates table (Labour & Cash) with units, basis, and dated sources (including $0 rows for Let's Encrypt TLS and declined backups) |
| `estimate.csv` | Bottom-up estimate exported values (35 rows: A01–A30, P01–P02, N01–N03; 604 h, $3,600) |
| `estimate.xlsx` | Formula-driven workbook with 5 sheets: `estimate`, `rollup` (`SUMIF`), `reserves` (EMV), `ev-detail` (W4 & W8 EV rules), `tco` (3-year TCO) |
| `estimate-summary.md` | WBS roll-up table, parametric cross-check (120 pts × 6 h/pt × $5 = $3,600), and basis of estimate |
| `cost-baseline.csv` | Time-phased weekly PV (W1–W14) with `Check = 0`, `WEEKLY_PV`, and `CUMULATIVE_PV` rows |
| `baseline.md` | Risk contingency EMVs, budget summary, reserve owners, funding tranches with headroom check, and Mermaid S-curve |
| `s-curve.png` | Rendered S-curve chart matching `cost-baseline.csv` `CUMULATIVE_PV` and the $3,850 cost baseline |
| `evm.csv` | Weekly earned value tracker (weeks 1–9) with PV from baseline, EV/AC, and formula columns for SV, CV, SPI, CPI, EAC, ETC, TCPI |
| `evm-status.md` | Week 4 and Week 8 status reports (3 EACs, ETC, VAC, TCPI, RAG thresholds), two-paragraph interpretations, and Mermaid SPI/CPI trend chart |
| `tco-business-case.md` | 3-year TCO (build vs. SaaS), cumulative chart, ROI (20.1%), payback (~26 months), NPV at 10% (+$673), sensitivity table, non-financial factors, and recommendation |
| `recovery-options.md` | *(Challenge)* Week-9 status table (CPI 0.80, SPI 0.85), three recovery options (A/B/C), comparison table, and recommendation |
| `CR-09.md` | *(Challenge)* Formal change request for scope trim (−$200) and partial reserve release ($90 contingency + $200 MR) to protect the week-14 pilot |
| `sponsor-briefing.md` | *(Challenge)* One-page executive briefing for the CCB with headline, four key numbers, Mermaid W1–W9 trend chart, recommendation, and decision due date |
| `checklist.md` | Team task breakdown, completion checkboxes, and Mermaid dependency flowchart |
| `README.md` | File list, inputs reused, budget summary vs. Lab-01 charter, and change log |

## Inputs Reused

| Earlier-Lab Input | Version / Status | How Used / Difference Note |
|---|---|---|
| `lab01/` project charter | v1.0 | Referenced ROM budget summary ("about $3,000", −50/+100 %) for comparison |
| Lab-04 WBS & dictionary | **Not conducted** | Used Lab-06 handout reference 10 WBS elements (+ WBS 11 Non-labour) |
| `lab05/activity-list.csv`, `lab05/estimates.csv`, `lab05/schedule.pod` | v1.0 | Exist in repo, but durations are expressed in **days** (107.01 days across 23 activities) rather than hours — used Lab-06 handout reference totals (604 h = 576 student h + 28 lecturer h, $3,600) and 14-week schedule |
| Lab-03 backlog size | fallback | Used 120 story points fallback for parametric cross-check |

## Change Log

| Date | Version | What Changed | Why |
|---|---|---|---|
| 2026-12-27 | v0.1 | Added `rates.csv` and `cost-management-plan.md` §1–2 (Task 1) | Establish resource rates, cost matrix, sunk/opportunity costs, and accuracy rules |
| 2026-12-28 | v0.2 | Added `estimate.csv`, `estimate.xlsx` (`estimate`, `rollup`, `reserves`), `estimate-summary.md`, `cost-baseline.csv`, `baseline.md`, `s-curve.png` (Tasks 2–3) | Build bottom-up estimate and time-phased cost baseline with EMV contingency and tranches |
| 2026-12-28 | v0.3 | Added `estimate.xlsx` (`tco`) and `tco-business-case.md` (Task 5.1) | Compare 3-year TCO of build vs. SaaS |
| 2026-12-29 | v0.4 | Added `estimate.xlsx` (`ev-detail`), `evm.csv`, and `evm-status.md` (Task 4) | Track earned value progress at weeks 4 and 8 |
| 2026-12-30 | v0.5 | Added `cost-management-plan.md` §3–6 (Task 5.2) | Complete estimating approach, reserves, EV rules, reporting, and change control |
| 2026-12-30 | v0.6 | Added `evm.csv` row 9, `recovery-options.md`, `CR-09.md`, and `sponsor-briefing.md` (Challenge) | Provide week-9 cost overrun recovery plan (CPI 0.80), CCB change request, and sponsor briefing |
| 2026-12-30 | v1.0 | Fixed `estimate-summary.md` table formatting, completed `tco-business-case.md` §3–6, fixed `ev-detail` sheet formulas and numeric cell types, cleaned `evm.csv` trailing prose, expanded `evm-status.md` with W4/W8 reports + chart, and created `README.md` (Task 5.3) | Resolve review findings and pass all Lab-06 rubric and submission checks |
