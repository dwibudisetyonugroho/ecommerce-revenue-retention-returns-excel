# End-to-End E-Commerce Revenue, Retention & Returns Intelligence

An end-to-end data analytics case study built in **Microsoft Excel (Power Query, Power Pivot Data Model & DAX)** on ~90 MB of e-commerce transaction logs (**1,067,371 raw records**). Guided by the **10-stage IBM Foundational Methodology for Data Science**, this project audits raw transactional anomalies, builds a 4-table Star Schema, segments customers with quintile-based RFM and cohort retention, and reconciles every pound down to `-£0.00`.

---

## Executive Snapshot

* **Dataset:** `online_retail_II.csv` (Dec 1, 2009 – Dec 9, 2011 | 1,067,371 raw lines → **1,033,036 verified unique records**)
* **Target Stakeholder:** Head of E-Commerce
* **Total Net Commercial Revenue:** **£19,003,147.78** (`£18,927,399.07` Net Merchandise + `+£75,748.71` Net Fees, Postage & Discounts)
* **Merchandise Return Rate:** **3.65%** (`£716,462.57` across `467,740` returned units)
* **Orders & Basket Size:** **39,516** valid orders | **£497.11** AOV (gross merchandise)
* **Repeat Buyer Engine:** **72.35%** repeat customer rate among active registered buyers
* **Audit Status:** **-£0.00** reconciliation variance against raw ledger totals

---

## Key Business Findings

1. **Champions Anchor Revenue, While 472 High-Value Accounts Are Slipping Away**
   * **1,257 Champions** generate **£11.29M** (~60% of net merchandise sales) with a healthy **2.52%** return rate.
   * **472 `At Risk (High Value)`** accounts representing **£1.32M** in past net sales have not ordered in 6+ months and carry a **5.51%** return rate—more than double Champions—pointing to fulfillment or return friction as a churn driver.
2. **A £2.57M Unregistered Guest Blind Spot**
   * Guest checkouts (`Customer ID` missing) generate **£2.57M** in net merchandise sales (**13.11%** of gross sales) at the highest AOV (**£881.34** vs. **£466.43** for registered accounts) and virtually zero returns (**0.25%**), yet cannot be tracked across orders or reached by retention campaigns.
3. **Return Value Is Heavily Skewed by Two Bulk Reversals and Localized Hotspots**
   * Just two cancelled bulk orders (`23843` *Paper Craft, Little Birdie* at **£168,469.60** and `23166` *Medium Ceramic Top Storage Jar* at **£77,479.64**) account for **34.3%** of all merchandise return value.
   * Among major markets (≥£50k gross sales), **Spain** stands out with a **13.25%** return rate (compared to **0.67%** in the Netherlands and **0.90%** in Australia). At the SKU level, `23113` (*Pantry Chopping Board*) lost **£4,803.06** to returns against only **£1,065.44** in net sales.
4. **Wholesale-Style Demand Timing**
   * Valid order volume peaks **Sunday through Thursday between 10:00 and 15:00** (peaking at **12:00** with **6,369 orders**), with Thursday active through `20:00` and Saturday nearly idle (**37 orders** across two years).

---

## Dashboard Tour

### 1. Executive Overview
![Executive Overview](images/01_executive_overview.jpg)
*Gross-to-net KPI strip, synced Year / Customer Type / Country slicers, monthly revenue vs. return rate trend (with Dec 2011 partial-month callout), RFM revenue breakdown, and Top 5 markets.*

### 2. Revenue Drivers, Demand Timing & Non-Merchandise Fees
![Revenue and Products](images/02_revenue_and_products.jpg)
*Top 10 merchandise SKUs, Top 10 international markets (excluding UK via dedicated DAX measures), Day-of-Week × Order-Hour heatmap, and non-merchandise offset breakdown (`DOT`/`POST` vs. `AMAZONFEE`/`BANK CHARGES`/`M`/`D`).*

### 3. Customer Retention, RFM Segmentation & Cohort Matrix
![Retention and RFM](images/03_retention_and_rfm.jpg)
*MECE quintile RFM scorecard, Registered vs. Guest economics, and a 25-month acquisition cohort retention matrix showing sustained 20%–50% long-tail retention in early cohorts.*

