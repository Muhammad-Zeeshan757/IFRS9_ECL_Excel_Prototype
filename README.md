# IFRS 9 Expected Credit Loss (ECL) Calculation Model - Excel Prototype

A transparent, single-sheet **IFRS 9 Expected Credit Loss (ECL)** calculation prototype built in Microsoft Excel.

This repository represents **Part 1** of an open-source credit risk modeling series—demonstrating how to structure regulatory credit risk logic, survival-based PD curves, collateral netting, and stage migration rules transparently in Excel before scaling to automated **Python** pipelines or Enterprise EPM platforms (such as Jedox).

---

## 🎯 Overview & Purpose

Designing an audit-ready IFRS 9 engine requires clear visibility into cash flow amortization, marginal probability of default curves, stage transition tracking, and macroeconomic scenario weighting. This self-contained workbook models a single non-revolving commercial facility (`Facility_ID: 123`) across its remaining contractual life to calculate both **12-Month ECL** and **Lifetime ECL (LECL)**.

### Sample Facility Snapshot (Included in Model)

| Parameter | Sample Value | Description |
| :--- | :--- | :--- |
| **Client / Facility** | `ABC Ltd.` (`ID: 123`) | Non-Revolving Funded Facility (`Non Retail Others`) |
| **Segment & Rating** | `CR` / `ORR 9` | Corporate segment with Obligor Risk Rating 9 |
| **Principal & Accrued Profit** | `100,000,000` / `1,500,000` | Gross exposure prior to liquid collateral deduction |
| **Liquid Collateral Held** | `0` | Supports Cash Collateral, Lien Deposit, and GoP Sukuk Collateral |
| **Net Initial EAD (`EAD_Start`)** | `101,500,000` | Exposure at Default after liquid collateral deduction |
| **EIR & Discount Rate** | `13.00%` / `3.25%` | Effective Interest Rate (`13.00%`) & Contractual Rate (`3.25%`) |
| **Payment Frequency** | `4` (Quarterly) | 13 scheduled repayment periods through `2029-11-03` |
| **Staging & Migration** | `Stage 1` -> `Stage 2` | `SICR: Yes` triggers Lifetime ECL (`Final ECL = LECL`) |

---

## 📐 Mathematical Formulation

To ensure full model validation transparency, the core quantitative equations implemented in the workbook are defined below:

### 1. Cumulative & Marginal Survival PD
Cumulative Probability of Default (`PD_Cum`) at period `t` is derived using a continuous exponential hazard rate survival approach based on exact elapsed days (`D` to `D_t`):

    PD_Cum(t) = 1 - (1 - PD_12M) ^ ((D_t - D) / 365)

Marginal PD (`PD_M`) for period `t` represents the incremental default probability between consecutive reporting dates:

    PD_M(t) = PD_Cum(t) - PD_Cum(t - 1)

### 2. Effective Interest Rate (EIR) Discounting
In accordance with IFRS 9, future expected credit losses are discounted back to the valuation date (`2026-09-30`) using the facility's **Effective Interest Rate (`EIR = 13.00%`)** on an `Actual/365` day-count basis:

    DF(t) = 1 / (1 + EIR) ^ ((D_t - D) / 365)

### 3. Period-Level & Scenario-Weighted ECL
For each macroeconomic scenario `s` (`Best`, `Base`, `Worst`) and period `t`:

    ECL_s(t) = EAD_Start(t) × PD_M,s(t) × LGD_s(t) × DF(t)

Total **12-Month ECL** (`3,874,210.07`) and **Lifetime ECL** (`7,022,553.71`) are aggregated across all scenarios using configurable probability weights (`w_Best = 15%`, `w_Base = 60%`, `w_Worst = 25%`).

---

## ⚙️ Model & Rebuttable Assumptions

