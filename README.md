# Retail Revenue & Profit Intelligence

## Recruiter quick view

**Business question:** Which products, channels and regions drive retail revenue and profit, and how do margins change?

**Included artifacts:** Synthetic-data generation script, validation script, proposed DAX measures, Power BI theme, report-design PDF and an earlier PBIX.

**Important limitation:** The PBIX currently in this repository does **not** reproduce the synthetic-data report shown in the PDF — it is a legacy report on a different dataset (single `Sheet1` table: Beverage Brand, Retailer, City/State, Invoice Date, Operating Profit/Margin). The DAX measures and report interactions still require implementation and validation in Power BI Desktop. Do not treat the PDF as proof of a working interactive PBIX. See [RECONCILIATION.md](RECONCILIATION.md) for the full audit.

**Reproduction path:** Generate the dataset, validate it, then follow `BUILD_GUIDE.md` to create and check the interactive report. Keep the final PBIX and visual reference synchronized before presenting this as a completed dashboard.

**Verified KPIs (2026-12-23, isolated run, deterministic):** 1,200 synthetic orders, 360 distinct customers, 4,790 units, net sales INR 15,099,553.95, profit INR 3,819,871.35, cost INR 11,279,682.60, profit margin 25.30%, average order value INR 12,582.96. The static PDF's printed cards (INR 1.51Cr sales, INR 38.20L profit, 25.3% margin, etc.) and labelled charts reconcile with these figures at the PDF's rounding — details in [RECONCILIATION.md](RECONCILIATION.md). Synthetic data only; not real business results.

### Power BI portfolio project by Sumit Gole

Explore retail revenue, profitability, product mix, sales channels and regional performance through a **synthetic retail dataset**, reusable DAX measures and a two-page dashboard design.

> **Project maturity:** Data generator, documentation, visual reference PDF and an earlier/reference PBIX are included. The existing PBIX is **not** the interactive implementation of the synthetic-data PDF. A new matching PBIX still needs to be built and validated in Power BI Desktop.

## Business problem
A retailer needs to understand where revenue comes from, which categories contribute to profit, how regional and channel performance differs, and whether sales growth translates into margin. This project lays out an analytical reporting workflow for those questions using demonstration data.

## Tools and techniques
- **Power BI Desktop:** data modeling, relationships, report pages, slicers and visuals (implementation instructions)
- **DAX:** revenue, profit, margin, order value, customer count and year-over-year measures (proposed definitions)
- **Python 3:** deterministic synthetic transaction generator, standard library only
- **CSV:** transparent, inspectable source for the planned interactive report
- **JSON:** optional custom Midnight Teal report theme

## Project workflow
```text
generate_dataset.py
       |
       v
sumit_retail_sales.csv  [generated locally]
       |
       v
Power BI Desktop > Power Query > RetailSales
       |
       v
Calendar relationship + DAX measures
       |
       v
Executive Overview / Profitability Deep Dive
       |
       v
New validated PBIX > PDF export
```

## Planned report pages
**Executive Overview:** total sales, total profit, units sold, profit margin, monthly revenue trend, category contribution, regional breakdown, channel split and top products.

**Profitability Deep Dive:** category profit contribution, margin comparison, total orders, distinct customers, average order value and cost.

The [dashboard PDF](Sumit_Gole_Retail_Intelligence_Dashboard.pdf) is a **static design/reference**, not an export of the existing PBIX. Its printed KPI cards and labelled chart values **were reconciled against the generator output on 2026-12-23** and match at the PDF's rounding (see [RECONCILIATION.md](RECONCILIATION.md)); that does not make it a Power BI export.

## Repository contents

| File | Description |
|---|---|
| [generate_dataset.py](generate_dataset.py) | Reproducible synthetic data generator; creates 1,200 rows |
| [validate_dataset.py](validate_dataset.py) | Validates CSV schema, arithmetic and prints actual KPI totals |
| [DAX_measures.txt](DAX_measures.txt) | Proposed DAX for the generated CSV |
| [theme.json](theme.json) | Optional Midnight Teal theme |
| [BUILD_GUIDE.md](BUILD_GUIDE.md) | Steps to build and test a matching interactive dashboard |
| [RECONCILIATION.md](RECONCILIATION.md) | Verified KPI reconciliation (validator vs PDF) and PBIX mismatch audit |
| [Sumit_Gole_Retail_Intelligence_Dashboard.pdf](Sumit_Gole_Retail_Intelligence_Dashboard.pdf) | Static two-page dashboard reference |
| [Sumit_Gole_Retail_Store_Analysis.pbix](Sumit_Gole_Retail_Store_Analysis.pbix) | Separate legacy/reference report; **not aligned to the PDF** |

## Run locally
1. Install **Python 3** and **Power BI Desktop** (Windows).
2. Clone this repository and run:
   ```bash
   python generate_dataset.py
   python validate_dataset.py
   ```
3. Import the generated `sumit_retail_sales.csv` into Power BI Desktop and follow [BUILD_GUIDE.md](BUILD_GUIDE.md).
4. Build and save a **new** `Sumit_Gole_Retail_Intelligence.pbix`. Reopen, refresh, validate its KPIs and export the final report to PDF.

**CSV schema:** `OrderID`, `OrderDate`, `CustomerID`, `Region`, `Category`, `Product`, `Quantity`, `UnitPrice`, `DiscountRate`, `NetSales`, `Cost`, `Profit`, `Channel`.

## Data quality and limitations
- Synthetic transactions; no real customer or company data.
- The generator creates 1,200 transactions with deterministic pseudo-random choices (seed 1609; repeated runs are byte-identical). Run the validator for **actual** totals; the PDF figures reconcile with them at rounded precision, as documented in RECONCILIATION.md.
- DAX measures are **not verified** in the legacy PBIX.
- The theme is **not confirmed** to be applied in the legacy PBIX.
- The legacy PBIX has **not** been functionally tested in Power BI Desktop; read-only inspection of its layout/metadata confirms it uses a different dataset and the built-in `CY22SU11` theme, not `theme.json`.
- The PDF and legacy PBIX should **not** be presented as the same completed report.

## Ownership and inspiration
Synthetic-data workflow, documentation and project branding: **Sumit Gole**. The legacy PBIX was supplied as a reference and its underlying report design should not be represented as newly authored. General inspiration: [PowerBI-Project](https://github.com/sachinkumar1609/PowerBI-Project).

## Next milestone
Build and validate the new Power BI report using the generated CSV; export the PDF **from that report**, replace the static reference PDF, and then update this status.