### 4. Returns, Cancellations & Revenue Leakage Diagnostics
![Returns and Leakage](images/04_returns_and_leakage.jpg)
*Top 10 returned SKUs comparing return value vs. net sales, return rate across major markets, and return behavior across RFM segments.*

### 5. IBM Methodology, Audit Trail & Recommendations
![Methodology and Audit](images/05_methodology_and_audit.jpg)
*Full 10-stage IBM lifecycle summary, row count waterfall (`1,067,371 → 1,033,036`), `-£0.00` financial reconciliation check, data caveats, and prioritized stakeholder actions.*

---

## Data Engineering & Analytical Highlights

### Why Power Query + Power Pivot (Instead of Flat Worksheets)
* **Bypassing Excel Row Limits:** At `1,067,371` rows, opening the CSV directly would silently truncate `18,795` records past Excel's `1,048,576`-row limit. Loading through Power Query directly into the compressed Data Model preserves 100% of records with smooth slicer performance.
* **Fixing Regional Locale Corruption on Ingestion:** Windows regional settings treated `.` as a thousands separator rather than a decimal point, inflating `Price` (`6.95 → 695`, `2.1 → 21`) and `Customer ID` (`13085.0 → 130850`) during auto-detection. Enforcing `UTF-8 (65001)` and explicit `en-US` locale parsing resolved all conversions with `0` errors.
* **Star Schema Design:** Cleaned once in a connection-only staging query (`stg_OnlineRetail`), then split into **`Fact_Transactions`** (`1,033,036`), **`Dim_Product`** (`5,131`), **`Dim_Customer`** (`5,943`), and **`Dim_Calendar`** (`739`). `StockCode` and `Invoice` were uppercased to prevent Power Pivot case-insensitive key collisions (`M` vs. `m`).

![Star Schema Diagram](images/star_schema_diagram.png)

### The Stage 8 Audit Catch (£278k Fee Misclassification)
During initial Stage 8 evaluation, auditing top returned SKUs exposed **`AMAZONFEE` (£241,988.30)** and **`BANK CHARGES` (£36,001.49)** still tagged as physical merchandise—alongside `ADJUST`, `ADJUST2`, `GIFT_0001_*`, and `TEST001`/`TEST002`. Looping back to Stage 6 to reclassify those non-product codes:
* Corrected the true **Merchandise Return Rate** from **5.06% → 3.65%**.
* Corrected **Guest Return Rate** from an apparent **10.95% → 0.25%** (the fees had carried null Customer IDs).

---

## Project Structure

* `workbook/Ecommerce_Intelligence_CaseStudy.xlsx` — Complete Excel workbook with Power Query ETL, Data Model, DAX measures, and 5 dashboard tabs.
* `presentation/` — Executive slide deck (`.pptx` and browser-ready `.pdf`).
* `docs/` — Full written case study documentation (`.docx` and `.pdf`).
* `scripts/` — Extracted Power Query M scripts and DAX measure definitions for easy review.
* `images/` — Dashboard and Data Model exports.

---

## How to Reproduce / Refresh

1. Download the `Online Retail II` dataset (`online_retail_II.csv`, ~90 MB) from the UCI Machine Learning Repository / Kaggle (excluded from this repo due to file size).
2. Open `workbook/Ecommerce_Intelligence_CaseStudy.xlsx` in Microsoft Excel (Windows, Microsoft 365 or Excel 2019+ with Power Pivot enabled).
3. Update the CSV file path in the `Source` step of `stg_OnlineRetail` inside **Data → Queries & Connections → Edit**.
4. Click **Data → Refresh All** to rebuild the Star Schema, recalculate RFM segments, and update all dashboards and audit checks.

---

## Recommendations Summary

1. **Win back `472` `At Risk (High Value)` accounts** via direct account-manager outreach and resolution of past delivery/return issues.
2. **Convert `£2.57M` in Guest orders** into registered accounts with lightweight checkout/post-order incentives to enable cohort retention marketing.
3. **Add bulk-order confirmation gates** to curb extreme reversals (`23843`, `23166`) and audit shipping/quality in **Spain (`13.25%`)** and SKU **`23113`**.
4. **Align promotional sends and support staffing** to the **Sun–Thu `10:00–15:00`** demand peak, backed by a 1-click monthly `Refresh All` cadence.