1. **Automated Annuity Amortization:** The model dynamically generates its own repayment schedule on an annuity basis derived directly from the facility's input parameters (`Principal`, `Profit Accrued`, `Discount Rate`, `Payment_Freq`, `Valuation_Date`, and `Expiry_Date`).
2. **Supported Payment Frequencies:** Accommodates multiple repayment structures:
   * `12` – Monthly
   * `4` – Quarterly
   * `2` – Semi-Annually
   * `1` – Yearly
   * `0` – Bullet Payment (where full principal and profit are settled at maturity, such as in Islamic financing **Murabaha / Sale Agreements**)
3. **Liquid Collateral Netting:** Eligible liquid collateral (`Cash Collateral`, `Lien Deposit`, and `GoP Sukuk Collateral`) is deducted directly from gross exposure to determine net `EAD`.
4. **Macroeconomic Scenario Weighting:** Incorporates three forward-looking macroeconomic scenarios (**Best**, **Base**, and **Worst**) with configurable probability weights (`15%`, `60%`, `25%`) applied across both PD and LGD parameters.
5. **SICR Trigger Criteria:** Evaluates Significant Increase in Credit Risk (`SICR`) using three primary indicators:
   * Current Days Past Due (`DPD_Current`) on the latest installment
   * Historical DPD performance over the trailing 1-year period (`DPD_30-59`, `DPD_60+`)
   * Obligor Risk Rating (`ORR`) deterioration
6. **Default Definition (`ORR 10`):** An Obligor Risk Rating (`ORR`) of `10` represents the regulatory default state (`PD = 100%` / Stage 3).
7. **6-Month Cooling-Off Period:** If a facility migrates into `Stage 2` or `Stage 3`, it must demonstrate consistent satisfactory performance across a **6-month cooling-off period** before curing back into `Stage 1`.
8. **Final ECL Recognition Rule:** Final ECL is governed by the post-cooling-off stage (`Stage_CoolOff`)—recognizing **12-Month ECL** for `Stage 1` and **Lifetime ECL (`LECL`)** for `Stage 2` or `Stage 3`.

---

## 🗂️ Workbook Architecture (Single-Tab Layout)

All inputs, schedules, and lookup matrices are consolidated onto a single worksheet for instant auditability (compatible with Excel 2016 / 2019 / 365):

* **Rows 1–10 (Facility & Summary Block):** Input parameters (blue cells), staging logic (`NPL`, `SICR`, `Stage`, `Stage_CoolOff`), and final ECL outputs (`12M_ECL`, `LECL`, `Final_ECL`).
* **Rows 12–25 (Cash Flow & ECL Engine):** Period-by-period amortization (`PMT = 9,697,234.13`), `EAD` trajectory, survival `PD` curves, `DF`, and scenario-level ECL calculations across 13 periods (`1,130` days).
* **Bottom Reference Matrices:** Embedded lookup tables for `PD` and `LGD` by `ORR` (1–10) and Segment (`CR`, `SME`, `AG`), `CCF` by facility code (`Non Retail Others`, `CC`, `LC`, `G`, `FG`), and historical `Facility_ID / Stage` tracking tables.

---

## 🚀 How to Use the Workbook

1. **Download** the `.xlsx` file from this repository.
2. **Modify Blue Input Cells:** Adjust facility parameters in the top summary block (e.g., `ORR`, `Principal`, `EIR`, `Payment_Freq`, `Liquid Collateral`, `DPD` buckets, or `SICR` status) to test different conventional and Islamic financing profiles.
3. **Update Lookup & Historical Tables:** Customize the `PD`, `LGD`, `CCF`, and historical `Facility_ID / Stage` tables at the bottom of the sheet to test stage-migration and cooling-off behavior.

---

## ➡️ What's Next?
* **Part 2 (Coming Soon):** A **Python** implementation (`pandas` & `numpy`) replicating this exact mathematical engine and assumption set to process thousands of loan facilities in seconds.

---

## ⚠️ Disclaimer
*All client names, facility identifiers, balances, collateral values, and risk parameters in this workbook are illustrative dummy data created strictly for educational and prototyping purposes.*

